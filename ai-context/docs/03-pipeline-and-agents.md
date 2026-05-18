# 03 · 多 Agent 流水线与 7 个专业 Agent

`/understand` 是 Understand-Anything 的核心命令，由一个 779 行的 `SKILL.md` 编排。本章拆解它的 7 个阶段（Phase 0–7），以及每个阶段调用的 Agent。

---

## 3.1 流水线全貌

```
┌─────────────────────────────────────────────────────────────────────────┐
│ /understand [path] [--full] [--auto-update] [--review] [--language zh] │
└─────────────────────────────────────────────────────────────────────────┘
                                  │
              ┌───────────────────┴────────────────────┐
              │                                        │
              ▼                                        ▼
   ┌─────────────────────┐                  ┌─────────────────────┐
   │ Phase 0  Pre-flight │  worktree 重定向  │ Phase 0.5 Ignore   │
   │  · 路径解析         │ ─────────────────►│  · 生成模板         │
   │  · 插件构建         │                  │  · 用户确认         │
   │  · 增量决策         │                  └─────────────────────┘
   └─────────┬───────────┘                           │
             ▼                                        ▼
   ┌─────────────────────┐                  ┌─────────────────────┐
   │ Phase 1  SCAN        │                  │ Phase 2  ANALYZE   │
   │  Agent: project-     │                  │  Agent: file-      │
   │  scanner             │                  │  analyzer × 5 并行 │
   │  · 文件清单 + 语言   │                  │  · 节点 + 边        │
   │  · framework 探测    │ batches of 20-30 │  · summary + tags  │
   │  · 解析 importMap    │ ────────────────►│  · 调用 extract-   │
   │  · fileCategory 分类 │                  │    structure.mjs   │
   └─────────┬───────────┘                  └────────┬───────────┘
                                                      │
                                          ┌──────────▼───────────┐
                                          │ merge-batch-graphs.py│
                                          │  · 去重 / 规范化 ID  │
                                          │  · tested_by linker  │
                                          │  → assembled-graph   │
                                          └──────────┬───────────┘
                                                     ▼
                                  ┌─────────────────────────────────┐
                                  │ Phase 3  ASSEMBLE REVIEW         │
                                  │  Agent: assemble-reviewer        │
                                  │  · 跨 batch 边漏检               │
                                  └────────────────┬────────────────┘
                                                   ▼
        ┌──────────────────────────┐  ┌──────────────────────────┐
        │ Phase 4  ARCHITECTURE    │  │ Phase 5  TOUR            │
        │  Agent: architecture-    │  │  Agent: tour-builder     │
        │  analyzer                │  │  · 5–15 步学习路线       │
        │  · 3–10 个 layer 划分    │  │  · 从 README → 代码      │
        │  · 注入语言/框架/locale  │  │                          │
        └────────────┬─────────────┘  └────────────┬─────────────┘
                     ▼                              ▼
                                  ┌─────────────────────────────────┐
                                  │ Phase 6  REVIEW                  │
                                  │  默认: 内联 Node 校验脚本        │
                                  │  --review: graph-reviewer agent  │
                                  └────────────────┬────────────────┘
                                                   ▼
                                  ┌─────────────────────────────────┐
                                  │ Phase 7  SAVE                    │
                                  │  · knowledge-graph.json          │
                                  │  · meta.json                     │
                                  │  · fingerprints.json             │
                                  │  · 触发 /understand-dashboard    │
                                  └─────────────────────────────────┘
```

---

## 3.2 Phase 0 · Pre-flight（预检）

`SKILL.md:23-169` 完成的工作：

1. **路径解析与 worktree 重定向**
   `git rev-parse --git-common-dir` 与 `--git-dir` 不一致 → 检测到 worktree → 重定向到主仓库根目录（避免 worktree 销毁时图谱丢失，issue #133）。可用 `UNDERSTAND_NO_WORKTREE_REDIRECT=1` 关闭。
2. **插件构建保障**
   按优先级查找 `PLUGIN_ROOT`：`$CLAUDE_PLUGIN_ROOT` → `~/.understand-anything-plugin` → 解析 `~/.agents/skills/understand` symlink → `~/.codex/...` → `~/.opencode/...` 等共 8 个候选位置；找到后若 `dist/` 不存在则 `pnpm install + pnpm --filter core build`。
3. **增量决策**

   | 条件 | 动作 |
   |------|------|
   | `--full` | 完整重建 |
   | 无 graph / meta | 完整重建 |
   | `--review` + 提交未变 | 仅跑 Phase 6 |
   | 提交未变 | 询问用户是否重建 |
   | 提交变化 | 增量更新（只重分析改动文件） |

4. **上下文采集**
   读取 `README.md` 头 3000 字、主 `package.json` / `pyproject.toml`、目录树（`find -maxdepth 2`）、入口文件（按 18 种约定文件名优先级匹配），全部塞进后续 Agent 的派发提示。

5. **Phase 0.5 · `.understandignore`**
   首次运行会生成模板（混合内置默认 + 项目 `.gitignore` 去重 + 检测到的 `tests/`、`docs/`、`fixtures/` 等），**等待用户确认**才进入 Phase 1。

## 3.3 Phase 1 · SCAN（项目扫描）

**Agent**: `project-scanner` (`agents/project-scanner.md`, 366 行)

**两阶段策略**：

```
Phase 1a: 写一段一次性脚本（Node.js 优先 / Python 备选 / 不允许 bash）
          → 跑 git ls-files / 递归遍历
          → 9 个步骤的确定性处理
          → 输出 ua-scan-results.json

Phase 1b: 读 ua-scan-results.json
          → 仅合成 description 字段
          → 写最终 scan-result.json
```

脚本 9 步骤：

1. 文件发现（`git ls-files` 优先）
2. 排除过滤（27 类硬编码 + 25 类需保留，比 `.gitignore` 更严格）
3. 用户 ignore 应用（合并默认 + 用户 `.understandignore`，支持 `!` 反选）
4. 语言检测（30+ 扩展名映射表，无匹配回落到 `lower(ext)`）
5. **fileCategory 分类**（`code` / `config` / `docs` / `infra` / `data` / `script` / `markup`，最具体优先匹配）
6. 行数统计（500+ 文件时分批 `wc -l`）
7. 框架探测（`package.json` / `Cargo.toml` / `go.mod` / `requirements.txt` / `pyproject.toml` / `Gemfile` / `pom.xml` 等，匹配 70+ 框架关键字）
8. 项目名提取（5 级优先级）
9. **importMap 解析**（10 种语言的 import 模式 + Python 绝对导入完整算法 + TS path alias）

**关键 trick：importMap 在 Phase 1 就算好**，传给 Phase 2 的每个 batch，避免 file-analyzer 重复解析（也避免 LLM 把外部包当成内部依赖）。

输出：

```json
{
  "name": "...",
  "description": "...",
  "languages": ["typescript", "yaml", ...],
  "frameworks": ["React", "Vite", "Docker", ...],
  "files": [{"path", "language", "sizeLines", "fileCategory"}],
  "totalFiles": 42,
  "filteredByIgnore": 0,
  "estimatedComplexity": "moderate",
  "importMap": { "src/index.ts": ["src/utils.ts", ...], ... }
}
```

## 3.4 Phase 2 · ANALYZE（文件分析）

**Agent**: `file-analyzer` (`agents/file-analyzer.md`, 474 行)
**并发**：最多 **5 个 subagent 并行**，每个 batch **20–30 文件**

**两阶段策略**：

```
Phase 2a: 调用 SKILL_DIR/extract-structure.mjs 做结构提取（确定性）
           ↑ 这一步不调用 LLM
           调用 core 的 TreeSitterPlugin + 13 种非代码 parser
           输出 ua-file-extract-results-<batchIndex>.json

Phase 2b: LLM 读上一步的结构数据，叠加：
           - summary（1–2 句话，按 fileCategory 调风格）
           - tags（3–5 个，hyphenated lowercase）
           - complexity（simple / moderate / complex）
           - 创建 GraphNode + GraphEdge
```

**节点类型映射（按 fileCategory）**：

| fileCategory | 默认节点类型 | 例外 |
|--------------|-----------|------|
| `code` | `file` | — |
| `config` | `config` | — |
| `docs` | `document` | — |
| `infra` | `service` | Dockerfile / docker-compose / K8s |
| `infra` | `pipeline` | `.github/workflows/*` / `.gitlab-ci.yml` / Jenkinsfile |
| `infra` | `resource` | `*.tf` / CloudFormation / Vagrantfile |
| `data` | `table` | SQL `CREATE TABLE` / 迁移 |
| `data` | `schema` | `*.graphql` / `*.proto` / `*.prisma` |
| `data` | `endpoint` | OpenAPI / Swagger |
| `script` / `markup` | `file` | 当作代码处理 |

**子节点抽取**：当 parser 输出 `services` / `endpoints` / `steps` / `resources` / `definitions` 数组时，必须为每条创建 `service:<path>:<name>` 形态的子节点（不是只产一个文件级节点）。

**Batch 合并**：所有 batch 完成后调用 `merge-batch-graphs.py`：
- 跨 batch 去重节点（按 `id`，保留最后一份）
- 规范化 ID（去双前缀、去项目名前缀、补齐前缀）
- 复杂度别名归一（`low` → `simple` 等）
- 重写边引用以匹配规范化后的 ID
- 删除指向不存在节点的悬挂边
- **`tested_by` linker 两遍**：
  - Pass 1：把 LLM 误产的 `test → production` 边翻转为 `production → test`
  - Pass 2：用路径约定补齐（`X.ts ↔ X.test.ts` / Python `tests/` / Go `_test.go` / Maven `src/test/...` / .NET `<App>.Tests/`）

## 3.5 Phase 3 · ASSEMBLE REVIEW（装配审核）

**Agent**: `assemble-reviewer`

读 `assembled-graph.json` + 各 batch JSON + `merge-batch-graphs.py` 的 stderr 报告 + Phase 1 的 `importMap`，专门发现 **跨 batch 漏掉的 `imports` 边**（A 文件在 batch 1，B 文件在 batch 2，原 file-analyzer 看不到对方）。产物 `assemble-review.json` 累计到 `$PHASE_WARNINGS`。

## 3.6 Phase 4 · ARCHITECTURE（层划分）

**Agent**: `architecture-analyzer` (`agents/architecture-analyzer.md`, 482 行)

**Prompt 拼接**：

```
基础 prompt
  + ./languages/<lang>.md（每个检测到的语言）
  + ./frameworks/<framework>.md（每个检测到的框架）
  + ./locales/<lang>.md（若 outputLanguage ≠ en）
  + 主 session 注入：directory tree, frameworks list
```

**两阶段策略**：

```
Phase 4a: 写脚本计算结构信号
  · 目录分组（剥离公共前缀）
  · NodeType 分组
  · 邻接矩阵（fan-in / fan-out）
  · 跨类别依赖（config→file, doc→file, service→file ...）
  · 组间 import 频率矩阵
  · 组内 import 密度
  · 目录名模式匹配（38 类约定 → 17 种 layer 标签）

Phase 4b: 基于结构信号，LLM 划 3–10 层
  · 每个文件级节点必须恰好属于一层
  · 层名考虑 outputLanguage（中文 → "API 层" 等）
```

**主流程归一化（5 步）**：unwrap envelope → rename `nodes`→`nodeIds` → 合成缺失 `id` → 文件路径加前缀 → 删悬挂引用。最终 layers 形如：

```json
[{
  "id": "layer:api",
  "name": "API 层",
  "description": "处理 HTTP 请求与路由",
  "nodeIds": ["file:src/routes/index.ts", "config:tsconfig.json", ...]
}]
```

## 3.7 Phase 5 · TOUR（学习路线）

**Agent**: `tour-builder` (`agents/tour-builder.md`, 380 行)

**两阶段策略**：

```
Phase 5a: 计算图拓扑
  · 按 fan-in 排序（重要性）取 top 20
  · 按 fan-out 排序（覆盖广度）取 top 20
  · 入口候选（README +5 / index.ts +3 / 顶层 +1 / 高 fan-out +1 ...）
  · 从顶级代码入口 BFS 计算 imports/calls 路径
  · 非代码节点清单（document / service / pipeline ...）
  · 紧耦合簇（双向边对扩展）

Phase 5b: LLM 设计 5–15 步教学路径
  · order 从 1 开始
  · 每步 1–5 个 nodeIds
  · 可选 languageLesson（generics / decorator 等概念）
  · 故事线对齐 README
```

主流程归一化：unwrap → rename `nodesToInspect`→`nodeIds` / `whyItMatters`→`description` → 路径加前缀 → 删悬挂 → 按 order 排序。

## 3.8 Phase 6 · REVIEW（图审核）

两条路径：

### 6a · 默认：内联 Node 脚本

`SKILL.md:558-635` 嵌入了一段 Node 脚本（写到 `tmp/ua-inline-validate.cjs`），逐项做：

- 节点必填字段（id / type / name / summary / tags）
- 节点 ID 唯一
- 边的 `source` / `target` 引用存在
- 文件级节点必须分配到某一层（且只能一层）
- 孤立节点告警
- 输出 `issues[]` / `warnings[]` / `stats{}`

### 6b · `--review`：完整 LLM 审核

派发 `graph-reviewer` Agent (`agents/graph-reviewer.md`, 241 行)：
- **9 个独立检查**：Schema、Referential Integrity、Completeness、Layer Coverage、Uniqueness、Tour Validation、Quality（含 self-loop / 孤儿）、Non-Code Node Quality（document 应有 `documents` 边等）、Type/ID 前缀一致性
- 域图（含 `domain`/`flow`/`step` 节点）会自动放宽 layers/tour 必填要求

修复策略：若 `issues` 非空，**自动修一次**（删悬挂边 / 填默认 tags）→ 再校验；仍失败则保存图谱但跳过 dashboard 自动启动。

## 3.9 Phase 7 · SAVE（持久化）

```
1. write knowledge-graph.json
2. write meta.json (gitCommitHash / lastAnalyzedAt / theme)
3. buildFingerprintStore(...) → fingerprints.json   ★ 增量更新基线
4. rm -rf intermediate/  tmp/
5. 报告 summary 给用户
6. validation 通过则触发 /understand-dashboard
```

`buildFingerprintStore` 的实现见 [`06-incremental-update.md`](./06-incremental-update.md)。

---

## 3.10 7 个 Agent 速查

| Agent | 行数 | 阶段 | 职责 | 关键技巧 |
|-------|------|------|------|--------|
| `project-scanner` | 366 | Phase 1 | 文件清单 + 语言/框架 + importMap | 9 步脚本 + 描述合成 |
| `file-analyzer` | 474 | Phase 2 | 节点 + 边创建 | 调 extract-structure.mjs，跨 batch 隔离 |
| `assemble-reviewer` | — | Phase 3 | 跨 batch 边漏检 | importMap 交叉对比 |
| `architecture-analyzer` | 482 | Phase 4 | 划分 layer | 38 类目录模式 + 依赖矩阵 |
| `tour-builder` | 380 | Phase 5 | 学习路径 | BFS + 紧耦合簇 + 入口评分 |
| `graph-reviewer` | 241 | Phase 6 | 完整 QA | 9 个独立检查 + 内联脚本 |
| `domain-analyzer` | 126 | `/understand-domain` | 业务域三级 | domain → flow → step（weight 编码顺序） |
| `article-analyzer` | 94 | `/understand-knowledge` | Wiki 隐式关系 | 不复制 wikilinks，仅抽 entity / claim / 5 种隐式边 |
| `knowledge-graph-guide` | 100 | `/understand-chat` | 图谱问答 | 教用户写 jq 查询 |

---

## 3.11 Agent 设计模式总结

读完 9 个 agent 提示词，能提炼出 4 个**通用模式**：

### 模式 1：「写脚本 → 跑脚本 → 读结果」三段论

每个 Agent 把任务拆成「确定性操作（写脚本）+ 语义判断（读结果加 LLM 智慧）」。脚本失败可重试 2 次。

### 模式 2：中间文件落盘 + 简短文本回应

Agent 写完 JSON 后只回主 session 一段 `"Approved | 42 nodes | 5 layers"` 这样的摘要，避免 LLM context 爆炸。

### 模式 3：明确的「输出语言指令」

`$LANGUAGE_DIRECTIVE` 在每个 Agent prompt 头部注入，让 summary / tags / layer name 都跟随用户语言偏好。技术词（middleware / hook / barrel）保留英文。

### 模式 4：Schema 驱动的归一化

每个产物（layers.json / tour.json / batch-*.json）都有「unwrap envelope → 改字段名 → 删悬挂引用」的归一化阶段，对 LLM 输出做防御性处理。

---

下一篇：[`04-knowledge-graph-schema.md`](./04-knowledge-graph-schema.md) 详解最终图谱的 Schema。
