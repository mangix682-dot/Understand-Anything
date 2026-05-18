# 02 · 整体架构

Understand-Anything 是**「pnpm Monorepo + 多形态插件 + 共享内核」**的三层架构。本章拆解每一层的职责、依赖关系与跨平台机制。

---

## 2.1 顶层结构总览

```
Understand-Anything (pnpm workspace)
├── understand-anything-plugin/   ← 插件主体（也是另一个 pnpm workspace）
│   ├── .claude-plugin/           ← Claude Code 注册元数据
│   ├── agents/    *.md           ← 7 个 Agent 系统提示
│   ├── skills/    */SKILL.md     ← 7 个 Skill 命令定义
│   ├── src/       *.ts           ← Skill 内联逻辑（chat/diff/explain/onboard）
│   └── packages/
│       ├── core/                 ← @understand-anything/core
│       └── dashboard/            ← @understand-anything/dashboard
├── .claude-plugin/               ← marketplace.json（仓库级）
├── .cursor-plugin/               ← Cursor 入口
├── .copilot-plugin/              ← VS Code Copilot 入口
├── install.sh / install.ps1      ← 多平台 symlink 安装器
└── homepage/                     ← Vite + React 官网（独立部署）
```

两层 pnpm workspace 嵌套是有意为之：

- **外层 workspace**：包含 `homepage/`、`understand-anything-plugin/` 与文档；用于版本发布和 lockfile 管理。
- **内层 workspace**（plugin 内部）：实际的 `core` + `dashboard` 复用，且能被独立打包到 npm registry / Cursor / Copilot 等。

## 2.2 三层架构（自下而上）

```
┌──────────────────────────────────────────────────────────────────┐
│ ① Skill / Agent 层（用户接触面）                                 │
│   /understand · /understand-dashboard · /understand-chat ...     │
│   project-scanner · file-analyzer · architecture-analyzer ...    │
│   ↓ 调用                                                         │
├──────────────────────────────────────────────────────────────────┤
│ ② Core 层（@understand-anything/core）                           │
│   tree-sitter · non-code parsers · fingerprint · schema · search │
│   GraphBuilder · LayerDetector · TourGenerator · NormalizeGraph  │
│   ↑ 被 Skill / Dashboard 复用                                    │
├──────────────────────────────────────────────────────────────────┤
│ ③ Dashboard 层（@understand-anything/dashboard）                 │
│   React 19 · Zustand · React Flow · Tailwind v4 · Vite           │
│   仅依赖 core 的 browser-safe subpath（./types ./schema ./search）│
└──────────────────────────────────────────────────────────────────┘
```

### 2.2.1 Skill / Agent 层

文件分布：

```
understand-anything-plugin/
├── agents/              ← 提示词（不含逻辑代码）
│   ├── project-scanner.md            (366 行)
│   ├── file-analyzer.md              (474 行)
│   ├── architecture-analyzer.md      (482 行)
│   ├── tour-builder.md               (380 行)
│   ├── graph-reviewer.md             (241 行)
│   ├── domain-analyzer.md            (126 行)
│   ├── article-analyzer.md           ( 94 行)
│   ├── assemble-reviewer.md
│   └── knowledge-graph-guide.md      ← 给 chat skill 用
├── skills/
│   ├── understand/
│   │   ├── SKILL.md                  (779 行，主流程编排)
│   │   ├── extract-structure.mjs     (317 行，调用 core)
│   │   ├── merge-batch-graphs.py     (1k+ 行，合并 + 规范化)
│   │   ├── merge-subdomain-graphs.py
│   │   ├── frameworks/<id>.md        ← 框架专属提示
│   │   ├── languages/<id>.md         ← 语言专属提示
│   │   └── locales/<lang>.md         ← 输出语言指引
│   ├── understand-chat/SKILL.md
│   ├── understand-dashboard/SKILL.md
│   ├── understand-diff/SKILL.md
│   ├── understand-domain/SKILL.md
│   ├── understand-explain/SKILL.md
│   ├── understand-knowledge/SKILL.md
│   └── understand-onboard/SKILL.md
└── src/                              ← Skill 的 TypeScript 实现
    ├── context-builder.ts            ← 给 chat 装配上下文
    ├── diff-analyzer.ts              ← 算 git diff 影响范围
    ├── explain-builder.ts            ← 文件解释器
    ├── onboard-builder.ts            ← Onboarding 文档生成
    ├── understand-chat.ts            ← chat 入口
    └── index.ts                      ← 共享工具
```

**关键设计**：Agent 提示是**纯 markdown** —— 不含任何代码 —— 由宿主 LLM 直接执行。Skill 提示则编排「调用 Agent → 等结果文件 → 调用下一个 Agent」的工作流，必要时穿插 `bash` / `node` 命令调用确定性脚本。

### 2.2.2 Core 层

`packages/core/src/` 主要模块：

```
core/src/
├── types.ts              ← GraphNode / GraphEdge / Layer / TourStep / KnowledgeGraph
├── schema.ts             ← Zod schema + validateGraph + autoFixGraph
├── search.ts             ← Fuse.js 模糊搜索
├── embedding-search.ts   ← 余弦相似度语义搜索
├── fingerprint.ts        ← 386 行：结构指纹 + 变更分析
├── change-classifier.ts  ← NONE / COSMETIC / STRUCTURAL 决策
├── ignore-filter.ts      ← .understandignore 解析（基于 ignore npm）
├── ignore-generator.ts   ← 生成 .understandignore 模板
├── staleness.ts          ← git diff 与图谱合并
├── plugins/
│   ├── tree-sitter-plugin.ts    ← 301 行：WASM tree-sitter 调度器
│   ├── registry.ts              ← 多 plugin 注册表
│   ├── discovery.ts             ← 用户自定义 plugin 加载
│   ├── extractors/              ← 10 种语言的 tree-sitter 抽取器
│   │   ├── typescript-extractor.ts (14k 行字节)
│   │   ├── python-extractor.ts (10k)
│   │   ├── go-extractor.ts (12k)
│   │   ├── rust-extractor.ts (15k)
│   │   ├── java-extractor.ts (13k)
│   │   ├── ruby-extractor.ts (12k)
│   │   ├── php-extractor.ts (15k)
│   │   ├── cpp-extractor.ts (16k)
│   │   ├── csharp-extractor.ts (16k)
│   │   └── base-extractor.ts
│   └── parsers/                 ← 13 种非代码 parser
│       ├── markdown / yaml / json / toml / env / sql
│       ├── graphql / protobuf / dockerfile / makefile
│       ├── shell / terraform
├── analyzer/
│   ├── graph-builder.ts         ← 把分析结果组装成 KnowledgeGraph
│   ├── llm-analyzer.ts          ← 拼装 Agent prompt
│   ├── layer-detector.ts        ← 启发式层检测（与 LLM 互补）
│   ├── tour-generator.ts        ← 启发式 Tour（与 LLM 互补）
│   ├── language-lesson.ts       ← 语言概念识别（generics / closure / decorator 等）
│   └── normalize-graph.ts       ← ID / 复杂度别名归一化
├── languages/
│   ├── language-registry.ts
│   ├── framework-registry.ts
│   ├── configs/<lang>.ts        ← 每个语言一个 config（41 个）
│   └── frameworks/<fx>.ts       ← 11 个框架 detection
└── persistence/                 ← 读写 .understand-anything/ 目录
```

**关键依赖**：

| 包 | 版本 | 用途 |
|---|------|------|
| `web-tree-sitter` | ^0.26.6 | 浏览器 / Node 通用 WASM 解析（避开 native binding 在 macOS arm64 + Node 24 的 bug） |
| `tree-sitter-{ts,js,py,go,rs,java,rb,php,c,cpp,csharp}` | 0.23–0.25 | 各语言 grammar |
| `zod` | ^4.3.6 | KnowledgeGraph schema 验证 |
| `ignore` | ^7.0.5 | `.gitignore` / `.understandignore` 模式匹配 |
| `fuse.js` | ^7.1.0 | 模糊搜索 |
| `yaml` | ^2.8.3 | YAML parser |

Core 通过 **subpath exports** 隔离 Node-only 与浏览器安全代码：

```json
// packages/core/package.json
"exports": {
  ".":         { "types": "./dist/index.d.ts",          "default": "./dist/index.js" },          // Node only
  "./search":  { "types": "./dist/search.d.ts",         "default": "./dist/search.js" },         // 浏览器 OK
  "./types":   { "types": "./dist/types.d.ts",          "default": "./dist/types.js" },          // 浏览器 OK
  "./schema":  { "types": "./dist/schema.d.ts",         "default": "./dist/schema.js" },         // 浏览器 OK
  "./languages": { ... }                                                                         // 浏览器 OK
}
```

Dashboard 仅 import `./search` / `./types` / `./schema`，避免把 `node:fs` / `web-tree-sitter` 等拉进 bundle。

### 2.2.3 Dashboard 层

`packages/dashboard/src/` 主要模块：

```
dashboard/src/
├── App.tsx                 ← 691 行：DEMO_MODE / Token gate / 数据加载
├── store.ts                ← 27k 行 Zustand store（中心化状态）
├── main.tsx                ← React 19 root
├── index.css               ← Tailwind v4 + 暗金主题变量
├── components/
│   ├── GraphView.tsx       ← 61k 行：核心图视图（最大组件）
│   ├── DomainGraphView.tsx
│   ├── KnowledgeGraphView.tsx ← Wiki 力导向 + 社区聚类
│   ├── NodeInfo.tsx        ← 23k：右侧详情面板
│   ├── ProjectOverview.tsx ← 项目概览
│   ├── FileExplorer.tsx    ← 文件树
│   ├── SearchBar.tsx
│   ├── FilterPanel.tsx
│   ├── LayerLegend.tsx     ← 层颜色图例
│   ├── LearnPanel.tsx      ← Tour 步骤面板
│   ├── DiffToggle.tsx      ← 显示/隐藏 diff overlay
│   ├── PathFinderModal.tsx ← 节点间路径查找
│   ├── CodeViewer.tsx      ← prism-react-renderer 代码查看
│   ├── ExportMenu.tsx      ← PNG / JSON 导出
│   ├── ThemePicker.tsx     ← 主题选择器
│   ├── PersonaSelector.tsx ← Junior / PM / Power
│   ├── MobileLayout.tsx    ← 移动端适配
│   └── *Node.tsx / *Cluster.tsx ← React Flow 自定义节点
├── contexts/I18nContext.tsx
├── hooks/useIsMobile.ts · useKeyboardShortcuts.ts
├── locales/                ← en / zh / zh-TW / ja / ko
├── themes/                 ← 多主题预设
└── utils/                  ← 14 个工具（颜色映射、布局计算等）
```

**关键库**：

| 库 | 用途 |
|---|------|
| `@xyflow/react` ^12 | 主图渲染（Custom Node + Edge） |
| `@dagrejs/dagre` ^2 | 分层有向图布局 |
| `elkjs` ^0.9.3 | 备用 ELK 布局（节点多时） |
| `d3-force` ^3 | 力导向（知识图模式） |
| `graphology` + `graphology-communities-louvain` | Wiki 模式社区聚类 |
| `zustand` ^5 | 全局状态（无 Redux 模板） |
| `prism-react-renderer` ^2 | 源码语法高亮 |
| `react-markdown` ^10 | 节点 summary 中的 Markdown 渲染 |
| `tailwindcss` ^4 + `@tailwindcss/vite` | 工具类样式 |

## 2.3 数据流（端到端）

```
                          ┌────────────────────────────────────────┐
                          │ 用户 IDE / CLI                         │
                          │   /understand                          │
                          └────────────────────────────────────────┘
                                       ↓ 编排
                          ┌────────────────────────────────────────┐
                          │ understand SKILL.md (主 session)       │
                          └────────────────────────────────────────┘
                  ↓ 派发                       ↓ 调用 node
┌───────────────────────────────┐   ┌────────────────────────────────┐
│ Agent subagent × N            │   │ extract-structure.mjs          │
│  - project-scanner            │   │  ↓ import @understand-anything/│
│  - file-analyzer × 5          │   │       core                     │
│  - architecture-analyzer      │   │  TreeSitterPlugin · Parsers    │
│  - tour-builder               │   │  PluginRegistry                │
│  - graph-reviewer (可选)      │   └────────────────────────────────┘
└───────────────────────────────┘             ↓
        ↓ 写中间结果                          ↓ 写中间结果
        ↓                                     ↓
┌──────────────────────────────────────────────────────────────────┐
│ .understand-anything/                                            │
│ ├── intermediate/    ← 阶段间通信（最后清理）                   │
│ │   ├── scan-result.json                                         │
│ │   ├── batch-*.json                                             │
│ │   ├── assembled-graph.json                                     │
│ │   ├── layers.json / tour.json / review.json                    │
│ │   └── domain-analysis.json                                     │
│ ├── tmp/             ← 脚本临时输入输出                         │
│ ├── knowledge-graph.json   ★ 最终图谱                            │
│ ├── domain-graph.json      ★ 领域图谱（可选）                    │
│ ├── meta.json              ← gitCommitHash / theme               │
│ ├── config.json            ← outputLanguage / autoUpdate         │
│ ├── fingerprints.json      ← 增量更新基线                        │
│ └── .understandignore      ← 用户自定义 ignore                   │
└──────────────────────────────────────────────────────────────────┘
        ↓ /understand-dashboard
┌──────────────────────────────────────────────────────────────────┐
│ Vite dev server                                                  │
│  /file-content.json   ← token + 路径白名单                        │
│  /knowledge-graph.json /domain-graph.json /meta.json /config.json │
└──────────────────────────────────────────────────────────────────┘
        ↓ HTTP fetch
┌──────────────────────────────────────────────────────────────────┐
│ React Dashboard (浏览器)                                         │
│  validateGraph (Zod) → store.setGraph → GraphView 渲染           │
└──────────────────────────────────────────────────────────────────┘
```

关键边界：

1. **Agent 不返回大量数据**：所有结构化产物落盘到 `intermediate/`，主 session 仅得到「成功/失败 + 关键计数」摘要。这是为了避免上下文爆炸（30 个文件 × 5 个 agent × 100 KB = 不可控）。
2. **Skill 调用 node 脚本**：`extract-structure.mjs`、`merge-batch-graphs.py` 是**确定性**操作，不交给 LLM 处理（避免幻觉）。
3. **Dashboard 与 Core 共享 Schema**：浏览器端用 `validateGraph`（Zod）防御损坏的图谱文件。

## 2.4 跨平台机制

`install.sh` 的核心逻辑：

```bash
# 1. clone 到 ~/.understand-anything/repo
# 2. cd 到 understand-anything-plugin/
# 3. pnpm install + pnpm --filter core build
# 4. 根据 platform 创建 symlink 到对应位置：

case "$PLATFORM" in
  codex)   ln -s "$REPO/agents"  "$HOME/.codex/understand-anything/agents" ;;
  vscode)  ln -s "$REPO/skills"  "$HOME/.copilot/skills" ;;
  gemini)  ln -s "$REPO/skills"  "$HOME/.gemini/skills" ;;
  ...
esac
```

而 `extract-structure.mjs` 用 `pathToFileURL` 包装 Windows 路径以避免 `ERR_UNSUPPORTED_ESM_URL_SCHEME`：

```js
// extract-structure.mjs:36-42
let core;
try {
  core = await import(pathToFileURL(require.resolve('@understand-anything/core')).href);
} catch {
  core = await import(pathToFileURL(resolve(pluginRoot, 'packages/core/dist/index.js')).href);
}
```

## 2.5 关键设计权衡

| 选择 | 收益 | 代价 |
|------|------|------|
| pnpm workspace | core / dashboard 共享类型，dev 体验顺滑 | 用户首次 `pnpm install` 较慢 |
| Agent prompt 写 markdown 而非 yaml | LLM 更易理解 | 对 IDE 高亮支持弱 |
| 中间文件落盘 | 上下文小，可调试 | I/O 多，并发需小心冲突（用 batchIndex 隔离） |
| WASM tree-sitter | 跨 Node 版本稳定 | 比 native 慢 2–3× |
| Zod schema | 浏览器端防御性验证 | bundle 体积 +50 KB |
| 多平台 symlink | 一份代码多端复用 | 升级需各平台重启 |

下一篇：[`03-pipeline-and-agents.md`](./03-pipeline-and-agents.md) 拆解 7 阶段流水线与 7 个 Agent。
