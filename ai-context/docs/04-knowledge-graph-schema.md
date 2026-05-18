# 04 · 知识图谱 Schema

`knowledge-graph.json` 是 Understand-Anything 整个流水线的「中央协议」——Agent、Skill、Dashboard 三方都靠它通信。本章逐字段拆解 Schema，并解释每个设计的动机。

> 源码位置：`packages/core/src/types.ts`、`packages/core/src/schema.ts`（664 行 Zod schema + 别名表）。

---

## 4.1 顶层结构

```ts
// types.ts:91-99
export interface KnowledgeGraph {
  version: string;            // 当前固定 "1.0.0"
  kind?: "codebase" | "knowledge"; // 可选：标记结构图谱 vs Wiki 图谱
  project: ProjectMeta;
  nodes: GraphNode[];
  edges: GraphEdge[];
  layers: Layer[];
  tour: TourStep[];
}

export interface ProjectMeta {
  name: string;
  languages: string[];
  frameworks: string[];
  description: string;
  analyzedAt: string;         // ISO 8601
  gitCommitHash: string;
}
```

派生产物：

| 文件 | 内容 |
|------|------|
| `.understand-anything/knowledge-graph.json` | 主结构图谱（codebase） |
| `.understand-anything/domain-graph.json` | 领域图谱（domain/flow/step） |
| `.understand-anything/meta.json` | `{lastAnalyzedAt, gitCommitHash, version, analyzedFiles, theme?}` |
| `.understand-anything/config.json` | `{autoUpdate, outputLanguage}` |
| `.understand-anything/diff-overlay.json` | git diff 在图谱中的覆盖（dashboard 高亮用） |
| `.understand-anything/fingerprints.json` | 增量更新指纹（详见 [`06-incremental-update.md`](./06-incremental-update.md)） |

---

## 4.2 节点（21 种类型）

```ts
// types.ts:1-7
export type NodeType =
  | "file" | "function" | "class" | "module" | "concept"          // 5 种代码
  | "config" | "document" | "service" | "table" | "endpoint"      // 5 种非代码
  | "pipeline" | "schema" | "resource"                            // 3 种基础设施
  | "domain" | "flow" | "step"                                    // 3 种领域
  | "article" | "entity" | "topic" | "claim" | "source";          // 5 种知识 Wiki
```

| 类别 | 类型 | ID 约定 | 典型来源 |
|------|------|--------|---------|
| **代码** | `file` | `file:src/App.tsx` | 任何源码文件 |
| | `function` | `function:src/utils.ts:format` | tree-sitter 提取的函数 |
| | `class` | `class:src/Auth.ts:AuthService` | 类 / interface / struct |
| | `module` | `module:auth` | 包 / 命名空间（逻辑分组） |
| | `concept` | `concept:dependency-injection` | 抽象设计概念 |
| **非代码** | `config` | `config:tsconfig.json` | YAML / JSON / TOML / env |
| | `document` | `document:README.md` | Markdown / RST / TXT |
| | `service` | `service:Dockerfile` | Dockerfile / docker-compose / K8s |
| | `table` | `table:migrations/001.sql:users` | SQL CREATE TABLE / 迁移 |
| | `endpoint` | `endpoint:routes/api.ts:GET-/users` | OpenAPI / 路由文件 |
| | `pipeline` | `pipeline:.github/workflows/ci.yml` | CI/CD |
| | `schema` | `schema:proto/user.proto` | GraphQL / Protobuf / Prisma |
| | `resource` | `resource:terraform/vpc.tf:main_vpc` | Terraform / CloudFormation |
| **领域** | `domain` | `domain:order-management` | 业务域（kebab-case） |
| | `flow` | `flow:create-order` | 业务流程 |
| | `step` | `step:create-order:validate-input` | 流程步骤 |
| **知识 Wiki** | `article` | `article:concepts/concept-brain` | Karpathy 风格 wiki 页 |
| | `entity` | `entity:karpathy` | wiki 提及但无独立页面的人/工具/论文 |
| | `topic` | `topic:agent-design` | 主题/分类 |
| | `claim` | `claim:decision-typescript:py-clones` | 断言 / 设计决策 |
| | `source` | `source:llm-os-paper-2024` | 引用的原始资源 |

### 4.2.1 节点字段

```ts
// types.ts:39-51
export interface GraphNode {
  id: string;
  type: NodeType;
  name: string;
  filePath?: string;                       // 代码 / 非代码节点必填
  lineRange?: [number, number];            // function / class 等带位置的节点
  summary: string;                         // LLM 生成，1–2 句
  tags: string[];                          // 3–5 个 hyphenated lowercase
  complexity: "simple" | "moderate" | "complex";
  languageNotes?: string;                  // 语言专属解释（如「这是 TS Generic」）
  domainMeta?: DomainMeta;                 // domain / flow / step 专用
  knowledgeMeta?: KnowledgeMeta;           // article / entity / claim 专用
}
```

`DomainMeta` / `KnowledgeMeta`：

```ts
export interface DomainMeta {
  entities?: string[];                     // 领域实体如 "Order", "Customer"
  businessRules?: string[];                // 不变量 / 约束
  crossDomainInteractions?: string[];      // 跨域交互文字描述
  entryPoint?: string;                     // "POST /api/orders" 等
  entryType?: "http" | "cli" | "event" | "cron" | "manual";
}

export interface KnowledgeMeta {
  wikilinks?: string[];                    // [[page-name]] 引用
  backlinks?: string[];                    // 反向链接
  category?: string;                       // index.md 中的分类
  content?: string;                        // 文章正文（截取 ~3000 字）
}
```

### 4.2.2 节点 ID 规范化

`schema.ts:17-75` 定义了 **NODE_TYPE_ALIASES** 表，专门处理 LLM 常见错别字：

```ts
{
  func: "function", fn: "function", method: "function",
  interface: "class", struct: "class",
  mod: "module", pkg: "module", package: "module",
  doc: "document", readme: "document", docs: "document",
  container: "service", deployment: "service", pod: "service",
  job: "pipeline", ci: "pipeline",
  route: "endpoint", api: "endpoint", query: "endpoint", mutation: "endpoint",
  setting: "config", env: "config", configuration: "config",
  infra: "resource", terraform: "resource",
  migration: "table", database: "table", db: "table", view: "table",
  proto: "schema", protobuf: "schema", definition: "schema", typedef: "schema",
  business_domain: "domain", business_flow: "flow", task: "step", business_step: "step",
  note: "article", page: "article", wiki_page: "article",
  person: "entity", actor: "entity", organization: "entity",
  tag: "topic", category: "topic", theme: "topic",
  assertion: "claim", decision: "claim", thesis: "claim",
  reference: "source", raw: "source", paper: "source",
}
```

`merge-batch-graphs.py` 在合并阶段用这张表把别名替换成 canonical 类型。

---

## 4.3 边（35 种类型，8 个类别）

```ts
// types.ts:10-19
export type EdgeType =
  | "imports" | "exports" | "contains" | "inherits" | "implements"   // ① 结构
  | "calls" | "subscribes" | "publishes" | "middleware"              // ② 行为
  | "reads_from" | "writes_to" | "transforms" | "validates"          // ③ 数据流
  | "depends_on" | "tested_by" | "configures"                        // ④ 依赖
  | "related" | "similar_to"                                          // ⑤ 语义
  | "deploys" | "serves" | "provisions" | "triggers"                 // ⑥ 基础设施
  | "migrates" | "documents" | "routes" | "defines_schema"           // ⑦ 模式/数据
  | "contains_flow" | "flow_step" | "cross_domain"                   // ⑧ 领域
  | "cites" | "contradicts" | "builds_on" | "exemplifies"            // ⑨ 知识
  | "categorized_under" | "authored_by";
```

### 4.3.1 边字段

```ts
// types.ts:54-61
export interface GraphEdge {
  source: string;                          // 节点 id
  target: string;                          // 节点 id
  type: EdgeType;
  direction: "forward" | "backward" | "bidirectional";
  description?: string;                    // cross_domain / 自定义关系常用
  weight: number;                          // 0.0–1.0
}
```

### 4.3.2 边权重约定

| 边类型 | 权重 | 含义 |
|--------|------|------|
| `contains` | 1.0 | 强结构包含（File contains Function） |
| `inherits`, `implements` | 0.9 | 类继承 / 接口实现 |
| `calls`, `exports`, `defines_schema` | 0.8 | 直接调用、显式暴露 |
| `imports`, `deploys`, `migrates` | 0.7 | 模块依赖 |
| `depends_on`, `configures`, `triggers` | 0.6 | 间接依赖 |
| `tested_by`, `documents`, `provisions`, `serves`, `routes` | 0.5 | 关联性较弱 |
| `flow_step` | 0.1–1.0 | **特殊：编码步骤顺序**（5 步 → 0.2/0.4/0.6/0.8/1.0） |
| 其他 | 0.5 | 默认 |

权重的两个用途：

1. **Dashboard 视觉**：边粗细、不透明度由权重映射。
2. **Tour / Diff 影响半径**：BFS 时按权重剪枝，避免低相关边干扰。

### 4.3.3 边类型别名

`schema.ts:78-122` 类似节点别名：

```ts
{
  extends: "inherits",
  invokes: "calls", invoke: "calls",
  uses: "depends_on", requires: "depends_on",
  relates_to: "related", related_to: "related",
  describes: "documents", documented_by: "documents",
  creates: "provisions", exposes: "serves", listens: "serves",
  defines: "defines_schema",
  has_flow: "contains_flow", next_step: "flow_step", interacts_with: "cross_domain",
  references: "cites", conflicts_with: "contradicts",
  refines: "builds_on", illustrates: "exemplifies", instance_of: "exemplifies",
  belongs_to: "categorized_under", written_by: "authored_by",
  // ... 30+ 别名
}
```

---

## 4.4 Layer（层）

```ts
// types.ts:64-69
export interface Layer {
  id: string;            // "layer:<kebab-case-name>"
  name: string;          // "API 层" / "Service Layer"
  description: string;
  nodeIds: string[];     // 包含的节点 ID 列表
}
```

### 4.4.1 层不变性

- 每个文件级节点（`file` / `config` / `document` / `service` / `pipeline` / `table` / `schema` / `resource` / `endpoint`）**必须恰好属于一个层**（Phase 6 校验）。
- 子节点（`function` / `class` / `step`）**不**直接进 layer，靠所属文件继承。
- 域图（含 `domain`/`flow`/`step`）允许 layers 为空。

### 4.4.2 主流程归一化（5 步）

LLM 输出的 layers 经常带瑕疵，主流程会做：

1. Unwrap envelope：`{layers: [...]}` → `[...]`
2. 字段重命名：`nodes` → `nodeIds`；对象 → ID 字符串
3. 合成缺失 ID：`layer:<kebab-case-name>`
4. 路径补前缀：`src/foo.ts` → `file:src/foo.ts`
5. 删悬挂引用：`nodeIds` 中不在 nodes 集合里的删除

### 4.4.3 颜色映射（Dashboard）

Dashboard 用层 ID 后缀决定颜色：

| 层名包含 | 颜色 |
|---------|------|
| `api` / `route` | 紫色 |
| `service` / `core` / `domain` | 蓝色 |
| `data` / `db` / `model` | 绿色 |
| `ui` / `component` / `view` | 橙色 |
| `util` / `helper` / `shared` | 灰色 |
| `infra` / `deploy` | 红色 |
| `test` | 黄色 |

---

## 4.5 Tour（学习路线）

```ts
// types.ts:72-78
export interface TourStep {
  order: number;         // 1, 2, 3, ...
  title: string;
  description: string;   // 2–4 句话
  nodeIds: string[];     // 1–5 个高亮节点
  languageLesson?: string; // 可选：解释 generic / closure / decorator 等
}
```

### 4.5.1 Tour 设计原则

- **5–15 步**（Phase 6 警告范围）
- **从 README 出发**：tour-builder 优先把 `document:README.md` 作为 step 1
- **故事性**：每步 description 必须用「为什么先看这个」的语气，不是「这是什么」
- **`languageLesson`** 仅在节点涉及非平凡语言概念时填充（如 TypeScript 泛型 / Python 装饰器 / Go interface 隐式实现）。`packages/core/src/analyzer/language-lesson.ts` 维护 12 种概念的检测器。

### 4.5.2 Tour 在 Dashboard 中的体现

`LearnPanel.tsx` 把 tour 步骤渲染为左侧抽屉：
- 当前步高亮 → React Flow 自动 zoom 到 `nodeIds`
- 上一步 / 下一步导航
- `languageLesson` 显示为底部小卡片
- Persona = "Learn" 时自动激活

---

## 4.6 Domain Graph（领域图谱）

`/understand-domain` 产出的 `domain-graph.json` 复用同一 Schema，但只用：

- 节点：`domain` / `flow` / `step`
- 边：`contains_flow` / `flow_step` / `cross_domain`
- `layers: []` 与 `tour: []`（Dashboard 用专门的 `DomainGraphView.tsx` 渲染）

三层结构：

```
domain:order-management         (entryPoint: "POST /api/orders")
├─ contains_flow → flow:create-order
│   ├─ flow_step (weight=0.2) → step:create-order:validate-input
│   ├─ flow_step (weight=0.4) → step:create-order:check-inventory
│   ├─ flow_step (weight=0.6) → step:create-order:reserve-stock
│   ├─ flow_step (weight=0.8) → step:create-order:create-record
│   └─ flow_step (weight=1.0) → step:create-order:emit-event
└─ contains_flow → flow:cancel-order
    └─ ...

domain:order-management
└─ cross_domain (description="emits OrderCreated event")
   → domain:notification
```

`flow_step.weight` 是顺序编码：5 步 → `0.2 / 0.4 / 0.6 / 0.8 / 1.0`，单调递增。

---

## 4.7 Knowledge Wiki Graph

`/understand-knowledge <wiki-path>` 产出的图谱 `kind: "knowledge"`：

- 节点：`article` / `entity` / `topic` / `claim` / `source`
- 边：`related`（来自 wikilinks）+ `cites` / `contradicts` / `builds_on` / `exemplifies` / `categorized_under` / `authored_by`

工作流（`understand-knowledge/SKILL.md`）：

```
1. parse-wiki.py（确定性）
   · 扫描 *.md
   · 提取 [[wikilinks]]
   · 创建 article 节点 + related 边
   · 解析 index.md 的 categories
2. article-analyzer Agent（10–15 篇/批次）
   · 抽取 entity（提及但无独立页的人/工具）
   · 抽取 claim（决策 / 论断）
   · 抽取 5 种隐式边
3. 合并 → kind="knowledge" 图谱
4. Dashboard 用 KnowledgeGraphView.tsx 渲染（force-directed + Louvain 社区聚类）
```

---

## 4.8 Schema 验证（Zod）

`packages/core/src/schema.ts` 暴露三个 API：

```ts
// 严格验证
validateGraph(graph: unknown): ValidationResult
  → { valid: boolean, issues: GraphIssue[] }

// 容错清理（用于 dashboard 加载时防御）
sanitizeGraph(graph: unknown): KnowledgeGraph

// 自动修复（用于 Phase 6 reviewer 后）
autoFixGraph(graph: KnowledgeGraph): KnowledgeGraph
  · 删悬挂边
  · 把别名替换为 canonical
  · 补缺失的 tags / summary 默认值
```

Dashboard 在 `App.tsx` 加载时调用：

```tsx
// dashboard/src/App.tsx (~line 130)
const result = validateGraph(rawGraph);
if (!result.valid) {
  setGraphIssues(result.issues);   // 顶部 WarningBanner 显示
}
const safe = sanitizeGraph(rawGraph);
setGraph(safe);                    // 即使有 issue 也能渲染
```

---

## 4.9 实例：一个完整的 KnowledgeGraph 片段

```json
{
  "version": "1.0.0",
  "kind": "codebase",
  "project": {
    "name": "my-api",
    "languages": ["typescript", "yaml"],
    "frameworks": ["Express", "Vitest", "Docker"],
    "description": "RESTful API for order management.",
    "analyzedAt": "2026-05-18T01:23:45.000Z",
    "gitCommitHash": "a1b2c3d4..."
  },
  "nodes": [
    { "id": "file:src/index.ts", "type": "file", "name": "index.ts",
      "filePath": "src/index.ts",
      "summary": "应用入口，启动 Express 服务并挂载所有路由。",
      "tags": ["entry-point", "server"], "complexity": "simple" },
    { "id": "function:src/index.ts:bootstrap", "type": "function", "name": "bootstrap",
      "filePath": "src/index.ts", "lineRange": [10, 45],
      "summary": "初始化中间件、连接数据库并启动监听。",
      "tags": ["entry-point"], "complexity": "moderate" },
    { "id": "config:tsconfig.json", "type": "config", "name": "tsconfig.json",
      "filePath": "tsconfig.json",
      "summary": "TypeScript 严格模式编译配置，启用路径别名。",
      "tags": ["configuration"], "complexity": "simple" },
    { "id": "service:Dockerfile", "type": "service", "name": "Dockerfile",
      "filePath": "Dockerfile",
      "summary": "多阶段构建产生最小 Node.js 生产镜像。",
      "tags": ["infrastructure", "containerization"], "complexity": "simple" },
    { "id": "document:README.md", "type": "document", "name": "README.md",
      "filePath": "README.md",
      "summary": "项目入门指南，含安装、配置、首个 API 调用。",
      "tags": ["documentation", "onboarding"], "complexity": "simple" }
  ],
  "edges": [
    { "source": "file:src/index.ts", "target": "function:src/index.ts:bootstrap",
      "type": "contains", "direction": "forward", "weight": 1.0 },
    { "source": "config:tsconfig.json", "target": "file:src/index.ts",
      "type": "configures", "direction": "forward", "weight": 0.6 },
    { "source": "service:Dockerfile", "target": "file:src/index.ts",
      "type": "deploys", "direction": "forward", "weight": 0.7 },
    { "source": "document:README.md", "target": "file:src/index.ts",
      "type": "documents", "direction": "forward", "weight": 0.5 }
  ],
  "layers": [
    { "id": "layer:entry", "name": "入口层", "description": "应用启动",
      "nodeIds": ["file:src/index.ts"] },
    { "id": "layer:config", "name": "配置层", "description": "项目配置",
      "nodeIds": ["config:tsconfig.json"] },
    { "id": "layer:infra", "name": "基础设施", "description": "部署相关",
      "nodeIds": ["service:Dockerfile"] },
    { "id": "layer:docs", "name": "文档", "description": "项目文档",
      "nodeIds": ["document:README.md"] }
  ],
  "tour": [
    { "order": 1, "title": "项目概览",
      "description": "从 README 入手，了解项目目标和入门步骤。",
      "nodeIds": ["document:README.md"] },
    { "order": 2, "title": "应用入口",
      "description": "查看 index.ts 如何启动 Express 服务。",
      "nodeIds": ["file:src/index.ts", "function:src/index.ts:bootstrap"] },
    { "order": 3, "title": "构建与部署",
      "description": "Dockerfile 演示了如何打包成生产镜像。",
      "nodeIds": ["service:Dockerfile"] }
  ]
}
```

---

## 4.10 Schema 设计哲学小结

1. **节点类型按「fileCategory + 子结构」编码**：一个 SQL 文件既能是 `file`（整体），又能内嵌多个 `table` 子节点，实现统一抽象。
2. **边类型按语义分类，不是按方向**：`imports` 与 `exports` 是同一条边的两个方向（用 `direction: forward/backward/bidirectional`）。
3. **权重承担多重含义**：既是「关系强度」，又能承载「步骤顺序」（flow_step）。
4. **别名表是 LLM 友好性的关键**：让 LLM 写 `extends` / `invokes` 也能 work，归一化到 canonical 集合。
5. **可选字段（`languageNotes` / `domainMeta` / `knowledgeMeta`）共享同一 Schema**：使 dashboard 一份代码即可渲染三种图谱。

下一篇：[`05-extraction-and-parsers.md`](./05-extraction-and-parsers.md) 深入结构提取层。
