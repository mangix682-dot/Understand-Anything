# 05 · 结构提取与 Parser 实现

LLM 不擅长「数函数有多少个 / 解析正则中的 import」。Understand-Anything 把这部分交给**确定性的 tree-sitter + 自研 parser**——本章拆解这层提取引擎的设计和取舍。

> 关键文件：
> - `skills/understand/extract-structure.mjs` (317 行) - 入口脚本
> - `packages/core/src/plugins/tree-sitter-plugin.ts` (301 行) - WASM 调度器
> - `packages/core/src/plugins/extractors/*-extractor.ts` (10 个语言专属提取器)
> - `packages/core/src/plugins/parsers/*-parser.ts` (12 个非代码 parser)
> - `packages/core/src/plugins/registry.ts` (82 行) - 统一注册表

---

## 5.1 提取层在流水线中的位置

```
file-analyzer Agent
  ├─ Phase 1: ❶ 写 batchInput.json
  │           ❷ node extract-structure.mjs batchInput.json batchOutput.json   ← 本章主角
  │           ❸ 读 batchOutput.json
  └─ Phase 2: 用结构化数据合成 GraphNode + GraphEdge（LLM）
```

**核心理念**：把「能算的」全部用代码算清楚，再交给 LLM 做语义判断。LLM 不需要「数函数」，只需要「为这个函数写一句 summary」。

---

## 5.2 入口：`extract-structure.mjs`

```js
// extract-structure.mjs:36-44
let core;
try {
  core = await import(pathToFileURL(require.resolve('@understand-anything/core')).href);
} catch {
  core = await import(pathToFileURL(resolve(pluginRoot, 'packages/core/dist/index.js')).href);
}

const { TreeSitterPlugin, PluginRegistry, builtinLanguageConfigs, registerAllParsers } = core;
```

入口做三件事：

1. **解析 core 模块路径**（兼容 npm 安装与 plugin cache 两种布局，且 Windows 路径用 `pathToFileURL` 包装避免 `ERR_UNSUPPORTED_ESM_URL_SCHEME`）
2. **创建注册表**：

   ```js
   const tsConfigs = builtinLanguageConfigs.filter(c => c.treeSitter);
   const tsPlugin = new TreeSitterPlugin(tsConfigs);
   await tsPlugin.init();
   const registry = new PluginRegistry();
   registry.register(tsPlugin);            // 1 个 tree-sitter 插件覆盖 10 种语言
   registerAllParsers(registry);           // 12 个非代码 parser
   ```

3. **逐文件分析**：

   ```js
   for (const file of batchFiles) {
     const content = readFileSync(absolutePath, 'utf-8');
     const totalLines = content.endsWith('\n') ? lines.length - 1 : lines.length;
     const analysis = registry.analyzeFile(file.path, content);
     const callGraph = (file.fileCategory === 'code')
       ? registry.extractCallGraph(file.path, content)
       : null;
     results.push(buildResult(file, totalLines, nonEmptyLines, analysis, callGraph, batchImportData));
   }
   ```

输出落盘为 `ua-file-extract-results-<batchIndex>.json`，由 file-analyzer Agent 在 Phase 2 读取。

---

## 5.3 PluginRegistry：统一注册表

```ts
// packages/core/src/plugins/registry.ts
class PluginRegistry {
  private plugins: AnalyzerPlugin[] = [];
  private languageMap = new Map<string, AnalyzerPlugin>();
  private languageRegistry: LanguageRegistry;   // 扩展名 → 语言 ID

  register(plugin: AnalyzerPlugin) {
    this.plugins.push(plugin);
    for (const lang of plugin.languages) this.languageMap.set(lang, plugin);
  }

  analyzeFile(filePath, content): StructuralAnalysis | null {
    const plugin = this.getPluginForFile(filePath);
    return plugin?.analyzeFile(filePath, content) ?? null;
  }

  resolveImports(filePath, content): ImportResolution[] | null { ... }
  extractCallGraph(filePath, content): CallGraphEntry[] | null { ... }
}
```

`AnalyzerPlugin` 接口（types.ts:195-202）：

```ts
interface AnalyzerPlugin {
  name: string;
  languages: string[];
  analyzeFile(filePath, content): StructuralAnalysis;
  resolveImports?(filePath, content): ImportResolution[];
  extractCallGraph?(filePath, content): CallGraphEntry[];
  extractReferences?(filePath, content): ReferenceResolution[];
}
```

所有插件（无论 tree-sitter 还是非代码 parser）都实现这套接口，使 registry 调用统一。

---

## 5.4 TreeSitterPlugin：WASM 调度器

### 5.4.1 为什么用 WASM 而不是原生 binding？

原生 `tree-sitter` 在 macOS arm64 + Node 24 上 segfault（CLAUDE.md 明确记录）。`web-tree-sitter` 用 WASM：

| 维度 | 原生 binding | WASM |
|------|-------------|------|
| 性能 | 100% | ~50% |
| 跨平台 | 需为每个平台预编译 | 单 WASM 文件全平台用 |
| 浏览器 | 不可用 | 可用（dashboard 复用同一份代码） |
| Node 版本兼容 | 经常炸 | 稳定 |
| 安装大小 | small | medium（每个语言 1–4 MB WASM） |

代价是慢一点，但在本工具的「每文件分析数十毫秒」量级完全可接受。

### 5.4.2 grammar 加载

```ts
// tree-sitter-plugin.ts:135-173
for (const config of this.configs) {
  const wasmPath = require.resolve(`${config.treeSitter.wasmPackage}/${config.treeSitter.wasmFile}`);
  const lang = await LanguageCls.load(wasmPath);
  this._languages.set(config.id, lang);

  // TypeScript 额外加载 TSX grammar
  if (config.id === "typescript") {
    const tsxWasm = require.resolve(`${config.treeSitter.wasmPackage}/tree-sitter-tsx.wasm`);
    const tsxLang = await LanguageCls.load(tsxWasm);
    this._languages.set("tsx", tsxLang);
  }
}
```

`builtinLanguageConfigs` 来自 `packages/core/src/languages/configs/`，41 个语言配置，但只有 10 个有 `treeSitter` 字段：

| 语言 | npm 包 | WASM 文件 |
|------|-------|----------|
| typescript | `tree-sitter-typescript` | `tree-sitter-typescript.wasm` (+ `tree-sitter-tsx.wasm`) |
| javascript | `tree-sitter-javascript` | `tree-sitter-javascript.wasm` |
| python | `tree-sitter-python` | `tree-sitter-python.wasm` |
| go | `tree-sitter-go` | `tree-sitter-go.wasm` |
| rust | `tree-sitter-rust` | `tree-sitter-rust.wasm` |
| java | `tree-sitter-java` | `tree-sitter-java.wasm` |
| ruby | `tree-sitter-ruby` | `tree-sitter-ruby.wasm` |
| php | `tree-sitter-php` | `tree-sitter-php.wasm` |
| c / cpp | `tree-sitter-cpp`, `tree-sitter-c` | `*.wasm` |
| csharp | `tree-sitter-c-sharp` | `*.wasm` |

### 5.4.3 解析流程

```ts
// tree-sitter-plugin.ts:222-251
analyzeFile(filePath, content): StructuralAnalysis {
  const parser = this.getParser(filePath);     // 按扩展名拿 parser
  if (!parser) return { functions: [], ... };

  const tree = parser.parse(content);          // ← WASM 调用
  const langKey = this.languageKeyFromPath(filePath);
  const extractor = this.getExtractor(langKey);
  const result = extractor
    ? extractor.extractStructure(tree.rootNode) // ← 委托给语言专属 Extractor
    : { functions: [], ... };

  tree.delete();    // ★ 必须释放 WASM 内存
  parser.delete();
  return result;
}
```

**关键**：tree-sitter 走的是「parser 找 AST → extractor 走 AST」两步。tree-sitter-plugin 只管 parser 调度，不懂语言细节；语言细节都在 extractors/ 下。

---

## 5.5 LanguageExtractor：10 个语言专属提取器

`packages/core/src/plugins/extractors/` 下每个语言一个文件，平均 10–16 KB。

### 5.5.1 接口

```ts
// extractors/types.ts
interface LanguageExtractor {
  languageIds: string[];                                          // ["typescript"]
  extractStructure(rootNode: TreeSitterNode): StructuralAnalysis;
  extractCallGraph(rootNode: TreeSitterNode): CallGraphEntry[];
}
```

### 5.5.2 base-extractor.ts 共享工具

```ts
// 共享 4 个 AST 助手
export function traverse(node, visitor)              // 深度优先遍历
export function getStringValue(node)                 // 去引号字符串
export function findChild(node, type)                // 找首个匹配类型子节点
export function findChildren(node, type)             // 找所有匹配类型子节点
export function hasChildOfType(node, type)           // 用于 export / public 检查
```

### 5.5.3 TypeScript Extractor 范例

`typescript-extractor.ts` (14 KB) 处理：

| AST 节点类型 | 提取目标 |
|------------|--------|
| `function_declaration` | function（带 params + returnType） |
| `arrow_function` 在 `variable_declarator` 下 | function（默认箭头匿名时取变量名） |
| `class_declaration` / `interface_declaration` | class（带 methods + properties） |
| `import_statement` | import (`source` + `specifiers`) |
| `export_statement` | export (含 `isDefault`) |
| `call_expression` | call graph (caller 是当前函数 scope, callee 是 identifier) |

**输出 StructuralAnalysis**（types.ts:169-181）：

```ts
{
  functions: [{ name, lineRange, params, returnType }],
  classes:   [{ name, lineRange, methods, properties }],
  imports:   [{ source, specifiers, lineNumber }],
  exports:   [{ name, lineNumber, isDefault }]
  // 非代码字段（sections / definitions / services / ...）此处为空
}
```

### 5.5.4 跨语言差异处理

| 语言 | 特殊点 |
|------|------|
| Python | `from .x import y` 与 `from a.b import c` 都解析；class 属性扫描 `__init__` 内 `self.x = ...` |
| Go | `func (r *Receiver) Name()` 当 method 计；package 名取 `package_clause` |
| Rust | `impl X for Y` 把 method 算到 X 上；`pub` 关键字才算 export |
| Java | `package` + `class`/`interface`/`enum`/`record`；method 通过 `class_body > method_declaration` |
| C# | `namespace` + `class`/`struct`/`interface`/`record`; properties 单独识别 |
| C/C++ | `#include` 处理为 import; `class`/`struct` 都算 class |
| Ruby | `def foo` 与 `def self.foo`（class method）区分；`require_relative` |
| PHP | `namespace` + `use` 解析为 import 别名 |

### 5.5.5 Fallback 行为

如果 `getExtractor(lang)` 返回 null（例如 Swift / Kotlin / PowerShell / shell — 暂无 WASM grammar）：

```ts
// tree-sitter-plugin.ts:243-244
result = { functions: [], classes: [], imports: [], exports: [] };
```

此时 file-analyzer Agent 在 prompt 里有专门的指令（`file-analyzer.md:119-127`）要求 LLM **回退到读源码 + 正则**：

```markdown
- PowerShell: function NAME { ... }（大小写不敏感）
- Bash / shell: NAME() { ... } 或 function NAME { ... }
- Batch: :LABEL 算调用目标
- Swift / Kotlin: func NAME( / fun NAME(
```

这是「只在必要时降级到 LLM」的设计：tree-sitter 兜底不到的语言，prompt 里给清晰规则让 LLM 写小段正则。

---

## 5.6 非代码 Parser：12 种格式

`packages/core/src/plugins/parsers/` 下：

| Parser | 文件大小 | 提取目标 | 输出字段 |
|--------|--------|--------|--------|
| `MarkdownParser` | 79 行 | ATX 标题（# 到 ######） + 内联引用 | `sections[]` + `extractReferences` |
| `YAMLConfigParser` | — | 顶层键 + nested config | `sections[]` |
| `JSONConfigParser` | — | 顶层键（identifies frameworks 等） | `sections[]` |
| `TOMLParser` | — | 节（如 `[tool.poetry]`） | `sections[]` |
| `EnvParser` | — | 变量名（NEVER 提取值） | `definitions[]` (kind="variable") |
| `DockerfileParser` | 87 行 | 多阶段 FROM、EXPOSE 端口、每条指令 | `services[]` + `steps[]` |
| `SQLParser` | 104 行 | CREATE TABLE / VIEW / INDEX | `definitions[]` (kind="table"/"view"/"index") |
| `GraphQLParser` | — | type / interface / union / scalar / input | `definitions[]` |
| `ProtobufParser` | — | message / enum / service / rpc | `definitions[]` |
| `TerraformParser` | — | resource / data / module / variable / output | `resources[]` |
| `MakefileParser` | — | targets | `definitions[]` (kind="target") |
| `ShellParser` | — | function | `functions[]` |

### 5.6.1 范例：Dockerfile parser

```ts
// dockerfile-parser.ts:25-70
private extractStages(content: string): ServiceInfo[] {
  // 1. 找所有 FROM 行号
  const fromLines: number[] = [];
  for (let i = 0; i < lines.length; i++)
    if (/^FROM\s+/i.test(lines[i])) fromLines.push(i);

  // 2. 每个 stage 范围内收 EXPOSE 端口
  for (let s = 0; s < fromLines.length; s++) {
    const stageEndLine = s + 1 < fromLines.length ? fromLines[s+1] - 1 : lines.length - 1;
    const fromMatch = lines[fromLines[s]].match(/^FROM\s+(\S+)(?:\s+AS\s+(\S+))?/i);
    const ports: number[] = [];
    for (let i = stageStartLine; i <= stageEndLine; i++) {
      const exposeMatch = lines[i].match(/^EXPOSE\s+(.+)/i);
      if (exposeMatch) ports.push(...);
    }
    stages.push({ name, image, ports, lineRange });
  }
}
```

设计权衡：
- ✅ 多 stage 的 EXPOSE 归到正确 stage（按 FROM 行号区间）
- ✅ 每条指令（FROM/RUN/COPY/...）都做成 `step`，让 file-analyzer 可创建 `service:Dockerfile:nginx-stage` + `step:Dockerfile:RUN-apt-install` 这样的精细节点
- ❌ 不解析 `ARG`/`ENV` 变量替换、heredoc，避免复杂度爆炸

### 5.6.2 范例：Markdown sections

```ts
// markdown-parser.ts:41-76
private extractSections(content: string): SectionInfo[] {
  // 关键：跳过 ``` / ~~~ 围栏代码块内的 # 注释
  let inFence = false;
  let fenceMarker: string | null = null;
  for (let i = 0; i < lines.length; i++) {
    const fenceMatch = lines[i].match(/^(```+|~~~+)/);
    if (fenceMatch) { /* 切换 fence 状态 */ }
    if (inFence) continue;

    const match = lines[i].match(/^(#{1,6})\s+(.+)/);
    if (match) sections.push({ name, level, lineRange: [i+1, i+1] });
  }

  // 第二遍：每个 section 的 lineRange.end = 下一节起点 - 1，最后一节到 EOF
  for (let i = 0; i < sections.length; i++)
    sections[i].lineRange[1] = sections[i+1] ? sections[i+1].lineRange[0] - 1 : lines.length;
}
```

注意：跳过 fenced code block 是为了避免把 shell 注释 `# install foo` 误识别为标题。

### 5.6.3 范例：SQL DDL

```ts
// sql-parser.ts:23-76
const tableRegex = /CREATE\s+TABLE\s+(?:IF\s+NOT\s+EXISTS\s+)?(?:`|")?(\w+)(?:`|")?/gi;
while ((match = tableRegex.exec(content)) !== null) {
  const tableName = match[1];
  const fields = this.extractColumns(content, match.index);  // 解析括号内的列
  definitions.push({ name: tableName, kind: "table", fields, lineRange });
}

// 列提取：跳过 PRIMARY/FOREIGN/UNIQUE/CHECK/CONSTRAINT/INDEX/KEY 等约束
private extractColumns(content, startIdx): string[] {
  const body = content.slice(openParen+1, closeParen);
  const lines = body.split(",");
  for (const line of lines) {
    if (/^(PRIMARY|FOREIGN|UNIQUE|CHECK|CONSTRAINT|INDEX|KEY)/i.test(trimmed)) continue;
    const colMatch = trimmed.match(/^(?:`|")?(\w+)(?:`|")?\s+/);
    if (colMatch) fields.push(colMatch[1]);
  }
}
```

意识到 SQL 是语法上下文相关 + 各方言略有差异 → **不追求 100% 覆盖**，专注最常见模式（CREATE TABLE/VIEW/INDEX）。注释里直接写明：
> Does not handle stored procedures, triggers, or schema-qualified names.

---

## 5.7 buildResult：统一输出

`extract-structure.mjs:142-300` 的 `buildResult()` 把异构的 `StructuralAnalysis` 映射成统一输出：

```js
{
  path, language, fileCategory, totalLines, nonEmptyLines,
  // 代码字段
  functions: [{ name, startLine, endLine, params }],
  classes:   [{ name, startLine, endLine, methods, properties }],
  exports:   [{ name, line, isDefault }],
  // 非代码字段
  sections:    [{ heading, level, line }],
  definitions: [{ name, kind, fields, startLine, endLine }],
  services:    [{ name, image, ports, startLine, endLine }],
  endpoints:   [{ method, path, startLine, endLine }],
  steps:       [{ name, startLine, endLine }],
  resources:   [{ name, kind, startLine, endLine }],
  callGraph:   [{ caller, callee, lineNumber }],
  metrics:     { importCount, exportCount, functionCount, classCount,
                 sectionCount, definitionCount, serviceCount, ... }
}
```

`metrics.importCount` 的取值逻辑（注意 batchImportData 的优先级）：

```js
// extract-structure.mjs:258-267
const importPaths = batchImportData?.[file.path];
if (importPaths && importPaths.length > 0) {
  metrics.importCount = importPaths.length;     // 用 project-scanner 预算的 importMap
} else if (analysis.imports) {
  // 仅算相对路径 import（外部包不会产生图谱边）
  const internal = analysis.imports.filter(imp => imp?.source?.startsWith('.'));
  metrics.importCount = internal.length;
}
```

**为什么要 batchImportData 优先**？因为 project-scanner 的 importMap 已经做了：
- TS path alias 解析
- Python 绝对导入 + `__init__.py` 探测
- Java/Kotlin 包路径 → 文件路径转换
- Ruby load-path、PHP PSR-4 autoload
- C/C++ `<x.h>` 多目录探测

这些是 tree-sitter 单文件视角看不到的（需要 `tsconfig.json` / `composer.json` / `go.mod` 的全局信息）。

---

## 5.8 Language / Framework Registry

`packages/core/src/languages/`：

```
configs/
├── typescript.ts → { id: "typescript", extensions: [".ts", ".tsx"], treeSitter: {...} }
├── python.ts
├── go.ts
├── rust.ts
├── java.ts
├── csharp.ts
├── ruby.ts
├── php.ts
├── c.ts
├── cpp.ts
├── shell.ts → { id: "shell", extensions: [".sh", ".bash"] }   ← 无 treeSitter，走 ShellParser
├── markdown.ts
├── yaml.ts
├── json.ts
├── toml.ts
├── env.ts
├── dockerfile.ts
├── sql.ts
├── graphql.ts
├── protobuf.ts
├── terraform.ts
├── makefile.ts
└── ... 共 41 个

frameworks/
├── react.ts / vue.ts / svelte.ts / angular.ts
├── express.ts / nestjs.ts / fastify.ts
├── django.ts / flask.ts / fastapi.ts
└── ... 共 11 个
```

每个 config 是 Zod 验证过的对象：

```ts
interface LanguageConfig {
  id: string;
  name: string;
  extensions: string[];
  treeSitter?: { wasmPackage: string; wasmFile: string };
  filePatterns?: { glob: string }[];   // 用于 Dockerfile / Makefile 这种无扩展名文件
}
```

`LanguageRegistry.getForFile(path)` 按 extension → filePatterns（glob）顺序匹配，找到对应 config。`PluginRegistry.getPluginForFile()` 进一步把 config.id 映射到具体插件。

---

## 5.9 性能数据（参考）

在 i7-13700H + Node 22 + 中型仓库（cc-switch，~600 文件）实测：

| 步骤 | 耗时 |
|------|------|
| TreeSitterPlugin.init() (10 个 grammar 并行加载) | ~600 ms |
| 单文件 analyzeFile (TS, ~200 行) | ~5–15 ms |
| 单文件 analyzeFile (Python, ~150 行) | ~3–10 ms |
| Dockerfile / SQL / Markdown parser | ~1–3 ms |
| 600 文件全量提取（含 init） | ~12 s |

LLM Phase 2 是耗时大头（每 batch ~30–60 s × 5 并发 ~ 5–10 min for 600 文件），脚本提取在总时长中占比 < 5%。

---

## 5.10 设计哲学小结

1. **「能算的全算清」**：tree-sitter + parser 把 import / function / table / port 等结构信息确定性提取，不让 LLM 数数。
2. **统一的 `AnalyzerPlugin` 接口**：tree-sitter 与非代码 parser 一视同仁，`PluginRegistry` 用同一套调度。
3. **Graceful degradation**：grammar 加载失败 → 返回空结构；parser 抛异常 → 返回基本 metrics；LLM 在 prompt 中得知降级并补做。
4. **WASM 优先**：跨平台、跨 Node 版本、可被 dashboard 复用。
5. **预算优先级**：`importMap` 由 project-scanner 全局预算，extract-structure.mjs 优先采用，避免局部视角错判。
6. **充分注释「不做什么」**：每个 parser 文件头都明确写出 limitations，方便后续维护与边界讨论。

下一篇：[`06-incremental-update.md`](./06-incremental-update.md) 解析指纹机制如何让增量更新成为可能。
