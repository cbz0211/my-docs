# 实践课2：组织建仓与源码分析 bingzhu chen

> 小组仓库：https://github.com/star091221/pi-hunnu-2026  
> 实际 clone 地址：https://github.com/star091221/pi-hunnu-2026.git  
> 分析分支：`main`  
> 分析提交：`c3cc91632d0a1950fb122605b190233f2aa0006e`  
> 本人重点分析模块：`coding-agent`、`durable`、`env`，并核对全仓构建链。

## 一、源码获取

### 1.1 小组组织仓库核对

通过 GitHub API 核对：

- Owner `star091221` 的类型为 **Organization**；
- 仓库 `star091221/pi-hunnu-2026` 为公开仓库；
- 该仓库是 `hunnuOpenSourceSoftware2026/pi-hunnu-2026` 的 fork；
- 默认分支为 `main`；
- `main` 当前提交为 `c3cc91632d0a1950fb122605b190233f2aa0006e`。

组织仓库页面截图：

![小组组织仓库 star091221/pi-hunnu-2026](lab2-evidence/00-organization-repo.png)

### 1.2 本地源码获取记录

网络恢复后，已执行标准 `git clone`，并进入生成的仓库目录核对：

```powershell
cd C:\Users\lenovo\WorkBuddy\2026-11-26-14-53-54
git clone --branch main https://github.com/star091221/pi-hunnu-2026.git pi-hunnu-2026-git
cd pi-hunnu-2026-git
Get-Location
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
```

本地仓库再次回读结果：

| 检查项 | 实际结果 |
|---|---|
| 当前目录 | `C:\Users\lenovo\WorkBuddy\2026-11-26-14-53-54\pi-hunnu-2026-git` |
| `origin`（fetch / push） | `https://github.com/star091221/pi-hunnu-2026.git` |
| 当前分支 | `main` |
| HEAD | `c3cc91632d0a1950fb122605b190233f2aa0006e` |
| 工作区状态 | 干净，`git status --short` 无输出 |
| 目录树 SHA | `e2880b178f119082bd4cd5e7ded30dcd546f5662` |

完整提交编号以本地 `git rev-parse HEAD` 的文本回读为准。该目录树与此前用于源码分析的 codeload 同提交源码包一致，因此下文分析仍然适用。

**S1：clone 与仓库信息截图**

![S1 当前目录、origin、main 分支、完整提交编号与干净状态](lab2-evidence/S1-clone-success.png)

**本地源码目录截图**

![pi-hunnu-2026-git 本地源码目录](lab2-evidence/S1-source-directory.png)

此前网络阻塞期间，曾先从 codeload 下载同一提交的源码包开展分析：

```text
https://codeload.github.com/star091221/pi-hunnu-2026/tar.gz/c3cc91632d0a1950fb122605b190233f2aa0006e
```

源码信息文本证据：`lab2-evidence/01-source-info.txt`。

### 1.3 首次 S1 截图问题记录

首次截图时当前目录是 `C:\Users\lenovo\WorkBuddy`，尚未进入 clone 生成的仓库，因此 Git 命令报 `fatal: not a git repository`；`dir` 列出的也是外层日期目录。两张图归档为问题记录，**不作为 S1 通过证据**。随后已重新完成标准 clone，并以本节的有效截图替换。

![首次尝试：在外层 WorkBuddy 目录执行 Git 命令](lab2-evidence/S1-attempt-wrong-directory.png)

![首次尝试：查看外层 WorkBuddy 目录](lab2-evidence/S1-attempt-parent-directory.png)

## 二、构建体系总览

### 2.1 根目录构建

根目录是 npm workspaces 单仓。`package.json` 的 `workspaces` 包含 `packages/*`、`apps/*` 以及若干示例 workspace，但根 `build` 脚本**没有使用** `npm run build --workspaces`，而是一条手工串行命令链：

```text
telemetry → schema → chord → tui → codemode → mcp
→ ai → durable → env → agent → coding-agent
```

证据：`package.json` 的 `scripts.build`。

这条命令链的特点：

1. 每次 `cd packages/<name> && npm run build` 读取该包的 `package.json`。
2. 前一个包失败时，`&&` 会终止整个构建。
3. 不包含 `evals`、`apps/p2`、`apps/p3` 和示例 workspace。
4. 不执行测试、lint 或根目录 `tsc --noEmit`。
5. 没有 TypeScript `references`、`composite` 或 `.tsbuildinfo` 增量缓存；顺序由根脚本人工维护。

### 2.2 子模块公共构建配置

大多数子模块执行：

```bash
tsc -p tsconfig.build.json
```

其 `tsconfig.build.json` 继承根目录 `tsconfig.base.json`。公共配置包括：

- `target: ES2024`
- `module/moduleResolution: Node16`（`ai` 为 `NodeNext`）
- `strict: true`
- `declaration: true`
- `declarationMap: true`
- `sourceMap: true`
- `inlineSources: true`
- `rewriteRelativeImportExtensions: true`

因此常规包会生成 `.js`、`.d.ts`、`.js.map`、`.d.ts.map`，输出到各自 `dist/`。

## 三、模块分析表

> 直接内部依赖只统计本仓库 workspace 包在 `package.json` 的 `dependencies` 中声明的依赖；`devDependencies`、`optionalDependencies`、`peerDependencies` 单独说明。11 个目标模块之间没有内部开发依赖、可选依赖或 peer 依赖。

| 模块 | 代码主要实现什么功能 | 本模块 build 执行什么、生成什么 | 直接依赖哪些内部模块 | 依据文件或代码位置 |
|---|---|---|---|---|
| `telemetry` | 与厂商无关的遥测契约和工具：Span、Metric、传播 carrier、内存实现、trace 渲染、adapter 一致性测试 | `tsc -p tsconfig.build.json`；生成 `dist/` 下 JS、声明和 source map | 无 | `packages/telemetry/package.json`；`src/index.ts`；`src/memory.ts`；`src/render.ts` |
| `schema` | 无运行时依赖的 JSON Schema builder、编译与校验，支持 Draft 2020-12/7、类型推断、错误路径和可选 coerce | `tsc -p tsconfig.build.json`；生成 `dist/`，含 `index` 和 `formats` 入口 | 无 | `packages/schema/package.json`；`src/builders.ts`；`src/validator.ts`；`src/compiler.ts` |
| `chord` | 跨进程对象运行时和应用框架：contract、facet、host、link、文档/事务/持久化、SQLite、HTTP/Worker/插件与 telemetry | `tsc -p tsconfig.build.json`；生成 `dist/` 的 JS、声明和 source map；不执行运行时插件 esbuild | `schema`、`telemetry` | `packages/chord/package.json`；`src/host/host.ts`；`src/contracts/declare.ts`；`src/telemetry.ts` |
| `tui` | 终端 UI 框架：差分渲染、主/备屏、组件、焦点、overlay、键鼠、ANSI/颜色、Markdown、自动补全、图片显示 | `tsc -p tsconfig.build.json`；生成 `dist/`；native addon 由独立 `build:native:*` 脚本处理 | 无 | `packages/tui/package.json`；`src/tui.ts`；`src/tui-main-screen.ts`；`src/components/editor.ts` |
| `codemode` | 模型生成 JavaScript 的 QuickJS/WASM 沙箱，支持 worker/远程/内联执行、工具调用、超时、内存限制和确定性模式 | `tsc -p tsconfig.build.json`；生成 `dist/`；不打包 QuickJS WASM | 无 | `packages/codemode/package.json`；`src/runtime/execution.ts`；`src/runtime/vm.ts`；`src/declarations.ts` |
| `mcp` | 独立 MCP 客户端：JSON-RPC、stdio/pipe/Streamable HTTP、tools/resources、OAuth、PKCE、token refresh | `tsc -p tsconfig.build.json`；生成 `dist/`，含 `oauth`、`testing` 入口 | 无 | `packages/mcp/package.json`；`src/client.ts`；`src/transports/streamable-http.ts`；`src/oauth/flow.ts` |
| `ai` | 统一 LLM 访问层：多 Provider 类型与适配、认证、流式事件、工具调用、usage/cost、模型目录、图片与分类模型 | `npm run generate-models && npm run build:offline`；先请求模型目录源并生成源码，再校验数据、`tsc` 编译、复制运行时 JSON；生成 `dist/` 和生成后的模型数据源码 | `schema`、`telemetry` | `packages/ai/package.json`；`catalog/generate.ts`；`scripts/check-model-data.ts`；`src/models.ts`；`src/utils/validation.ts` |
| `durable` | 持久化 Agent Harness：会话/transcript/文档/任务原子存储、崩溃恢复、generation/tool/compaction 任务、hooks、Code Mode、多存储后端 | `tsc -p tsconfig.build.json`；生成 `dist/`；不打包静态资源或 native 文件 | `chord`、`ai`、`codemode`、`schema`、`telemetry` | `packages/durable/package.json`；`src/harness/harness.ts`；`src/harness/generation.ts`；`src/storage/sqlite/storage.ts` |
| `env` | Durable 的远程执行环境：Rust daemon 帧协议、SSH 部署、文件树/watch、PTY、进程管道和本地增强环境 | `tsc -p tsconfig.build.json`；只生成 `dist/` TypeScript 产物；**不编译 Rust daemon** | `chord`、`durable` | `packages/env/package.json`；`src/remote-env.ts`；`src/connection.ts`；`src/ssh.ts`；`daemon/Cargo.toml` |
| `agent` | 通用有状态 Agent 运行时：消息历史、模型流、工具循环、steering/follow-up、abort/continue、hooks 和 transport 抽象 | `tsc -p tsconfig.build.json`；生成 `dist/` | `ai`、`schema` | `packages/agent/package.json`；`src/agent.ts`；`src/agent-loop.ts`；`src/types.ts` |
| `coding-agent` | 最终 Pi CLI/SDK：TUI、print/JSON/RPC、会话管理、编码工具、模型认证、扩展、skills、MCP、Code Mode 和导出 | `npm run build:unbundled && node ../../scripts/build-coding-agent-bundle.mjs`；先 `tsc`、设置可执行位、复制主题/图片/HTML 资源，再用 esbuild 生成 `dist/bundle/` | `agent`、`ai`、`codemode`、`mcp`、`tui` | `packages/coding-agent/package.json`；`scripts/build-coding-agent-bundle.mjs`；`src/core/agent-session.ts`；`src/core/sdk.ts` |

## 四、模块层级与依赖关系图

箭头方向统一为 **使用方 → 被依赖方**，只画 `package.json` 中可核验的直接内部依赖。

```mermaid
flowchart TB
  subgraph L5["产品入口"]
    coding-agent["coding-agent<br/>Pi CLI / SDK"]
  end
  subgraph L4["Agent 编排与执行环境"]
    agent["agent<br/>通用 Agent 运行时"]
    env["env<br/>远程执行环境"]
  end
  subgraph L3["持久化 Harness"]
    durable["durable<br/>持久化 Agent Harness"]
  end
  subgraph L2["模型、运行时、协议与 UI"]
    ai["ai<br/>统一 LLM 访问层"]
    chord["chord<br/>跨进程对象运行时"]
    codemode["codemode<br/>QuickJS/WASM 沙箱"]
    mcp["mcp<br/>MCP 客户端"]
    tui["tui<br/>终端 UI 框架"]
  end
  subgraph L1["基础契约与工具"]
    telemetry["telemetry<br/>遥测契约与工具"]
    schema["schema<br/>JSON Schema 构建与校验"]
  end

  coding-agent --> agent
  coding-agent --> ai
  coding-agent --> codemode
  coding-agent --> mcp
  coding-agent --> tui
  agent --> ai
  agent --> schema
  env --> durable
  env --> chord
  durable --> chord
  durable --> ai
  durable --> codemode
  durable --> schema
  durable --> telemetry
  ai --> schema
  ai --> telemetry
  chord --> schema
  chord --> telemetry
```

可编辑图源：`LAB2-dependency.mmd`。

层级划分依据不是目录名，而是各包 `package.json` 的运行时直接依赖：

- 基础层：`telemetry`、`schema` 不依赖其他内部包；
- 服务/运行时层：`chord`、`ai` 只依赖基础层，`tui`、`codemode`、`mcp` 不依赖其他内部包；
- 持久化层：`durable` 组合 `chord`、`ai`、`codemode` 和基础契约；
- 编排/环境层：`agent` 依赖 `ai`，`env` 依赖 `durable` 与 `chord`；
- 产品层：`coding-agent` 组合 Agent、模型、UI、MCP 和 Code Mode。

## 五、三个问题回答

### 5.1 根目录与子模块中的 `npm run build` 分别读取什么配置、执行什么工作？

**根目录：**

- 读取根 `package.json` 的 `scripts.build`；
- `workspaces` 定义本地包链接范围，但根 build 脚本本身不遍历 workspace；
- 按固定顺序进入 11 个包目录，逐个执行其 `npm run build`；
- 不做拓扑排序、并行构建、测试或 lint。

**子模块：**

- 读取各自 `package.json` 的 `scripts.build`；
- 常规包执行 `tsc -p tsconfig.build.json`；
- TypeScript 读取包内 `tsconfig.build.json`，并继承根 `tsconfig.base.json`；
- 下游包可通过 `paths` 指向前置包的 `dist/*.d.ts`，例如 `durable`、`env`、`agent`、`coding-agent`；
- `ai` 额外执行模型目录生成、数据校验和 JSON 复制；
- `coding-agent` 额外执行资源复制和 esbuild bundle。

### 5.2 构建顺序和模块依赖有什么关系？相邻构建的模块是否一定互相依赖？

构建顺序与依赖关系**相关但不完全等价**。

- 有依赖的模块必须后置，例如 `chord` 依赖先构建的 `telemetry`、`schema`；`durable` 依赖先构建的 `chord`、`ai`、`codemode` 等；`coding-agent` 最后构建，因为它依赖 `agent`、`ai`、`tui`、`mcp`、`codemode`。
- 相邻模块不一定互相依赖。例如：
  - `telemetry → schema`：两者互不依赖；
  - `chord → tui`：无直接依赖；
  - `tui → codemode`、`codemode → mcp`、`mcp → ai`：均无直接依赖；
  - `env → agent`：无直接依赖。
- 当前顺序是根脚本中人工维护的契约，不是 TypeScript 自动推导的项目引用顺序。新增包或调整依赖时，需要同步修改根脚本。

### 5.3 选择一条至少三个模块的依赖路径，说明分工。

路径：

```text
coding-agent → agent → ai → schema / telemetry
```

分工：

1. `coding-agent` 面向用户，负责 CLI/TUI、会话、工具和扩展，把 Agent 运行时嵌入产品；
2. `agent` 负责有状态 Agent 循环：管理消息、调用模型流、执行工具、处理 steering/follow-up 和 hooks；
3. `ai` 负责统一模型访问：Provider 适配、认证、流式事件、usage/cost 和工具调用；
4. `schema` 提供工具参数和消息结构的 JSON Schema 校验；
5. `telemetry` 提供模型调用和 Agent 运行过程的 Span/Metric 契约。

这条路径体现了“产品入口 → Agent 编排 → 模型访问 → 基础契约”的分层。

## 六、重点分析模块记录

### 6.1 `coding-agent`

重点核对了 `package.json`、`scripts/build-coding-agent-bundle.mjs`、`src/core/agent-session.ts` 和 `src/core/sdk.ts`。结论：

- 普通 build 同时生成未打包 `dist/` 和 esbuild `dist/bundle/`；
- 发布 bin 指向 `dist/bundle/cli.js`；
- bundle 会处理懒加载 Provider、OAuth、Bedrock、图片 worker 和 codemode worker；
- `build:binary` 才生成独立二进制，不在根 build 链中。

### 6.2 `durable`

重点核对了 Harness、generation/tool/compaction 任务和存储后端。结论：

- 它是“先持久化，再发布”的实验性 Agent Harness；
- 直接组合 `chord`、`ai`、`codemode`、`schema`、`telemetry`；
- 普通 build 只编译 TypeScript，不生成存储后端或 native 资源；
- `tsconfig.build.json` 的 `paths` 明确指向 `chord` 和 `ai` 的 `dist` 声明，说明构建顺序对其类型解析有实际影响。

### 6.3 `env`

重点核对了 `RemoteExecutionEnv`、SSH 部署和 Rust daemon。结论：

- 它把 Durable 的 `ExecutionEnv` 实现为远程 daemon 客户端；
- 普通 `npm run build` 不编译 `daemon/` Rust 二进制；
- daemon 需要单独的 `cargo build --manifest-path daemon/Cargo.toml --locked`；
- 因此“TS 包构建成功”不等于“远程执行环境完整可用”。

## 七、提交检查

- [x] 已核对小组 Owner 为 Organization，仓库是课程仓库 fork；
- [x] 已记录 clone URL、分支 `main` 和完整提交编号；
- [x] 已完成 11 个模块的功能、build、直接内部依赖和代码依据分析；
- [x] 已提供 Mermaid 可读图与 `.mmd` 可编辑图源；
- [x] 已回答三个问题；
- [ ] 网络恢复后补标准 `git clone` 与 S1 终端截图；
- [ ] 将报告、图片和图源放入个人作业仓库；
- [ ] 在课程作业仓库提交 Issue，标题：`实践课2：组织建仓与源码分析 bingzhu chen`；
- [ ] Issue 正文提供个人报告链接、小组仓库链接和实际 clone 地址。
