# `/understand-knowledge` —— Karpathy Wiki 知识图谱

把符合 [Karpathy LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) 三层模式的笔记仓库变成可探索的知识图谱：article / source / topic / entity / claim + wikilinks + 隐式关系 + Louvain 聚类。

> 与 `/understand` 区别：那个针对**代码库**，本命令针对**研究笔记 / 思维仓库 / 资料库**。最终产物同样是 `knowledge-graph.json`，但 `kind: "knowledge"`，dashboard 走 force-directed 布局而非 Dagre 分层。

---

## 元信息

| 项 | 值 |
|---|---|
| **命令注册** | `skills/understand-knowledge/SKILL.md`（约 5.6 KB） |
| **必填参数** | `[wiki-directory]`（默认 CWD） |
| **前置条件** | 目录里有 `index.md` + 多个 `.md` 含 wikilinks (`[[target]]`) |
| **主产物** | `<TARGET_DIR>/.understand-anything/knowledge-graph.json`（`kind: "knowledge"`） |
| **元数据** | `<TARGET_DIR>/.understand-anything/meta.json` |
| **自动后续** | 调用 `/understand-dashboard <TARGET_DIR>` |

---

## Karpathy Wiki 三层模式

```
<wiki-root>/
├── index.md              ← 目录 + 分类（# H1 = 主分类, ## H2 = 子分类）
├── log.md                ← 操作日志（可选）
├── CLAUDE.md / AGENTS.md ← schema 配置（可选）
├── raw/                  ← 原始资料（PDF、文章、数据；本命令不解析内容，只登记）
│   ├── attention-is-all-you-need.pdf
│   └── lecun-2018-talk.txt
└── *.md                  ← wiki 文章主体（含 wikilinks）
    ├── transformer-attention.md
    ├── decision-typescript-python.md
    └── ...
```

**检测信号**：
- 必须：`index.md` + 多个 `.md` 含 `[[target]]` 形式 wikilink
- 可选：`raw/` 目录、schema 文件、`log.md`

---

## 阶段总览

```
Phase 1  DETECT       parse-knowledge-base.py 扫文件 → scan-manifest.json
Phase 2  SCAN         (Phase 1 已完成扫描)
Phase 3  ANALYZE      article-analyzer 子 Agent ×3 并行 → analysis-batch-*.json
Phase 4  MERGE        merge-knowledge-graph.py → assembled-graph.json
Phase 5  SAVE         validate + 写 knowledge-graph.json + 清理
Phase 6  Dashboard    自动调 /understand-dashboard
```

---

## Phase 1 — DETECT

### 触发的代码

| 类型 | 路径 |
|---|---|
| 解析脚本 | `<PLUGIN_ROOT>/skills/understand-knowledge/parse-knowledge-base.py`（约 19 KB） |

### 运行

```bash
python3 <PLUGIN_ROOT>/skills/understand-knowledge/parse-knowledge-base.py <TARGET_DIR>
```

### 脚本动作

| 动作 | 说明 |
|---|---|
| Detect | 必须有 `index.md` + 至少 1 个含 wikilink 的 `.md`，否则 exit 1 |
| 解析 `index.md` | 按 # H1 / ## H2 抽取分类目录 → topic 节点 + categorized_under 边 |
| 扫每个 `.md`（除 `index.md` / `log.md`） | 提取 frontmatter / 标题层级 / wikilinks `[[target]]` |
| 扫 `raw/` 目录 | 每文件登记为 source 节点（仅 filename + size，**不解析内容**） |
| wikilink resolution | 解析 `[[target]]` → 匹配现有 article 的 stem；未匹配的标记 `unresolved` |
| 生成 article 节点 | 含 headings、frontmatter、content（前 N 字给 Phase 3） |
| 生成 source 节点 | 含 filename、size、fileType |
| 生成 topic 节点 | 来自 `index.md` 分类 |
| 生成 related 边 | 每个 wikilink → 一条 related 边（权重 0.7） |
| 生成 categorized_under 边 | article → topic（权重 1.0） |

### 输出

```
<TARGET_DIR>/.understand-anything/intermediate/scan-manifest.json
```

形如：

```jsonc
{
  "project": { "name": "...", "description": "..." },
  "nodes": [
    { "id": "article:transformer-attention",
      "type": "article",
      "name": "Transformer Attention",
      "filePath": "transformer-attention.md",
      "summary": "...",
      "knowledgeMeta": {
        "wikilinks": ["[[attention-is-all-you-need]]", "[[layer-norm]]"],
        "headings": ["# Overview", "## Multi-head attention"],
        "frontmatter": { "tags": ["dl"], "created": "2024-..." },
        "content": "<前 2000 字>"
      } },
    { "id": "source:attention-is-all-you-need.pdf",
      "type": "source", ... },
    { "id": "topic:deep-learning",
      "type": "topic", ... }
  ],
  "edges": [
    { "source": "article:transformer-attention",
      "target": "article:attention-is-all-you-need",
      "type": "related", "weight": 0.7 },
    { "source": "article:transformer-attention",
      "target": "topic:deep-learning",
      "type": "categorized_under", "weight": 1.0 }
  ],
  "statistics": {
    "articles": 42, "sources": 8, "topics": 7,
    "wikilinks": 156, "unresolved": 3
  }
}
```

### 主流程报告

```
Detected Karpathy wiki: 42 articles, 8 sources, 7 topics, 156 wikilinks (3 unresolved)
Categories: Deep Learning, Software Architecture, ...
```

---

## Phase 2 — SCAN

**已在 Phase 1 完成**（parse 脚本一次完成所有确定性扫描）。

---

## Phase 3 — ANALYZE（×3 并行）

### 触发的代码 / 提示文件

| 类型 | 路径 |
|---|---|
| Agent prompt | `<PLUGIN_ROOT>/agents/article-analyzer.md`（约 4 KB） |

### Batching

主 SKILL 读 scan-manifest.json 的 article 列表，按 **10–15 篇 / 批** 分组，**优先把同分类的合一批**（同分类文章更可能有隐式关联）。

### Agent 任务

只提取 **3 类「隐式知识」**（parse 脚本无法捕获的）：

| 类型 | 说明 | ID 格式 |
|---|---|---|
| **entity** | 文中提到但无独立 wiki 页的人 / 工具 / 论文 / 组织 | `entity:karpathy`, `entity:pytorch` |
| **claim** | 决策 / 论断 / 关键洞见（独立的 atomic assertion） | `claim:decision-typescript-python:ts-core-py-clones` |
| **implicit edge** | 文章间的非 wikilink 关联（4 种） | 见下表 |

### 隐式边的 4 种类型

| Edge type | 含义 | weight |
|---|---|---|
| `builds_on` | A 显式扩展/精炼/取代 B 的思想 | 0.8 |
| `contrasts_with` | A 与 B 是相对立场 | 0.6 |
| `applies` | A 在具体场景中应用 B 的概念 | 0.7 |
| `cites` | A 直接引用 B（包括外部资料 source） | 0.5 |

### Agent 严格规则

1. **不重复 wikilink 边** —— parse 脚本已为每个 `[[link]]` 建了 related 边
2. **保守** —— 仅有清晰文本证据时才建边
3. **去重 entity** —— 同人 / 工具在多篇出现，只建一次
4. **用现有 ID** —— 边指向 article 时用 parse 脚本生成的精确 ID
5. **规模** —— 10–15 篇一批，期望产 ~5–15 entity / ~5–10 claim / ~10–20 implicit edge

### 输出

每个 Agent 写入：

```
<TARGET_DIR>/.understand-anything/intermediate/analysis-batch-<N>.json
```

形如：

```jsonc
{
  "nodes": [
    { "id": "entity:karpathy", "type": "entity",
      "name": "Andrej Karpathy", "summary": "...", "tags": ["entity", "people"],
      "complexity": "simple" },
    { "id": "claim:decision-typescript-python:ts-core-py-clones",
      "type": "claim",
      "name": "TS core, Python clones",
      "summary": "TypeScript serves as canonical impl; Python copies for ecosystem reach.",
      "tags": ["claim", "architecture"],
      "complexity": "simple" }
  ],
  "edges": [
    { "source": "article:transformer-attention",
      "target": "article:rnn-limitations",
      "type": "contrasts_with", "weight": 0.6 },
    { "source": "article:karpathy-lecture-2024",
      "target": "entity:karpathy",
      "type": "cites", "weight": 0.5 }
  ]
}
```

### 容错

任何 batch 失败 → 记 warning **继续**。即便所有 Agent 都失败，parse 脚本的基础图仍可用。

---

## Phase 4 — MERGE

### 触发的代码

| 类型 | 路径 |
|---|---|
| 合并脚本 | `<PLUGIN_ROOT>/skills/understand-knowledge/merge-knowledge-graph.py`（约 17 KB） |

### 运行

```bash
python3 <PLUGIN_ROOT>/skills/understand-knowledge/merge-knowledge-graph.py <TARGET_DIR>
```

### 脚本动作

| 动作 | 说明 |
|---|---|
| 读 scan-manifest.json | 基础图 |
| 读 analysis-batch-*.json | 所有 batch 的隐式节点/边 |
| 实体去重 | 大小写不敏感的 name 匹配 |
| 节点/边类型归一化 | 通过别名表 |
| 构建 layers | 从 `index.md` 分类 → 每个 H1 一个 layer |
| 构建 tour | 按 `index.md` section 顺序 → 每个 section 一步 |
| 输出 | `<TARGET_DIR>/.understand-anything/intermediate/assembled-graph.json` |

### 主流程报告

```
Merge summary:
  + 7 layers built from index.md categories
  + 7 tour steps built from index.md section order
  + 12 entities, 18 claims added from LLM analysis
  + 47 implicit edges added (builds_on: 12, contrasts_with: 5, applies: 18, cites: 12)
  Total: 64 nodes, 217 edges
```

---

## Phase 5 — SAVE

### 行为

```
1. 读 intermediate/assembled-graph.json
2. 基本验证：
   - 每条 edge.source/target 都必须指向已存在节点
   - 每节点必须有: id, type, name, summary, tags, complexity
   - 删除 dangling edges
3. 写到 <TARGET_DIR>/.understand-anything/knowledge-graph.json
   (注意: 不是 "wiki-knowledge-graph.json", 故意复用主文件名,
    用 `kind: "knowledge"` 区分)
4. 写 <TARGET_DIR>/.understand-anything/meta.json
5. 清理 intermediate/
```

### meta.json

```jsonc
{
  "lastAnalyzedAt": "2026-05-18T...",
  "gitCommitHash": "<git rev-parse HEAD 或 空字符串>",
  "version": "1.0.0",
  "analyzedFiles": 42        // = wiki articles 数
}
```

### 主流程报告

```
Knowledge graph saved: 42 articles, 12 entities, 7 topics, 18 claims, 8 sources
217 edges (156 wikilink, 42 categorized, 19 implicit)
7 layers, 7 tour steps
```

---

## Phase 6 — Dashboard

自动调用：

```
/understand-dashboard <TARGET_DIR>
```

Dashboard 加载后检测 `kind === "knowledge"`，切换到 **`<KnowledgeGraphView>`**：

- 不用 Dagre 分层；改用 **force-directed**（D3-force / cola）
- 应用 **Louvain 社区检测** 自动着色（每个聚类一个颜色）
- 节点大小按 degree 缩放
- 支持按 entity / claim / topic 类型筛选

> 详细原理：[`@e:/codingnet/cc-switch/external/Understand-Anything/ai-context/docs/07-dashboard.md`](../07-dashboard.md) 的 KnowledgeGraphView 章节。

---

## 涉及的所有文件清单

### 上游脚本与配置

```
<PLUGIN_ROOT>/skills/understand-knowledge/SKILL.md                    (主流程剧本)
<PLUGIN_ROOT>/skills/understand-knowledge/parse-knowledge-base.py     (Phase 1, 18 KB)
<PLUGIN_ROOT>/skills/understand-knowledge/merge-knowledge-graph.py    (Phase 4, 17 KB)
<PLUGIN_ROOT>/agents/article-analyzer.md                              (Phase 3 Agent)
```

### 用户 wiki 数据

```
读:
<TARGET_DIR>/index.md                                  (分类目录, 必需)
<TARGET_DIR>/*.md                                       (wiki 文章, 必需)
<TARGET_DIR>/raw/*                                      (原始资料, 可选)
<TARGET_DIR>/CLAUDE.md, AGENTS.md, log.md              (元信息, 可选)

中间:
<TARGET_DIR>/.understand-anything/intermediate/scan-manifest.json
<TARGET_DIR>/.understand-anything/intermediate/analysis-batch-*.json
<TARGET_DIR>/.understand-anything/intermediate/assembled-graph.json

写 (最终):
<TARGET_DIR>/.understand-anything/knowledge-graph.json   (kind: "knowledge")
<TARGET_DIR>/.understand-anything/meta.json
```

---

## 错误处理

| 失败点 | 行为 |
|---|---|
| `parse-knowledge-base.py` 报「非 Karpathy 模式」 | 告知用户期望的目录结构 + STOP |
| 任一 article-analyzer batch 失败 | 记 warning，**继续**（基础图仍可用） |
| 验证步骤删除悬挂边 | 写 warning 到日志，仍保存 |
| `raw/` 内为二进制（PDF / docx） | 仅登记元信息（filename + size），**不**解析内容 |
| wikilink 未解析 | 标记 `unresolved`，前端用灰色显示 |

---

## 一图速查

```
用户运行 /understand-knowledge <wiki-dir>
         │
         ▼
┌─────────────────────────────────────────┐
│ Phase 1  DETECT                          │
│   parse-knowledge-base.py                │
│   → intermediate/scan-manifest.json      │
│   (articles/sources/topics 节点          │
│    + wikilink + categorized_under 边)   │
└────────────┬────────────────────────────┘
             ▼ (Phase 2 已在 Phase 1 完成)
┌─────────────────────────────────────────┐
│ Phase 3  ANALYZE (×3 并行)                │
│   agents/article-analyzer.md             │
│   提取 entity / claim / implicit 边      │
│   → intermediate/analysis-batch-*.json   │
└────────────┬────────────────────────────┘
             ▼
┌─────────────────────────────────────────┐
│ Phase 4  MERGE                            │
│   merge-knowledge-graph.py                │
│   - 实体去重                              │
│   - 从 index.md 建 layers + tour          │
│   → intermediate/assembled-graph.json    │
└────────────┬────────────────────────────┘
             ▼
┌─────────────────────────────────────────┐
│ Phase 5  SAVE                             │
│   验证 + 删悬挂边                         │
│   写: knowledge-graph.json (kind=         │
│        "knowledge")                       │
│   写: meta.json                           │
│   清理: intermediate/                     │
└────────────┬────────────────────────────┘
             ▼
┌─────────────────────────────────────────┐
│ Phase 6  /understand-dashboard            │
│   → KnowledgeGraphView                    │
│   (force-directed + Louvain 聚类)        │
└─────────────────────────────────────────┘
```

---

## 与 `/understand` 的对比

| 维度 | `/understand` | `/understand-knowledge` |
|---|---|---|
| 输入 | 代码仓库 | Karpathy wiki 仓库 |
| 节点类型 | file/function/class/module/concept/config/document/service/table/endpoint/pipeline/schema/resource | article/source/topic/entity/claim |
| 边类型 | imports/calls/contains/...（26 种） | related/categorized_under/builds_on/contrasts_with/applies/cites |
| 主要 parser | tree-sitter (10 语言) + 13 非代码 parser | Markdown + wikilinks |
| 关键 Agent | project-scanner, file-analyzer, architecture-analyzer, tour-builder, graph-reviewer | article-analyzer（仅 1 个） |
| layers | architecture-analyzer 推断 | 从 index.md 分类直接构造 |
| tour | tour-builder LLM 合成 | 从 index.md section 顺序构造 |
| dashboard 布局 | Dagre 分层 | Force-directed + Louvain |
| `kind` 字段 | `"codebase"` | `"knowledge"` |

---

## 相关文档

- [`02-understand-dashboard.md`](./02-understand-dashboard.md) —— dashboard 入口
- [`@e:/codingnet/cc-switch/external/Understand-Anything/ai-context/docs/04-knowledge-graph-schema.md`](../04-knowledge-graph-schema.md) —— Schema 对 article/source/topic/entity/claim 的支持
- [`@e:/codingnet/cc-switch/external/Understand-Anything/ai-context/docs/05-extraction-and-parsers.md`](../05-extraction-and-parsers.md) —— Markdown parser 与 wikilink 解析的实现
- [`@e:/codingnet/cc-switch/external/Understand-Anything/ai-context/docs/08-applications.md`](../08-applications.md) —— 「Karpathy Wiki 图谱」场景
- 原始 Karpathy 模式：[https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
