# `/understand-explain` —— 单组件深度解释

针对一个具体的文件 / 函数 / 类，结合知识图谱的**邻居关系**和**实际源码**，生成「上下文丰富」的深度解释。

---

## 元信息

| 项 | 值 |
|---|---|
| **命令注册** | `skills/understand-explain/SKILL.md`（57 行，**纯 LLM 流程**） |
| **必填参数** | `[file-path]` 或 `[file-path]:[name]`（如 `src/auth/login.ts:verifyToken`） |
| **前置条件** | `.understand-anything/knowledge-graph.json` 必须存在 |
| **主产物** | stdout（自然语言深度解释） |
| **特性** | 同时利用「图谱邻居」和「源码细节」 → 比 `cat <file> \| claude "explain"` 信息量高得多 |

---

## 阶段总览

```
Phase 0  前置检查
Phase 1  Grep 目标节点
Phase 2  Grep 出/入边（neighborhood）
Phase 3  Grep 邻居节点（取 name/summary/type）
Phase 4  Grep layer 归属
Phase 5  Read 源码文件
Phase 6  生成多视角解释
```

---

## Phase 0 — 前置检查

### 读

```
<PROJECT_ROOT>/.understand-anything/knowledge-graph.json
```

不存在 → 提示用户先跑 `/understand` 并 STOP。

---

## Phase 1 — Grep 目标节点

### 输入解析

`$ARGUMENTS` 有两种格式：

| 格式 | 例 | 解析 |
|---|---|---|
| 纯文件路径 | `src/auth/login.ts` | grep `"filePath": "src/auth/login.ts"` 找 file 节点 |
| 文件 + 名 | `src/auth/login.ts:verifyToken` | grep `"name": "verifyToken"` 后过滤 filePath |
| 节点 ID | `function:src/auth/login.ts:verifyToken` | 直接 grep 该 ID |

### 收集

目标节点的：

```
id, type, name, filePath, summary, tags, complexity, languageNotes
```

存为 `targetNode`。

---

## Phase 2 — Grep 邻居边

### 行为

```bash
# 出边: 这个节点依赖谁
grep "\"source\".*\"<targetId>\"" knowledge-graph.json

# 入边: 谁依赖这个节点
grep "\"target\".*\"<targetId>\"" knowledge-graph.json
```

### 收集

每条边的 `{ source, target, type, weight }`。提取**对端节点 ID 列表**：

```
outgoing: [t for {source: targetId, target: t, ...}]
incoming: [s for {source: s, target: targetId, ...}]
```

---

## Phase 3 — Grep 邻居节点

对 `outgoing ∪ incoming` 中的每个 ID：

```bash
grep "\"id\": \"<neighborId>\"" knowledge-graph.json --after 5
```

提取邻居节点的 `name / summary / type / filePath`。

构建上下文：

```
"verifyToken 依赖于:
  - jwt.decode (function in src/utils/jwt.ts) - Decode JWT signature
  - tokenCache.get (function in src/cache/token.ts) - Cache layer for tokens
verifyToken 被以下使用:
  - AuthMiddleware (class in src/auth/middleware.ts) - Express middleware
  - WebSocket.authenticate (method in src/ws/auth.ts) - WS auth handshake"
```

---

## Phase 4 — Grep layer 归属

```bash
grep -B 2 "\"<targetId>\"" knowledge-graph.json | grep -B 1 "layer"
```

或更稳妥地：在 `layers[]` 数组里查哪些 layer 的 `nodeIds` 包含 targetId。

收集：

```
"verifyToken 属于 'Auth Layer' 层:
  '负责所有身份验证、令牌签发与会话管理'"
```

---

## Phase 5 — Read 源码

```bash
read <PROJECT_ROOT>/<filePath>
```

如果 `targetNode.type` 是 `function` 或 `class`，**只读 lineRange 范围**（如果图谱里有，节省 token）；否则读全文。

---

## Phase 6 — 多视角解释

LLM 在 prompt 中收到所有上面的信息，生成包含以下 5 个视角的解释：

| 视角 | 内容 |
|---|---|
| **架构定位** | 该组件属于哪个 layer，为什么存在 |
| **内部结构** | function/class 内部由 `contains` 边导出的子结构 |
| **外部连接** | 依赖谁、被谁依赖（来自 Phase 2 边） |
| **数据流** | 从源码读出的 input → processing → output |
| **关键模式** | 设计模式、idioms、复杂度告警 |

### 输出风格

- 假设读者**可能不熟悉这门编程语言**（Phase 0 时可借助 outputLanguage）
- 引用具体文件路径与行号
- 高亮 patterns / idioms / 复杂度

### 例（精简版）

```markdown
# `verifyToken` (function in src/auth/login.ts)

## 架构定位
位于 **Auth Layer**，承担「JWT 验证」职责。Auth Layer 的中文描述是
「负责所有身份验证、令牌签发与会话管理」。

## 内部结构
本函数是简单 leaf —— 不 `contains` 任何子节点。32 行代码，complexity 为
moderate（图谱评估）。

## 外部连接
- **依赖**:
  - `jwt.decode` (src/utils/jwt.ts:15-30) —— 解码 JWT 签名
  - `tokenCache.get` (src/cache/token.ts:42-58) —— 缓存层避免重复解码
- **使用方**:
  - `AuthMiddleware` (src/auth/middleware.ts) —— Express 中间件，每个请求都调
  - `WebSocket.authenticate` (src/ws/auth.ts) —— WS 握手时调

## 数据流
输入: token 字符串 (JWT 三段)
  ↓ tokenCache.get(hash)              ← 优先查缓存
  ↓ jwt.decode(token, secretKey)      ← 缓存未命中时解码
  ↓ 验证 exp / iat / iss
  ↓ 写入缓存
输出: { userId, claims } 或 throw TokenError

## 关键模式
1. **缓存层**: 用 SHA-256 hash 作为缓存键，避免每次都做昂贵的 RSA 验证
2. **早期返回**: token 格式错误时 throw 明确异常，不让上层吃 null
3. **复杂度告警**: 图谱标 moderate 因为有 5 个分支条件和外部依赖，建议保持
   小巧；当前已接近重构边界，新增逻辑时考虑拆分
```

---

## 涉及的所有文件清单

### 上游脚本与配置

```
<PLUGIN_ROOT>/skills/understand-explain/SKILL.md       (主流程剧本, 57 行)
```

### 项目数据文件

```
读:
<PROJECT_ROOT>/.understand-anything/knowledge-graph.json   (必需)
<PROJECT_ROOT>/<filePath>                                   (源码)

写: 无
```

---

## 错误处理

| 失败点 | 行为 |
|---|---|
| 图谱不存在 | 提示先跑 `/understand` |
| 目标节点找不到 | 列出可能的近似匹配（按 name 模糊） |
| 源文件不存在 | 仅基于图谱邻居解释，注明源文件已删 |
| 节点 type 是 module/concept（无 filePath） | 跳过 Phase 5（无源码可读），仅基于图谱解释 |

---

## 一图速查

```
用户运行 /understand-explain src/auth/login.ts:verifyToken
         │
         ▼
┌─────────────────────────────────────────┐
│ skills/understand-explain/SKILL.md      │
│   Phase 0  确认图谱                      │
└────────────┬────────────────────────────┘
             ▼
┌─────────────────────────────────────────┐
│ Phase 1  Grep "name"+"filePath"          │
│   → targetNode                           │
└────────────┬────────────────────────────┘
             ▼
┌─────────────────────────────────────────┐
│ Phase 2  Grep "source"/"target"          │
│   → outgoing/incoming edges              │
└────────────┬────────────────────────────┘
             ▼
┌─────────────────────────────────────────┐
│ Phase 3  Grep 邻居节点 ID                │
│   → 邻居 summary/type/filePath           │
└────────────┬────────────────────────────┘
             ▼
┌─────────────────────────────────────────┐
│ Phase 4  Grep layer 归属                 │
│   → 该节点所在 layer 信息                │
└────────────┬────────────────────────────┘
             ▼
┌─────────────────────────────────────────┐
│ Phase 5  Read 源码                       │
│   → 实际函数/类代码                      │
└────────────┬────────────────────────────┘
             ▼
┌─────────────────────────────────────────┐
│ Phase 6  LLM 综合 5 视角解释             │
│   1. 架构定位                            │
│   2. 内部结构                            │
│   3. 外部连接                            │
│   4. 数据流                              │
│   5. 关键模式                            │
└─────────────────────────────────────────┘
```

---

## 相关文档

- [`06-understand-chat.md`](./06-understand-chat.md) —— 多节点 / 跨主题问答（与本命令的「单节点深度」互补）
- [`@e:/codingnet/cc-switch/external/Understand-Anything/ai-context/docs/08-applications.md`](../08-applications.md) —— 「单文件深度解释」场景章节
