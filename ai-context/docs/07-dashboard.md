# 07 · 交互式 Dashboard

`/understand-dashboard` 启动一个 Vite 本地服务，把 `knowledge-graph.json` 渲染成可拖拽、可搜索的 Web 界面。本章拆解前端架构、状态管理与关键交互。

> 关键文件：
> - `packages/dashboard/src/App.tsx` (691 行) - 入口、token gate、数据加载
> - `packages/dashboard/src/store.ts` (785 行) - Zustand 中心化状态
> - `packages/dashboard/src/components/GraphView.tsx` (61 KB) - 主图视图
> - `packages/dashboard/src/components/NodeInfo.tsx` (540 行) - 右侧详情
> - `packages/dashboard/src/utils/{layout,elk-layout,louvain,containers,edgeAggregation,filters}.ts`

---

## 7.1 启动与数据加载

### 7.1.1 启动入口（`/understand-dashboard`）

`skills/understand-dashboard/SKILL.md` 的工作：

```bash
1. 找 PLUGIN_ROOT（与 /understand 相同的查找逻辑）
2. cd $PLUGIN_ROOT/packages/dashboard
3. 设置 VITE_PROJECT_DIR=$PROJECT_ROOT 给 vite dev server
4. 生成随机 access token
5. pnpm dev:dashboard 启动 Vite
6. 在默认浏览器打开 http://localhost:5173/?token=<TOKEN>
```

Vite dev server 暴露 6 个端点：

| 路径 | 内容 | 鉴权 |
|------|------|------|
| `/knowledge-graph.json` | 主图谱 | token query |
| `/domain-graph.json` | 领域图谱（可选） | token |
| `/meta.json` | gitCommitHash + theme | token |
| `/config.json` | outputLanguage / autoUpdate | token |
| `/diff-overlay.json` | git diff 影响节点（可选） | token |
| `/file-content.json?path=...` | 单文件源码 | token + **路径白名单**（仅图谱中已知路径可访问） |

### 7.1.2 Token 鉴权

```tsx
// App.tsx:61-76
function resolveInitialToken(): string | null {
  if (DEMO_MODE) return "__demo__";
  const params = new URLSearchParams(window.location.search);
  const urlToken = params.get("token");
  if (urlToken) {
    sessionStorage.setItem(SESSION_TOKEN_KEY, urlToken);
    // 清掉地址栏里的 token
    params.delete("token");
    window.history.replaceState(null, "", ...);
    return urlToken;
  }
  return sessionStorage.getItem(SESSION_TOKEN_KEY);
}
```

设计要点：
- URL 里 token 立即转存 sessionStorage 并从地址栏清掉，避免被书签 / 历史记录泄漏
- 没有 token 时显示 `<TokenGate>` 让用户手动输入
- DEMO_MODE 下跳过 token gate（用于在线 Demo 站）

### 7.1.3 数据加载与 Schema 验证

```tsx
// App.tsx:123-154
useEffect(() => {
  fetch(dataUrl("knowledge-graph.json", accessToken))
    .then(res => res.json())
    .then(data => {
      const result = validateGraph(data);   // ← Zod 严格验证
      if (result.success && result.data) {
        setGraph(result.data);
        setGraphIssues(result.issues);       // 顶部 WarningBanner 显示
        if (data.kind === "knowledge") {
          useDashboardStore.getState().setViewMode("knowledge");
          useDashboardStore.getState().setIsKnowledgeGraph(true);
        }
        for (const issue of result.issues) {
          if (issue.level === "auto-corrected") console.warn(...);
          else if (issue.level === "dropped") console.error(...);
        }
      } else if (result.fatal) {
        setLoadError(`Invalid knowledge graph: ${result.fatal}`);
      }
    });
}, [setGraph]);
```

Schema 校验三种结果：

| 级别 | 行为 |
|------|------|
| `auto-corrected` | 自动修补（如把别名替换为 canonical），仅 console.warn |
| `dropped` | 删除有问题的节点 / 边（如悬挂引用），console.error + WarningBanner |
| `fatal` | 整个图谱无法解析，显示 `<ErrorScreen>` |

Dashboard 即使在「图谱有 issue」的情况下也能渲染（用 `sanitizeGraph` 兜底），但顶部会显示警告条让用户知道。

---

## 7.2 状态管理：Zustand Store

`store.ts` (785 行) 是整个 Dashboard 的中心。一份 store 管理所有状态，无 Redux/MobX 复杂度。

### 7.2.1 状态分组

```ts
interface DashboardStore {
  // ─── 核心数据 ───
  graph: KnowledgeGraph | null;
  domainGraph: KnowledgeGraph | null;
  nodesById: Map<string, GraphNode>;       // 索引（setGraph 时构建）
  nodeIdToLayerId: Map<string, string>;    // 「first matching layer wins」
  nodeIdToLayerIds: Map<string, Set<string>>; // 「any layer membership」用于过滤

  // ─── 选中与导航 ───
  selectedNodeId: string | null;
  navigationLevel: "overview" | "layer-detail";
  activeLayerId: string | null;
  nodeHistory: string[];                   // 最多 50 条历史

  // ─── 视图模式 ───
  viewMode: "structural" | "domain" | "knowledge";
  isKnowledgeGraph: boolean;
  detailLevel: "file" | "class";           // 显示文件级 还是 class 级
  showFunctionsInClassView: boolean;

  // ─── 搜索 ───
  searchQuery: string;
  searchResults: SearchResult[];
  searchEngine: SearchEngine | null;       // Fuse.js + 嵌入相似度
  searchMode: "fuzzy" | "semantic";

  // ─── 过滤 ───
  filters: { nodeTypes, complexities, layerIds, edgeCategories };
  nodeTypeFilters: Record<NodeCategory, boolean>;

  // ─── Tour ───
  tourActive: boolean;
  currentTourStep: number;
  tourHighlightedNodeIds: string[];

  // ─── Persona ───
  persona: "non-technical" | "junior" | "experienced";

  // ─── Diff Overlay ───
  diffMode: boolean;
  changedNodeIds: Set<string>;             // git diff 直接影响
  affectedNodeIds: Set<string>;            // 经过 BFS 算出的影响半径

  // ─── 代码查看器 ───
  codeViewerOpen: boolean;
  codeViewerNodeId: string | null;
  codeViewerExpanded: boolean;

  // ─── Container（layer 容器）展开状态 ───
  expandedContainers: Set<string>;
  containerLayoutCache: Map<string, {childPositions, actualSize}>;
  containerSizeMemory: Map<string, {width, height}>;

  // ─── ReactFlow ───
  reactFlowInstance: ReactFlowInstance | null;

  // ─── Layout-time issues ───
  layoutIssues: GraphIssue[];

  // ... + 大量 setter / action（共 70+ 字段）
}
```

### 7.2.2 索引构建（setGraph 入口）

```ts
// store.ts:74-95
function buildGraphIndexes(graph): { nodesById, nodeIdToLayerId, nodeIdToLayerIds } {
  const nodesById = new Map();
  for (const node of graph.nodes) nodesById.set(node.id, node);

  const nodeIdToLayerId = new Map();         // 「first wins」用于导航
  const nodeIdToLayerIds = new Map();        // 「all memberships」用于过滤
  for (const layer of graph.layers) {
    for (const nid of layer.nodeIds) {
      if (!nodeIdToLayerId.has(nid)) nodeIdToLayerId.set(nid, layer.id);
      let set = nodeIdToLayerIds.get(nid) ?? new Set();
      set.add(layer.id);
      nodeIdToLayerIds.set(nid, set);
    }
  }
  return { nodesById, nodeIdToLayerId, nodeIdToLayerIds };
}
```

**两个层映射的设计动机**（注释 store.ts:60-72 说得很清楚）：

- `nodeIdToLayerId`: 一个节点理论上只在一层 → 但 schema 不强约束 → 导航场景（点节点跳到对应层）需要单一答案 → 取「第一层」
- `nodeIdToLayerIds`: 过滤场景（用户勾掉 L1 但勾上 L2，节点同属两层应保留）→ 需要全集

### 7.2.3 节点类型分组

```ts
// store.ts:14
type NodeType = "file" | "function" | "class" | "module" | "concept"
              | "config" | "document" | "service" | "table" | "endpoint"
              | "pipeline" | "schema" | "resource"
              | "domain" | "flow" | "step"
              | "article" | "entity" | "topic" | "claim" | "source";

// store.ts:31-40
const EDGE_CATEGORY_MAP: Record<EdgeCategory, string[]> = {
  structural: ["imports", "exports", "contains", "inherits", "implements"],
  behavioral: ["calls", "subscribes", "publishes", "middleware"],
  "data-flow": ["reads_from", "writes_to", "transforms", "validates"],
  dependencies: ["depends_on", "tested_by", "configures"],
  semantic: ["related", "similar_to"],
  infrastructure: ["deploys", "serves", "provisions", "triggers", "migrates", "documents", "routes", "defines_schema"],
  domain: ["contains_flow", "flow_step", "cross_domain"],
  knowledge: ["cites", "contradicts", "builds_on", "exemplifies", "categorized_under", "authored_by"],
};
```

`NodeCategory` 把 21 种类型归并为 7 个类别（code/config/docs/infra/data/domain/knowledge），用于 `nodeTypeFilters` 一键开关。

---

## 7.3 GraphView：主图渲染（61 KB 的核心组件）

### 7.3.1 React Flow + Dagre + ELK

| 库 | 角色 |
|----|------|
| `@xyflow/react` | React Flow v12，渲染 Custom Node + Edge + 控件 |
| `@dagrejs/dagre` | 默认布局：分层有向图（适合 architecture 模式） |
| `elkjs` | 备用布局：节点多 / 复杂时切到 ELK（更精细但更慢） |
| `d3-force` | Knowledge 模式：力导向 |
| `graphology` + `graphology-communities-louvain` | Knowledge 模式：Louvain 社区聚类 |

布局选择策略（`utils/layout.ts` + `utils/elk-layout.ts`）：

```
viewMode === "structural" → Dagre 分层布局（容器化为 layer 内嵌）
                        OR ELK（节点 > 阈值时）
viewMode === "domain"     → DomainGraphView：水平流程图（domain → flow → step）
viewMode === "knowledge"  → KnowledgeGraphView：d3-force 力导向 + Louvain 着色
```

### 7.3.2 Container（层容器）

`utils/containers.ts`：每个 layer 渲染为可展开/收起的 ContainerNode，内嵌该层的所有节点。

```
┌─ Layer: API 层 ──────────────┐
│  ┌─ file:routes/index.ts ─┐  │
│  ┌─ file:routes/users.ts ─┐  │
│  ┌─ endpoint:GET-/users ──┐  │
└──────────────────────────────┘
        │ imports
        ▼
┌─ Layer: Service 层 ──────────┐
│  ┌─ file:services/auth.ts ┐  │
└──────────────────────────────┘
```

**懒计算 + 缓存**：`containerLayoutCache: Map<containerId, {childPositions, actualSize}>` —— 只对当前展开的 container 计算内部布局，收起时保留位置缓存（用户再展开时不重排）。

### 7.3.3 Custom Node 类型

`components/` 下定义了多种自定义节点：

| 组件 | 用途 |
|------|------|
| `CustomNode.tsx` | 普通节点（按类型着色 + 复杂度 badge） |
| `ContainerNode.tsx` | Layer 容器（可展开） |
| `LayerClusterNode.tsx` | overview 模式下层的紧凑表示 |
| `DomainClusterNode.tsx` | Domain 视图下的域聚合 |
| `FlowNode.tsx` / `StepNode.tsx` | Domain 视图下的水平节点 |
| `PortalNode.tsx` | 跨容器边的「传送门」节点 |

### 7.3.4 Edge 聚合

`utils/edgeAggregation.ts`：当容器收起时，多条「容器内 → 容器外」的边会聚合为一条「容器 → 目标」的「逻辑边」，避免视图过度密集。

---

## 7.4 NodeInfo：右侧详情面板（23 KB）

`components/NodeInfo.tsx` (540 行) 是用户点选节点后的详细视图。设计亮点：

### 7.4.1 类型驱动的渲染

```tsx
// NodeInfo.tsx:7-29
const typeBadgeColors: Record<NodeType, string> = {
  file: "text-node-file ...",
  function: "text-node-function ...",
  config: "text-node-config ...",
  service: "text-node-service ...",
  domain: "text-node-concept ...",
  // ... 21 种类型一一对应
};
```

每种节点类型用 TailwindCSS 自定义颜色（在 `tailwind.config` 里）+ 不同的子内容：

| 类型 | 显示内容 |
|------|--------|
| `file` | summary, tags, complexity, **导入/被导入列表**, **包含的 function/class** |
| `function` | summary, params, returnType, **调用图（caller/callee）** |
| `class` | summary, methods, properties, **继承关系**, **实现接口** |
| `config` | summary, **被哪些文件 configures** |
| `document` | summary, **documents 哪些文件** |
| `service` | summary, **deploys 哪些文件**, ports |
| `table` / `schema` | summary, fields, **migrates / defines_schema 哪些** |
| `domain` | summary, entities, businessRules, **contains_flow 列表**, cross_domain 链接 |
| `flow` | summary, entryPoint, entryType, **flow_step 列表（按权重排序）** |
| `step` | summary, filePath, lineRange |
| `article` | summary, **wikilinks**, **backlinks**, **category** |

### 7.4.2 双向边解释

```tsx
// NodeInfo.tsx:37-44
function getDirectionalLabel(edgeType, isSource, t): string {
  const labels = t.edgeLabels[edgeType];
  if (!labels) return ...;
  return isSource ? labels.forward : labels.backward;
}
```

例如 `imports` 边：
- 当前节点是 source → 显示 "imports"
- 当前节点是 target → 显示 "imported by"

每个 edge type 在 i18n 文件里都有 `forward` 和 `backward` 双标签。

### 7.4.3 Knowledge 节点专属

```tsx
// NodeInfo.tsx:46-100+
function KnowledgeNodeDetails({ node, graph }) {
  // Wikilinks (outgoing related)
  const wikilinks = graph.edges.filter(e => e.type === "related" && e.source === node.id)
                                .map(e => graph.nodes.find(n => n.id === e.target));
  // Backlinks (incoming related)
  const backlinks = graph.edges.filter(e => e.type === "related" && e.target === node.id)
                                .map(e => graph.nodes.find(n => n.id === e.source));
  // Category
  const categoryEdge = graph.edges.find(e => e.type === "categorized_under" && e.source === node.id);
  // ...
}
```

Wiki 模式下重点展示 wikilinks / backlinks，模拟 Obsidian 等笔记软件的体验。

---

## 7.5 搜索：双引擎

### 7.5.1 模糊搜索（Fuse.js）

```ts
// packages/core/src/search.ts
class SearchEngine {
  constructor(graph: KnowledgeGraph) {
    this.fuse = new Fuse(graph.nodes, {
      keys: ["name", "summary", "tags", "filePath"],
      threshold: 0.4,
      ignoreLocation: true,
    });
  }
  search(query: string): SearchResult[] { return this.fuse.search(query); }
}
```

适合「我记得有个叫 auth 的文件」「有没有 middleware 这个 tag」这类查询。

### 7.5.2 语义搜索（嵌入余弦相似度）

```ts
// packages/core/src/embedding-search.ts
class SemanticSearchEngine {
  // 简单 TF-IDF / Bag-of-Words 实现，浏览器内可跑（不需远程 API）
  search(query: string, options: SemanticSearchOptions): SearchResult[] { ... }
}
```

适合「哪些部分负责处理认证？」「数据持久化在哪做？」这类自然语言查询。

### 7.5.3 切换

```tsx
const searchMode = useDashboardStore(s => s.searchMode);   // "fuzzy" | "semantic"
```

`SearchBar.tsx` 提供切换按钮，用户可以在两种模式间即时切换。

---

## 7.6 Persona 自适应

```ts
// store.ts:12
type Persona = "non-technical" | "junior" | "experienced";
```

| Persona | 影响 |
|---------|------|
| `non-technical`（PM / 产品） | 隐藏 function / class 节点；NodeInfo 只显示 summary，省略 imports/exports 等技术字段 |
| `junior`（新人） | 显示 file + class 节点；自动激活 LearnPanel 引导 |
| `experienced`（资深） | 显示所有节点；展开所有详情；启用键盘快捷键提示 |

切换由 `<PersonaSelector>` 完成，会持久化到 sessionStorage。

---

## 7.7 Tour（学习路线）渲染

```tsx
// 主流程
1. 用户切到 "Learn" persona 或点 LearnPanel 按钮
2. store.startTour() → tourActive = true, currentTourStep = 1
3. <LearnPanel> 显示当前 step 的 title / description / languageLesson
4. tourHighlightedNodeIds = currentStep.nodeIds → GraphView 高亮 + 自动 zoom
5. ⌨️ 键盘 ← / → 切上下步（App.tsx:307-326）
6. 完成最后一步或按 Escape 退出
```

`useKeyboardShortcuts` hook 注册全局快捷键（`hooks/useKeyboardShortcuts.ts`）。

---

## 7.8 Diff Overlay（差异高亮）

数据流：

```
本地命令: /understand-diff
  ↓ 写
.understand-anything/diff-overlay.json
  {
    "changedNodeIds": ["file:src/auth.ts", "function:src/auth.ts:login"],
    "affectedNodeIds": ["file:src/api.ts", "file:src/middleware.ts"]
  }
  ↓ Dashboard 加载
useEffect → setDiffOverlay(changed, affected)
  ↓
DiffToggle 组件按下 "d" 键 → diffMode = true
  ↓
GraphView:
  · changedNodeIds → 红色边框 + 闪烁
  · affectedNodeIds → 黄色边框
  · 其他节点 → 半透明
```

`affectedNodeIds` 是从 `changedNodeIds` 出发，按 `imports`/`calls` 边做 2 跳 BFS 算出的影响半径。

---

## 7.9 主题系统

`themes/` 目录：

```
themes/
├── presets.ts           ← luxury-dark / classic-light / cyberpunk 等 5 套
├── accents.ts           ← 强调色
├── ThemeProvider.tsx    ← React Context 提供
└── index.ts             ← 类型导出
```

`<ThemeProvider metaTheme={metaTheme}>` 会优先采用 `meta.json` 里持久化的主题设置（用户上次的选择），fallback 到默认 luxury-dark：
- 主色：黑 `#0a0a0a` / 灰 `#1c1c1c`
- 强调：金 / 琥珀 `#d4a574`
- 字体：DM Serif Display（标题）+ Inter（正文）

`<ThemePicker>` 让用户切换 + 写回 `meta.json`。

---

## 7.10 国际化（i18n）

```
src/locales/
├── en.json
├── zh.json
├── zh-TW.json
├── ja.json
└── ko.json

contexts/I18nContext.tsx → useI18n() Hook
```

特殊设计：**locale 受 `config.json` 的 `outputLanguage` 字段决定** —— 用户跑 `/understand --language zh` 时，graph 的 summary 已经是中文，dashboard UI 自动切到对应语言确保一致性。

---

## 7.11 移动端适配

```tsx
// App.tsx
const isMobile = useIsMobile();   // matchMedia (max-width: 768px)
return isMobile ? <MobileLayout /> : <DesktopLayout />;
```

`MobileLayout` 把右侧 NodeInfo 做成 `<MobileDrawer>`（底部上滑），把搜索/过滤等放进 `<MobileBottomNav>`。

---

## 7.12 代码查看器

```tsx
// components/CodeViewer.tsx
1. 用户点 file 节点 → store.openCodeViewer(nodeId)
2. fetch /file-content.json?path=src/foo.ts&token=...
3. prism-react-renderer 高亮 + 行号
4. 默认半屏（底部滑出），点 expand 按钮变全屏 modal
```

**安全控制**：`/file-content.json` 端点的服务端代码（在 `vite.config.ts` 中实现）会：
- 验证 token
- **校验请求路径在图谱节点已知路径白名单内**（防越界读取系统文件）
- 限制文件大小

---

## 7.13 性能优化要点

| 措施 | 效果 |
|------|------|
| Lazy load `CodeViewer` / `LearnPanel` / `PathFinderModal` / `KeyboardShortcutsHelp` | 首屏 bundle 减小 |
| `containerLayoutCache` 缓存子布局 | 重新展开容器时无重排 |
| Web Worker 跑布局（`utils/layout.worker.ts`） | 不阻塞主线程 |
| Zustand selector + Map 索引 | 节点查询 O(1) |
| `nodeIdToLayerIds` 用 Set 而非 Array | 过滤时 O(1) 命中 |
| ELK 仅在节点 > 阈值时启用 | Dagre 在小图上更快 |
| Tour highlight 用 React Flow 的 className 切换，不重 mount | 平滑过渡 |

---

## 7.14 设计哲学小结

1. **Schema-first 防御**：Zod `validateGraph` 在加载时拦截错误，结合 `sanitizeGraph` 让坏图谱也能渲染（顶部警告）。
2. **Zustand 单 store**：避免 Redux 模板代码，但用 selector 精确订阅减少重渲染。
3. **双层映射**（first-wins vs all-memberships）：用语义化的命名让代码意图清晰，避免「为什么这里用哪个 map」的困惑。
4. **Persona 而非选项**：把「显示什么」抽象成用户角色，而非一堆复选框，降低认知负担。
5. **类型驱动的渲染**：21 种节点 + 35 种边各有专属渲染分支，用 `Record<Type, ...>` 表强制完备。
6. **核心模块共享**：`SearchEngine` / `validateGraph` 来自 `@understand-anything/core` 的 browser-safe 子路径，CLI 与 Dashboard 共用 → 验证逻辑唯一来源。
7. **本地优先 + Token Gate**：所有数据走本地 Vite，远程仅 demo 模式；token 减少误访问风险，路径白名单防越权。

下一篇：[`08-applications.md`](./08-applications.md) 列举主要应用场景。
