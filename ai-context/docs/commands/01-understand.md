# `/understand` —— 主分析命令

`/understand` 是整个插件的「心脏」，负责把一个项目目录变成完整的 `knowledge-graph.json`。本篇按 9 个阶段（Phase 0 / 0.5 / 1 / 2 / 3 / 4 / 5 / 6 / 7）拆解，每阶段标注**调用的代码文件、Agent prompt 文件、读写的文件路径**。

---

## 元信息

| 项 | 值 |
|---|---|
| **命令注册** | `skills/understand/SKILL.md` (前置 frontmatter `name: understand`) |
| **可选参数** | `--full` / `--auto-update` / `--no-auto-update` / `--review` / `--language <lang>` / 任意 `<dir>` |
| **主产物** | `<PROJECT_ROOT>/.understand-anything/knowledge-graph.json` |
| **元数据** | `meta.json`、`fingerprints.json` |
| **运行时长** | 中型仓库（500–1000 文件）约 5–10 分钟（5 个并行 Agent） |
| **Token 消耗** | 约 30–80 K（取决于文件数与是否走 `--review`） |

> SKILL.md 共 779 行，是流水线的「编排剧本」；以下每阶段标注的是它内部对应的 Phase 序号。

---

## 阶段总览

```
Phase 0     Pre-flight                ← 决定走全量 / 增量 / review-only / STOP
Phase 0.5   Ignore Configuration      ← 生成或确认 .understandignore
Phase 1     SCAN                      ← project-scanner 扫全树
Phase 2     ANALYZE (×5 并行)          ← file-analyzer 处理每批文件
            └ merge-batch-graphs.py    ← 确定性合并 + 归一化
Phase 3     ASSEMBLE REVIEW           ← assemble-reviewer 校对
Phase 4     ARCHITECTURE              ← architecture-analyzer 划分 layers
Phase 5     TOUR                      ← tour-builder 生成学习路线
Phase 6     REVIEW                    ← 内联校验（默认）或 graph-reviewer (--review)
Phase 7     SAVE                      ← 写最终图谱 + 指纹 + 清理
```

---

## Phase 0 — Pre-flight

### 触发的代码 / 提示文件

无 Agent 调用，全部由主流程在 SKILL.md 内联完成。

### 读写

| 操作 | 路径 | 用途 |
|---|---|---|
| 读 | `<PROJECT_ROOT>/.understand-anything/knowledge-graph.json` | 判断是否已有图谱 |
| 读 | `<PROJECT_ROOT>/.understand-anything/meta.json` | 取 `gitCommitHash` |
| 读 | `<PROJECT_ROOT>/.understand-anything/config.json` | 取 `outputLanguage` |
| 读 | `<PROJECT_ROOT>/README.md` 或 `README.rst`、`readme.md` | 注入 Agent 上下文（前 3000 字） |
| 读 | 主清单：`package.json` / `pyproject.toml` / `Cargo.toml` / `go.mod` / `pom.xml` | framework 推断辅助 |
| 读 | `find <PROJECT_ROOT> -maxdepth 2 -type f -not -path '*/node_modules/*' ...` 输出 | 顶层目录树（前 100 行） |
| 写 | `<PROJECT_ROOT>/.understand-anything/config.json` | 仅在 `--auto-update` / `--no-auto-update` / `--language` 出现时 |
| 写 | `<PROJECT_ROOT>/.understand-anything/intermediate/` | 创建目录 |
| 写 | `<PROJECT_ROOT>/.understand-anything/tmp/` | 创建目录 |

### 关键决策

```
| 已有图谱? | commit 变化? | 动作 |
| 否       | -          | 全量 |
| 是       | 否         | 询问用户：(a) --full / (b) --review / (c) STOP |
| 是       | 是         | 增量 (走 git diff lastCommit..HEAD) |
| --review | -          | 把现有 knowledge-graph.json 复制为 intermediate/assembled-graph.json，跳到 Phase 6 |
```

git worktree 重定向：若检测到当前在 worktree 中（`git rev-parse --git-dir != --git-common-dir`），自动把 `PROJECT_ROOT` 改为主仓库根，避免 `.understand-anything/` 被清理（issue #133）。

### Subdomain 合并

若 `.understand-anything/` 下存在 `*-knowledge-graph.json`（不含 `knowledge-graph.json` 本身），自动调用：

```
python <PLUGIN_ROOT>/skills/understand/merge-subdomain-graphs.py <PROJECT_ROOT>
```

合并所有子域图谱到主 `knowledge-graph.json`（节点 / 边按 ID 去重）。

---

## Phase 0.5 — Ignore Configuration

### 读写

| 操作 | 路径 |
|---|---|
| 读 | `<PROJECT_ROOT>/.understand-anything/.understandignore`（如存在） |
| 读 | `<PROJECT_ROOT>/.gitignore`（首次自动生成 starter 时） |
| 写 | `<PROJECT_ROOT>/.understand-anything/.understandignore`（首次创建 starter） |

### 行为

- **存在 `.understandignore`**：报告「已找到，确认后继续」，**等待用户输入**
- **不存在**：跑一段 Node.js 一次性脚本，从 `.gitignore` 取规则去重默认 `node_modules/` / `.git/` / `dist/` ... 后写入 starter，**等待用户确认**

> 这是流水线**唯一会等用户输入**的阶段。

---

## Phase 1 — SCAN

### 触发的代码 / 提示文件

| 类型 | 路径 |
|---|---|
| Agent prompt | `<PLUGIN_ROOT>/agents/project-scanner.md`（约 23 KB） |
| Agent 写脚本 | `<PROJECT_ROOT>/.understand-anything/tmp/ua-project-scan.js`（Node.js，由 Agent 现写现跑） |

### 调用方式

主 SKILL 用 Task 工具 dispatch 一个子 Agent，prompt 由 `project-scanner.md` 拼接以下注入内容：

```
> Project root: <PROJECT_ROOT>
> Write output to: <PROJECT_ROOT>/.understand-anything/intermediate/scan-result.json
> $LANGUAGE_DIRECTIVE  (例: "Generate description in Chinese")
> README content (前 3000 字)
> Manifest content
> Top directory tree
```

### Agent 内部两阶段

#### Agent Phase 1（Discovery Script）

Agent 写一个 Node.js 脚本到 `tmp/ua-project-scan.js`，脚本完成：

1. 递归扫文件（应用 `.understandignore` 与默认排除）
2. 分类 `fileCategory`（code / config / docs / infra / data / script / markup）
3. 按扩展名 / shebang 检测语言
4. 解析主清单 → 推断 frameworks
5. **解析每个代码文件的 import**（Node.js 用正则 + `require.resolve`、Python 用 AST、Go 用 `package`/`import`、Rust 用 `mod`/`use` 等）
6. 把所有内部已解析路径写入 `importMap`（外部包剔除）
7. 输出到 `tmp/ua-scan-results.json`

执行：
```bash
node <PROJECT_ROOT>/.understand-anything/tmp/ua-project-scan.js \
  "<PROJECT_ROOT>" \
  "<PROJECT_ROOT>/.understand-anything/tmp/ua-scan-results.json"
```

#### Agent Phase 2（Description Synthesis）

Agent 读 `tmp/ua-scan-results.json`，**调 LLM** 写 `description` 字段（应用 `$LANGUAGE_DIRECTIVE`），剥掉 `scriptCompleted` / `rawDescription` / `readmeHead` 等中间字段，最终写入：

```
<PROJECT_ROOT>/.understand-anything/intermediate/scan-result.json
```

### 输出 schema（关键字段）

```jsonc
{
  "name": "...",
  "description": "...",                  // LLM 合成
  "languages": ["typescript", "python"],
  "frameworks": ["React", "Express"],
  "files": [
    { "path": "src/index.ts",
      "language": "typescript",
      "fileCategory": "code",
      "sizeLines": 42 }
  ],
  "totalFiles": 42,
  "filteredByIgnore": 0,
  "estimatedComplexity": "moderate",     // small / moderate / large / very-large
  "importMap": {                          // 后续唯一权威
    "src/index.ts": ["src/utils.ts", "src/config.ts"],
    "src/utils.ts": []
  }
}
```

> `importMap` 是 Phase 2 创建 `imports` 边时的**唯一权威**——file-analyzer **严禁**再去重新解析 import。

---

## Phase 2 — ANALYZE（5 并行）

### 触发的代码 / 提示文件

| 类型 | 路径 |
|---|---|
| Agent prompt | `<PLUGIN_ROOT>/agents/file-analyzer.md`（约 30 KB，最大的 Agent prompt） |
| 提取脚本 | `<PLUGIN_ROOT>/skills/understand/extract-structure.mjs`（约 10 KB） |
| 共享 core | `<PLUGIN_ROOT>/packages/core/dist/index.js` （TreeSitterPlugin / extractors / parsers） |
| 合并脚本 | `<PLUGIN_ROOT>/skills/understand/merge-batch-graphs.py`（约 47 KB） |

### Batching 策略

主 SKILL 把 Phase 1 的 `files[]` 分成每批 **20–30 文件**，相关非代码文件**尽量同批**：

- Dockerfile + docker-compose.yml + .dockerignore → 同批（便于建跨文件 `depends_on`）
- SQL migrations → 同批（按文件名排序）
- `.github/workflows/*` → 同批
- `docs/*.md` → 同批

最多 **5 个 Agent 并行 dispatch**。

### 单个 file-analyzer Agent 的 3 步流程

#### Agent Step 1：写 batch input

Agent 把分配到的文件列表写入：
```
<PROJECT_ROOT>/.understand-anything/tmp/ua-file-analyzer-input-<batchIndex>.json
```

格式：
```jsonc
{
  "projectRoot": "/abs/project",
  "batchIndex": 1,
  "batchFiles": [
    { "path": "src/auth.ts", "language": "typescript",
      "fileCategory": "code", "sizeLines": 120 }
  ],
  "batchImportData": {
    "src/auth.ts": ["src/utils.ts"]   // 来自 Phase 1 importMap 的本批切片
  }
}
```

#### Agent Step 2：跑 extract-structure.mjs

```bash
node <PLUGIN_ROOT>/skills/understand/extract-structure.mjs \
  <PROJECT_ROOT>/.understand-anything/tmp/ua-file-analyzer-input-<batchIndex>.json \
  <PROJECT_ROOT>/.understand-anything/tmp/ua-file-extract-results-<batchIndex>.json
```

`extract-structure.mjs` 内部：

1. 动态 import `@understand-anything/core`（先试 `require.resolve`，失败则用 `pluginRoot/packages/core/dist/index.js`）
2. 用 `builtinLanguageConfigs.filter(c => c.treeSitter)` 创建 TreeSitterPlugin（10 个 WASM grammar）
3. `registerAllParsers(registry)` 注册 12 个非代码 parser
4. 对每个文件：`registry.analyzeFile(path, content)` → 提取 functions/classes/imports/exports/sections/services/...
5. 代码文件额外算 `extractCallGraph()`
6. 写出统一格式 results（含 metrics、callGraph、importCount 等）

> 详细原理见 [`@e:/codingnet/cc-switch/external/Understand-Anything/ai-context/docs/05-extraction-and-parsers.md`](../05-extraction-and-parsers.md)。

#### Agent Step 3：语义化 + 写 batch JSON

Agent 读 `ua-file-extract-results-<batchIndex>.json`，**调 LLM** 为每个 function/class 合成 summary、tags、complexity，应用 `$LANGUAGE_DIRECTIVE`，组装为 GraphNode + GraphEdge，最终写入：

```
<PROJECT_ROOT>/.understand-anything/intermediate/batch-<batchIndex>.json
```

**自检**：所有代码文件的 `imports` 边数必须 `=== sum(batchImportData[file].length)`，否则就是漏写了。

### Phase 2 末尾：merge-batch-graphs.py（确定性）

```bash
python <PLUGIN_ROOT>/skills/understand/merge-batch-graphs.py <PROJECT_ROOT>
```

读取 `intermediate/batch-*.json`，一遍合并 + 归一化：

| 动作 | 说明 |
|---|---|
| 节点合并 | 按 ID 去重；冲突时取 summary 长的 |
| ID 归一化 | 去掉双前缀（`file:file:src/x.ts`）、项目名前缀；缺前缀时补 `file:` |
| complexity 归一化 | `low → simple` / `medium → moderate` / `high → complex` |
| edge type 归一化 | 按别名表统一（详见 `core/src/schema.ts`） |
| `tested_by` 反向修复 | 测试文件 → 生产文件的边自动翻转方向 |
| 缺失 imports 补全 | 用 `importMap` 二次扫描 |
| 悬挂边删除 | source/target 不存在的节点对应的边删掉 |

输出：

```
<PROJECT_ROOT>/.understand-anything/intermediate/assembled-graph.json
```

并向 stderr 报告统计（被合并的 batch 数、被修复的边数等），主 SKILL 把这些填入 `$PHASE_WARNINGS`。

---

## Phase 3 — ASSEMBLE REVIEW

### 触发的代码 / 提示文件

| 类型 | 路径 |
|---|---|
| Agent prompt | `<PLUGIN_ROOT>/agents/assemble-reviewer.md`（约 5 KB） |

### 读写

| 操作 | 路径 |
|---|---|
| 读 | `<PROJECT_ROOT>/.understand-anything/intermediate/assembled-graph.json` |
| 读 | `<PROJECT_ROOT>/.understand-anything/intermediate/batch-*.json`（用于交叉对照） |
| 读注入 | `$IMPORT_MAP`（来自 Phase 1）作为 prompt 上下文 |
| 写 | `<PROJECT_ROOT>/.understand-anything/intermediate/assemble-review.json` |

### 检查项

assemble-reviewer 是「跨 batch 漏检兜底」：

- 检查每个文件的 `imports` 边数是否等于 importMap 期望
- 检查 `tested_by` 边方向
- 检查跨 batch 节点是否被错误改名
- 输出 `notes[]`（warnings）写入 `assemble-review.json`，进入 `$PHASE_WARNINGS`

> 这一步是「**确定性合并脚本之外的 LLM 检查层**」，不直接改图谱，只产出报告。

---

## Phase 4 — ARCHITECTURE

### 触发的代码 / 提示文件

| 类型 | 路径 |
|---|---|
| Agent prompt | `<PLUGIN_ROOT>/agents/architecture-analyzer.md`（约 22 KB） |

### 读写

| 操作 | 路径 |
|---|---|
| 读注入 | `assembled-graph.json` 中 **所有节点** + **所有边** 摘要进 prompt |
| 写 | `<PROJECT_ROOT>/.understand-anything/intermediate/layers.json` |

### Agent 任务

- 识别架构层（如 API / Service / Domain / Data / UI / Infra）
- 每层 3–7 个，命名贴合项目语境
- 每节点至少在一个 layer 中（也允许多层）

### 主流程的 5 步归一化

```
1. unwrap envelope:       { "layers": [...] } → [...]
2. rename legacy fields:  nodes → nodeIds, 内部对象 → string id
3. synthesize id:         id 缺失时由 name 派生
4. add file: prefix:      纯路径补前缀
5. drop dangling:         未在 nodes[] 出现的 id 删除
```

归一化后的 `layers` 数组合并到 `assembled-graph.json` 的 `layers` 字段。

---

## Phase 5 — TOUR

### 触发的代码 / 提示文件

| 类型 | 路径 |
|---|---|
| Agent prompt | `<PLUGIN_ROOT>/agents/tour-builder.md`（约 21 KB） |

### 读写

| 操作 | 路径 |
|---|---|
| 读注入 | `assembled-graph.json`（含已合入的 layers） |
| 写 | `<PROJECT_ROOT>/.understand-anything/intermediate/tour.json` |

### Agent 任务

5–15 步引导路线，每步包含：
- `order` (1-indexed)
- `title` / `description`（受 `$LANGUAGE_DIRECTIVE`）
- `nodeIds[]`（要看的节点）
- `languageLesson?`（语言知识点，如 "TypeScript decorator 语法"）

### 主流程的 5 步归一化

类似 Phase 4：
1. unwrap `{ steps: [...] }`
2. `nodesToInspect → nodeIds` / `whyItMatters → description`
3. 缺 order 时按数组顺序补
4. 删悬挂 nodeIds
5. 按 order 排序

合入 `assembled-graph.json` 的 `tour` 字段。

---

## Phase 6 — REVIEW

### 双路径选择

```
没有 --review (默认)  → 内联确定性校验（Node 脚本）
有 --review            → graph-reviewer Agent (LLM)
```

### 默认路径：内联校验

主 SKILL 写一段 Node.js CommonJS 脚本：

| 操作 | 路径 |
|---|---|
| 写脚本 | `<PROJECT_ROOT>/.understand-anything/tmp/ua-inline-validate.cjs` |
| 执行 | `node ua-inline-validate.cjs <assembled-graph> <review-out>` |
| 读 | `<PROJECT_ROOT>/.understand-anything/intermediate/assembled-graph.json` |
| 写 | `<PROJECT_ROOT>/.understand-anything/intermediate/review.json` |

校验项（脚本基于 `core/src/schema.ts` 的 Zod schema）：

- 每个 edge.source/target 必须存在于 nodes
- 每个 layer.nodeIds 必须存在
- 每个 tour.nodeIds 必须存在
- 节点 ID 命名规则
- Schema 字段完备性

退出非零 → 主 SKILL 读 stderr 修脚本重试 1 次。

### `--review` 路径：full LLM

| 类型 | 路径 |
|---|---|
| Agent prompt | `<PLUGIN_ROOT>/agents/graph-reviewer.md`（约 12 KB） |
| 读 | `intermediate/assembled-graph.json` |
| 写 | `intermediate/review.json` |

LLM 检查更深层语义问题（如「summary 写得是否清楚」「跨层依赖是否合理」等）。

### 主流程的修复回路

读 `review.json` 的 `issues[]`：

```
issues 为空            → 直接 Phase 7
issues 非空 + 涉及 layer → 回 Phase 4 重跑（仅 1 次）
issues 非空 + 涉及 tour  → 回 Phase 5 重跑（仅 1 次）
issues 仅是 warning     → 记录到 $PHASE_WARNINGS，继续 Phase 7
```

---

## Phase 7 — SAVE

### 读写

| 操作 | 路径 | 内容 |
|---|---|---|
| 读 | `<PROJECT_ROOT>/.understand-anything/intermediate/assembled-graph.json` | 最终态 |
| 读 | Phase 1 收集的源码文件路径列表 | 生成指纹 |
| **写** | `<PROJECT_ROOT>/.understand-anything/knowledge-graph.json` | 主产物 |
| **写** | `<PROJECT_ROOT>/.understand-anything/meta.json` | `{ lastAnalyzedAt, gitCommitHash, version: "1.0.0", analyzedFiles }` |
| **写** | `<PROJECT_ROOT>/.understand-anything/fingerprints.json` | 增量基线 |
| 清理 | `rm -rf intermediate/ tmp/` | |

### Fingerprint 生成代码

主 SKILL 写一段调用核心模块的脚本：

```js
import { buildFingerprintStore, saveFingerprints } from '@understand-anything/core';
const store = await buildFingerprintStore('<PROJECT_ROOT>', sourceFilePaths);
saveFingerprints('<PROJECT_ROOT>', store);
```

实际函数体在：
- `<PLUGIN_ROOT>/packages/core/src/fingerprint.ts:253-291` (`buildFingerprintStore`)
- `<PLUGIN_ROOT>/packages/core/src/fingerprint-storage.ts` (`saveFingerprints`)

### 自动后续

- 验证通过 → 自动调用 `/understand-dashboard`（详见 [`02-understand-dashboard.md`](./02-understand-dashboard.md)）
- 验证未通过 → 仍保存图谱，**跳过 dashboard 自启**，向用户报告

---

## 错误处理

| 失败点 | 行为 |
|---|---|
| 任意子 Agent 失败 | 重试 1 次（带失败上下文） |
| 重试仍失败 | 跳过该阶段，记录到 `$PHASE_WARNINGS`，继续 |
| Phase 1 fatal error | STOP（图谱无源头） |
| 任何阶段失败 | 「partial graph 优先」原则，永远不静默丢弃 |
| 警告汇总 | Phase 7 总结时**全量呈现**给用户 |

---

## 涉及的所有文件清单

### Agent prompt（共 5 个）

```
<PLUGIN_ROOT>/agents/project-scanner.md         Phase 1
<PLUGIN_ROOT>/agents/file-analyzer.md           Phase 2 (×5 并行)
<PLUGIN_ROOT>/agents/assemble-reviewer.md       Phase 3
<PLUGIN_ROOT>/agents/architecture-analyzer.md   Phase 4
<PLUGIN_ROOT>/agents/tour-builder.md            Phase 5
<PLUGIN_ROOT>/agents/graph-reviewer.md          Phase 6 (--review)
```

### 脚本（共 4 个）

```
<PLUGIN_ROOT>/skills/understand/extract-structure.mjs       Phase 2 提取
<PLUGIN_ROOT>/skills/understand/merge-batch-graphs.py       Phase 2 末尾合并
<PLUGIN_ROOT>/skills/understand/merge-subdomain-graphs.py   Phase 0 子域合并 (可选)
<PROJECT_ROOT>/.understand-anything/tmp/ua-project-scan.js  Phase 1 (Agent 现写)
<PROJECT_ROOT>/.understand-anything/tmp/ua-inline-validate.cjs  Phase 6 (主 SKILL 现写)
```

### Core 模块

```
<PLUGIN_ROOT>/packages/core/dist/index.js
  ↑ 导出: TreeSitterPlugin, PluginRegistry, builtinLanguageConfigs,
         registerAllParsers, buildFingerprintStore, saveFingerprints,
         normalizeGraph, validateGraph
```

### 输入文件（用户项目）

```
<PROJECT_ROOT>/                  → 整个项目（Phase 1 扫）
<PROJECT_ROOT>/.gitignore        → Phase 0.5 starter 生成
<PROJECT_ROOT>/README.md         → Phase 0 注入上下文
<PROJECT_ROOT>/package.json 等   → framework 推断
```

### 输入 / 输出文件（`.understand-anything/`）

```
读：
.understand-anything/knowledge-graph.json   (Phase 0, 增量场景)
.understand-anything/meta.json              (Phase 0)
.understand-anything/config.json            (Phase 0)
.understand-anything/.understandignore      (Phase 0.5, Phase 1)

中间：
.understand-anything/intermediate/scan-result.json
.understand-anything/intermediate/batch-1..N.json
.understand-anything/intermediate/assembled-graph.json
.understand-anything/intermediate/assemble-review.json
.understand-anything/intermediate/layers.json
.understand-anything/intermediate/tour.json
.understand-anything/intermediate/review.json
.understand-anything/tmp/ua-project-scan.js
.understand-anything/tmp/ua-scan-results.json
.understand-anything/tmp/ua-file-analyzer-input-<i>.json
.understand-anything/tmp/ua-file-extract-results-<i>.json
.understand-anything/tmp/ua-inline-validate.cjs

写（最终）：
.understand-anything/knowledge-graph.json   (Phase 7)
.understand-anything/meta.json              (Phase 7)
.understand-anything/fingerprints.json      (Phase 7)
.understand-anything/config.json            (仅 --auto-update / --language)
```

---

## 一图速查

```
                                 ┌─────────────────────────────────┐
README.md / package.json ──┐    │ Phase 0: SKILL.md (主流程)        │
.gitignore ────────────────┤    │   读: knowledge-graph.json (旧)   │
PROJECT_ROOT 全树 ─────────┤    │       meta.json, config.json      │
                           │    │   写: config.json (条件)          │
                           ▼    └─────────────────────────────────┘
                    ┌──────────────────────────────────────────┐
                    │ Phase 0.5: SKILL.md (主流程)              │
                    │   读/写: .understandignore               │
                    └─────────────┬────────────────────────────┘
                                  ▼
                    ┌──────────────────────────────────────────┐
                    │ Phase 1: agents/project-scanner.md       │
                    │   Agent 写 + 跑 ua-project-scan.js        │
                    │   写: intermediate/scan-result.json      │
                    └─────────────┬────────────────────────────┘
                                  ▼
              ┌───────────────────┴───────────────────┐
              ▼                   ▼                   ▼
   agents/file-analyzer.md  ×N (5 并行 batch)
     + skills/understand/extract-structure.mjs
     + packages/core/dist/index.js
     写: intermediate/batch-1..N.json
              └───────────────────┬───────────────────┘
                                  ▼
                    ┌──────────────────────────────────────────┐
                    │ skills/understand/merge-batch-graphs.py  │
                    │   写: intermediate/assembled-graph.json  │
                    └─────────────┬────────────────────────────┘
                                  ▼
                    ┌──────────────────────────────────────────┐
                    │ Phase 3: agents/assemble-reviewer.md     │
                    │   写: intermediate/assemble-review.json  │
                    └─────────────┬────────────────────────────┘
                                  ▼
              ┌───────────────────┴───────────────────┐
              ▼                                       ▼
  Phase 4:                                   Phase 5:
  agents/architecture-analyzer.md            agents/tour-builder.md
  写: intermediate/layers.json               写: intermediate/tour.json
              └───────────────────┬───────────────────┘
                                  ▼
                    ┌──────────────────────────────────────────┐
                    │ Phase 6: 内联 ua-inline-validate.cjs      │
                    │         OR agents/graph-reviewer.md      │
                    │   写: intermediate/review.json           │
                    └─────────────┬────────────────────────────┘
                                  ▼
                    ┌──────────────────────────────────────────┐
                    │ Phase 7: SKILL.md + core/fingerprint.ts  │
                    │   写: knowledge-graph.json               │
                    │       meta.json                          │
                    │       fingerprints.json                  │
                    │   清理: rm -rf intermediate/ tmp/        │
                    └─────────────┬────────────────────────────┘
                                  ▼
                       自动调 /understand-dashboard
```

---

## 相关文档

- [`02-understand-dashboard.md`](./02-understand-dashboard.md) —— Phase 7 末尾自动启动的 UI
- [`@e:/codingnet/cc-switch/external/Understand-Anything/ai-context/docs/03-pipeline-and-agents.md`](../03-pipeline-and-agents.md) —— 阶段「为什么这样做」
- [`@e:/codingnet/cc-switch/external/Understand-Anything/ai-context/docs/05-extraction-and-parsers.md`](../05-extraction-and-parsers.md) —— `extract-structure.mjs` 的内部
- [`@e:/codingnet/cc-switch/external/Understand-Anything/ai-context/docs/06-incremental-update.md`](../06-incremental-update.md) —— 增量更新（Phase 7 fingerprints 的下次复用）
- [`@e:/codingnet/cc-switch/external/Understand-Anything/ai-context/docs/09-phase-io-files.md`](../09-phase-io-files.md) —— 全阶段 I/O 速查表
