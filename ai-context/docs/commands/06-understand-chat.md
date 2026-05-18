# `/understand-chat` —— 自然语言问答

用自然语言询问关于代码库的问题，从图谱中精确检索相关节点 + 边作为上下文，再让 LLM 生成有据可依的答案。

---

## 元信息

| 项 | 值 |
|---|---|
| **命令注册** | `skills/understand-chat/SKILL.md`（54 行，**纯 LLM 流程**） |
| **必填参数** | `[query]`（自然语言问题） |
| **前置条件** | `.understand-anything/knowledge-graph.json` 必须存在 |
| **主产物** | stdout（带文件路径引用的回答） |

---

## 阶段总览

```
Phase 0  前置检查
Phase 1  Grep 项目元数据（最少上下文）
Phase 2  Grep 候选节点（name/summary/tags 三路搜索）
Phase 3  Grep 1-hop 边
Phase 4  Grep layer 归属
Phase 5  生成回答（引用具体节点）
```

---

## Phase 0 — 前置检查

读 `<PROJECT_ROOT>/.understand-anything/knowledge-graph.json`，不存在 → 提示用户先跑 `/understand` 并 STOP。

---

## Phase 1 — Grep 项目元数据

仅取 `project` 段（name / description / languages / frameworks）作为整体语境。

---

## Phase 2 — 三路搜索

提取 query 关键词后并行做：

```bash
# 路径 1: name 字段模糊
grep -i "\"name\":.*<keyword>" knowledge-graph.json

# 路径 2: summary 字段语义
grep -i "\"summary\":.*<keyword>" knowledge-graph.json

# 路径 3: tags 数组
grep -i "\"tags\":.*<keyword>" knowledge-graph.json
```

合并去重 → `candidateNodeIds[]`。

---

## Phase 3 — 1-hop 边

对每个 candidate ID，grep `source` / `target` 字段，收集**直接邻居**的节点 ID 与边类型。这构成「**查询子图**」。

---

## Phase 4 — Grep layer 归属

定位每个 candidate 所属 layer，告诉 LLM 「这些节点散落在哪几个架构层」。

---

## Phase 5 — 生成回答

LLM 在 prompt 中收到：

- 项目元数据
- 候选节点的 summary + tags + filePath + complexity
- 1-hop 邻居与边
- layer 上下文
- 原始 query

输出要求：

- **引用具体节点**（带 `node-id` 或文件路径）
- 解释相关 layer
- 不匹配时坦诚说「没找到，可能相关的术语是 …」

### 例

> **Q**: 这个项目的支付流程是怎么走的？

> **A**:
> 入口在 `endpoint:routes/payment.ts:POST-/pay`，主要 5 步：
> 1. `validatePayload` (function in `src/routes/payment.ts:15-32`) 校验请求
> 2. `reserveAmount` (function in `src/services/payment.ts:80-145`) 调用支付网关
> 3. `writeAuditLog` (function in `src/services/payment.ts:148-160`) 写审计
> 4. 失败时 `rollback` (function in `src/services/payment.ts:128-180`) 反向操作
> 5. 成功时 publishes 到 `topic:payment.completed`
>
> 涉及 2 个 layer：**API Layer**（路由层）→ **Payment Service Layer**（业务逻辑）。
>
> 复杂度热点：`reserveAmount` 标记为 complex，涉及外部 API 失败重试。

---

## 涉及的所有文件清单

```
读:
<PLUGIN_ROOT>/skills/understand-chat/SKILL.md            (流程剧本, 54 行)
<PROJECT_ROOT>/.understand-anything/knowledge-graph.json (必需)

写: 无
```

---

## 错误处理

| 失败点 | 行为 |
|---|---|
| 图谱不存在 | 提示先跑 `/understand` |
| 候选为空 | 坦诚回复并建议「可能相关的术语：…」 |
| 候选过多（>20） | LLM 自行裁剪，挑最相关的 5–10 个解释 |

---

## 一图速查

```
用户: /understand-chat 支付流程怎么走的？
         │
         ▼
┌─────────────────────────────────────────┐
│ skills/understand-chat/SKILL.md         │
└────────────┬────────────────────────────┘
             ▼
Phase 0 确认图谱
Phase 1 Grep project 元数据
Phase 2 三路搜索 (name/summary/tags)
        → candidateNodeIds
Phase 3 Grep 1-hop 边
        → 子图
Phase 4 Grep layer 归属
Phase 5 LLM 综合输出 (引用节点路径)
```

---

## 相关文档

- [`05-understand-explain.md`](./05-understand-explain.md) —— 单节点深度（vs 本命令的跨节点 Q&A）
- [`@e:/codingnet/cc-switch/external/Understand-Anything/ai-context/docs/08-applications.md`](../08-applications.md) —— 「自然问答」场景
