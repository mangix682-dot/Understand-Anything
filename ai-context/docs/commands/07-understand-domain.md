# `/understand-domain` —— 业务领域图谱

抽取「**业务领域 / 业务流程 / 业务步骤**」三层结构，产出可在 dashboard 横向 flow 视图浏览的 `domain-graph.json`。和 `/understand` 的「**结构图谱**」互补（一个看代码结构，一个看业务语义）。

---

## 元信息

| 项 | 值 |
|---|---|
| **命令注册** | `skills/understand-domain/SKILL.md`（141 行，含双路径调度） |
| **可选参数** | `--full`（强制重新扫描，忽略已有图谱） |
| **前置条件** | 无（如果有结构图谱则走 Path 2，更便宜） |
| **主产物** | `<PROJECT_ROOT>/.understand-anything/domain-graph.json` |
| **自动后续** | 调用 `/understand-dashboard`（dashboard 会自动切到 domain 视图） |

---

## 双路径设计

```
是否存在 knowledge-graph.json?  ─┐
                                │ 否 / 显式 --full
                                ▼
                        Path 1: 轻量扫描 (Python preprocessing)
                                │
                                ▼
                        domain-analyzer (LLM, Option A)
                                
                                │
                                │ 是 (默认)
                                ▼
                        Path 2: 派生自图谱 (零 IO)
                                │
                                ▼
                        domain-analyzer (LLM, Option B)
```

**Path 1 更贵**（要跑 Python 脚本扫源文件），**Path 2 几乎零开销**（只读图谱）。

---

## 阶段总览

```
Phase 0  解析 PROJECT_ROOT + PLUGIN_ROOT (含 worktree 重定向)
Phase 1  探测是否有 knowledge-graph.json → 选择 Path
Phase 2  Path 1: 跑 extract-domain-context.py
Phase 3  Path 2: 直接读 knowledge-graph.json
Phase 4  Dispatch domain-analyzer Agent
Phase 5  Validate + Save → domain-graph.json
Phase 6  自动调 /understand-dashboard
```

---

## Phase 0 — 解析 PROJECT_ROOT + PLUGIN_ROOT

### 行为

1. **PROJECT_ROOT**: 当前 CWD
2. **worktree 重定向**: 若在 git worktree（`git rev-parse --git-dir` 与 `--git-common-dir` 不同），自动改用主仓库根（避免 worktree 临时清理时把 `.understand-anything/` 一起销毁）。可用 `UNDERSTAND_NO_WORKTREE_REDIRECT=1` 关闭。
3. **PLUGIN_ROOT**: 按 8 级优先级查找含 `package.json` + `pnpm-workspace.yaml` 的目录（见 [`README.md`](./README.md)「共享基础设施」）

> 与 `/understand` 共享同一套 worktree / PLUGIN_ROOT 逻辑（SKILL.md:23-86）。

---

## Phase 1 — 探测路径

```
若存在 <PROJECT_ROOT>/.understand-anything/knowledge-graph.json
  AND --full 未传 → Path 2 (Phase 3)
否则 → Path 1 (Phase 2)
```

---

## Phase 2 — Path 1：轻量扫描

### 触发的代码

| 类型 | 路径 |
|---|---|
| 预处理脚本 | `<PLUGIN_ROOT>/skills/understand-domain/extract-domain-context.py` |

### 运行

```bash
python <PLUGIN_ROOT>/skills/understand-domain/extract-domain-context.py "<PROJECT_ROOT>"
```

### 脚本动作

| 动作 | 说明 |
|---|---|
| 应用 `.gitignore` | 排除 build / node_modules 等 |
| 文件树构建 | 按 maxdepth 收集，输出树状结构 |
| **入口点检测** | HTTP 路由（Express `app.get`、Flask `@route`、FastAPI 装饰器）、CLI（`commander`、`argparse`）、事件 handler、cron job、exported handler |
| 文件签名提取 | 每个文件的 exports 与 imports |
| 入口点代码快照 | 函数签名 + 前 5–10 行（让 LLM 不用 read 整个文件） |
| 项目元数据 | package.json、README 前 N 字 |

### 输出

```
<PROJECT_ROOT>/.understand-anything/intermediate/domain-context.json
```

Schema 形如：

```jsonc
{
  "projectMeta": { "name": "...", "version": "...", "readme": "..." },
  "fileTree": [...],
  "entryPoints": [
    { "type": "http", "method": "POST", "path": "/api/orders",
      "filePath": "src/routes/orders.ts", "line": 42,
      "snippet": "app.post('/api/orders', async (req, res) => {\n  ...\n})" },
    { "type": "cli", "command": "import-csv",
      "filePath": "src/cli/import.ts", "line": 15, "snippet": "..." }
  ],
  "fileSignatures": {
    "src/services/order.ts": {
      "exports": ["createOrder", "OrderStatus"],
      "imports": ["./payment", "./inventory"]
    }
  }
}
```

> 设计动机：**LLM 不擅长在大仓库里发现入口**，而 Python 用正则 + AST 几秒就能扫完。所以让 Python 做廉价部分，LLM 专注语义推断。

---

## Phase 3 — Path 2：派生自图谱

### 行为

读 `<PROJECT_ROOT>/.understand-anything/knowledge-graph.json`，整理为给 domain-analyzer 的 prompt：

```
- All nodes (id, type, name, summary, tags, complexity, filePath)
- All edges (especially calls, imports, contains)
- All layers (id, name, description)
- Tour steps if available
```

**无需读源文件** —— 图谱已包含足够的语义概要。

---

## Phase 4 — Dispatch domain-analyzer

### 触发的代码 / 提示文件

| 类型 | 路径 |
|---|---|
| Agent prompt | `<PLUGIN_ROOT>/agents/domain-analyzer.md`（约 6 KB） |

### Agent 任务

识别 **3 层结构**：

| 层级 | 例 |
|---|---|
| **domain** | "Order Management", "User Authentication", "Payment Processing" |
| **flow**（隶属 domain） | "Create Order", "Process Refund" |
| **step**（隶属 flow） | "Validate Input", "Check Inventory", "Charge Card" |

### 输出 schema

写入 `<PROJECT_ROOT>/.understand-anything/intermediate/domain-analysis.json`：

```jsonc
{
  "version": "1.0.0",
  "project": { "name": "...", "description": "..." },
  "nodes": [
    {
      "id": "domain:order-management",
      "type": "domain",
      "name": "Order Management",
      "summary": "...",
      "tags": ["business-logic"],
      "complexity": "moderate",
      "domainMeta": {
        "entities": ["Order", "OrderItem", "Customer"],
        "businessRules": ["Order total must be > 0", "..."],
        "crossDomainInteractions": ["calls Payment domain to charge"]
      }
    },
    {
      "id": "flow:create-order",
      "type": "flow",
      "name": "Create Order",
      "summary": "...",
      "domainMeta": {
        "entryPoint": "POST /api/orders",
        "entryType": "http"   // http | cli | event | cron | manual
      }
    },
    {
      "id": "step:create-order:validate-input",
      "type": "step",
      "name": "Validate Input",
      "filePath": "src/routes/orders.ts",
      "lineRange": { "start": 42, "end": 58 }
    }
  ],
  "edges": [
    { "source": "domain:order-management",
      "target": "flow:create-order",
      "type": "contains_flow", "weight": 1.0 },
    { "source": "flow:create-order",
      "target": "step:create-order:validate-input",
      "type": "flow_step", "weight": 0.1 },        // 0.1, 0.2, 0.3 ... 编码顺序
    { "source": "domain:order-management",
      "target": "domain:payment-processing",
      "type": "cross_domain", "weight": 0.6,
      "description": "Charges customer via Payment domain" }
  ],
  "layers": [],   // 故意为空; domain view 不用 layers
  "tour": []      // 故意为空; domain view 不用 tour
}
```

### 重要规则

1. **`flow_step` 权重编码步骤顺序**：N 步则用 `1/N, 2/N, ..., N/N`（限制 0.0–1.0，最小 0.1）。Dashboard 据此从左到右排序。
2. 每个 flow 必须有 `contains_flow` 边连到一个 domain
3. 每个 step 必须有 `flow_step` 边连到一个 flow
4. `cross_domain` 边可写 `description` 描述交互
5. ID 用 kebab-case（`domain:order-management`，**不**用 `domain:OrderManagement`）
6. 尺度：2–6 个 domain / 每个 2–5 flow / 每 flow 3–8 step

---

## Phase 5 — Validate + Save

### 行为

```
1. 读 intermediate/domain-analysis.json
2. 调 validateGraph (与主图谱同一套 Zod schema, 已包含 domain/flow/step 类型)
3. 失败时记 warning 但**继续保存**（error-tolerance）
4. 写入 <PROJECT_ROOT>/.understand-anything/domain-graph.json
5. 清理 intermediate/domain-analysis.json + intermediate/domain-context.json
```

> domain-graph.json 与 knowledge-graph.json **共用同一套 Zod schema**（`packages/core/src/schema.ts`），只是 `nodes[].type` 取 `domain` / `flow` / `step`，`layers` 与 `tour` 为空。

---

## Phase 6 — 自动启动 Dashboard

行为：调用 `/understand-dashboard`。

Dashboard 加载时若检测到：

- 仅 `knowledge-graph.json` → 走 GraphView（Dagre）
- 仅 `domain-graph.json` → 走 DomainGraphView（水平 flow，从左到右按 flow_step weight 排列）
- 两者都有 → 用户可在 ViewModeSelector 切换

---

## 涉及的所有文件清单

### 上游脚本与配置

```
<PLUGIN_ROOT>/skills/understand-domain/SKILL.md                  (主流程剧本, 141 行)
<PLUGIN_ROOT>/skills/understand-domain/extract-domain-context.py (Path 1 预处理)
<PLUGIN_ROOT>/agents/domain-analyzer.md                          (Agent prompt)
<PLUGIN_ROOT>/packages/core/src/schema.ts                        (验证用 Zod schema)
```

### 项目数据文件

```
读 (Path 1):
<PROJECT_ROOT>/                                       全树 (受 .gitignore)
<PROJECT_ROOT>/package.json, README.md 等             元数据

读 (Path 2):
<PROJECT_ROOT>/.understand-anything/knowledge-graph.json

中间:
<PROJECT_ROOT>/.understand-anything/intermediate/domain-context.json   (Path 1)
<PROJECT_ROOT>/.understand-anything/intermediate/domain-analysis.json   (Agent 输出)

写 (最终):
<PROJECT_ROOT>/.understand-anything/domain-graph.json
```

---

## 错误处理

| 失败点 | 行为 |
|---|---|
| `extract-domain-context.py` 失败 | STOP, 报错 |
| domain-analyzer 失败 | 重试 1 次；仍失败则跳过 dashboard 启动 |
| `validateGraph` 失败 | 记 warning, 仍保存（部分图优先于无图） |
| Path 1 + 大型仓库（>5000 文件） | Python 扫描可能 30s+；考虑先跑 `/understand` 再用 Path 2 |

---

## 一图速查

```
用户运行 /understand-domain [--full]
         │
         ▼
┌─────────────────────────────────────────┐
│ Phase 0  PROJECT_ROOT + PLUGIN_ROOT     │
│   (含 worktree 重定向)                   │
└────────────┬────────────────────────────┘
             ▼
┌─────────────────────────────────────────┐
│ Phase 1  探测                            │
│   knowledge-graph.json 存在?            │
└──────┬──────────────────────────┬───────┘
       │ 否 / --full              │ 是
       ▼                          ▼
┌─────────────────────┐  ┌─────────────────────┐
│ Phase 2  Path 1      │  │ Phase 3  Path 2      │
│ extract-domain-      │  │ 读 knowledge-graph   │
│ context.py           │  │   .json              │
│ → domain-context     │  │                      │
│   .json              │  │                      │
└──────────┬──────────┘  └──────────┬──────────┘
           │                         │
           └────────────┬────────────┘
                        ▼
┌─────────────────────────────────────────┐
│ Phase 4  Dispatch domain-analyzer       │
│   agents/domain-analyzer.md             │
│   → intermediate/domain-analysis.json   │
└────────────┬────────────────────────────┘
             ▼
┌─────────────────────────────────────────┐
│ Phase 5  Validate + Save                │
│   validateGraph (Zod)                   │
│   写: domain-graph.json                  │
│   清理: intermediate/domain-*.json      │
└────────────┬────────────────────────────┘
             ▼
┌─────────────────────────────────────────┐
│ Phase 6  自动调 /understand-dashboard    │
│   → 显示 DomainGraphView (水平 flow)    │
└─────────────────────────────────────────┘
```

---

## 相关文档

- [`01-understand.md`](./01-understand.md) —— 结构图谱（前提，可被本命令复用）
- [`02-understand-dashboard.md`](./02-understand-dashboard.md) —— domain-graph.json 的消费端
- [`@e:/codingnet/cc-switch/external/Understand-Anything/ai-context/docs/04-knowledge-graph-schema.md`](../04-knowledge-graph-schema.md) —— domain / flow / step 在 Schema 中的位置
- [`@e:/codingnet/cc-switch/external/Understand-Anything/ai-context/docs/08-applications.md`](../08-applications.md) —— 「业务领域建模」场景
