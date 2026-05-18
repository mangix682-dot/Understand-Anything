---
inclusion: always
priority: highest
---

# Understand-Anything · Core Steering

> 这是 `Understand-Anything` 项目的**核心引导文件**。任何 AI 助手在本仓库工作时**必须**先读完本文档，再读 `ai-context/docs/` 中按需相关的细节文件。

---

## 项目一句话定位

`Understand-Anything` 是一款**跨平台的 AI 编码 Agent 插件**：通过**多 Agent 流水线 + 确定性脚本 + LLM 语义分析**，把代码库（或 Karpathy 风格 LLM Wiki）转换成

1. `.understand-anything/knowledge-graph.json` —— 21 种节点 + 35 种边的结构化图谱
2. 交互式 React Web Dashboard —— React Flow 力导向布局、引导路线、Diff 影响、Persona 自适应

它**不是** RAG / LSP / Repo Map，定位是「给人看 + 给 LLM 喂」的混合产物。

---

## 先决条件

- Node.js >= 22（开发用 v24）
- pnpm >= 10（由根 `package.json` 的 `packageManager` 字段固定）
- Python 3.10+（仅 Phase 2 / domain-context / wiki 解析的离线脚本需要）
- 可选：`tree-sitter` 的 WASM 资源（已通过 `web-tree-sitter` 打入 npm 包，无需手动装原生模块）

---

## 仓库布局（Monorepo + pnpm workspaces）

```
understand-anything/
├── understand-anything-plugin/         ← Claude Code / Cursor / opencode 通用插件
│   ├── packages/core/                  ← @understand-anything/core
│   │   └── src/                          shared engine: types, schema, search,
│   │                                     fingerprint, plugins, parsers, tours
│   ├── packages/dashboard/             ← @understand-anything/dashboard
│   │   └── src/                          React + TS + Vite + React Flow + Zustand
│   ├── src/                              skill-side TS for /chat /diff /explain /onboard
│   ├── skills/                           SKILL.md（每个 slash command 一篇）
│   │   ├── understand/                   主流水线（Phase 0–7）
│   │   ├── understand-dashboard/         启动 Dashboard
│   │   ├── understand-diff/              git diff × graph 影响分析
│   │   ├── understand-onboard/           入职引导
│   │   ├── understand-explain/           单文件深讲
│   │   ├── understand-chat/              图谱问答
│   │   ├── understand-domain/            业务域抽取（双路径）
│   │   └── understand-knowledge/         Karpathy Wiki 解析
│   └── agents/                         ← 专业 Agent 的 prompt（.md）
│       ├── project-scanner.md
│       ├── file-analyzer.md
│       ├── architecture-analyzer.md
│       ├── tour-builder.md
│       ├── graph-reviewer.md
│       ├── domain-analyzer.md
│       ├── article-analyzer.md
│       └── knowledge-graph-guide.md
├── .claude-plugin/                     ← Claude Code 插件 manifest
├── .cursor-plugin/                     ← Cursor 插件 manifest
├── .copilot-plugin/                    ← Copilot 插件 manifest
└── ai-context/
    ├── steering/                       ← 本文件所在 — 永远先读
    └── docs/                           ← 深度解析（按需读）
```

详细结构与跨平台符号链接安装机制 → `ai-context/docs/02-architecture.md`。

---

## 三层架构（必背）

| 层 | 角色 | 关键产物 |
|---|------|---------|
| **Skill / Agent** | LLM 编排，写 prompt | `skills/*/SKILL.md`、`agents/*.md` |
| **Core**（Node + browser-safe） | 确定性逻辑：tree-sitter 解析、指纹、Schema、搜索 | `packages/core/src/**` |
| **Dashboard**（React + Vite） | 可视化 + token 鉴权数据 API | `packages/dashboard/src/**` |

**重要约束**：Dashboard **只能**从 core 的 *browser-safe 子路径*导入 —— `./search`、`./types`、`./schema`、`./tours`，**绝不** import 主入口（会拉进 Node.js 模块导致打包失败）。

---

## Agent 流水线（`/understand` 主命令）

7 个 Phase + 7 个 Agent + 中间产物全部落盘 `.understand-anything/intermediate/`：

```
Phase 0  git/scope check        (Sonnet 主会话)
Phase 1  project-scanner        → file-list.json + import-map.json
Phase 2  file-analyzer × N      → batch-*.json   ← 并行 5 路、批 20–30 文件
Phase 3  merge-batch-graphs.py  → assembled-graph.json   (确定性 Python)
Phase 4  architecture-analyzer  → layers
Phase 5  tour-builder           → tours
Phase 6  graph-reviewer         → 校验 + 修补
Phase 7  落盘 knowledge-graph.json + meta.json + fingerprints.json
         自动触发 /understand-dashboard
```

- **所有 Agent 的 `model:` 都设为 `inherit`** —— 跨平台兼容（Claude Code / Cursor / opencode / Copilot）
- **中间文件不返回 LLM 上下文**，仅落盘，下一阶段按需 grep
- **Phase 2 是成本与质量的关键瓶颈**（详见 `ai-context/docs/10-model-selection.md` 与 `11-hybrid-openai-claude.md`）

每个 slash command 的逐阶段拆解 → `ai-context/docs/commands/`。

---

## Dashboard 关键设计

- **暗色奢华主题**：背景 `#0a0a0a`、点缀金/琥珀 `#d4a574`、标题字体 `DM Serif Display`
- **图优先布局**：左 75% React Flow + 右 360px Sidebar
- **没有** ChatPanel、**没有** Monaco Editor
- **Sidebar 标签**：
  - `Info`：默认 `ProjectOverview` → 选中节点切 `NodeInfo` → Learn persona 时显 `LearnPanel`
  - `Files`：`FileExplorer` 树（从 graph 派生，不读磁盘）
- **代码查看器**：`prism-react-renderer`，从底部滑出；展开按钮升级为全屏 modal
- **源码访问**：通过 dev server 的 `/file-content.json` 端点；**access token + graph 派生的路径白名单**双层门禁
- **加载图时**做 schema 校验，错误以 banner 提示

---

## 关键命令（开发态）

```bash
pnpm install                                              # 装全部依赖
pnpm --filter @understand-anything/core build             # 构建 core
pnpm --filter @understand-anything/core test              # 测 core
pnpm --filter @understand-anything/skill build            # 构建 skill 包
pnpm --filter @understand-anything/skill test             # 测 skill
pnpm --filter @understand-anything/dashboard build        # 构建 Dashboard
pnpm dev:dashboard                                        # 起 Dashboard dev server
pnpm lint                                                 # 全仓 ESLint
```

---

## 项目约定（提交代码必看）

- TypeScript **strict 模式**全开
- 测试框架 **Vitest**（不要换 Jest）
- ESM 模块（根 `"type": "module"`）
- 数据落盘统一在被分析项目的 `.understand-anything/` 下
- core 用 **subpath exports** 隔离 Node 依赖：`./search`、`./types`、`./schema`、`./tours`
- agent prompt 必须保持 `model: inherit`，不要硬编码厂商模型名
- 所有 SKILL.md / agent.md 内的路径都用 `$PLUGIN_ROOT` / `$PROJECT_ROOT` 占位，不要写绝对路径
- 中间文件命名固定：`batch-<i>.json`、`assembled-graph.json`、`domain-context.json` —— 改名会破坏下游

---

## 历史踩坑（绕行清单）

| 坑 | 解 |
|----|----|
| `tree-sitter` 原生绑定在 darwin/arm64 + Node 24 上挂掉 | 全部走 `web-tree-sitter`（WASM） |
| Dashboard 误 import core 主入口 → 把 Node fs 拉进浏览器 | 只用 `./search`、`./types`、`./schema` 等子路径 |
| Symlink 测插件失败 | Claude Search/Glob 不跟随 symlink，必须用 `cp -R` 进缓存（见下文） |
| `marketplace.json` 里加 `"version"` 字段 | 会触发 schema 校验失败，不要加 |
| Worktree 中跑 `/understand-domain` 后产物消失 | SKILL.md 已内置 worktree → main repo 重定向逻辑，不要绕过 |
| `/understand-domain` Path 2 大型仓库会爆 context | 当前**无大小护栏**，对 1M LOC 仓库务必先 `/understand <subdir>` 切小（详见 `commands/07-understand-domain.md`） |

---

## 版本同步规则

push 前**五个文件**版本号必须同步 bump：

1. `understand-anything-plugin/package.json` → `version`
2. `understand-anything-plugin/.claude-plugin/plugin.json` → `version`
3. `.claude-plugin/plugin.json` → `version`
4. `.cursor-plugin/plugin.json` → `version`
5. `.copilot-plugin/plugin.json` → `version`

**注意**：`.claude-plugin/marketplace.json` **不带 version**，加了会校验失败 —— `plugins[]` 只支持 `name` + `source`。

---

## 本地调试插件（symlink 不可用）

Claude Code 把插件缓存在：
```
~/.claude/plugins/cache/understand-anything/understand-anything/<version>/
```

调试本地修改的标准流程：

```bash
# 1. 构建
pnpm --filter @understand-anything/core build
pnpm --filter @understand-anything/skill build

# 2. 查 marketplace 当前版本
ls ~/.claude/plugins/cache/understand-anything/understand-anything/

# 3. 替换缓存（<VERSION> 替换成上一步的版本号）
rm -rf ~/.claude/plugins/cache/understand-anything/understand-anything/<VERSION>
cp -R ./understand-anything-plugin ~/.claude/plugins/cache/understand-anything/understand-anything/<VERSION>

# 4. 起新 Claude Code 会话（旧会话 prompt 已缓存在 context 里）

# 5. 在目标项目跑：
/understand --full
```

后续小改增量同步：
```bash
pnpm --filter @understand-anything/core build && \
cp -R ./understand-anything-plugin/* ~/.claude/plugins/cache/understand-anything/understand-anything/<VERSION>/
```

回滚：从 marketplace 卸载并重装即可重建缓存。

---

## 辅助脚本

- `scripts/generate-large-graph.mjs` —— 生成假的 `knowledge-graph.json`（默认 3000 节点）压测 Dashboard 布局，**非生产链路**。

```bash
node scripts/generate-large-graph.mjs [nodeCount]
```

---

## 深入阅读路径

| 你想搞懂什么 | 读哪个 |
|--------------|-------|
| 项目能干啥、跟 RAG/LSP 啥区别 | `ai-context/docs/01-overview.md`、`08-applications.md` |
| Monorepo / 三层架构 / 跨平台安装 | `ai-context/docs/02-architecture.md` |
| 7 阶段流水线、Agent 怎么协作 | `ai-context/docs/03-pipeline-and-agents.md` |
| 节点 / 边 / 层 / 路线的 schema | `ai-context/docs/04-knowledge-graph-schema.md` |
| tree-sitter / 非代码 parser / Plugin Registry | `ai-context/docs/05-extraction-and-parsers.md` |
| 指纹与增量更新 | `ai-context/docs/06-incremental-update.md` |
| Dashboard 怎么写的（Zustand / React Flow / token 鉴权） | `ai-context/docs/07-dashboard.md` |
| 每个阶段读写哪些文件 | `ai-context/docs/09-phase-io-files.md` |
| LLM 模型选型与成本（Sonnet vs Opus vs GPT-5） | `ai-context/docs/10-model-selection.md` |
| 混合模式：OpenAI 跑量 + Claude 跑高层 | `ai-context/docs/11-hybrid-openai-claude.md` |
| 某个 slash command 内部到底在干什么 | `ai-context/docs/commands/0X-<name>.md` |

---

## 快速健康检查（接手前 5 分钟）

```bash
# 1. 装依赖
pnpm install

# 2. 跑 core 单测
pnpm --filter @understand-anything/core test

# 3. 跑 skill 单测
pnpm --filter @understand-anything/skill test

# 4. 起 Dashboard 看眼
pnpm dev:dashboard

# 5. 在自己仓库跑一次完整流水
/understand --full
```

通过 = 环境就绪，可以动代码。
