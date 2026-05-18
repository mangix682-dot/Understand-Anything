# Slash Commands 详解

本子目录把 Understand-Anything 提供的 8 个 slash command **一命令一文件**展开，每篇都包含：

- 上游 SKILL 文件路径（命令本体）
- 阶段切分（每阶段输入 / 输出 / 调用的代码与 prompt 文件）
- 涉及的所有 Agent prompt（`.md`）路径
- 涉及的所有脚本（`.py` / `.mjs` / `.js`）路径
- 失败回退与边界情况
- ASCII 速查图

> 与上层 `@e:/codingnet/cc-switch/external/Understand-Anything/ai-context/docs/03-pipeline-and-agents.md` 和 `@e:/codingnet/cc-switch/external/Understand-Anything/ai-context/docs/09-phase-io-files.md` 互补：那边按「概念 / 文件 I/O」横切，这里按「**命令**」纵切，每个命令读完就能独立复现。

---

## 命令矩阵

| 文档 | 命令 | 主要作用 | 上游 SKILL 路径 | 是否需要图谱 |
|---|---|---|---|---|
| `01-understand.md` | `/understand` | 全量 / 增量分析项目，生成主图谱 | `skills/understand/SKILL.md` | 否（产生图谱） |
| `02-understand-dashboard.md` | `/understand-dashboard` | 启动 Vite 本地服务可视化图谱 | `skills/understand-dashboard/SKILL.md` | **是** |
| `03-understand-diff.md` | `/understand-diff` | 分析 git diff / PR 的影响范围 | `skills/understand-diff/SKILL.md` | **是** |
| `04-understand-onboard.md` | `/understand-onboard` | 从图谱合成入职 README | `skills/understand-onboard/SKILL.md` | **是** |
| `05-understand-explain.md` | `/understand-explain` | 单文件 / 函数的深度解释 | `skills/understand-explain/SKILL.md` | **是** |
| `06-understand-chat.md` | `/understand-chat` | 自然语言问答 | `skills/understand-chat/SKILL.md` | **是** |
| `07-understand-domain.md` | `/understand-domain` | 抽取业务领域图谱（domain/flow/step） | `skills/understand-domain/SKILL.md` | 否（双路径） |
| `08-understand-knowledge.md` | `/understand-knowledge` | 生成 Karpathy 风格 Wiki 知识图谱 | `skills/understand-knowledge/SKILL.md` | 否 |

**所有路径以 [`@e:/codingnet/cc-switch/external/Understand-Anything/`](../../../) 为根**。安装后通常通过 `~/.agents/skills/<name>` 等 symlink 暴露。

---

## 命令分类

### 生成类（写入图谱 / 衍生产物）

```
/understand            → .understand-anything/knowledge-graph.json
                       → .understand-anything/meta.json
                       → .understand-anything/fingerprints.json

/understand-domain     → .understand-anything/domain-graph.json

/understand-knowledge  → .understand-anything/knowledge-graph.json (kind="knowledge")

/understand-diff       → .understand-anything/diff-overlay.json
```

### 消费类（读图谱产出报告 / 视图）

```
/understand-dashboard  → 启动 Vite (port 5173) + 浏览器
/understand-onboard    → stdout（用户重定向到 docs/ONBOARDING.md）
/understand-explain    → stdout（自然语言深度解释）
/understand-chat       → stdout（Q&A 回答）
```

---

## 共享基础设施

所有命令在执行前都会做以下查找：

1. **PROJECT_ROOT 解析**：默认 CWD，`/understand` 与 `/understand-domain` 还会做 git worktree 重定向（避免 worktree 临时清理时把 `.understand-anything/` 一起销毁）。
2. **PLUGIN_ROOT 查找**（按优先级）：
   - `${CLAUDE_PLUGIN_ROOT}` （Claude Code 注入）
   - `~/.understand-anything-plugin` （universal symlink）
   - 由 `~/.agents/skills/<name>` 真实路径反推（`realpath` + `cd ../..`）
   - `~/.copilot/skills/<name>` 反推（Copilot 私有 skill）
   - `~/.codex/understand-anything/understand-anything-plugin`
   - `~/.opencode/understand-anything/understand-anything-plugin`
   - `~/.pi/understand-anything/understand-anything-plugin`
   - `~/understand-anything/understand-anything-plugin`
3. **找不到时退出码 1，列出所有尝试过的路径**。

> 在所有命令文件中，提及 `<PLUGIN_ROOT>` 的地方都默认指向上述第一个匹配的目录。

---

## 进入

按顺序阅读：[`01-understand.md`](./01-understand.md) → [`02-understand-dashboard.md`](./02-understand-dashboard.md) → 其他命令。
