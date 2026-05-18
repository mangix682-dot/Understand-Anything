# 09 · 各阶段输入 / 输出文件清单

本文是一份**纯粹的文件 I/O 速查表**，逐阶段列出 Understand-Anything 流水线读什么、写什么。和 [`03-pipeline-and-agents.md`](./03-pipeline-and-agents.md) 互补：那篇讲「为什么这样做」，本篇讲「具体读写哪些路径」。

> 全部基于 `skills/understand/SKILL.md` (779 行) 与 `agents/*.md` 的实际代码路径整理。

---

## 0. 工作目录约定

```
$PROJECT_ROOT/                              ← 用户的项目根
└─ .understand-anything/
   ├─ knowledge-graph.json                  ← 最终产物（Phase 7 写入）
   ├─ domain-graph.json                     ← /understand-domain 才生成
   ├─ meta.json                             ← Phase 7 写入
   ├─ config.json                           ← Phase 0 配置（autoUpdate, outputLanguage）
   ├─ fingerprints.json                     ← Phase 7 写入（增量更新基线）
   ├─ diff-overlay.json                     ← /understand-diff 才生成
   ├─ .understandignore                     ← Phase 0.5 用户维护
   │
   ├─ intermediate/                         ← 阶段产物（Phase 7 末尾会被清理）
   │  ├─ scan-result.json
   │  ├─ batch-1.json … batch-N.json
   │  ├─ assembled-graph.json
   │  ├─ assemble-review.json
   │  ├─ layers.json
   │  ├─ tour.json
   │  └─ review.json
   │
   └─ tmp/                                  ← Agent 临时脚本与中转文件（Phase 7 末尾会被清理）
      ├─ ua-project-scan.js
      ├─ ua-scan-results.json
      ├─ ua-file-analyzer-input-<batchIndex>.json
      ├─ ua-file-extract-results-<batchIndex>.json
      └─ ua-inline-validate.cjs
```

**两个目录的角色差异**：

- `intermediate/` —— 阶段间「公开协议」，下一阶段读取。命名是稳定的（`scan-result.json`、`batch-<N>.json` 等），新加阶段时通常按这套命名扩展。
- `tmp/` —— Agent 内部临时脚本与每批次中转产物，阶段结束就不再被读，命名带 `ua-` 前缀以避免与用户文件冲突。

两者都在 **Phase 7 步骤 3** 被 `rm -rf` 清理。如需保留供调试，可以注释掉 SKILL 的 cleanup 步骤。

---

## 1. 阶段总览

```
┌──────────────────────────────────────────────────────────────────────┐
│  Phase 0    Pre-flight                                                │
│             read:  meta.json, knowledge-graph.json (if exist)         │
│             write: config.json                                        │
├──────────────────────────────────────────────────────────────────────┤
│  Phase 0.5  Ignore Configuration                                      │
│             read/write: .understand-anything/.understandignore        │
├──────────────────────────────────────────────────────────────────────┤
│  Phase 1    SCAN  ──┐                                                 │
│             read: 整个 PROJECT_ROOT                                   │
│             write: intermediate/scan-result.json                      │
├─────────────────────┼────────────────────────────────────────────────┤
│  Phase 2    ANALYZE │ (子 Agent ×5 并行)                              │
│             read:   intermediate/scan-result.json                    │
│                     源码文件                                          │
│             write:  intermediate/batch-1.json … batch-N.json         │
│                     (经 merge-batch-graphs.py 合并)                  │
│             write:  intermediate/assembled-graph.json (中间)         │
├──────────────────────────────────────────────────────────────────────┤
│  Phase 3    ASSEMBLE REVIEW                                           │
│             read:   intermediate/assembled-graph.json                │
│                     intermediate/batch-*.json                        │
│             write:  intermediate/assemble-review.json                │
├──────────────────────────────────────────────────────────────────────┤
│  Phase 4    ARCHITECTURE                                              │
│             read:   intermediate/assembled-graph.json (节点边)       │
│             write:  intermediate/layers.json                         │
├──────────────────────────────────────────────────────────────────────┤
│  Phase 5    TOUR                                                      │
│             read:   intermediate/assembled-graph.json + layers.json  │
│             write:  intermediate/tour.json                           │
├──────────────────────────────────────────────────────────────────────┤
│  Phase 6    REVIEW                                                    │
│             read:   intermediate/assembled-graph.json                │
│             write:  intermediate/review.json                         │
├──────────────────────────────────────────────────────────────────────┤
│  Phase 7    SAVE                                                      │
│             read:   intermediate/assembled-graph.json (最终态)       │
│             write:  knowledge-graph.json                             │
│             write:  meta.json                                        │
│             write:  fingerprints.json                                │
│             cleanup: rm -rf intermediate/ tmp/                       │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 2. 逐阶段详表

### Phase 0 — Pre-flight

| 项 | 路径 |
|---|---|
| **读** | `$PROJECT_ROOT/.understand-anything/knowledge-graph.json`（如已存在，用于决定走全量还是增量） |
| **读** | `$PROJECT_ROOT/.understand-anything/meta.json`（取 `gitCommitHash`） |
| **读** | `$PROJECT_ROOT/.understand-anything/config.json`（取 `outputLanguage`） |
| **读** | `$PROJECT_ROOT/README.md` 或 `README.rst`（前 3000 字，注入到子 Agent 上下文） |
| **读** | 主清单文件之一：`package.json` / `pyproject.toml` / `Cargo.toml` / `go.mod` / `pom.xml` |
| **读** | 顶层目录树：`find $PROJECT_ROOT -maxdepth 2 -type f` 的结果 |
| **写** | `$PROJECT_ROOT/.understand-anything/config.json`（如指定了 `--auto-update` / `--language`） |
| **建** | 目录 `intermediate/` 与 `tmp/` |
| **特例** | `--review` 模式：把现有 `knowledge-graph.json` **复制**到 `intermediate/assembled-graph.json`，然后直接跳到 Phase 6 |

### Phase 0.5 — Ignore Configuration

| 项 | 路径 |
|---|---|
| **读** | `$PROJECT_ROOT/.understand-anything/.understandignore`（如存在） |
| **读** | `$PROJECT_ROOT/.gitignore`（首次自动生成 `.understandignore` 时） |
| **写** | `$PROJECT_ROOT/.understand-anything/.understandignore`（首次创建starter文件） |

### Phase 1 — SCAN（`project-scanner` Agent）

| 项 | 路径 |
|---|---|
| **读** | `$PROJECT_ROOT/**` 全树（受 `.understandignore` 与内置默认 `node_modules/` / `.git/` 等过滤） |
| **读** | `.understandignore` 解析 |
| **读** | 主清单（`package.json`, `requirements.txt`, `go.sum`, ...）以提取 framework |
| **写脚本** | `$PROJECT_ROOT/.understand-anything/tmp/ua-project-scan.js` |
| **运行** | `node ua-project-scan.js "$PROJECT_ROOT" "$PROJECT_ROOT/.understand-anything/tmp/ua-scan-results.json"` |
| **写中转** | `$PROJECT_ROOT/.understand-anything/tmp/ua-scan-results.json` |
| **写产物** | `$PROJECT_ROOT/.understand-anything/intermediate/scan-result.json` |

`scan-result.json` 字段（Agent 在 Phase 2 用 LLM 把 description 字段填充后写入）：

```json
{
  "name": "...",
  "description": "...",                 // LLM 合成，受 outputLanguage 影响
  "languages": ["typescript", ...],
  "frameworks": ["React", "Express"],
  "files": [
    { "path": "src/index.ts", "language": "typescript",
      "fileCategory": "code", "sizeLines": 42 },
    ...
  ],
  "totalFiles": 42,
  "filteredByIgnore": 0,
  "estimatedComplexity": "moderate",     // small / moderate / large / very-large
  "importMap": {                         // 路径 → 项目内已解析 import 路径列表
    "src/index.ts": ["src/utils.ts", "src/config.ts"],
    "src/utils.ts": []
  }
}
```

> `importMap` 是后续 Phase 2 创建 `imports` 边时的**唯一权威**——file-analyzer 严禁再去重新解析 import。

### Phase 2 — ANALYZE（`file-analyzer` Agent × 5 并行）

| 项 | 路径 |
|---|---|
| **读** | `$PROJECT_ROOT/.understand-anything/intermediate/scan-result.json` |
| **读** | 当前 batch 的源码文件（绝对路径） |
| **读** | `<SKILL_DIR>/extract-structure.mjs`（脚本本体，由 SKILL 目录提供） |
| **读** | `@understand-anything/core`（从插件 cache 路径动态 import） |
| **写中转** | `$PROJECT_ROOT/.understand-anything/tmp/ua-file-analyzer-input-<batchIndex>.json` |
| **运行** | `node <SKILL_DIR>/extract-structure.mjs <input> <output>` |
| **写中转** | `$PROJECT_ROOT/.understand-anything/tmp/ua-file-extract-results-<batchIndex>.json` |
| **写产物** | `$PROJECT_ROOT/.understand-anything/intermediate/batch-<batchIndex>.json` |

`batch-<i>.json` 内容形如：

```json
{
  "nodes": [
    { "id": "file:src/auth.ts", "type": "file", "name": "auth.ts",
      "filePath": "src/auth.ts", "summary": "...", "tags": [...], "complexity": "moderate" },
    { "id": "function:src/auth.ts:login", "type": "function", ... }
  ],
  "edges": [
    { "source": "file:src/auth.ts", "target": "function:src/auth.ts:login",
      "type": "contains", "direction": "forward", "weight": 1.0 }
  ]
}
```

#### 合并阶段（Phase 2 末尾，确定性脚本）

| 项 | 路径 |
|---|---|
| **运行** | `python <SKILL_DIR>/merge-batch-graphs.py $PROJECT_ROOT` |
| **读** | `$PROJECT_ROOT/.understand-anything/intermediate/batch-*.json` (全部) |
| **写** | `$PROJECT_ROOT/.understand-anything/intermediate/assembled-graph.json` |

`assembled-graph.json` 是后续所有阶段的**核心读取对象**。脚本动作：归一化 ID、统一别名、修复反向 `tested_by`、补缺失 imports、删悬挂边。

### Phase 3 — ASSEMBLE REVIEW（`assemble-reviewer` Agent）

| 项 | 路径 |
|---|---|
| **读** | `$PROJECT_ROOT/.understand-anything/intermediate/assembled-graph.json` |
| **读** | `$PROJECT_ROOT/.understand-anything/intermediate/batch-*.json` (用于交叉对照) |
| **读** | `$IMPORT_MAP`（来自 Phase 1，作为 prompt 上下文注入） |
| **写** | `$PROJECT_ROOT/.understand-anything/intermediate/assemble-review.json` |

输出包含跨 batch 漏检 / 边语义不当等告警，进入 `$PHASE_WARNINGS`。

### Phase 4 — ARCHITECTURE（`architecture-analyzer` Agent）

| 项 | 路径 |
|---|---|
| **读** | `$PROJECT_ROOT/.understand-anything/intermediate/assembled-graph.json`（提取节点 + 边作为 prompt） |
| **写** | `$PROJECT_ROOT/.understand-anything/intermediate/layers.json` |

主流程读完 `layers.json` 后做 5 步归一化：unwrap envelope / 字段重命名 / 合成缺失 ID / 补 `file:` 前缀 / 删悬挂引用。归一化结果作为最终 `layers` 数组直接合并到 assembled graph。

### Phase 5 — TOUR（`tour-builder` Agent）

| 项 | 路径 |
|---|---|
| **读** | `assembled-graph.json` 中的节点 + 边（含 layers，已合入） |
| **写** | `$PROJECT_ROOT/.understand-anything/intermediate/tour.json` |

主流程同样做 5 步归一化（unwrap、改字段名 `nodesToInspect → nodeIds`、`whyItMatters → description`、删悬挂、按 order 排序），结果合并到 assembled graph 的 `tour` 字段。

### Phase 6 — REVIEW（双路径）

#### Default：内联确定性校验

| 项 | 路径 |
|---|---|
| **写脚本** | `$PROJECT_ROOT/.understand-anything/tmp/ua-inline-validate.cjs` |
| **读** | `$PROJECT_ROOT/.understand-anything/intermediate/assembled-graph.json` |
| **运行** | `node ua-inline-validate.cjs <assembled-graph> <review-out>` |
| **写** | `$PROJECT_ROOT/.understand-anything/intermediate/review.json` |

#### `--review` 路径：full LLM `graph-reviewer` Agent

| 项 | 路径 |
|---|---|
| **读** | `$PROJECT_ROOT/.understand-anything/intermediate/assembled-graph.json` |
| **写** | `$PROJECT_ROOT/.understand-anything/intermediate/review.json` |

主流程读 `review.json`，根据 `issues` 数组决定是否回到 Phase 4 或 Phase 5 重跑。

### Phase 7 — SAVE

| 项 | 路径 |
|---|---|
| **读** | `$PROJECT_ROOT/.understand-anything/intermediate/assembled-graph.json`（最终态） |
| **读** | Phase 1 收集的源码文件路径列表（用于生成指纹） |
| **写最终产物** | `$PROJECT_ROOT/.understand-anything/knowledge-graph.json` |
| **写元数据** | `$PROJECT_ROOT/.understand-anything/meta.json` |
| **写指纹** | `$PROJECT_ROOT/.understand-anything/fingerprints.json` |
| **清理** | `rm -rf intermediate/ tmp/` |
| **可选触发** | `/understand-dashboard`（验证通过时） |

`meta.json` 字段：

```json
{
  "lastAnalyzedAt": "2026-05-18T01:23:45.000Z",
  "gitCommitHash": "a1b2c3d4...",
  "version": "1.0.0",
  "analyzedFiles": 42
}
```

`fingerprints.json` 字段（详见 [`06-incremental-update.md`](./06-incremental-update.md)）：

```json
{
  "version": "1.0.0",
  "gitCommitHash": "...",
  "generatedAt": "...",
  "files": {
    "src/auth.ts": {
      "filePath": "src/auth.ts",
      "contentHash": "<sha256>",
      "functions": [{ "name": "login", "params": [...], "exported": true, "lineCount": 28 }],
      "classes": [...],
      "imports": [...],
      "exports": [...],
      "totalLines": 120,
      "hasStructuralAnalysis": true
    }
  }
}
```

---

## 3. 增量更新（Hook 触发）的 I/O 流

完整说明见 [`06-incremental-update.md`](./06-incremental-update.md)，此处仅列文件：

| 阶段 | 读 | 写 |
|---|---|---|
| Phase 0 Pre-flight | `meta.json`, `config.json`, `git diff` 输出 | — |
| Phase 1 Fingerprint Check（**0 LLM token**） | `fingerprints.json`, 变更源码 | `intermediate/change-analysis.json` |
| Phase 2 Targeted Re-analysis | `change-analysis.json`, `knowledge-graph.json`, 变更文件 | `intermediate/batch-*.json` |
| Phase 3 Architecture Re-run（仅 ARCHITECTURE_UPDATE） | `assembled-graph.json` | `intermediate/layers.json`, `tour.json` |
| Phase 4 Save | `assembled-graph.json` | `knowledge-graph.json`, `meta.json`, `fingerprints.json`（更新基线） |

---

## 4. 衍生命令的 I/O

### `/understand-domain`（生成领域图谱）

| 项 | 路径 |
|---|---|
| **读**（Option B） | `.understand-anything/knowledge-graph.json` |
| **读**（Option A） | `.understand-anything/intermediate/domain-context.json`（独立扫描产物） |
| **写产物** | `.understand-anything/domain-graph.json`（与主图同 Schema，`kind` 隐含 codebase，仅含 `domain` / `flow` / `step` 节点） |

### `/understand-knowledge <wiki-dir>`（Wiki 图谱）

| 项 | 路径 |
|---|---|
| **读** | `<wiki-dir>/**/*.md`（含 wikilinks、`index.md` 分类） |
| **运行** | `parse-wiki.py`（确定性扫描） |
| **写中转** | 多个 `intermediate/wiki-batch-*.json` |
| **写产物** | `<wiki-dir>/.understand-anything/knowledge-graph.json`，**`kind: "knowledge"`** |

### `/understand-diff`

| 项 | 路径 |
|---|---|
| **读** | `.understand-anything/knowledge-graph.json` |
| **读** | `git diff lastCommit..HEAD --name-only` 输出 |
| **写产物** | `.understand-anything/diff-overlay.json`：`{ "changedNodeIds": [...], "affectedNodeIds": [...] }` |
| **回写**（dashboard 加载时） | 仅读，不写 |

### `/understand-dashboard`

只读以下文件：

```
.understand-anything/knowledge-graph.json    (必需)
.understand-anything/meta.json               (主题、commit 信息)
.understand-anything/config.json             (outputLanguage)
.understand-anything/domain-graph.json       (可选)
.understand-anything/diff-overlay.json       (可选)
源码文件                                       (CodeViewer 按需读取，受路径白名单保护)
```

写入：仅向 `meta.json` 回写用户主题选择 (`theme` 字段)。

### `/understand-onboard`

| 项 | 路径 |
|---|---|
| **读** | `.understand-anything/knowledge-graph.json` |
| **写** | stdout（用户通常重定向到 `docs/ONBOARDING.md`） |

### `/understand-explain <file>`

| 项 | 路径 |
|---|---|
| **读** | `.understand-anything/knowledge-graph.json` |
| **读** | 指定的源码文件 |
| **写** | stdout |

### `/understand-chat <question>`

| 项 | 路径 |
|---|---|
| **读** | `.understand-anything/knowledge-graph.json` |
| **写** | stdout（自然语言回答 + 文件路径引用） |

---

## 5. Subdomain Graph 合并

如果用户先在 monorepo 子目录单独跑过 `/understand`（产生 `frontend-knowledge-graph.json` / `backend-knowledge-graph.json` 等），主流程 Phase 0 会自动调用：

```bash
python <SKILL_DIR>/merge-subdomain-graphs.py $PROJECT_ROOT
```

| 项 | 路径 |
|---|---|
| **读** | `.understand-anything/*knowledge-graph*.json`（除主文件以外的所有匹配） |
| **读** | `.understand-anything/knowledge-graph.json`（如已存在则作为 base） |
| **写** | `.understand-anything/knowledge-graph.json`（合并后） |

合并行为：**节点和边按 ID 去重**；保留所有 layers 与 tour（按子域顺序拼接）。

---

## 6. Hook 触发链

`hooks/hooks.json` 定义两个钩子，触发后注入提示让 LLM 读取 `auto-update-prompt.md`：

| Hook | 触发条件 | 读 | 注入主 session 的指令 |
|---|---|---|---|
| `PostToolUse` (Bash) | `git commit/merge/cherry-pick/rebase` 命令 | `config.json`（验证 autoUpdate=true） + `knowledge-graph.json`（验证存在） | "读 `auto-update-prompt.md` 并执行" |
| `SessionStart` | 每次 Claude Code 启动 | `config.json` + `meta.json`（对比 commitHash 与当前 HEAD） | 同上 |

`auto-update-prompt.md` 自身的读写见上文「3. 增量更新」表。

---

## 7. 失败回退策略

每阶段对 I/O 失败的容错：

| 阶段 | 失败行为 |
|---|---|
| Phase 0 寻找 README/manifest | 缺失则直接跳过，不报错（仅作为上下文） |
| Phase 1 `ua-project-scan.js` 异常退出 | 主流程 STOP 并报错 |
| Phase 2 `extract-structure.mjs` 失败 | file-analyzer 报错；不允许写 fallback 脚本，必须修源 |
| Phase 2 单个 batch 失败 | 重试 1 次；仍失败则跳过该 batch，记录到 `$PHASE_WARNINGS` |
| Phase 3/4/5/6 子 Agent 失败 | 重试 1 次；仍失败则跳过该阶段（partial graph 优先） |
| Phase 6 内联校验脚本异常 | 修脚本重试 1 次；仍失败则改用 `--review` LLM 路径 |
| Phase 7 写 `knowledge-graph.json` 失败 | 致命错误，向用户报错 |

`$PHASE_WARNINGS` 列表会在 Phase 7 总结里全量展示给用户，**绝不静默丢弃**。

---

## 8. 一图速查

```
                                 ┌───────────────┐
README.md / package.json ──┐     │  config.json  │ ◄──── Phase 0
.gitignore ────────────────┤     │  meta.json    │ ◄──── (read existing)
源码全树 ──────────────────┤     └───────────────┘
                           ▼
                  ┌─────────────────────┐
                  │  Phase 1 SCAN       │
                  │  → scan-result.json │
                  └──────────┬──────────┘
                             │
              ┌──────────────┴──────────────┐
              ▼              ▼              ▼
       file-analyzer   file-analyzer   file-analyzer  (×5 并行)
      → batch-1.json  → batch-2.json  → batch-N.json
              └──────────────┬──────────────┘
                             ▼
              ┌──────────────────────────────┐
              │ merge-batch-graphs.py (确定性) │
              │ → assembled-graph.json        │
              └──────────────┬───────────────┘
                             │
                             ▼
              ┌──────────────────────────────┐
              │ Phase 3 assemble-review      │
              │ → assemble-review.json       │
              └──────────────┬───────────────┘
                             │
              ┌──────────────┴──────────────┐
              ▼                             ▼
   Phase 4 architecture            Phase 5 tour
   → layers.json                   → tour.json
              └──────────────┬──────────────┘
                             ▼
              ┌──────────────────────────────┐
              │ Phase 6 review               │
              │ → review.json                │
              └──────────────┬───────────────┘
                             ▼
              ┌──────────────────────────────┐
              │ Phase 7 SAVE                 │
              │ → knowledge-graph.json       │
              │ → meta.json                  │
              │ → fingerprints.json          │
              │ → cleanup intermediate/, tmp/│
              └──────────────────────────────┘
```

---

## 相关文档

- 阶段「为什么这样做」 → [`03-pipeline-and-agents.md`](./03-pipeline-and-agents.md)
- Schema 字段定义 → [`04-knowledge-graph-schema.md`](./04-knowledge-graph-schema.md)
- 提取脚本细节 → [`05-extraction-and-parsers.md`](./05-extraction-and-parsers.md)
- 增量更新流 → [`06-incremental-update.md`](./06-incremental-update.md)
- Dashboard 读取 → [`07-dashboard.md`](./07-dashboard.md)
