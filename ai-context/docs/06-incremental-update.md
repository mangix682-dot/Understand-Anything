# 06 · 增量更新与指纹机制

跑一次完整的 `/understand` 在中型仓库通常 5–10 分钟（5 个并行 Agent × 大量 LLM 调用）。**Understand-Anything 设计了一套基于结构指纹的增量更新机制**，让 git commit 后 80% 的更新在「零 LLM token」内完成。

> 关键文件：
> - `packages/core/src/fingerprint.ts` (386 行) - 指纹生成与比较
> - `packages/core/src/change-classifier.ts` (144 行) - 决策矩阵
> - `packages/core/src/staleness.ts` (91 行) - git diff + graph merge
> - `understand-anything-plugin/hooks/hooks.json` - PostToolUse / SessionStart
> - `understand-anything-plugin/hooks/auto-update-prompt.md` (227 行) - 自动更新流程

---

## 6.1 问题：增量为什么难？

朴素的方案是：

```
git diff lastCommit..HEAD --name-only → 重分析这些文件 → 合并图谱
```

但有几个隐藏陷阱：

1. **格式化提交「假改」**：Prettier 改了一千个文件的引号 → 全量重分析 → 浪费 5 分钟
2. **重命名一个变量「真假改」**：函数 body 改了，但签名没变 → 应跳过下游影响分析
3. **新增目录**：`mkdir src/billing/` 不仅要分析新文件，还要重跑 layer 划分（架构变了）
4. **大重构「应放弃增量」**：60% 文件结构变化时，partial 合并产生的图谱不如全量重建一致

Understand-Anything 把这些情况编码成 4 档动作：`SKIP / PARTIAL_UPDATE / ARCHITECTURE_UPDATE / FULL_UPDATE`。

---

## 6.2 Fingerprint：结构指纹

### 6.2.1 数据结构

```ts
// fingerprint.ts:9-46
interface FunctionFingerprint {
  name: string;
  params: string[];
  returnType?: string;
  exported: boolean;
  lineCount: number;            // 用于「显著体量变化」检测
}

interface ClassFingerprint {
  name: string;
  methods: string[];            // 已排序
  properties: string[];         // 已排序
  exported: boolean;
  lineCount: number;
}

interface ImportFingerprint {
  source: string;               // 模块路径
  specifiers: string[];         // 已排序
}

interface FileFingerprint {
  filePath: string;
  contentHash: string;          // SHA-256
  functions: FunctionFingerprint[];
  classes: ClassFingerprint[];
  imports: ImportFingerprint[];
  exports: string[];
  totalLines: number;
  hasStructuralAnalysis: boolean; // 没有 tree-sitter 支持时为 false
}

interface FingerprintStore {
  version: "1.0.0";
  gitCommitHash: string;
  generatedAt: string;
  files: Record<string, FileFingerprint>;  // key: 项目相对路径
}
```

整个 store 持久化为 `.understand-anything/fingerprints.json`，作为下次更新的对比基线。

### 6.2.2 指纹的「无关」字段

注意指纹**不**包含：

- 函数 / 类的实现内容
- 注释
- 局部变量
- 调用图细节

只保留**「会影响知识图谱节点和边的元素」**：函数名、参数、返回类型、导出状态、类成员、import / export 列表。这正是「COSMETIC vs STRUCTURAL」的关键边界 —— 只有这些字段变了，下游图谱才需要更新。

### 6.2.3 生成时机

`buildFingerprintStore()` 在 Phase 7 SAVE 阶段调用：

```ts
// fingerprint.ts:253-291
function buildFingerprintStore(projectDir, filePaths, registry, gitCommitHash): FingerprintStore {
  const files: Record<string, FileFingerprint> = {};
  for (const filePath of filePaths) {
    const content = readFileSync(absolutePath, "utf-8");
    const analysis = registry.analyzeFile(filePath, content);   // 复用 PluginRegistry
    if (analysis) {
      files[filePath] = extractFileFingerprint(filePath, content, analysis);
    } else {
      // 无 tree-sitter 支持：仅 contentHash（保守：任何修改 = STRUCTURAL）
      files[filePath] = {
        filePath, contentHash: contentHash(content),
        functions: [], classes: [], imports: [], exports: [],
        totalLines: content.split("\n").length,
        hasStructuralAnalysis: false,
      };
    }
  }
  return { version: "1.0.0", gitCommitHash, generatedAt: ..., files };
}
```

**关键设计**：用同一个 `PluginRegistry` 做指纹和图谱分析 → 保证基线和增量的解析逻辑完全一致，不会因解析器升级导致假阳性。

---

## 6.3 ChangeLevel：三档变更分级

```ts
// fingerprint.ts:48
type ChangeLevel = "NONE" | "COSMETIC" | "STRUCTURAL";
```

### 6.3.1 比较算法

```ts
// fingerprint.ts:131-246
function compareFingerprints(oldFp, newFp): FileChangeResult {
  // 1. 快速路径：contentHash 相同 → NONE
  if (oldFp.contentHash === newFp.contentHash) return { changeLevel: "NONE", details: [] };

  // 2. 保守路径：任一指纹无结构分析 → STRUCTURAL
  if (!oldFp.hasStructuralAnalysis || !newFp.hasStructuralAnalysis)
    return { changeLevel: "STRUCTURAL", details: ["no structural analysis available"] };

  // 3. 函数对比
  for (const name of newFuncNames) if (!oldFuncNames.has(name)) details.push(`new function: ${name}`);
  for (const name of oldFuncNames) if (!newFuncNames.has(name)) details.push(`removed function: ${name}`);
  for (const newFn of newFp.functions) {
    const oldFn = ...;
    if (JSON.stringify(oldFn.params) !== JSON.stringify(newFn.params)) details.push(`params changed: ${newFn.name}`);
    if (oldFn.returnType !== newFn.returnType)            details.push(`return type changed: ${newFn.name}`);
    if (oldFn.exported !== newFn.exported)                details.push(`export status changed: ${newFn.name}`);
    // 体量大幅变化 (>50% 增长或缩水) → 视为可能的语义变化
    const ratio = newFn.lineCount / oldFn.lineCount;
    if (ratio > 1.5 || ratio < 0.5)
      details.push(`significant size change: ${newFn.name} (${oldFn.lineCount} → ${newFn.lineCount} lines)`);
  }

  // 4. 类对比（new/removed + methods/properties/exported 各自比较）
  // 5. import 对比（按 source + 排序后 specifiers 拼字符串）
  // 6. export 对比（排序后比较）

  if (details.length > 0) return { changeLevel: "STRUCTURAL", details };
  return { changeLevel: "COSMETIC", details: ["internal logic changed (no structural impact)"] };
}
```

### 6.3.2 分级直觉

| 修改类型 | 级别 | 原因 |
|--------|------|------|
| 缩进 / 改注释 / 重排函数 body | COSMETIC | contentHash 变 但所有签名不变 |
| 改 Prettier 单引号 → 双引号 | COSMETIC | 只是引号 |
| 重命名局部变量 | COSMETIC | 名字、签名、import 都不动 |
| 新增 / 删除函数 | STRUCTURAL | 节点数量变化 |
| 改函数参数 / 返回类型 | STRUCTURAL | edge 描述可能要变 |
| 新增 import | STRUCTURAL | 边数量变化 |
| 函数从 50 行变 200 行 | STRUCTURAL | "significant size change" |
| `export` 状态翻转 | STRUCTURAL | 节点的「可见性」语义变化 |

### 6.3.3 「显著体量变化」的取舍

`ratio > 1.5 || ratio < 0.5` 这条规则把「函数从 50 行变 200 行」也算 STRUCTURAL。理由：
- 体量大幅变化通常意味着语义重构（增添了大段新逻辑）
- summary 应该重写
- 复杂度等级（simple → moderate → complex）可能要调

代价：偶尔会因「补了一段 debug 日志」而误判，但保守策略对图谱质量更友好。

---

## 6.4 ChangeAnalysis：单次比对结果

```ts
// fingerprint.ts:56-63
interface ChangeAnalysis {
  fileChanges: FileChangeResult[];     // 每个变更文件的结果
  newFiles: string[];                   // 新增文件（不在 store 里）
  deletedFiles: string[];               // 删除文件（store 里但磁盘上没了）
  structurallyChangedFiles: string[];   // STRUCTURAL 列表
  cosmeticOnlyFiles: string[];          // COSMETIC 列表
  unchangedFiles: string[];             // NONE 列表
}
```

`analyzeChanges()` 把 `git diff` 输出与 store 对比，生成完整 ChangeAnalysis。

---

## 6.5 UpdateDecision：4 档动作矩阵

`change-classifier.ts` 把 ChangeAnalysis 翻译为可执行决策：

```ts
// change-classifier.ts:4-10
interface UpdateDecision {
  action: "SKIP" | "PARTIAL_UPDATE" | "ARCHITECTURE_UPDATE" | "FULL_UPDATE";
  filesToReanalyze: string[];
  rerunArchitecture: boolean;
  rerunTour: boolean;
  reason: string;
}
```

### 6.5.1 决策矩阵

| 条件 | 动作 | rerun architecture? | rerun tour? |
|------|------|------|------|
| 全部 NONE / COSMETIC | **SKIP** | ❌ | ❌ |
| 结构变更文件 ≤10，无目录结构变化 | **PARTIAL_UPDATE** | ❌ | ❌ |
| 出现新目录 / 删目录，**或** 11–30 文件结构变化 | **ARCHITECTURE_UPDATE** | ✅ | ✅ |
| > 30 文件，**或** > 50% 文件结构变化 | **FULL_UPDATE** | ✅（建议用户改用 `/understand --full`） | ✅ |

### 6.5.2 详细代码

```ts
// change-classifier.ts:21-87
function classifyUpdate(analysis, totalFilesInGraph, allKnownFiles): UpdateDecision {
  const structuralCount = structurallyChangedFiles.length + newFiles.length + deletedFiles.length;

  // 完全无结构变化 → SKIP
  if (structuralCount === 0) {
    return { action: "SKIP", filesToReanalyze: [], rerunArchitecture: false, rerunTour: false,
             reason: cosmeticCount > 0
               ? `${cosmeticCount} file(s) have cosmetic-only changes`
               : "No changes detected" };
  }

  // 太多变化 → 推荐全量重建
  if (structuralCount > 30 || (totalFilesInGraph > 0 && structuralCount / totalFilesInGraph > 0.5)) {
    return { action: "FULL_UPDATE", filesToReanalyze: [...], rerunArchitecture: true, rerunTour: true,
             reason: `${structuralCount} files have structural changes — full rebuild recommended` };
  }

  // 目录结构变化 or >10 文件 → 架构级更新
  const hasDirectoryChanges = detectDirectoryChanges(newFiles, deletedFiles, allKnownFiles);
  if (hasDirectoryChanges || structuralCount > 10) {
    return { action: "ARCHITECTURE_UPDATE", filesToReanalyze, rerunArchitecture: true, rerunTour: true,
             reason: hasDirectoryChanges ? "Directory structure changed" : "..." };
  }

  // 局部变化 → 只重分析这几个文件，不动 layers/tour
  return { action: "PARTIAL_UPDATE", filesToReanalyze, rerunArchitecture: false, rerunTour: false,
           reason: `${structuralCount} file(s) have structural changes: ${summarizeChanges(analysis)}` };
}
```

### 6.5.3 目录变化检测

```ts
// change-classifier.ts:94-114
function detectDirectoryChanges(newFiles, deletedFiles, allKnownFiles): boolean {
  const existingDirs = new Set(allKnownFiles.map(f => topDirectory(f)).filter(Boolean));
  for (const f of newFiles)
    if (topDirectory(f) && !existingDirs.has(topDirectory(f))) return true;
  for (const f of deletedFiles)
    if (topDirectory(f) && !existingDirs.has(topDirectory(f))) return true;
  return false;
}
```

只看顶级目录段（`src/billing/foo.ts` 的 top dir 是 `src`）。新增 `billing/` 目录 → 触发 architecture 更新；新增 `src/util/` 子目录 → 不算（仍属 `src`）。

---

## 6.6 Hook 集成：自动触发

`understand-anything-plugin/hooks/hooks.json` 定义两个钩子：

### 6.6.1 PostToolUse Hook（Bash 命令拦截）

```json
{
  "matcher": "Bash",
  "command": "printf '%s' \"$TOOL_INPUT\" | grep -qE 'git\\s+(commit|merge|cherry-pick|rebase)'
              && [ -f .understand-anything/config.json ]
              && grep -q '\"autoUpdate\".*true' .understand-anything/config.json
              && [ -f .understand-anything/knowledge-graph.json ]
              && echo \"[understand-anything] Commit detected with auto-update enabled.
                       You MUST read the file at ${CLAUDE_PLUGIN_ROOT}/hooks/auto-update-prompt.md
                       and execute its instructions to incrementally update the knowledge graph.\"
              || true"
}
```

触发条件（**逻辑 AND**）：
1. 当前 Bash 命令包含 `git commit / merge / cherry-pick / rebase`
2. 项目有 `.understand-anything/config.json` 且 `autoUpdate: true`
3. 已有 `knowledge-graph.json`

满足时 echo 一段提示注入到主 session，**强制 LLM** 读取 `auto-update-prompt.md` 并执行。

### 6.6.2 SessionStart Hook（陈旧检测）

```json
{
  "command": "[ -f .understand-anything/config.json ]
              && grep -q '\"autoUpdate\".*true' .understand-anything/config.json
              && [ -f .understand-anything/meta.json ]
              && [ -f .understand-anything/knowledge-graph.json ]
              && [ \"$(node -p \"... meta.json gitCommitHash\")\" != \"$(git rev-parse HEAD)\" ]
              && echo \"[understand-anything] Knowledge graph is stale. ...\""
}
```

每次 Claude Code 会话启动时，对比 `meta.json` 里记录的 commitHash 与当前 HEAD —— 不一致就提示 LLM 自动跑增量。

### 6.6.3 启用方式

```bash
/understand --auto-update
# 写入 .understand-anything/config.json: {"autoUpdate": true}
```

或：

```bash
/understand --no-auto-update    # 关闭
```

---

## 6.7 auto-update-prompt.md：增量主流程

`hooks/auto-update-prompt.md` (227 行) 是 hook 触发后的执行剧本：

```
Phase 0  Pre-flight (零 token)
  · 读 meta.json 拿到 lastCommitHash
  · git diff lastCommitHash..HEAD --name-only
  · 过滤为源码文件
  · 完全无变化 → 仅更新 meta.json STOP
  · 仅非源码变化 → 同上 STOP
        ↓
Phase 1  Fingerprint Check (零 LLM token)
  · 写一段 fingerprint-check.mjs
  · 跑 analyzeChanges + classifyUpdate
  · 写 change-analysis.json
  · 决策门：
    - SKIP → 仅更新 meta.json hash STOP「Zero tokens spent」
    - FULL_UPDATE → 报告并建议手动 /understand --full STOP
    - PARTIAL / ARCHITECTURE → 进入 Phase 2
        ↓
Phase 2  Targeted Re-Analysis (本流程唯一的 LLM 阶段)
  · file-analyzer × 5 并行，仅分析 filesToReanalyze
  · merge-batch-graphs.py 合并
  · 用 mergeGraphUpdate() 把新 nodes/edges 注入 existing graph
        ↓
Phase 3  Architecture Re-run (仅 ARCHITECTURE_UPDATE)
  · 重跑 architecture-analyzer
  · 重跑 tour-builder
        ↓
Phase 4  Save
  · 写 knowledge-graph.json
  · 更新 fingerprints.json (新基线)
  · 更新 meta.json gitCommitHash
```

---

## 6.8 mergeGraphUpdate：节点级合并算法

```ts
// staleness.ts:54-90
function mergeGraphUpdate(existingGraph, changedFilePaths, newNodes, newEdges, newCommitHash): KnowledgeGraph {
  const changedSet = new Set(changedFilePaths);

  // 1. 算出要删的节点 ID（属于变更文件的旧节点）
  const removedNodeIds = new Set(
    existingGraph.nodes
      .filter(n => n.filePath !== undefined && changedSet.has(n.filePath))
      .map(n => n.id)
  );

  // 2. 保留不属于变更文件的节点
  const retainedNodes = existingGraph.nodes.filter(n => !removedNodeIds.has(n.id));

  // 3. 保留 source 和 target 都不在删除集合的边
  const retainedEdges = existingGraph.edges.filter(
    e => !removedNodeIds.has(e.source) && !removedNodeIds.has(e.target)
  );

  // 4. 合并新内容
  return {
    ...existingGraph,
    project: { ...existingGraph.project, gitCommitHash: newCommitHash, analyzedAt: ... },
    nodes: [...retainedNodes, ...newNodes],
    edges: [...retainedEdges, ...newEdges],
  };
}
```

**关键策略**：按 `filePath` 维度整体替换 —— 文件 X 的所有相关节点（file:X / function:X:foo / class:X:Bar）连同涉及它们的所有边一起删除，再 append 新分析结果。这避免了「保留旧函数节点 + 添加新函数节点」造成的重复。

> 注意：`layers` 和 `tour` 在 PARTIAL_UPDATE 下**不更新**，可能出现微小不一致（旧的 layer 还引用着已经删掉再 append 的同 ID 节点 —— 通常 ID 也保持稳定，所以没问题）。架构级更新会重跑 layer/tour。

---

## 6.9 性能数据（参考）

仍以 cc-switch 仓库（~600 文件）为例：

| 场景 | 全量 `/understand` | 增量 hook（auto-update） |
|------|------|------|
| Prettier 格式化全文件 | 5–10 min, 数十 K token | **< 5 s, 0 token**（全 COSMETIC） |
| 改 1 个函数的内部实现 | 同上 | **< 5 s, 0 token**（COSMETIC） |
| 新增 1 个文件 + 1 个函数 | 同上 | ~30 s, ~5K token（PARTIAL × 1 file） |
| 新增整个 `src/billing/` 目录（10 文件） | 同上 | ~2 min, ~30K token（ARCHITECTURE） |
| 大重构（150 文件） | 同上 | 触发 FULL_UPDATE，提示用户手动跑 `--full` |

> 实际数字取决于文件大小、模型选择、网络延迟。但「Prettier 提交 = 0 token」这个性质是恒成立的，体感节省非常明显。

---

## 6.10 设计哲学小结

1. **「能不调 LLM 就不调」**：fingerprint check 在 Phase 1 用纯 Node 脚本完成 SKIP 判定，零 token。
2. **「保守优先于激进」**：无 tree-sitter 支持的文件 → 保守视为 STRUCTURAL；体量大幅变化 → 视为 STRUCTURAL；用户的 happy path（COSMETIC 跳过）零误伤。
3. **「数量阈值 + 类型阈值」复合判断**：30 文件 / 50% 比例 / 10 文件 / 目录结构变化 都参与决策，避免单一指标失真。
4. **Hook 强制注入**：使用 PostToolUse + SessionStart 两个 hook 冗余触发，不依赖用户主动跑命令。
5. **指纹与图谱共用 PluginRegistry**：保证比较逻辑与建图逻辑一致，避免因解析器升级导致全量误判。
6. **filePath 维度整体替换**：合并算法简单、可靠、没有节点冗余风险。

下一篇：[`07-dashboard.md`](./07-dashboard.md) 拆解前端可视化层。
