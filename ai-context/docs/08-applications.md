# 08 · 主要应用与落地场景

前面 7 章拆解了「Understand-Anything 怎么做的」，本章回答「**它能解决哪些真实问题**」。每个场景给出：触发命令 / 工作机制 / 适用边界 / 实际收益。

---

## 8.1 场景 1：新人入职引导（Onboarding）

### 8.1.1 痛点

新人加入团队，面对 20 万行陌生代码：
- README 写于一年前，已与代码不一致
- 想画一张架构图，但 5 个老员工说出 5 种版本
- 跟着 git blame 一行行读，1 周也读不完核心模块

### 8.1.2 解决方案

**前置一次（团队 lead 操作）**：

```bash
/understand --auto-update
git add .understand-anything/knowledge-graph.json
git commit -m "chore: add architecture knowledge graph"
```

**新人到岗（self-service）**：

```bash
git clone <repo>
cd <repo>
/understand-dashboard       # 直接打开浏览器看图
```

新人能立即看到：
- **Tour 指引** —— 5–15 步从 README 一路走到核心模块（`tour-builder` Agent 设计的故事线）
- **Layer 着色** —— API / Service / Data / UI 一目了然
- **持续问答** —— `/understand-chat 这个项目的认证流程是怎么走的？`

或者生成一份 onboarding 文档：

```bash
/understand-onboard > docs/ONBOARDING.md
```

`onboard-builder.ts` 直接把 graph 转换成结构化 Markdown：

```ts
// onboard-builder.ts:7-124
function buildOnboardingGuide(graph): string {
  // 1. Project Overview（项目元信息表格）
  // 2. Architecture（按 layer 列举关键节点）
  // 3. Key Concepts（type === "concept" 的节点）
  // 4. Getting Started（tour 转换成 5–15 步的「先看 X，再看 Y」）
  // 5. File Map（所有文件 + 用途 + 复杂度的表格）
  // 6. Complexity Hotspots（complexity === "complex" 的列表，提醒「这些值得多花时间」）
}
```

### 8.1.3 适用边界

| 场景 | 适用 |
|------|------|
| 项目 50–10000 文件 | ✅ |
| > 10000 文件 | ⚠ 建议拆子目录分别生成 |
| 多语言 monorepo | ✅（每种语言独立 extractor） |
| 闭源 / 私有仓库 | ✅（全本地，不上传） |
| 完全未注释的代码 | ⚠ summary 质量取决于代码命名是否规范 |
| 纯 framework 配置库（如 Webpack 配置仓库） | ⚠ 节点多但少结构关系，图谱意义有限 |

### 8.1.4 实际收益

- 新人 **第 1 天**就能在 dashboard 中看到全貌（取代 1 周的「跟着读」）
- Tour 把「先看哪个文件」这个隐性知识固化到团队产物中
- `--language zh` 让中文团队的 summary 更直观

---

## 8.2 场景 2：PR Review 影响分析（Diff Impact）

### 8.2.1 痛点

PR 涉及 20 个文件的修改，Reviewer 想知道：
- 这些修改连带影响了哪些下游模块？
- 跨了几个架构层？是否违反分层原则？
- 有没有改到「红色 complexity=complex」的节点？

肉眼很难评估，靠 Reviewer 的肌肉记忆容易漏。

### 8.2.2 解决方案

```bash
/understand-diff
```

`diff-analyzer.ts` 的核心逻辑：

```ts
// 1. git diff lastCommit..HEAD --name-only → changedFiles
// 2. 在图谱中找 filePath ∈ changedFiles 的节点 → changedNodes
// 3. 把 contains 的子节点也算进 changed（function/class）
// 4. 1-hop BFS：所有连接 changedNodeIds 的边的另一端 → affectedNodes
// 5. 找出 changedNodes ∪ affectedNodes 触及的 layers → affectedLayers
// 6. 输出结构化 markdown
```

输出 markdown 包含：

| 段落 | 内容 |
|------|------|
| **Changed Components** | 改动节点的 name / type / summary / 文件路径 / 复杂度 |
| **Affected Components** | 1-hop 下游节点（被影响的） |
| **Affected Layers** | 跨了几个架构层 |
| **Impacted Relationships** | 受影响的边列表（imports / calls / configures 等） |
| **Unmapped Files** | 改动文件中**不在图谱**里的（说明图谱过期或新增文件） |
| **Risk Assessment** | 自动生成的 4 项风险信号 |

### 8.2.3 风险评估算法

```ts
// diff-analyzer.ts:158-194
const complexChanges = changedNodes.filter(n => n.complexity === "complex");
const crossLayerCount = new Set(affectedLayers.map(l => l.id)).size;

if (complexChanges.length > 0)        → "High complexity"
if (crossLayerCount > 1)              → "Cross-layer impact"
if (affectedNodes.length > 5)         → "Wide blast radius"
if (unmappedFiles.length > 0)         → "New/unmapped files"
if (none of the above)                → "Low risk"
```

### 8.2.4 工作流嵌入

把 `/understand-diff` 输出贴到 PR description / GitHub Action comment / Slack：

```yaml
# .github/workflows/pr-impact.yml（假设伪代码）
- run: claude /understand-diff > /tmp/impact.md
- uses: marocchino/sticky-pull-request-comment@v2
  with:
    path: /tmp/impact.md
```

### 8.2.5 实际收益

- **可视化** —— Dashboard 同时打开 Diff Mode（按 `d` 键），changedNodes 红色高亮、affectedNodes 黄色，跨层一眼可见
- **Reviewer 减负** —— 不再需要肉眼追踪「改 A 影响 B」
- **风险量化** —— 给 PR 打上 Low/Medium/High 标签，决定是否需要更细致的回归测试

---

## 8.3 场景 3：架构治理（Layer Drift Detection）

### 8.3.1 痛点

理想架构是 `routes → services → models`，但代码里：
- 有人偷懒，让 `routes/foo.ts` 直接 `import db.ts`，绕过 service
- Code review 时这种违规不易发现
- 半年后跨层调用越来越多，难以重构

### 8.3.2 解决方案

Dashboard 的 **Layer Cluster 视图** + **Filter Panel**：

```
打开 dashboard
  ↓
detailLevel = "file"，看到 layer 分组的 imports 边走向
  ↓
开 FilterPanel → edgeCategories 只勾 "structural" (imports/exports/contains/inherits)
  ↓
观察是否有 API 层节点直接 → Data 层节点（跳过 Service 层）
```

更严格的检查方式：

```bash
# 用 jq 直接查图谱
jq '.edges[] | select(.type == "imports") | select(.source | startswith("file:src/routes/")) | select(.target | startswith("file:src/db/"))' \
  .understand-anything/knowledge-graph.json
```

或者写一个团队 lint：

```ts
// scripts/check-layers.ts
import graph from "./.understand-anything/knowledge-graph.json";
const apiLayer = graph.layers.find(l => l.name.includes("API"));
const dataLayer = graph.layers.find(l => l.name.includes("Data"));
const apiNodes = new Set(apiLayer.nodeIds);
const dataNodes = new Set(dataLayer.nodeIds);
const violations = graph.edges.filter(
  e => e.type === "imports" && apiNodes.has(e.source) && dataNodes.has(e.target)
);
if (violations.length > 0) { console.error("Layer violation:", violations); process.exit(1); }
```

### 8.3.3 实际收益

- 把分层规则**显式化**（写进图谱 + lint）
- 新人提交跨层 import 时，CI 立即拒绝
- 每月一次跑 `/understand --full --review` 重新审视层划分是否仍合理

---

## 8.4 场景 4：业务领域建模（DDD）

### 8.4.1 痛点

技术架构清楚（API/Service/Data），但**业务逻辑看不清**：
- 「下单」流程涉及哪些代码？
- 「支付失败」走哪条 catch 路径？
- 业务团队拿到代码图谱看不懂技术节点

### 8.4.2 解决方案

```bash
/understand-domain
```

`domain-analyzer` Agent 产出 `domain-graph.json`，三层结构：

```
domain:order-management              ← 业务域
├─ contains_flow → flow:create-order ← 业务流程
│   ├─ flow_step (0.2) → step:create-order:validate-input
│   ├─ flow_step (0.4) → step:create-order:check-inventory
│   ├─ flow_step (0.6) → step:create-order:reserve-stock
│   ├─ flow_step (0.8) → step:create-order:create-record
│   └─ flow_step (1.0) → step:create-order:emit-event
└─ contains_flow → flow:cancel-order
    └─ ...

domain:order-management
└─ cross_domain → domain:notification (description="emits OrderCreated event")
```

Dashboard 切到 Domain View（顶部 ViewMode 切换），看到水平流程图：

```
┌─────────────────┐  contains_flow  ┌──────────┐  flow_step  ┌──────────┐
│ Order Mgmt      │ ───────────────►│ Create   │ ───────────►│ Validate │
│ Domain          │                  │ Order    │             │ Input    │
└─────────────────┘                  └──────────┘             └──────────┘
       │
       │ cross_domain (emits OrderCreated)
       ▼
┌─────────────────┐
│ Notification    │
│ Domain          │
└─────────────────┘
```

### 8.4.3 两种生成路径

`/understand-domain` 自动选择：

| 前置条件 | 路径 | 说明 |
|--------|------|------|
| 已有 `knowledge-graph.json` | **Option B** | 从节点 summary、tags、edges 推断业务域，零额外扫描 |
| 无 knowledge-graph.json | **Option A** | 跑 `domain-context.json` 预处理（轻量 Python 扫描），再喂给 LLM |

### 8.4.4 实际收益

- **业务团队**：能直接看 Domain View，理解流程
- **架构师**：识别跨域依赖（cross_domain 边），评估解耦机会
- **新功能设计**：先看 domain graph 知道要在哪些 flow 里加 step
- **DDD 文档**：直接 export 成事件风暴图的输入

---

## 8.5 场景 5：单文件深度解释（/understand-explain）

### 8.5.1 痛点

PR 里某个文件有几百行，老员工写的，没注释。「这 600 行到底干了什么？」

### 8.5.2 解决方案

```bash
/understand-explain src/auth/middleware.ts
```

`explain-builder.ts` 从图谱中：
1. 找到该文件节点 + 所有 contains 子节点（function/class）
2. 找该文件的 imports / 被 imports
3. 找该文件的 layer / 在 tour 中的位置
4. 找跨此文件的所有边（calls、tested_by、configures 等）
5. 把这些信息组装成一份「上下文丰富」的 prompt 让 LLM 生成解释

输出比 `cat src/auth/middleware.ts | claude "解释一下"` 好得多 —— 因为附带了「这个文件在整个项目里扮演什么角色」的语义。

### 8.5.3 实际收益

- 不再有「孤立文件解释」（缺乏项目上下文）
- 解释自然引用相关文件（"这里调用的 `loadUser` 来自 `src/services/user.ts:loadUser`"）

---

## 8.6 场景 6：自然语言代码问答（/understand-chat）

### 8.6.1 痛点

「**这个项目的支付流程是怎么走的？**」
传统答法：grep "payment" → 看 30 个文件 → 拼凑

### 8.6.2 解决方案

```bash
/understand-chat 这个项目的支付流程是怎么走的？
```

工作机制（`context-builder.ts` + `understand-chat.ts`）：

```
1. 加载 knowledge-graph.json
2. 用 SearchEngine 做 fuzzy + semantic 搜索 → 找候选节点
3. 沿 calls / imports 边做 2-hop BFS → 收集相关上下文
4. 拼装成结构化 prompt：
   - 项目 overview
   - 候选节点的 summary + tags + filePath
   - 关键边
   - 用户问题
5. 调 LLM 生成自然语言回答（引用具体节点）
```

回答样例：

> 支付流程入口在 `endpoint:routes/payment.ts:POST-/pay`，主要 5 步：
> 1. `function:routes/payment.ts:validatePayload` 校验请求
> 2. `function:services/payment.ts:reserveAmount` 调用支付网关
> 3. `function:services/payment.ts:writeAuditLog` 写审计
> 4. 失败时进入 `function:services/payment.ts:rollback` (位于 `src/services/payment.ts:128`)
> 5. 成功时 publishes 到 `topic:payment.completed`
>
> 复杂度热点：`reserveAmount` 标记为 complex（涉及外部 API 失败重试）。

### 8.6.3 实际收益

- 替代 grep + 肉眼拼凑
- 答案带文件路径和行号，可直接跳转
- 适合非技术 PM 提问（结合 `--language zh` 中文回答）

---

## 8.7 场景 7：Karpathy 风格 LLM Wiki 知识图谱

### 8.7.1 痛点

把研究笔记 / 思考文档做成 [Karpathy 推的 LLM-friendly wiki 形式](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) 后：
- 几百篇 markdown，wikilinks 太多看不清结构
- 想找「这个观点在哪几篇被提及」要逐个搜
- 隐式联系（A 反驳了 B、C 是 D 的实例）没有显式表达

### 8.7.2 解决方案

```bash
/understand-knowledge ~/notes
```

工作流（`understand-knowledge/SKILL.md`）：

```
Phase 1: parse-wiki.py（确定性 Python 脚本）
  · 扫描 *.md 文件
  · 解析 [[wikilinks]]
  · 创建 article 节点 + related 边
  · 解析 index.md 的 categories → topic 节点
        ↓
Phase 2: article-analyzer Agent（10-15 篇/批次）
  · 抽取 entity（提及的人/工具/论文，但无独立 wiki 页）
  · 抽取 claim（论断 / 设计决策）
  · 抽取 5 种隐式边：
    - builds_on   (refines / elaborates)  weight 0.8
    - contradicts (conflicts with)        weight 0.9
    - exemplifies (instance of)           weight 0.7
    - authored_by (written by)            weight 0.6
    - cites       (references)            weight 0.7
        ↓
Phase 3: 合并 → kind="knowledge" graph
        ↓
Dashboard 用 KnowledgeGraphView.tsx 渲染：
  · d3-force 力导向
  · graphology Louvain 社区聚类
  · 同主题节点自动靠近 + 同色
```

### 8.7.3 实际收益

- Wiki 从「线性文件夹」变成「带语义关系的图谱」
- 一眼看到主题聚类（哪些文章在讨论同一类问题）
- 反向链接（backlinks）一目了然
- 可发现「我之前主张过 X，后来又写了反 X 的文章」（contradicts 边）

---

## 8.8 场景 8：架构演化跟踪（auto-update + git history）

### 8.8.1 痛点

想知道「过去 6 个月架构变了多少？哪些层增长最快？」

### 8.8.2 解决方案

```bash
/understand --auto-update          # 启用 hook
```

每次 commit 都触发 fingerprint check + 增量更新（详见 [`06-incremental-update.md`](./06-incremental-update.md)）。

把 `.understand-anything/knowledge-graph.json` commit 进仓库，于是 **每个 commit 对应一份图谱**，可以：

```bash
# 切到 6 个月前的 commit
git checkout HEAD~500
cat .understand-anything/knowledge-graph.json | jq '.layers[] | {name, count: (.nodeIds | length)}'

# 切回今天
git checkout main
cat .understand-anything/knowledge-graph.json | jq '.layers[] | {name, count: (.nodeIds | length)}'

# 对比两次输出 → 哪些 layer 暴涨/萎缩
```

或者写脚本扫整段 git log，画出「层节点数随时间」的演化图。

### 8.8.3 实际收益

- 架构演化可量化
- 复盘时容易看出「Q3 我们引入了 billing 模块，节点数 +50」
- 风险预警：某个 layer 爆增 3 倍 → 应该考虑拆分

---

## 8.9 场景 9：跨项目知识对比

### 8.9.1 痛点

公司内有 5 个微服务，想看：
- 它们的架构是否一致？
- 有没有一个服务的 layer 划分明显异常？
- 是否存在跨服务的命名冲突？

### 8.9.2 解决方案

```bash
for dir in service-a service-b service-c service-d service-e; do
  cd $dir
  /understand
  cd ..
done

# 然后用一个聚合脚本
node aggregate-graphs.mjs service-*/. understand-anything/knowledge-graph.json
```

每个项目的 `knowledge-graph.json` 是相同 Schema → 容易跨项目分析：

```ts
// 简化伪代码
const graphs = projects.map(p => loadGraph(p));
// 1. 各项目层数分布
graphs.forEach(g => console.log(g.project.name, g.layers.length));
// 2. 各项目复杂度分布
graphs.forEach(g => {
  const complex = g.nodes.filter(n => n.complexity === "complex").length;
  console.log(g.project.name, complex / g.nodes.length);
});
// 3. 共享框架检测
const allFrameworks = graphs.map(g => new Set(g.project.frameworks));
// 找共同 framework / 独有 framework
```

### 8.9.3 实际收益

- 跨服务架构标准化检查
- 识别哪个服务是「另类」需要重点 review
- 服务边界讨论可以用图谱说话，不再靠拍脑袋

---

## 8.10 场景 10：Plugin 作者借鉴

### 8.10.1 借鉴点

如果你正在做类似的 Claude Code / Cursor 插件，这套架构有几个**通用模式**值得借鉴：

| 模式 | 文件位置 | 借鉴点 |
|------|--------|------|
| **多 Agent 编排** | `skills/understand/SKILL.md` (779 行) | 7 阶段流水线 + 每阶段调度子 Agent |
| **Agent 写文件不返回数据** | 所有 `agents/*.md` | 中间产物落盘到 `intermediate/`，Agent 只回简短摘要 |
| **「写脚本 → 跑脚本 → 读结果」三段论** | 所有 `agents/*.md` Phase 1 | 把确定性操作封装成脚本，让 LLM 只做语义判断 |
| **Schema 驱动的归一化** | `core/src/analyzer/normalize-graph.ts` | 节点 ID / 类型 / 复杂度别名表 + 主流程归一化 |
| **指纹增量更新** | `core/src/fingerprint.ts` + `change-classifier.ts` | SHA-256 + 结构指纹 → 三档变更分级 → 4 档动作 |
| **Hook 自动注入** | `hooks/hooks.json` + `hooks/auto-update-prompt.md` | PostToolUse + SessionStart 双重触发，无需用户主动调用 |
| **Browser-safe subpath exports** | `core/package.json` exports | core 同时给 CLI 和 Dashboard 用，subpath 隔离 Node-only API |
| **跨平台 symlink 安装** | `install.sh` / `install.ps1` | 一份代码安装到 Codex / OpenCode / Cursor 等 13+ 平台 |
| **多 Agent 跨 batch 协调** | `merge-batch-graphs.py` + `assemble-reviewer.md` | 跨 batch 边漏检 / `tested_by` 边翻转修复 |
| **Persona 自适应 UI** | `dashboard/src/components/PersonaSelector.tsx` | 把「显示什么」抽象为用户角色 |

### 8.10.2 不建议借鉴的点

| 反模式 | 原因 |
|------|------|
| 把 779 行 SKILL 编排塞进单个 markdown 文件 | 维护性差，建议拆分为多个 phase 文件 |
| Agent 模型固定 `inherit` | 跨平台兼容好，但失去为不同 Agent 选不同模型的优化空间 |
| 生成图谱 commit 进仓库 | git diff 噪音大，需要 git-lfs；可考虑改为发布到独立服务 |

---

## 8.11 场景对比矩阵

| 场景 | 命令 | 涉及模块 | 关键产物 |
|------|------|--------|--------|
| Onboarding | `/understand` + `/understand-onboard` | 7 阶段流水线 + onboard-builder | Dashboard + ONBOARDING.md |
| PR Diff | `/understand-diff` | diff-analyzer + Dashboard Diff Mode | Markdown + 红黄高亮 |
| 架构治理 | `jq` + Dashboard | layers + edges 查询 | 违规列表 |
| 业务建模 | `/understand-domain` | domain-analyzer Agent | domain-graph.json |
| 文件解释 | `/understand-explain <file>` | explain-builder + 图谱上下文 | 富上下文解释 |
| 自然问答 | `/understand-chat <q>` | context-builder + SearchEngine | 引用具体节点的回答 |
| Wiki 图谱 | `/understand-knowledge <dir>` | parse-wiki.py + article-analyzer | kind="knowledge" 图谱 |
| 架构演化 | `--auto-update` + git log | fingerprint + 历史图谱 | 时序对比脚本 |
| 跨项目对比 | 多次 `/understand` + 自定义脚本 | 共享 Schema | 跨项目聚合分析 |
| 插件借鉴 | 阅读源码 | 全栈 | 自己的插件 |

---

## 8.12 总结

Understand-Anything 的真正价值不在「单次跑一下看图」，而在把它**纳入团队工作流**：

1. **入职第一天**：clone + `/understand-dashboard`
2. **每次 commit**：自动增量更新（hook 触发，0 token）
3. **每个 PR**：`/understand-diff` 自动生成影响报告
4. **每月架构 review**：跨项目对比 + 历史演化分析
5. **不定期**：`/understand-domain` 抽业务、`/understand-knowledge` 整理 wiki

这套工作流的本质是把**「项目级别理解」从口口相传变成可查询、可对比、可演化的产物**。

---

## 文档系列结束

至此完成 8 篇专题文档。回到 [`README.md`](./README.md) 选择阅读路径，或直接访问上游仓库：

- 主仓库：<https://github.com/Lum1104/Understand-Anything>
- 在线 Demo：<https://understand-anything.com/demo/>
- Discord：<https://discord.gg/pydat66RY>

如发现本系列与上游最新代码不一致，**以源码为准**。
