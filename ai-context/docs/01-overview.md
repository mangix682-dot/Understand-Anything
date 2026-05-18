# 01 · 项目定位与核心特性

## 1.1 一句话定位

> **Understand Anything is a multi-agent code intelligence plugin that turns any codebase, knowledge base, or docs into an interactive knowledge graph.**

它解决一个具体且高频的问题：**新加入团队的工程师面对 20 万行陌生代码时，不知道从哪里看起**。传统做法是「读 README → 搜文件 → 慢慢摸」，Understand-Anything 把这个过程自动化为：

```
源码 → 多 Agent 并行分析 → 结构化知识图谱 → 交互式 Dashboard
```

最终产物：

1. `.understand-anything/knowledge-graph.json`：21 种节点 / 35 种边的图谱
2. 可拖拽、可搜索、可点击的 Web Dashboard，按架构层着色，支持引导路线（Tour）

## 1.2 关键设计选择

| 维度 | 选择 | 反面（业界常见做法） |
|------|------|------------------|
| 解析层 | **tree-sitter (WASM)** | 正则 / 编译器 SDK |
| 智能层 | **多 Agent + LLM** | 纯静态分析 |
| 隔离层 | **Agent 写中间文件，不返回大量上下文** | 直接把分析结果塞回主 session |
| 增量层 | **结构指纹（function/class/import 签名）** | 仅比较 mtime / contentHash |
| 跨平台 | **Skill + Plugin 双形态** | 单一 IDE 绑定 |
| 输出层 | **JSON + Web Dashboard** | 仅命令行文本 |
| 本地化 | **5 种语言 locale + 节点级语言指令** | 仅英文 |

## 1.3 功能矩阵

### 1.3.1 核心命令（7 个 Skill）

| 命令 | 作用 | 触发的 Agent |
|------|------|------------|
| `/understand [path] [--full|--language zh\|--review]` | 全量或增量构建结构图谱 | scanner / file × 5 / architecture / tour / reviewer |
| `/understand-dashboard` | 启动本地 Vite Dashboard 服务并打开浏览器 | （无） |
| `/understand-chat <question>` | 基于图谱回答自然语言问题 | knowledge-graph-guide |
| `/understand-diff` | 分析当前 git diff 在图谱中的影响范围 | （主 session 内联） |
| `/understand-explain <file>` | 深度解释某个文件 / 函数 | （主 session 内联） |
| `/understand-onboard` | 生成新人 Onboarding 文档 | （主 session 内联） |
| `/understand-domain` | 抽取业务域 / 流程 / 步骤的领域图谱 | domain-analyzer |
| `/understand-knowledge <wiki-path>` | 解析 Karpathy 风格 LLM Wiki | article-analyzer |

### 1.3.2 Dashboard 主要交互

| 功能 | 实现要点 |
|------|--------|
| 力导向 + Dagre 双布局 | `@xyflow/react` + `@dagrejs/dagre` |
| 模糊 + 语义双搜索 | `fuse.js` + Cosine Similarity（`embedding-search.ts`） |
| 引导路线 (Tour) | 5–15 步 → `LearnPanel.tsx` |
| Diff Overlay | `diff-overlay.json` → `DiffToggle.tsx` |
| Persona 自适应 UI | Junior / PM / Power → 控制详情密度 |
| 层着色与图例 | `LayerLegend.tsx` + 颜色映射 |
| 多语言 | `locales/` 下的 5 个 JSON |
| 暗金主题 | TailwindCSS v4 + DM Serif Display |

### 1.3.3 跨平台支持

源仓库 `install.sh` / `install.ps1` 创建符号链接到对应平台目录：

| 平台 | 入口 | 安装方式 |
|------|------|--------|
| Claude Code（原生） | `.claude-plugin/plugin.json` | `/plugin install understand-anything` |
| Cursor | `.cursor-plugin/plugin.json` | clone 仓库即自动发现 |
| VS Code + Copilot | `.copilot-plugin/plugin.json` | clone 仓库即自动发现 |
| Copilot CLI | `understand-anything-plugin` | `copilot plugin install` |
| Codex / OpenCode / OpenClaw / Antigravity / Gemini CLI / Pi Agent / Vibe CLI / Hermes / Cline / KIMI CLI | `~/.understand-anything/repo` | `install.sh <platform>` |

跨平台关键点：所有 Agent 的 `model` 字段统一设为 `inherit`，由宿主决定 LLM；`@understand-anything/core` 通过 subpath exports（`./search`、`./types`、`./schema`）保证浏览器可用。

## 1.4 不擅长的场景（边界）

清晰列出**不**适合用 Understand-Anything 的场景，避免误用：

| 场景 | 推荐替代 | 原因 |
|------|---------|------|
| 给 LLM 提供精确符号定位 | LSP（Roslyn / pyright / rust-analyzer） | tree-sitter 仅做名字匹配，无类型推断 |
| 给 LLM 注入压缩 system prompt | Aider Repo Map | Understand-Anything 的产物是大型 JSON，不适合 token 受限场景 |
| 单文件代码补全 | LSP completion | Understand-Anything 是「项目级理解」 |
| 实时增量（按键即更新） | LSP / IDE | Understand-Anything 走 git commit 触发 |
| 强一致性要求（如生成代码） | 编译器后端 | LLM Agent 输出有概率性 |

详见对比文档 [`12-repomap-lsp-understand-comparison.md`](../claude-code-ecosystem/12-repomap-lsp-understand-comparison.md)。

## 1.5 适合的典型场景

| 场景 | 怎么用 |
|------|------|
| 新人入职 | 团队预先 commit 一份 `knowledge-graph.json`，新人 `/understand-dashboard` 直接看 |
| PR Review | 作者本地跑 `/understand-diff`，把影响节点贴进 PR description |
| 架构治理 | 看 Layer 颜色分布，识别违反分层的 import |
| 文档同步 | `/understand-onboard` 生成新人手册并提交 docs/ |
| 业务建模 | `/understand-domain` 抽取领域 → 生成 DDD 文档 |
| 个人 Wiki | `/understand-knowledge ~/notes` 把 Markdown 笔记变成知识图谱 |

## 1.6 仓库目录速览

```
Understand-Anything/
├── .claude-plugin/         ← Claude Code 插件入口
├── .copilot-plugin/        ← VS Code Copilot 插件入口
├── .cursor-plugin/         ← Cursor 插件入口
├── README.md / READMEs/    ← 多语言主 README
├── docs/superpowers/       ← 上游设计文档
├── homepage/               ← 官网（含 Live Demo）
├── install.sh / install.ps1 ← 多平台一键安装脚本
└── understand-anything-plugin/   ← 插件主体
    ├── agents/             ← 7 个 Agent prompt（*.md）
    ├── skills/             ← 7 个 Skill 定义
    │   └── understand/SKILL.md  ← 779 行，最复杂的 skill
    ├── src/                ← Skill 主流程 TypeScript（chat/diff/explain/onboard）
    └── packages/
        ├── core/           ← 共享分析引擎（tree-sitter / 指纹 / Schema / Search）
        └── dashboard/      ← React + Vite 可视化前端
```

下一篇：[`02-architecture.md`](./02-architecture.md) 拆解三层架构。
