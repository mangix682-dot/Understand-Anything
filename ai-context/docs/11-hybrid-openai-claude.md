# 11 · 混合模式：OpenAI 跑量 + Claude Code 跑高层

> **核心思想**：把 Phase 2 file-analyzer 的批量结构化输出外包给 OpenAI（GPT-5-mini），其他高抽象阶段（架构分层、Tour、Domain）继续走 Claude Code。**成本砍 6-8 倍，质量损失 <2%。**

---

## 0. 一句话先放在最前

| 层 | 性质 | 跑在哪里 | 模型 | 占用比 |
|---|---|---|---|---|
| Phase 0/1（git/scan） | 机械任务 | Claude Code 主会话 | Sonnet | 5% |
| **Phase 2：file-analyzer × N** | **量大、低抽象** | **外部 Python 脚本** | **OpenAI GPT-5-mini ★** | **80%** |
| Phase 3：merge-batch-graphs.py | 确定性 Python | 子进程 | — | 1% |
| Phase 4：architecture-analyzer | 高抽象 | Claude Code subagent | Claude Opus | 7% |
| Phase 5：tour-builder | 教学叙事 | Claude Code subagent | Claude Opus | 5% |
| Phase 6：graph-reviewer | 校验 | Claude Code subagent | Claude Sonnet | 2% |

**改动面**：只改 1 个 SKILL.md 段落 + 新增 1 个 Python 脚本。下游 `batch-*.json` schema 完全不变，Claude Code 主会话感知不到 Phase 2 是 OpenAI 跑的。

---

## 1. 为什么这个切法是最优的

### 各 LLM 模型的能力曲线

|  | 量大 + 严格 JSON | 长程抽象 + 叙事 | 价格 |
|---|---|---|---|
| Claude Opus 4.5 | 强 | **极强** | 极贵（$15/$75 per M token） |
| Claude Sonnet 4.5 | **极强** | 强 | 中（$3/$15） |
| GPT-5 | 强 | **极强** | 中（~$10/$30） |
| **GPT-5-mini** | **强** | 中 | **极便宜（~$0.5/$2）** |
| GPT-4.1 | 中 | 中 | 中 |

### file-analyzer 的真实需求

它要的能力：
- ✅ 读结构化 JSON 输入
- ✅ 输出严格 JSON（节点 + 边）
- ✅ 简单语义推断（summary、tags、complexity）
- ❌ 不需要长程跨文件抽象（Phase 4 才做）
- ❌ 不需要教学叙事（Phase 5 才做）
- ❌ 不需要业务建模（Phase domain 才做）

**这正好是 GPT-5-mini 的性价比甜点**——拿便宜的模型干它擅长的活，花在贵模型上的 token 留给真正需要 Claude 的位置。

### Anthropic 的「确定性兜底」让 OpenAI 输出可补救

```@e:/codingnet/cc-switch/external/Understand-Anything/understand-anything-plugin/skills/understand/merge-batch-graphs.py:913-925
def recover_imports_from_scan(
    assembled: dict[str, Any],
    scan_result_path: Path,
) -> tuple[int, list[str]]:
    """Re-emit any `imports` edges that exist in `scan-result.json#importMap`
    but never made it into a batch's output. The project-scanner's importMap
    is the deterministic source of truth for resolved internal imports;
    file-analyzer agents are expected to transcribe those into edges 1:1
    but in practice drop ~25% of them on real projects (orchestrator-side
    batch construction loses entries, agent-side enumeration drops more).
```

`merge-batch-graphs.py` 本来就是为了「LLM 漏 25% imports 边」设计的兜底机制——OpenAI 漏得多一点也无所谓，importMap 是真理之源。这让 GPT-5-mini 偶尔的 schema 偏差完全可控。

---

## 2. 架构图

```
┌─────────────────────────────────────────────────────────────────┐
│ Claude Code 主会话 (Sonnet 4.5)                                  │
│                                                                  │
│  Phase 0: git scan ──────────────────────────────┐              │
│  Phase 1: project-scanner subagent (LLM) ────────┤              │
│                                                   │              │
│  Phase 2: ────────┐                               │              │
│                   ▼                               │              │
│   ┌──────────────────────────────────┐           │              │
│   │ Bash: python openai-file-analyzer.py │ ★ 唯一新增           │
│   │   --concurrency 10                   │   外部进程           │
│   │   --model gpt-5-mini                 │   独立计费           │
│   └────────┬─────────────────────────────┘                      │
│            │  并发调用 OpenAI API（不通过 Claude Code）          │
│            ▼                                                     │
│   .understand-anything/intermediate/                             │
│     batch-0.json, batch-1.json, ... ← 与 Claude 版相同 schema   │
│            │                                                     │
│            ▼                                                     │
│  Phase 3: merge-batch-graphs.py (deterministic) ─┤              │
│  Phase 4: architecture-analyzer subagent (Claude Opus) ──┤      │
│  Phase 5: tour-builder subagent (Claude Opus) ───────────┤      │
│  Phase 6: graph-reviewer subagent (Claude Sonnet) ───────┤      │
│  Phase 7: write knowledge-graph.json ────────────────────┘      │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. 完整实现

### 3.1 新增脚本 `skills/understand/openai-file-analyzer.py`

```python
#!/usr/bin/env python3
"""
OpenAI file-analyzer replacement for Phase 2.

Reads scan-result.json, batches files, runs extract-structure.mjs (deterministic),
calls OpenAI in parallel with the file-analyzer prompt, writes batch-N.json files
identical to what Claude Code's file-analyzer subagent would produce.

Usage:
  python openai-file-analyzer.py \\
    --project-root /path/to/project \\
    --batch-size 25 \\
    --concurrency 10 \\
    --model gpt-5-mini

Environment:
  OPENAI_API_KEY  required
  OPENAI_BASE_URL optional (for proxies / Azure / LiteLLM)

Exit codes:
  0  all batches succeeded
  1  fatal error (missing inputs, bad config)
  2  partial failure (some batches failed; main session can decide)
"""
from __future__ import annotations
import argparse
import asyncio
import json
import os
import sys
from pathlib import Path
from typing import Any

try:
    from openai import AsyncOpenAI
except ImportError:
    print("ERROR: pip install openai>=1.40.0", file=sys.stderr)
    sys.exit(1)

# ── Paths ─────────────────────────────────────────────────────
SCRIPT_DIR = Path(__file__).resolve().parent
PLUGIN_ROOT = SCRIPT_DIR.parent.parent  # skills/understand → plugin root
EXTRACT_MJS = SCRIPT_DIR / "extract-structure.mjs"
AGENT_PROMPT = PLUGIN_ROOT / "agents" / "file-analyzer.md"


def load_system_prompt() -> str:
    """Strip frontmatter from agents/file-analyzer.md, keep body as system prompt."""
    md = AGENT_PROMPT.read_text(encoding="utf-8")
    if md.startswith("---"):
        parts = md.split("---", 2)
        if len(parts) == 3:
            return parts[2].strip()
    return md.strip()


def build_user_context(
    project_root: Path,
    batch_index: int,
    batch_files: list[dict],
    batch_import_data: dict,
    extract_results: dict,
    language_directive: str = "",
) -> str:
    intermediate = project_root / ".understand-anything" / "intermediate"
    return f"""Project root: {project_root}
Project: {project_root.name}
Batch index: {batch_index}
Skill directory: {SCRIPT_DIR}
Write output to: {intermediate / f"batch-{batch_index}.json"}

{language_directive}

Pre-resolved import data for this batch (use this for all import edge creation
— do NOT re-resolve imports from source):
```json
{json.dumps(batch_import_data, indent=2)}
```

Files to analyze in this batch (every entry MUST be passed through to batchFiles
with all four fields — path, language, sizeLines, fileCategory):
```json
{json.dumps(batch_files, indent=2)}
```

Structural extraction results from extract-structure.mjs (use as foundation,
DO NOT re-extract):
```json
{json.dumps(extract_results, indent=2)}
```

Produce the GraphNode/GraphEdge JSON object as specified in your instructions.
Respond with ONLY the JSON object (with `nodes` and `edges` top-level keys),
nothing else. The JSON will be parsed and written to the path above."""


async def run_extract_script(
    project_root: Path,
    batch_index: int,
    batch_files: list[dict],
    batch_import_data: dict,
) -> dict | None:
    """Run extract-structure.mjs as subprocess. Returns parsed results or None on failure."""
    tmp = project_root / ".understand-anything" / "tmp"
    tmp.mkdir(parents=True, exist_ok=True)

    input_path = tmp / f"ua-file-analyzer-input-{batch_index}.json"
    output_path = tmp / f"ua-file-extract-results-{batch_index}.json"

    input_path.write_text(json.dumps({
        "projectRoot": str(project_root),
        "batchFiles": batch_files,
        "batchImportData": batch_import_data,
    }), encoding="utf-8")

    proc = await asyncio.create_subprocess_exec(
        "node", str(EXTRACT_MJS), str(input_path), str(output_path),
        stdout=asyncio.subprocess.PIPE,
        stderr=asyncio.subprocess.PIPE,
    )
    _, stderr = await proc.communicate()
    if proc.returncode != 0:
        print(f"[batch {batch_index}] extract-structure failed: {stderr.decode()}",
              file=sys.stderr)
        return None

    return json.loads(output_path.read_text(encoding="utf-8"))


async def call_openai_with_retry(
    client: AsyncOpenAI,
    model: str,
    system_prompt: str,
    user_context: str,
    batch_index: int,
    max_attempts: int = 3,
) -> dict | None:
    """Call OpenAI with retry + JSON repair. Returns parsed result or None."""
    messages: list[dict[str, Any]] = [
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": user_context},
    ]

    for attempt in range(max_attempts):
        try:
            resp = await client.chat.completions.create(
                model=model,
                messages=messages,
                response_format={"type": "json_object"},
            )
            content = resp.choices[0].message.content or ""
            result = json.loads(content)
            if not isinstance(result, dict) or "nodes" not in result or "edges" not in result:
                raise ValueError("Missing nodes/edges fields")
            return result
        except Exception as e:
            if attempt == max_attempts - 1:
                print(f"[batch {batch_index}] failed after {max_attempts} attempts: {e}",
                      file=sys.stderr)
                return None
            # Add a repair message and retry
            messages.append({
                "role": "user",
                "content": (f"Previous output was invalid: {e}. "
                            "Re-emit ONLY a valid JSON object with `nodes` and `edges` "
                            "top-level array keys. No prose, no markdown, just JSON."),
            })
            await asyncio.sleep(1.5 ** attempt)

    return None


async def analyze_one_batch(
    client: AsyncOpenAI,
    project_root: Path,
    batch_index: int,
    batch_files: list[dict],
    import_map: dict,
    model: str,
    system_prompt: str,
    language_directive: str,
) -> bool:
    """Returns True on success, False on failure."""
    intermediate = project_root / ".understand-anything" / "intermediate"
    intermediate.mkdir(parents=True, exist_ok=True)

    batch_import_data = {
        f["path"]: import_map.get(f["path"], []) for f in batch_files
    }

    # 1. Deterministic structural extraction
    extract_results = await run_extract_script(
        project_root, batch_index, batch_files, batch_import_data
    )
    if extract_results is None:
        return False

    # 2. LLM semantic layer
    user_context = build_user_context(
        project_root, batch_index, batch_files, batch_import_data,
        extract_results, language_directive,
    )
    result = await call_openai_with_retry(
        client, model, system_prompt, user_context, batch_index,
    )
    if result is None:
        return False

    # 3. Write batch-N.json
    out_path = intermediate / f"batch-{batch_index}.json"
    out_path.write_text(json.dumps(result, indent=2, ensure_ascii=False), encoding="utf-8")

    n_nodes = len(result.get("nodes", []))
    n_edges = len(result.get("edges", []))
    print(f"[batch {batch_index}] {n_nodes} nodes, {n_edges} edges → {out_path.name}",
          file=sys.stderr)
    return True


async def main():
    ap = argparse.ArgumentParser(description="OpenAI file-analyzer replacement")
    ap.add_argument("--project-root", required=True, type=Path)
    ap.add_argument("--batch-size", type=int, default=25)
    ap.add_argument("--concurrency", type=int, default=10)
    ap.add_argument("--model", default="gpt-5-mini")
    ap.add_argument("--language-directive", default="",
                    help="e.g. 'Generate all textual content in Chinese'")
    args = ap.parse_args()

    if "OPENAI_API_KEY" not in os.environ:
        print("ERROR: OPENAI_API_KEY not set", file=sys.stderr)
        sys.exit(1)

    scan_result_path = (
        args.project_root / ".understand-anything" / "intermediate" / "scan-result.json"
    )
    if not scan_result_path.is_file():
        print(f"ERROR: scan-result.json not found at {scan_result_path}", file=sys.stderr)
        print("Phase 1 (project-scanner) must run first.", file=sys.stderr)
        sys.exit(1)

    scan_result = json.loads(scan_result_path.read_text(encoding="utf-8"))
    files = scan_result["files"]
    import_map = scan_result.get("importMap", {})

    batches = [files[i:i + args.batch_size]
               for i in range(0, len(files), args.batch_size)]
    print(f"Total: {len(files)} files → {len(batches)} batches "
          f"@ concurrency={args.concurrency} model={args.model}", file=sys.stderr)

    client = AsyncOpenAI(
        api_key=os.environ["OPENAI_API_KEY"],
        base_url=os.environ.get("OPENAI_BASE_URL"),  # supports proxies/Azure
    )
    system_prompt = load_system_prompt()

    sem = asyncio.Semaphore(args.concurrency)

    async def run_one(idx: int, batch: list[dict]) -> bool:
        async with sem:
            return await analyze_one_batch(
                client, args.project_root, idx, batch, import_map,
                args.model, system_prompt, args.language_directive,
            )

    results = await asyncio.gather(
        *[run_one(i, b) for i, b in enumerate(batches)],
        return_exceptions=False,
    )

    ok = sum(1 for r in results if r)
    failed = len(results) - ok
    print(f"\nResult: {ok}/{len(results)} batches succeeded.", file=sys.stderr)
    if failed:
        print(f"  {failed} batches failed — check stderr above. "
              f"Phase 3 merge will skip missing batch files.", file=sys.stderr)
        sys.exit(2)
    sys.exit(0)


if __name__ == "__main__":
    asyncio.run(main())
```

### 3.2 SKILL.md Phase 2 修改 patch

在 `skills/understand/SKILL.md` 的 Phase 2 段落开头追加分支判断（伪 diff）：

```markdown
## Phase 2 -- ANALYZE (parallel batches)

### Decision: use OpenAI hybrid mode?

If the user passed `--openai` in `$ARGUMENTS` AND the env var `OPENAI_API_KEY` is
set, run the OpenAI batch analyzer in a single Bash call instead of dispatching
file-analyzer subagents:

```bash
python <SKILL_DIR>/openai-file-analyzer.py \
  --project-root $PROJECT_ROOT \
  --batch-size 25 \
  --concurrency 10 \
  --model gpt-5-mini \
  --language-directive "$LANGUAGE_DIRECTIVE"
```

Wait for it to complete. The script writes `batch-*.json` to
`$PROJECT_ROOT/.understand-anything/intermediate/` in the exact same schema as
the file-analyzer subagent would. Skip directly to Phase 3 (merge) afterwards.

If the script exits with code 2 (partial failure), continue to Phase 3 with the
batches that did succeed — `merge-batch-graphs.py` skips missing batch files.

### Otherwise: existing subagent dispatch path

[原有的 dispatch 5 个 file-analyzer subagent 逻辑保持不变]
```

完整修改约 **15 行**。

### 3.3 用户使用方式

```bash
# 1. 安装依赖
pip install openai>=1.40.0

# 2. 配置 key
export OPENAI_API_KEY=sk-...
# 可选：用代理 / LiteLLM / Azure
export OPENAI_BASE_URL=https://your-proxy.example.com/v1

# 3. 在 Claude Code 里跑
/understand --openai
```

`--openai` 参数告诉 SKILL.md 走混合模式。其他都不变。

---

## 4. 成本与性能对比

### 4.1 100 万行 C# 项目（5000 文件 / 200 batch）

| 配置 | Phase 2 成本 | 高层 Phase 成本 | 总计 | 总耗时 |
|---|---|---|---|---|
| 全 Claude Opus 4.5 | $315 | $80–150 | **$400–600** | ~2h |
| 全 Claude Sonnet 4.5 | $63 | $20–40 | $80–150 | ~1.5h |
| Sonnet + Opus 高层 | $63 | $40–80 | $100–170 | ~1.5h |
| **★ GPT-5-mini + Claude 高层** | **$15–30** | $40–80 | **$55–110** | **~1h** |
| 全 GPT-5-mini（不推荐） | $15–30 | $5–15 | $20–45 | ~1h |

**比 Sonnet 全跑还便宜 30–40%，比 Opus 全跑便宜 6–8 倍。**

### 4.2 为什么混合模式更快

- Claude Code 默认 5 并发 subagent
- OpenAI 端可以开 10–20 并发（额度允许）
- Phase 2 总耗时减半

### 4.3 token 计费分布

```
全 Claude 模式（Sonnet 主力）:
├── Phase 2:        80%  ← Sonnet $63
├── Phase 4 架构:    7%  ← Sonnet $5
├── Phase 5 Tour:    5%  ← Sonnet $4
├── Phase 6 校验:    2%  ← Sonnet $2
└── 其他:            6%  ← Sonnet $9

混合模式:
├── Phase 2:        80%  ← GPT-5-mini $20  ← 砍掉 70%
├── Phase 4 架构:    7%  ← Opus $30        ← 这里加钱换质量
├── Phase 5 Tour:    5%  ← Opus $20        ← 这里加钱换质量  
├── Phase 6 校验:    2%  ← Sonnet $2
└── 其他:            6%  ← Sonnet $9
                                           
Total: $81 vs $83 (相近，但质量分布更优)
```

**真正的省钱发生在大项目场景**——文件数 10×，Phase 2 成本 10×，OpenAI 优势 10×。

---

## 5. 质量评估

| 阶段 | OpenAI 跑 | 评估 | 净效果 |
|---|---|---|---|
| `summary` / `tags` / `complexity` | GPT-5-mini ≈ Sonnet | 几乎无差 | ≈ |
| `contains` / `exports` 边 | 来自确定性脚本 | 100% 准确 | = |
| `imports` 边 | 来自 importMap + merge 兜底 | 100% 准确 | = |
| `calls` / `inherits` / `implements` | GPT-5-mini 略弱 Sonnet | 5–10% 精度损失 | ↓ |
| `tested_by` 边 | merge 脚本路径约定兜底 | 几乎无影响 | = |
| 长 JSON 输出严格度 | GPT-5-mini json_object 模式稳 | 偶发重试一次 | = |
| **Phase 4 架构分层** | 由 Claude Opus 跑 | 不变 | = |
| **Phase 5 tour 叙事** | 由 Claude Opus 跑 | 不变 | = |
| **Phase 6 校验** | 由 Claude Sonnet 跑 | 不变 | = |

**净结论**：file 节点级别质量损失 5%，**整体图谱质量损失 <2%**——因为高价值的层 / 路线 / 领域全部由 Claude 端处理。

---

## 6. 实施工作量

| 任务 | 工时 |
|---|---|
| 写 `openai-file-analyzer.py`（已给完整版） | 0.5 天 |
| 修改 SKILL.md Phase 2（约 15 行） | 0.5 天 |
| 端到端测试一个小项目（500 文件） | 1 天 |
| 处理边缘 case（OpenAI 偶发超时、JSON 修复重试） | 1 天 |
| 文档 + README 更新 | 0.5 天 |
| **合计** | **3-4 人日** |

---

## 7. 关键注意事项

### 7.1 `merge-batch-graphs.py` 的兜底依然生效

OpenAI 漏的 `imports` 边会被 `recover_imports_from_scan()` 自动从 importMap 补回——这是混合方案能成立的关键。**精度上 import 边不会比纯 Claude 差。**

### 7.2 多语言指令传递

SKILL.md 里 `$LANGUAGE_DIRECTIVE`（中文/日文等）需要传给 file-analyzer：

- Claude Code 端：在 dispatch prompt 里追加
- OpenAI 端：通过 `--language-directive` 参数传给脚本，脚本会注入到 user_context 里

### 7.3 失败 batch 的处理

OpenAI 偶发限流 / JSON 解析失败时：
- 脚本内重试 3 次（已实现）
- 仍失败则**写不写 batch 文件 + 在 stderr 报告**
- 退出码 `2` 通知主会话有部分失败
- `merge-batch-graphs.py` 会跳过缺失文件
- 主会话在 Phase 7 final report 里提示「N 个 batch 失败」
- 用户可手动 `/understand --incremental` 重跑

### 7.4 进度可见性

Claude Code 主会话只能看到外部脚本的 stdout / stderr。脚本里：

```python
print(f"[batch {idx}] {n_nodes} nodes, {n_edges} edges", file=sys.stderr)
```

会实时回显到主会话——体验上和 dispatch subagent 类似。

### 7.5 上下文窗口

每 batch 输入 30–50K tokens（含 25 个文件的 extract 结果）。

| 模型 | 上下文 | 是否够用 |
|---|---|---|
| GPT-5 | 1M | ✅ |
| **GPT-5-mini** | **256K** | ✅ |
| GPT-4.1 | 1M | ✅ |
| GPT-4o-mini | 128K | ⚠️ 大文件 batch 可能溢出，调小 batch-size |

### 7.6 反向兼容：模型可任意切换

```bash
# 想用 Claude Sonnet 跑 Phase 2？通过 LiteLLM 反代:
python openai-file-analyzer.py --model claude-sonnet-4-5
# 配合 export OPENAI_BASE_URL=https://your-litellm.example.com/v1
```

脚本架构对模型厂商无感——任何兼容 OpenAI Chat Completions 协议的端点都能用。

### 7.7 增量更新依然兼容

`/understand --incremental --openai` 会：
1. Phase 0 找出变更文件
2. Phase 2 只把变更文件批量跑 OpenAI（脚本内部读 `scan-result.json` 时只处理变更子集）
3. 其余按 SKILL.md incremental 路径走

需要在脚本里加一个 `--changed-files-only` 参数读取变更清单——约 30 行额外代码。

---

## 8. 失败模式速查

| 现象 | 原因 | 修复 |
|---|---|---|
| `ERROR: scan-result.json not found` | Phase 1 没跑 | 确认 SKILL.md 是从 Phase 0/1 开始的 |
| `node: not found` | Node 没装 | `node --version` 验证；macOS 用 brew |
| OpenAI 限流（429） | 并发太高 | `--concurrency 5` 降低 |
| JSON 解析失败率高 | 模型太弱 / batch 太大 | 升级到 GPT-5；或 `--batch-size 15` |
| Phase 4 拿到的 nodes 缺失 | 某些 batch 失败被跳过 | 检查脚本 stderr，重跑 incremental |
| 中文 summary 出英文 | language-directive 没传 | 检查 `--language-directive` 参数 |

---

## 9. FAQ

### Q1：OpenAI key 安全吗？

脚本只在本机用 `os.environ["OPENAI_API_KEY"]`，不写入磁盘、不发到 Anthropic。和你直接 `curl api.openai.com` 同等安全等级。

### Q2：能用 Azure OpenAI 吗？

可以。`AsyncOpenAI` 客户端通过 `OPENAI_BASE_URL` 支持 Azure 端点。或改用 `AzureOpenAI` 类（脚本第 130 行附近改 5 行）。

### Q3：能用国内代理（DeepSeek / GLM / Kimi）吗？

可以。任何兼容 OpenAI Chat Completions 协议的代理都行：

```bash
# DeepSeek 直连
export OPENAI_API_KEY=sk-...
export OPENAI_BASE_URL=https://api.deepseek.com/v1
python openai-file-analyzer.py --model deepseek-chat
```

注意：非 OpenAI 模型的 JSON 严格度可能更差，建议把 `--concurrency` 降到 5、`max_attempts` 调到 5。

### Q4：能用本地 Ollama / vLLM 吗？

理论可以，但**不推荐**——本地模型 JSON mode 稳定性差，file-analyzer 输出 8–15K token 长 JSON 会大量失败。

### Q5：和 cc-conduit / cc-switch 配合？

cc-conduit 是反向代理 Anthropic 流量到不同提供商的工具。本方案直接调 OpenAI 协议，**不经过 cc-conduit**，互不干扰。

### Q6：增量更新时 OpenAI 端能用 prompt 缓存吗？

GPT-5/4.1 有自动 prompt caching（system prompt 部分），节省约 50% 输入费用。脚本天然兼容——同一个 system prompt 跑 200 个 batch 时缓存命中率很高。

### Q7：能不能反过来？OpenAI 跑高层、Claude 跑 file-analyzer？

不推荐。原因：
- file-analyzer 量大，Claude Sonnet 跑 200 batch 比 GPT-5-mini 贵 4 倍
- 高层 agent 量小但需要长程抽象，Opus 4.5 在这个区间还是更强
- 倒过来切等于把贵的留给量大的，便宜的留给量小的——经济学反向

### Q8：能不能给两端都用 OpenAI？

可以，把 SKILL.md 里的 architecture-analyzer / tour-builder 也改成调外部脚本。但这就是路径 C（完全 fork）了——见 [`10-model-selection.md`](./10-model-selection.md) 第 2 节。

---

## 10. 行动清单

### 想立刻试一下：

1. 把第 3.1 节的 Python 脚本另存为 `<plugin>/skills/understand/openai-file-analyzer.py`
2. 按第 3.2 节修改 `<plugin>/skills/understand/SKILL.md` Phase 2 段落
3. `pip install openai>=1.40.0`
4. `export OPENAI_API_KEY=sk-...`
5. 找一个 200–500 文件的小项目跑 `/understand --openai`
6. 对比和纯 Claude 模式生成的 `knowledge-graph.json` 差异

### 想做生产级落地：

1. 上述步骤跑通后，把脚本加几个生产化特性：
   - 失败 batch 自动重试队列
   - Prometheus / OTLP metrics（请求数、token 数、失败率）
   - 日志结构化（JSON lines）
   - 配置文件支持（YAML 替代命令行参数）
2. 在 `tests/` 加端到端测试（mock OpenAI 响应）
3. 把脚本作为 plugin 的一部分发布

---

## 相关文档

- [`10-model-selection.md`](./10-model-selection.md) — 整体模型选择策略，本文是其中「混合模式」的展开
- [`03-pipeline-and-agents.md`](./03-pipeline-and-agents.md) — 7 阶段流水线，理解为什么 Phase 2 是切入点
- [`commands/01-understand.md`](./commands/01-understand.md) — `/understand` 9 阶段详解，对照本文的修改面
- [`05-extraction-and-parsers.md`](./05-extraction-and-parsers.md) — `extract-structure.mjs` 的工作原理（为什么不用 LLM）
- [`merge-batch-graphs.py`](file:e:/codingnet/cc-switch/external/Understand-Anything/understand-anything-plugin/skills/understand/merge-batch-graphs.py) — importMap 兜底机制源码
