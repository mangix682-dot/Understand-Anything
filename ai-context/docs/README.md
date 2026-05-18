# Understand-Anything 深度解析

> 把任意代码库、知识库、文档变成可交互、可搜索、可问答的知识图谱。

本目录系统拆解 [Lum1104/Understand-Anything](https://github.com/Lum1104/Understand-Anything) 的架构、实现原理与主要应用，覆盖从源码扫描到 Dashboard 渲染的完整链路。

---

## 项目一句话定位

Understand-Anything 是一款**跨平台的 AI 编码 Agent 插件**，通过**多 Agent 流水线 + 确定性脚本 + LLM 语义分析**，把代码库（或 Karpathy 风格 LLM Wiki）转化为：

1. **`knowledge-graph.json`** —— 21 种节点 + 35 种边的结构化知识图谱
2. **交互式 Web Dashboard** —— React Flow 力导向布局、引导路线、Diff 影响分析、Persona 自适应

它**不是** RAG，**不是** LSP，**不是** Repo Map —— 它是「给人看 + 给 LLM 喂」的混合产物，定位与 Aider Repo Map / Roslyn LSP 互补（详见 [`12-repomap-lsp-understand-comparison.md`](../claude-code-ecosystem/12-repomap-lsp-understand-comparison.md)）。

---

## 文档索引

| # | 文档 | 主题 | 阅读时长 |
|---|------|------|---------|
| - | [README.md](./README.md) | 索引（你正在看） | 3 min |
| 01 | [overview.md](./01-overview.md) | 项目定位、功能特性、多平台安装 | 8 min |
| 02 | [architecture.md](./02-architecture.md) | Monorepo / Plugin / Core / Dashboard 三层架构 | 10 min |
| 03 | [pipeline-and-agents.md](./03-pipeline-and-agents.md) | 7 阶段流水线 + 7 个专业 Agent | 15 min |
| 04 | [knowledge-graph-schema.md](./04-knowledge-graph-schema.md) | 21 种节点 / 35 种边 / 层 / 路线的 Schema | 12 min |
| 05 | [extraction-and-parsers.md](./05-extraction-and-parsers.md) | tree-sitter + 13 种非代码 parser 的结构提取 | 12 min |
| 06 | [incremental-update.md](./06-incremental-update.md) | 指纹机制与变更分类（NONE/COSMETIC/STRUCTURAL） | 10 min |
| 07 | [dashboard.md](./07-dashboard.md) | React + Zustand + React Flow 的可视化 Dashboard | 12 min |
| 08 | [applications.md](./08-applications.md) | 入职引导、PR 影响分析、领域建模、Wiki 图谱 | 10 min |
| 09 | [phase-io-files.md](./09-phase-io-files.md) | 各阶段输入/输出文件清单（速查表） | 5 min |
| 10 | [model-selection.md](./10-model-selection.md) | **LLM 模型选择与成本权衡**：Sonnet vs Opus、OpenAI 可行性、$100 vs $600 决策 | 10 min |
| 11 | [hybrid-openai-claude.md](./11-hybrid-openai-claude.md) | **混合模式实施方案**：OpenAI 跑量 + Claude Code 跑高层，含完整 Python 脚本 + SKILL.md patch | 12 min |
| — | [commands/](./commands/README.md) | **每个 slash command 一篇详解**：调用的代码、Agent prompt、读写文件 | 30 min（按需） |

总计：约 117 分钟可通读全部内容，外加 30 分钟可通读 8 个命令的详细分解。

---

## 阅读路径建议

### 路径 A：产品视角（PM / 技术决策者）
```
01 overview → 08 applications → 04 schema
```
聚焦「能解决什么问题」「图谱长什么样」「怎么落地到我们团队」。

### 路径 B：架构视角（架构师 / 技术 Lead）
```
01 overview → 02 architecture → 03 pipeline → 04 schema → 06 incremental
```
聚焦「整体设计」「Agent 协作」「图谱 Schema」「增量更新策略」。

### 路径 C：实现视角（开发者 / Plugin 作者）
```
02 architecture → 05 extraction → 03 pipeline → 06 incremental → 07 dashboard
```
聚焦「核心模块」「tree-sitter 提取」「Agent prompt 工程」「指纹算法」「前端可视化」。

### 路径 D：迁移借鉴（Claude Code 生态作者）
```
03 pipeline → 04 schema → 08 applications
```
聚焦「如何借鉴这套多 Agent 工作流」「Schema 如何为 LLM 友好」「Skill / Agent / Hook 的组织」。

---

## 核心概念速查

| 概念 | 一句话 | 详细说明 |
|------|--------|---------|
| **Skill** | 用户可调用的命令（如 `/understand`） | [`03-pipeline-and-agents.md`](./03-pipeline-and-agents.md) |
| **Agent** | 子任务专家（如 `project-scanner`） | [`03-pipeline-and-agents.md`](./03-pipeline-and-agents.md) |
| **Phase** | 流水线阶段（Phase 0–7） | [`03-pipeline-and-agents.md`](./03-pipeline-and-agents.md) |
| **Knowledge Graph** | `.understand-anything/knowledge-graph.json` | [`04-knowledge-graph-schema.md`](./04-knowledge-graph-schema.md) |
| **Domain Graph** | `.understand-anything/domain-graph.json` | [`04-knowledge-graph-schema.md`](./04-knowledge-graph-schema.md) |
| **Fingerprint** | 文件结构指纹（tree-sitter 衍生） | [`06-incremental-update.md`](./06-incremental-update.md) |
| **Layer** | 架构层（API/Service/Data 等） | [`04-knowledge-graph-schema.md`](./04-knowledge-graph-schema.md) |
| **Tour** | 5–15 步的引导学习路径 | [`04-knowledge-graph-schema.md`](./04-knowledge-graph-schema.md) |
| **Persona** | 用户画像（Junior / PM / Power） | [`07-dashboard.md`](./07-dashboard.md) |

---

## 参考资源

- 上游仓库：<https://github.com/Lum1104/Understand-Anything>
- 官网与在线 Demo：<https://understand-anything.com/>
- Discord：<https://discord.gg/pydat66RY>
- License：MIT

> 本文档基于上游仓库快照（截至 2026-05），不保证与最新版本逐字对齐 —— 如需准确以源码为准。
