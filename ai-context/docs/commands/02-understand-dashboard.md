# `/understand-dashboard` —— 启动可视化

把已生成的 `knowledge-graph.json` 在浏览器里打开成可拖拽、可搜索、可高亮的 Web 界面。

---

## 元信息

| 项 | 值 |
|---|---|
| **命令注册** | `skills/understand-dashboard/SKILL.md` |
| **可选参数** | `[project-path]`（默认 CWD） |
| **前置条件** | 项目内必须已有 `.understand-anything/knowledge-graph.json` |
| **主进程** | Vite dev server（默认 `127.0.0.1:5173`） |
| **退出方式** | 终端 Ctrl+C 或关闭命令行 |

---

## 阶段总览

```
Phase 0  解析 PROJECT_ROOT
Phase 1  确认 knowledge-graph.json 存在
Phase 2  解析 PLUGIN_ROOT 找 dashboard 包
Phase 3  pnpm install + core 包构建
Phase 4  启动 Vite (后台)
Phase 5  捕获带 token 的 URL，回报用户
```

---

## Phase 0 — 解析 PROJECT_ROOT

### 行为

- `$ARGUMENTS` 含路径 → 用它
- 否则 → 当前 CWD

> 与 `/understand` 不同，这里**不做** worktree 重定向（因为只是只读启动 server）。

---

## Phase 1 — 确认图谱存在

### 读

```
<PROJECT_ROOT>/.understand-anything/knowledge-graph.json
```

不存在 → 报「No knowledge graph found. Run /understand first.」并 STOP。

---

## Phase 2 — 解析 PLUGIN_ROOT

按以下优先级查找包含 `packages/dashboard/` 的目录：

```
1. ${CLAUDE_PLUGIN_ROOT}                                      (Claude Code 注入)
2. $HOME/.understand-anything-plugin                          (universal symlink)
3. realpath ~/.agents/skills/understand-dashboard/../..       (~/.agents 反推)
4. realpath ~/.copilot/skills/understand-dashboard/../..      (Copilot 反推)
5. $HOME/.codex/understand-anything/understand-anything-plugin
6. $HOME/.opencode/understand-anything/understand-anything-plugin
7. $HOME/.pi/understand-anything/understand-anything-plugin
8. $HOME/understand-anything/understand-anything-plugin
```

**判定标准**：候选目录下存在 `packages/dashboard/`。

任何一项命中 → 设为 `<PLUGIN_ROOT>`；全部失败 → 报错列出所有尝试路径并 STOP（参见 `skills/understand-dashboard/SKILL.md:55-68`）。

---

## Phase 3 — 依赖安装与 core 构建

### 涉及代码 / 配置文件

| 类型 | 路径 |
|---|---|
| Dashboard 包 | `<PLUGIN_ROOT>/packages/dashboard/` |
| Vite 配置 | `<PLUGIN_ROOT>/packages/dashboard/vite.config.ts` (~13 KB) |
| Core 包 | `<PLUGIN_ROOT>/packages/core/` |
| 构建产物 | `<PLUGIN_ROOT>/packages/core/dist/` |
| Workspace | `<PLUGIN_ROOT>/pnpm-workspace.yaml` |

### 命令

```bash
# 1. 安装依赖
cd <PLUGIN_ROOT>/packages/dashboard
pnpm install --frozen-lockfile 2>/dev/null || pnpm install

# 2. 构建 core (dashboard 通过 ESM 子路径导入 @understand-anything/core/search 等)
cd <PLUGIN_ROOT>
pnpm --filter @understand-anything/core build
```

> Core 构建产生 `dist/index.js` + 多个 subpath 出口（`dist/search.js`, `dist/schema.js`, `dist/types.js`），dashboard 用 browser-safe 子路径，CLI 命令用 Node 全功能子路径，详见 [`@e:/codingnet/cc-switch/external/Understand-Anything/ai-context/docs/02-architecture.md`](../02-architecture.md)。

---

## Phase 4 — 启动 Vite

### 命令

```bash
cd <PLUGIN_ROOT>/packages/dashboard
GRAPH_DIR=<PROJECT_ROOT> npx vite --host 127.0.0.1
```

**后台运行**，让用户能继续使用终端。

### `vite.config.ts` 关键行为

| 区段 | 行为 | 来源 |
|---|---|---|
| ACCESS_TOKEN | 启动时生成 16 字节随机 hex（或读 env `UNDERSTAND_ACCESS_TOKEN`） | `vite.config.ts:12` |
| `server.host: "127.0.0.1"` | **只绑定本地回环**，不允许同 LAN 设备访问 | `vite.config.ts:188` |
| `server.port: 5173` | 默认 5173；占用时 Vite 自动取下一个 | `vite.config.ts:189` |
| `server.open` | 启动时自动打开浏览器到 `?token=<TOKEN>` | `vite.config.ts:190` |
| `serve-knowledge-graph` 中间件 | 处理 6 个数据 API（详见下表） | `vite.config.ts:236+` |
| listening hook | 在终端 stdout 打印「🔑 Dashboard URL: ...?token=...」 | `vite.config.ts:243` |

### 数据 API 端点（全部受 token 保护）

| 路径 | 内容 | 字段定位 |
|---|---|---|
| `/knowledge-graph.json` | 主图谱 | `vite.config.ts:301` |
| `/domain-graph.json` | 领域图谱（可选） | `vite.config.ts:299` |
| `/meta.json` | 主题、commit、version | `vite.config.ts:298` |
| `/config.json` | outputLanguage、autoUpdate | `graphFileCandidates()` |
| `/diff-overlay.json` | 差异高亮（可选） | `vite.config.ts:253` |
| `/file-content.json?path=...` | 单文件源码（CodeViewer 用） | `vite.config.ts:270` |

### Token 鉴权（3 层防护）

```ts
// vite.config.ts:265
if (url.searchParams.get("token") !== ACCESS_TOKEN) {
  sendJson(res, 403, { error: "Forbidden: missing or invalid token" });
  return;
}
```

任何不带 token 的请求都返回 403。

### 文件读取的额外路径白名单

`/file-content.json` 还做：
- 路径必须是图谱已知 filePath（防越权读 `/etc/passwd`）
- 必须以 `<PROJECT_ROOT>` 为前缀
- 大小不超过 `MAX_SOURCE_FILE_BYTES = 1 MB`（`vite.config.ts:13`）

```ts
// vite.config.ts:127
if (!isInsideProject) {
  return rejectFileRequest("Path must stay inside the project");
}
```

### `graphFileCandidates()` 文件查找顺序

```ts
// vite.config.ts:15-22
function graphFileCandidates(fileName: string): string[] {
  const graphDir = process.env.GRAPH_DIR;
  return [
    ...(graphDir
      ? [path.resolve(graphDir, `.understand-anything/${fileName}`)]
      : []),
    path.resolve(process.cwd(), `.understand-anything/${fileName}`),
  ];
}
```

→ 优先用 `GRAPH_DIR` env，回退到 CWD。

---

## Phase 5 — 报告 URL

### 解析终端输出

主 SKILL 监听 Vite stdout，捕获形如：

```
  🔑  Dashboard URL: http://127.0.0.1:5174/?token=a1b2c3d4e5f6
```

提取完整 URL（含 token），向用户报告：

```
Dashboard started at http://127.0.0.1:5174/?token=a1b2c3d4e5f6
Viewing: <PROJECT_ROOT>/.understand-anything/knowledge-graph.json

The dashboard is running in the background. Press Ctrl+C in the terminal to stop it.
```

> **必须**带 `?token=` —— 缺失会被 `<TokenGate>` 组件拦截，要求用户从终端找 token 手动粘贴。

---

## 浏览器侧（首屏）

启动后浏览器加载 `<PLUGIN_ROOT>/packages/dashboard/index.html`，主入口：

```
src/main.tsx → src/App.tsx
```

`App.tsx` 流程（`vite.config.ts` 已注入 token；前端再做 sessionStorage 中转）：

1. URL → 提取 `?token=` → 存 sessionStorage → 清地址栏
2. 并行 fetch:
   - `/meta.json` → 主题
   - `/config.json` → outputLanguage  
   - `/knowledge-graph.json` → 主图谱（必需）
   - `/domain-graph.json` → 可选
   - `/diff-overlay.json` → 可选
3. 用 Zod `validateGraph()` 严格校验图谱
4. setGraph 进 Zustand store
5. 切到合适的 ViewMode：
   - `kind: "knowledge"` → KnowledgeGraphView (force-directed + Louvain)
   - 有 domainGraph → DomainGraphView (水平 flow)
   - 否则 → GraphView (默认 Dagre 分层)

> 详细前端架构：[`@e:/codingnet/cc-switch/external/Understand-Anything/ai-context/docs/07-dashboard.md`](../07-dashboard.md)。

---

## 涉及的所有文件清单

### 上游脚本与配置

```
<PLUGIN_ROOT>/skills/understand-dashboard/SKILL.md            (主流程剧本)
<PLUGIN_ROOT>/packages/dashboard/vite.config.ts               (Vite + 数据 API)
<PLUGIN_ROOT>/packages/dashboard/index.html                   (HTML 入口)
<PLUGIN_ROOT>/packages/dashboard/package.json                 (依赖声明)
<PLUGIN_ROOT>/packages/dashboard/src/main.tsx                 (React 入口)
<PLUGIN_ROOT>/packages/dashboard/src/App.tsx                  (主应用)
<PLUGIN_ROOT>/packages/dashboard/src/store.ts                 (Zustand store)
<PLUGIN_ROOT>/pnpm-workspace.yaml                             (workspace 声明)
```

### Core 包（被 dashboard 通过 ESM subpath 导入）

```
<PLUGIN_ROOT>/packages/core/dist/search.js     → SearchEngine, SemanticSearchEngine
<PLUGIN_ROOT>/packages/core/dist/schema.js     → validateGraph, sanitizeGraph
<PLUGIN_ROOT>/packages/core/dist/types.js      → GraphNode, KnowledgeGraph, ...
```

### 项目数据文件（运行时）

```
读：
<PROJECT_ROOT>/.understand-anything/knowledge-graph.json   (必需)
<PROJECT_ROOT>/.understand-anything/meta.json              (主题、commit)
<PROJECT_ROOT>/.understand-anything/config.json            (outputLanguage)
<PROJECT_ROOT>/.understand-anything/domain-graph.json      (可选)
<PROJECT_ROOT>/.understand-anything/diff-overlay.json      (可选)
<PROJECT_ROOT>/<file>                                       (受白名单, CodeViewer 用)

写：
<PROJECT_ROOT>/.understand-anything/meta.json              (回写 theme 字段)
```

---

## 错误处理

| 失败点 | 行为 |
|---|---|
| `knowledge-graph.json` 不存在 | 提示用户先跑 `/understand` |
| PLUGIN_ROOT 找不到 | 列出所有尝试路径，要求用户检查安装 |
| `pnpm install` 失败 | Vite 不会启动；终端报告依赖错误 |
| Core 包未构建 | 浏览器 import 失败，显示空白；查看控制台 |
| Port 5173 占用 | Vite 自动取 5174 / 5175（终端会显示新端口） |
| Token 校验失败 | 浏览器收到 403 → 显示 `<TokenGate>` |
| 图谱 schema 校验失败 | `validateGraph` 返回 fatal → ErrorScreen；返回 issues → 顶部 WarningBanner，UI 仍可用 |

---

## 一图速查

```
用户运行 /understand-dashboard [path]
         │
         ▼
┌─────────────────────────────────────────────┐
│ Phase 0: skills/understand-dashboard/        │
│         SKILL.md                             │
│  ─ 解析 PROJECT_ROOT                          │
└────────────┬────────────────────────────────┘
             ▼
┌─────────────────────────────────────────────┐
│ Phase 1: 检查                                │
│  读: .understand-anything/knowledge-graph.json│
└────────────┬────────────────────────────────┘
             ▼
┌─────────────────────────────────────────────┐
│ Phase 2: 找 PLUGIN_ROOT                      │
│  优先级: ${CLAUDE_PLUGIN_ROOT}                │
│         > ~/.understand-anything-plugin       │
│         > 各 IDE 安装路径                     │
└────────────┬────────────────────────────────┘
             ▼
┌─────────────────────────────────────────────┐
│ Phase 3: 依赖 / 构建                          │
│  cd <PLUGIN_ROOT>/packages/dashboard          │
│  pnpm install                                 │
│  cd <PLUGIN_ROOT>                             │
│  pnpm --filter @understand-anything/core build│
└────────────┬────────────────────────────────┘
             ▼
┌─────────────────────────────────────────────┐
│ Phase 4: 启动 Vite                           │
│  GRAPH_DIR=<PROJECT_ROOT> npx vite           │
│   ─ packages/dashboard/vite.config.ts        │
│   ─ host: 127.0.0.1, port: 5173              │
│   ─ ACCESS_TOKEN 生成                        │
│   ─ 6 个数据 API 全部受 token 保护            │
└────────────┬────────────────────────────────┘
             ▼
┌─────────────────────────────────────────────┐
│ Phase 5: 捕获 stdout                         │
│  '🔑 Dashboard URL: http://...?token=...'    │
│  → 报告给用户，自动打开浏览器                  │
└─────────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────┐
│ 浏览器加载                                    │
│  src/main.tsx → src/App.tsx                  │
│   ─ TokenGate 校验 token                     │
│   ─ fetch 数据 API                            │
│   ─ Zod validateGraph                        │
│   ─ Zustand setGraph                          │
│   ─ React Flow 渲染                           │
└─────────────────────────────────────────────┘
```

---

## 相关文档

- [`01-understand.md`](./01-understand.md) —— 生成图谱的命令；Phase 7 末尾会自动调用本命令
- [`03-understand-diff.md`](./03-understand-diff.md) —— diff-overlay 与本命令配合显示差异
- [`@e:/codingnet/cc-switch/external/Understand-Anything/ai-context/docs/07-dashboard.md`](../07-dashboard.md) —— 浏览器侧 React/Zustand 详细架构
