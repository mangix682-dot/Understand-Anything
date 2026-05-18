# `/understand-diff` —— 差异影响分析

把 `git diff` 的变更映射回知识图谱，识别**改动节点**、**1-hop 受影响节点**、**跨层影响**与**风险评估**，并写一份 dashboard 用的高亮覆盖文件。

---

## 元信息

| 项 | 值 |
|---|---|
| **命令注册** | `skills/understand-diff/SKILL.md`（71 行，**纯 LLM 流程**，无脚本） |
| **可选参数** | 无显式 args；可在自然语言中说「针对 PR #123」「针对 main 分支」 |
| **前置条件** | `.understand-anything/knowledge-graph.json` 必须存在 |
| **主产物** | `.understand-anything/diff-overlay.json` |
| **辅助产物** | LLM 直接在对话里输出结构化报告 |
| **后续动作** | 用户跑 `/understand-dashboard` 即可看到红/黄高亮 |

> 注：`understand-anything-plugin/src/diff-analyzer.ts` 是核心包里的**程序化辅助函数**（同样的逻辑），可以被 CI 脚本直接 `import` 使用。命令本身走 LLM 流程更灵活。

---

## 阶段总览

```
Phase 0  确认图谱存在
Phase 1  取 changed files (git diff / PR)
Phase 2  Grep 项目元数据（minimal context）
Phase 3  Grep 节点（filePath 匹配）
Phase 4  Grep 边（1-hop 邻居）
Phase 5  Grep 层（受影响 layers）
Phase 6  生成结构化 markdown 报告
Phase 7  写 diff-overlay.json
```

> 全程**只读图谱**，不调用任何 Agent 子流程，但每步都用 grep + 限行 read 把 token 用量压到最低。

---

## Phase 0 — 前置检查

### 读

```
<PROJECT_ROOT>/.understand-anything/knowledge-graph.json
```

不存在 → 提示用户先跑 `/understand` 并 STOP。

---

## Phase 1 — 取 changed files

### 三种触发场景

| 场景 | 命令 |
|---|---|
| 工作树有未提交改动 | `git diff --name-only` |
| 在 feature 分支 | `git diff main...HEAD --name-only`（或用户指定 base 分支） |
| 用户提到 PR 编号 | 用 GitHub CLI / API 拿 diff（如 `gh pr diff 123 --name-only`） |

### 输出

字符串数组 `changedFiles[]`，例：

```
src/auth/login.ts
src/auth/middleware.ts
src/services/user.ts
package.json
```

---

## Phase 2 — Grep 项目元数据（最少上下文）

### 行为

```bash
# 用 Grep 工具或 limit 读
read knowledge-graph.json --limit 50
# 或
grep -A 10 '"project"' knowledge-graph.json
```

只取 `project` 节内容（name / description / languages / frameworks / analyzedAt / gitCommitHash）。

> **关键设计**：不全量读图谱（容易溢出 context），按需 grep。

---

## Phase 3 — Grep 节点

### 行为

对每个 `changedFile`：

```bash
grep "\"filePath\".*\"src/auth/login.ts\"" knowledge-graph.json
```

捕获**所有**匹配到 `filePath: src/auth/login.ts` 的节点（含文件本身、文件内的 function、文件内的 class）。

### 收集的字段

```jsonc
[
  {
    "id": "file:src/auth/login.ts",
    "type": "file",
    "name": "login.ts",
    "summary": "...",
    "tags": [...],
    "complexity": "moderate"
  },
  {
    "id": "function:src/auth/login.ts:verifyToken",
    "type": "function",
    "summary": "..."
  },
  ...
]
```

存入 `changedNodes[]`，所有 ID 进 `changedNodeIds: Set<string>`。

### 未映射的文件

如果某 `changedFile` 在图谱中找不到任何节点（如新增文件、被忽略的脚本），加入 `unmappedFiles[]` 后续报警。

---

## Phase 4 — Grep 边（1-hop 邻居）

### 行为

对每个 `id ∈ changedNodeIds`：

```bash
grep "\"source\".*\"function:src/auth/login.ts:verifyToken\"" knowledge-graph.json   # 出边
grep "\"target\".*\"function:src/auth/login.ts:verifyToken\"" knowledge-graph.json   # 入边
```

收集所有匹配的边，提取 `source` / `target` / `type` / `weight`。

### 计算

```
affectedNodeIds = (出边 target ∪ 入边 source) - changedNodeIds
impactedEdges   = 所有匹配到的边
```

### 语义解读

| 边类型 | 出边方向 | 入边方向 |
|---|---|---|
| `imports` | 改动节点依赖谁 | 谁依赖改动节点（**最关键**） |
| `calls` | 改动节点调用谁 | 谁调用改动节点 |
| `tested_by` | （理论上不出现于生产文件） | 哪些测试覆盖改动节点 |
| `depends_on` | runtime 依赖目标 | runtime 依赖来源 |
| `configures` | 配置目标 | 被谁配置 |

> 入边的「**谁依赖改动节点**」是 PR review 的核心 —— 改了 `verifyToken`，谁会受影响？

---

## Phase 5 — Grep 受影响 layers

### 行为

```bash
grep "\"layers\"" knowledge-graph.json --after 200
```

或更精确：对每个 `id ∈ changedNodeIds ∪ affectedNodeIds`，检查它是否出现在某个 layer 的 `nodeIds[]`。

### 输出

`affectedLayers[]`：每个含 `{ id, name, description, nodeIds }`。

`affectedLayers.length` 是「**跨层数**」，是后续风险评估的关键指标。

---

## Phase 6 — 结构化报告

### 报告章节（命令直接 stdout）

```markdown
# Diff Analysis: <project-name>

## Changed Components
- **verifyToken** (function) — Validates JWT token signature and expiry
  - File: `src/auth/login.ts`
  - Complexity: moderate
- ...

## Affected Components
These components are connected to changed code and may need attention:
- **AuthMiddleware** (class) — Express middleware that calls verifyToken
- **User** (class) — depends on auth result
- ...

## Affected Layers
- **API Layer**: routes that consume auth middleware
- **Service Layer**: business logic depending on user identity
- ...

## Impacted Relationships
- function:src/auth/login.ts:verifyToken --[calls]--> function:src/utils/jwt.ts:decode
- function:src/auth/middleware.ts:authenticate --[calls]--> function:src/auth/login.ts:verifyToken
- ...

## Unmapped Files
- `src/auth/new-2fa.ts` (new file, not yet in graph)

## Risk Assessment
- **High complexity**: 1 complex component changed (verifyToken)
- **Cross-layer impact**: Changes span 3 architectural layers
- **Wide blast radius**: 8 components affected downstream
- **New/unmapped files**: 1 file not in graph (run /understand to refresh)
```

### Risk Assessment 4 项指标

| 指标 | 触发条件 |
|---|---|
| `High complexity` | 任一 changedNode 的 `complexity === "complex"` |
| `Cross-layer impact` | `affectedLayers.length > 1` |
| `Wide blast radius` | `affectedNodes.length > 5` |
| `New/unmapped files` | `unmappedFiles.length > 0` |
| `Low risk` | 以上全部不触发 |

---

## Phase 7 — 写 diff-overlay.json

### 写

```
<PROJECT_ROOT>/.understand-anything/diff-overlay.json
```

### Schema

```jsonc
{
  "version": "1.0.0",
  "baseBranch": "main",                            // 用户用的 base
  "generatedAt": "2026-05-18T02:30:00.000Z",
  "changedFiles": ["src/auth/login.ts", ...],
  "changedNodeIds": [
    "file:src/auth/login.ts",
    "function:src/auth/login.ts:verifyToken",
    ...
  ],
  "affectedNodeIds": [                             // 不含 changedNodeIds
    "class:src/auth/middleware.ts:AuthMiddleware",
    ...
  ]
}
```

### Dashboard 消费

`<PLUGIN_ROOT>/packages/dashboard/src/App.tsx:156-178` 加载时若发现该文件且字段合法，调 `setDiffOverlay(changed, affected)` 进 store；用户按 `d` 键切到 Diff Mode：

| 高亮 | 颜色 | 来源 |
|---|---|---|
| changedNodeIds | 红色边框 + 闪烁 | 直接修改 |
| affectedNodeIds | 黄色边框 | 1-hop 受影响 |
| 其他节点 | 半透明 | 焦点之外 |

---

## 程序化用法（CI 脚本）

如果你想在 CI 里跑而非手动 `/understand-diff`，可直接调用核心 TS 函数：

```ts
// 文件: external/Understand-Anything/understand-anything-plugin/src/diff-analyzer.ts

import { buildDiffContext, formatDiffAnalysis } from
  "@understand-anything/plugin/src/diff-analyzer";
import graph from "<PROJECT_ROOT>/.understand-anything/knowledge-graph.json";

const ctx = buildDiffContext(graph, changedFiles);
const md = formatDiffAnalysis(ctx);
fs.writeFileSync("/tmp/impact.md", md);
```

`buildDiffContext` 与 `formatDiffAnalysis` 提供与 LLM 流程**等价的输出**（不需要 LLM）。CI 集成例：

```yaml
- name: Generate impact report
  run: node ci/diff-impact.js > impact.md
- uses: marocchino/sticky-pull-request-comment@v2
  with:
    path: impact.md
```

---

## 涉及的所有文件清单

### 上游脚本与配置

```
<PLUGIN_ROOT>/skills/understand-diff/SKILL.md          (主流程剧本, 71 行)
<PLUGIN_ROOT>/src/diff-analyzer.ts                     (199 行 TS 核心)
```

### 项目数据文件

```
读:
<PROJECT_ROOT>/.understand-anything/knowledge-graph.json   (必需)
git diff 的输出                                              (变更文件列表)

写:
<PROJECT_ROOT>/.understand-anything/diff-overlay.json       (主产物)
```

---

## 错误处理

| 失败点 | 行为 |
|---|---|
| 图谱不存在 | 提示先跑 `/understand` |
| `git` 不可用 / 不在 git 仓库 | 提示用户手动列出变更文件 |
| `changedFiles` 为空 | 报告「无变更」STOP（可选写空 overlay） |
| 全部 changedFiles 都 unmapped | 报告「图谱过期」，建议跑 `/understand` 增量更新 |

---

## 一图速查

```
用户运行 /understand-diff
         │
         ▼
┌─────────────────────────────────────────┐
│ skills/understand-diff/SKILL.md         │
│  Phase 0  确认图谱                       │
└────────────┬────────────────────────────┘
             ▼
┌─────────────────────────────────────────┐
│ Phase 1  git diff [base]...HEAD          │
│   → changedFiles[]                       │
└────────────┬────────────────────────────┘
             ▼
┌─────────────────────────────────────────┐
│ Phase 2  Grep "project"                  │
│   → 项目元数据                           │
└────────────┬────────────────────────────┘
             ▼
┌─────────────────────────────────────────┐
│ Phase 3  Grep "filePath" × N             │
│   → changedNodes[], changedNodeIds       │
│   → unmappedFiles[]                      │
└────────────┬────────────────────────────┘
             ▼
┌─────────────────────────────────────────┐
│ Phase 4  Grep "source"/"target" × N      │
│   → impactedEdges, affectedNodeIds       │
└────────────┬────────────────────────────┘
             ▼
┌─────────────────────────────────────────┐
│ Phase 5  Grep "layers"                   │
│   → affectedLayers[]                     │
└────────────┬────────────────────────────┘
             ▼
┌─────────────────────────────────────────┐
│ Phase 6  Markdown 报告 (stdout)          │
│   含 Risk Assessment 4 项指标            │
└────────────┬────────────────────────────┘
             ▼
┌─────────────────────────────────────────┐
│ Phase 7  写 diff-overlay.json            │
│   { changedNodeIds, affectedNodeIds }   │
└─────────────────────────────────────────┘
             │
             ▼
   提示用户跑 /understand-dashboard
   → 按 d 键看红/黄高亮
```

---

## 相关文档

- [`02-understand-dashboard.md`](./02-understand-dashboard.md) —— diff-overlay.json 的消费端
- [`@e:/codingnet/cc-switch/external/Understand-Anything/ai-context/docs/08-applications.md`](../08-applications.md) —— 「PR Review 影响分析」场景章节
- 程序化等价物：`@e:/codingnet/cc-switch/external/Understand-Anything/understand-anything-plugin/src/diff-analyzer.ts`
