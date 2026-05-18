# 10 · LLM 模型选择与成本权衡

> 「Opus 全跑」「OpenAI 直接接」「Sonnet 够不够」——把这三个问题一次说清。

---

## 0. 一句话先放在最前

Understand-Anything 是 **Claude Code 插件**，整套 agent 调度依赖 Anthropic 独家的 `Task` 工具 + `Skill / Subagent` 协议。

- ✅ **官方支持**：Anthropic Claude 系列（Sonnet / Opus / Haiku）
- ⚠️ **可绕路支持**：通过 `Claude Code Router` / `LiteLLM` 反代到 GPT-5 / DeepSeek / GLM / Kimi 等，但有 5–15% 失败率
- ❌ **不能直接用**：OpenAI Responses API、Gemini API 等无法直接驱动 SKILL.md 流水线

---

## 1. 为什么不能直接换成 OpenAI

整套流水线的「调度器」是 Claude Code CLI 本身。所有 agent 文件都长这样：

```yaml
---
name: file-analyzer
description: |
  Analyzes batches of source files to produce knowledge graph nodes and edges.
model: inherit
---
```

`model: inherit` 是 **Claude Code 的 frontmatter 语法**，含义：「继承主会话当前模型」。这不是 MCP，不是 OpenAI Assistants API，也不是 LangGraph——是 Anthropic 的私有约定。

SKILL.md 里大量出现的 dispatch 语句：

> Run up to **5 subagents concurrently** using parallel dispatch.

也是直接对应 Claude Code 的 `Task` 工具并发能力。OpenAI / Gemini / 国内大模型的官方 API 都没有等价机制。

| 想用 | 能否直接驱动 SKILL.md | 备注 |
|---|---|---|
| Claude Sonnet / Opus / Haiku（Anthropic API） | ✅ | 原生支持 |
| Claude Code 自带订阅 | ✅ | 同上 |
| OpenAI GPT-5 / GPT-4.1 / o3 | ⚠️ | 需 LiteLLM 反代成 Anthropic 协议 |
| DeepSeek V3.2 / Kimi K2 / GLM-4.6 | ⚠️ | 同上，且 JSON 严格度参差 |
| Gemini 2.5 Pro | ⚠️ | 同上 |
| 自建 vLLM / Ollama | ⚠️ | 需要会写代理 |

---

## 2. 「Opus 4.5 / 4.6 当主力」够不够

**够用，但浪费钱**。

作者**只在一处明确要求 Opus**：

```text
docs/superpowers/specs/2026-04-01-business-domain-knowledge-design.md
> One new agent: domain-analyzer (opus model). Handles both paths.
```

其余 agent 全部 `model: inherit`——意思是「跟随主会话即可，不强求 Opus」。

### Phase / Agent 与模型档位的对应

| Phase | Agent | 关键能力需求 | 推荐档位 | Opus 必要性 |
|---|---|---|---|---|
| 0 | (主会话) | git diff / 路径判断 | 主会话模型 | — |
| 1 | `project-scanner` | 文件枚举 + 规则分类（机械任务） | Sonnet / Haiku | 否 |
| 2 | `file-analyzer` × N batch | **占 80%+ token 消耗**；产 JSON + 推断 calls/inherits | **Sonnet** | **否（全 Opus 会爆钱）** |
| 3 | `assemble-reviewer` | 跨 batch 一致性校验 | Sonnet | 否 |
| 4 | `architecture-analyzer` | 高层抽象 + 依赖图聚类 | **Opus** | 是 |
| 5 | `tour-builder` | 教学叙事 + 节点序列化 | **Opus** | 是 |
| 6 | `graph-reviewer` | schema 校验 | Sonnet | 否 |
| `domain` | `domain-analyzer` | 业务抽象 | **Opus** | **是（spec 强制）** |
| `knowledge` | `article-analyzer` | 实体抽取 | Sonnet | 否 |

> **核心规律**：**量大的任务用 Sonnet，需要"抽象 / 叙事 / 业务建模"的位置用 Opus**。

---

## 3. 成本对比：100 万行 C# 项目实测估算

假设：5000 个 `.cs` 文件 → ~200 个 Phase 2 batch。

### Phase 2（量最大的环节）

| 配置 | 输入价 | 输出价 | 总成本 |
|---|---|---|---|
| Opus 4.5 全跑 | $15/M × 6M | $75/M × 3M | **~$315** |
| Sonnet 4.5 全跑 | $3/M × 6M | $15/M × 3M | **~$63** |
| **比值** | | | **5× 价差** |

### 整套流水线总成本（首次冷跑）

| 模型策略 | Phase 2 | Phase 4/5/6 + domain + 杂项 | 合计 |
|---|---|---|---|
| 全 Opus 4.5 | $315 | $80–150 | **$400–600** |
| 全 Sonnet 4.5 | $63 | $20–40 | **$80–150** |
| **混合（推荐）** | $63（Sonnet） | $40–80（关键位置 Opus） | **$100–170** |

**5 倍成本差，质量提升约 10%**——经济学上不划算。

---

## 4. 推荐配置

直接覆盖 agent frontmatter（或写到 `agent.local.md` overlay 里）：

```yaml
# agents/file-analyzer.md
model: claude-sonnet-4-5      # ★ 量大，sonnet 性价比拉满

# agents/project-scanner.md
model: claude-sonnet-4-5      # 机械任务

# agents/architecture-analyzer.md
model: claude-opus-4-5        # ★ 抽象能力需求高

# agents/tour-builder.md
model: claude-opus-4-5        # ★ 教学叙事

# agents/domain-analyzer.md
model: claude-opus-4-5        # ★ spec 强制

# agents/assemble-reviewer.md
model: claude-sonnet-4-5

# agents/graph-reviewer.md
model: claude-sonnet-4-5

# agents/article-analyzer.md
model: claude-sonnet-4-5
```

主会话本身使用 Sonnet 4.5 即可（成本/质量平衡）。

### 三种典型场景的预设

| 场景 | file-analyzer | architecture / tour / domain | 备注 |
|---|---|---|---|
| **省钱探索** | Sonnet | Sonnet | 全 Sonnet，节点对了就行 |
| **生产推荐** | Sonnet | **Opus** | 默认 sweet spot |
| **极致质量** | Opus | Opus | 旗舰演示 / 内部架构治理 |
| **超大项目** | Sonnet | Opus | 100k+ 文件唯一可行选择 |

---

## 5. 各模型在本流水线的适配度

### Claude 系列（原生支持）

| 模型 | 角色 | 强项 | 短板 |
|---|---|---|---|
| Claude Opus 4.5 | 高层 agent | 抽象 / 长程推理 / 教学叙事 | 贵 5× |
| **Claude Sonnet 4.5** | **file-analyzer 主力** | **工具使用 / JSON 输出极稳 / 200K context** | 抽象推理略弱 |
| Claude Haiku 4.5 | project-scanner | 极快 + 便宜 | 复杂推理不行 |

### 通过反代可用的非 Claude 模型

| 模型 | 推荐岗位 | 注意事项 |
|---|---|---|
| **OpenAI GPT-5 / o3** | architecture-analyzer / domain-analyzer | 长程推理强，但 tool-call 协议需翻译 |
| **OpenAI GPT-4.1** | file-analyzer | JSON 输出严格度不如 Sonnet，需要重试机制 |
| **DeepSeek V3.2** | file-analyzer（极致省钱） | 中文场景好，英文 prompt 推理质量略降 |
| **GLM-4.6 / Kimi K2** | 国内代理首选 | 网络/路由稳定性影响大 |
| **Gemini 2.5 Pro** | architecture / tour | 长 context 强（2M），但调度协议距离 Claude 最远 |

### 反代方案选择

- **官方推荐**：直接 Anthropic API，最稳
- **国内/合规**：[Claude Code Router](https://github.com/musistudio/claude-code-router) → DeepSeek / GLM / Kimi
- **跨厂商混搭**：[LiteLLM](https://github.com/BerriAI/litellm) → 任意 OpenAI 兼容 endpoint
- **本仓库 cc-switch / cc-conduit** 也是此类代理工具

---

## 6. 选错模型的失败模式

不同模型出问题时表现**完全不一样**，定位时按此表对号入座：

| 现象 | 大概率原因 | 修复 |
|---|---|---|
| Phase 2 batch JSON 解析失败率高 | 模型不严格遵守 JSON schema（常见于 GPT-4.1 / 小模型） | 升级到 Sonnet 4.5；或在 prompt 里加 `Respond with ONLY valid JSON` 并启用 JSON mode |
| `calls` 边大量缺失 | 模型上下文窗口被填满（非 Sonnet 类） | 把 batch size 从 25 降到 15 |
| 层划分支离破碎（Phase 4） | 用了 Sonnet/Haiku 做 architecture-analyzer | 升级到 Opus |
| Tour 步骤生硬、跳跃 | 同上（教学叙事是 Opus 的强项） | tour-builder 切 Opus |
| Domain graph 节点错位 | 没遵守 spec 用 Opus | domain-analyzer 切 Opus |
| 整体跑不动 / subagent 启动失败 | 用了 OpenAI 直连（没经反代） | 改用 Anthropic API 或挂代理 |
| token 账单爆掉 | 全 Opus + 大项目 | 改混合配置（见第 4 节） |

---

## 7. FAQ

### Q1：Opus 4.6 存在吗？

截至本文撰写时（2026-05），Anthropic 官方 Opus 系列最新版本是 **Opus 4.5**。如果你看到 "4.6" 标签，多半是第三方路由把别的模型映射成 Opus 名称——查清楚再用。

### Q2：能不能跑本地模型？

可以，但**强烈不建议**。本地模型（Llama 3 70B / Qwen 2.5 72B / DeepSeek V3）需要：

- 工具调用能力 ≥ Sonnet 3.7 水准（多数本地模型达不到）
- 严格 JSON 输出能力（同上）
- 长 context（≥128K，本地推理速度堪忧）
- 反代协议翻译（vLLM + LiteLLM）

对一次性产图任务，云端 API 成本（$100/次）远低于自建推理基础设施。**除非合规要求**否则不要走这条路。

### Q3：能不能给不同 agent 配不同 API key？

可以，需要在 LiteLLM 这类反代层做路由。`agents/*.md` 里的 `model:` 字段经过反代后映射到不同后端。**生产环境不推荐**——会让 debug 变成噩梦。

### Q4：增量更新需要重新跑全套吗？

不需要。`--incremental` 路径只重跑 Phase 2 的**变更文件**那部分 batch。`merge-batch-graphs.py` 会把新结果与现有 `knowledge-graph.json` 合并。**增量成本通常只有首次的 5–10%**（$5–15/次）。所以即便首次用了 Opus 全跑，后续维护成本也可控。

### Q5：模型选择影响 Dashboard 吗？

不影响。Dashboard 是纯前端，读 `knowledge-graph.json` 渲染。模型只影响图的**生成质量**，不影响呈现。

---

## 8. 决策树

```
                  ┌────────────────────────────────┐
                  │  我要跑 /understand 命令         │
                  └─────────────┬──────────────────┘
                                │
                ┌───────────────┴────────────────┐
                │ 项目规模？                       │
                └───────────────┬────────────────┘
                                │
              ┌─────────────────┼─────────────────┐
            <500 文件          500-5000          >5000
              │                 │                  │
        全 Sonnet         混合（推荐）      混合 + 分子目录跑
        $5-15           $100-170           $50/次 × N
              │                 │                  │
              └─────────────────┴─────────────────┘
                                │
                ┌───────────────┴────────────────┐
                │ 必须用非 Claude 模型？          │
                └───────────────┬────────────────┘
                                │
                       ┌────────┴────────┐
                       是                 否
                       │                  │
                ┌──────┴──────┐    直接走 Anthropic
                │ LiteLLM 反代 │
                │ + 接受 5-15% │
                │   失败率重试 │
                └─────────────┘
```

---

## 9. 行动清单（Quick Action）

如果你只想抄作业、不想读完上面 9 节，按下面执行：

1. **首次跑、500-5000 文件**：
   - 主会话：Sonnet 4.5
   - `architecture-analyzer.md` + `tour-builder.md` + `domain-analyzer.md` 改 `model: claude-opus-4-5`
   - 其余保持 `model: inherit`
   - 预算 $100-170，时间 1-2h

2. **5000+ 文件**：
   - 不要整库跑，按子目录 / .asmdef 分批
   - 模型同上
   - 预算 $50/批 × N

3. **必须用 OpenAI / 国内模型**：
   - 装 [Claude Code Router](https://github.com/musistudio/claude-code-router)
   - 把 Anthropic endpoint 改成你的反代地址
   - 准备好接受 5-15% 失败率 + 手动重试 1-2 个 batch

4. **预算紧张、能接受平庸叙事**：
   - 全 Sonnet 4.5
   - 预算 $80-150

5. **追求极致质量、内部架构治理**：
   - 全 Opus 4.5
   - 预算 $400-600
   - 备注：投入产出比一般

---

## 相关文档

- [`README.md`](./README.md) — 文档索引
- [`03-pipeline-and-agents.md`](./03-pipeline-and-agents.md) — 各 agent 的具体职责
- [`commands/01-understand.md`](./commands/01-understand.md) — `/understand` 9 阶段完整流程
- [`commands/07-understand-domain.md`](./commands/07-understand-domain.md) — domain-analyzer 为何强制 Opus
