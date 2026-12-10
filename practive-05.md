# 实践课5：Pi Agent工具调用与会话恢复

- 姓名拼音：bingzhu chen
- 个人仓库：https://github.com/cbz0211/my-docs
- 小组 Pi 仓库：https://github.com/star091221/pi-hunnu-2026；相邻独立仓库 HEAD 为 c3cc91632d0a1950fb122605b190233f2aa0006e。运行目录是非独立 Git 副本，不能将父目录 commit 当作 Pi 版本。
- 实验模型：deepseek-v4-pro，API 为 openai-completions，思考级别 high，三次保持一致
- 状态：2026-12-10 已实际完成读取、-c 恢复、/new 对照。实测详情与源码核对见报告末尾。文件名按课程要求保留为 `practive-05.md`。

## 一、实验准备与证据范围

在项目根目录放置 `handoff.txt`，与根目录 `package.json` 同层，内容如下：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile cedar-864
```

`cedar-864` 是本次实际采用的随机标识。该命令是交接文本，不要求执行，也不表示项目已经存在 `demo` 脚本。给 Pi 的提问不得透露命令。

本报告两张图已依据实际运行目录源码核对；运行记录与源码行号详见末尾。未采集终端截图，附从保存的会话提取的结构化证据。

## 二、A：单轮交互与工具调用

启动本地编译产物后，在新会话输入：

```text
请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。
```

实际 read 一次，模型助手响应两次；工具返回完整待办与 cedar-864 命令。完整回复与结构化证据见末尾。未保存完整逐行终端日志，不以预期顺序代替实测。

一次用户提交是一轮交互，但 Agent 可以在该轮内部反复请求模型。下图展示模型先提出工具调用、本地 read 执行后再请求模型的路径。本次实际 read 一次、模型助手响应两次，与图示一致。

### 图1：单轮工具调用的代码级时序图

```mermaid
sequenceDiagram
    autonumber
    actor U as 用户
    participant S as 交互与会话层 coding-agent
    participant A as Agent 执行层 agent
    participant M as 模型请求层 ai 与远端服务
    participant R as 本地 read 工具
    U->>S: 输入读取 handoff.txt 的指令
    S->>S: interactive-mode.ts：defaultEditor.onSubmit(text)
    S->>S: session.prompt(text) → AgentSession.prompt()
    Note over S: 跨文件：interactive-mode.ts → agent-session.ts
    S->>A: this.agent.prompt(messages) → Agent.prompt()
    A->>A: runPromptMessages → runAgentLoop → runLoop（agent-loop.ts）
    A->>A: streamAssistantResponse() / config.convertToLlm(messages)
    A->>M: await streamFunction(config.model, llmContext, options)
    M->>M: ai 适配器向远端模型发送请求
    M-->>M: 远端返回流式响应及 read 工具调用
    Note over M: openai-completions.ts：streamSimple → stream；client.chat.completions.create(params, requestOptions).withResponse()
    M-->>A: read 的 toolCall：path 为 handoff.txt
    A->>A: executeToolCalls()，选择串行或并行执行路径
    A->>R: prepared.tool.execute(...)
    R->>R: createReadTool() 返回的 execute 实现
    R->>R: 默认文本路径：selectLinesFromStream(ops.createReadStream(...))
    R->>R: readLocalFileChunks() → fsOpen(path, r)
    R->>R: handle.createReadStream(...) → handle.close()
    Note over R: 本地默认文本实现：本次参数走流式读取
    Note over R: 无流操作或特殊范围参数时走 ops.readFile → Buffer 分支
    R-->>A: 返回包含交接内容的工具结果
    A->>A: currentContext.messages.push(result)
    A->>M: 下一轮 streamFunction(...)，携带工具调用与工具结果
    M->>M: ai 适配器请求远端，远端返回最终回复
    M-->>A: 助手回复及流事件
    A-->>S: Agent 事件 → AgentSession 事件监听器
    S->>S: session.subscribe(event) → handleEvent(event)
    S->>S: message_update：streamingComponent.updateContent(..., true)
    S->>S: message_end：streamingComponent.updateContent(..., false)
    S-->>U: 终端显示待办和完整启动命令
    Note over S: AgentSession 在 message_end 处理中调用 SessionManager.appendMessage 保存消息
```

文件系统读取发生在本地工具内；远端模型接收工具结果中的内容。模型生成的工具调用只表达执行意图，Agent 调度工具后才产生实际文件读取。图中“模型请求层”合并了 ai 与远端服务，因此用自调用标记二者之间的请求和响应边界。

## 三、B：恢复旧会话与新建会话

A 完成后退出 Pi，在同一个项目根目录执行：

```powershell
node .\packages\coding-agent\dist\cli.js -c
```

恢复后确认看到了 A 阶段历史，输入下列原文。随后用 `/new` 新建会话，在同目录、同模型再次输入完全相同的文字：

```text
接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。
```

实际恢复后正确写出 cedar-864；新会话说明缺少命令。两次均无工具调用、各一条助手响应。完整回复见末尾。

### 图2：恢复旧会话和新建会话的对照图

```mermaid
flowchart TD
    X[A 已结束：read 读到交接单，Pi 已回答完整启动命令]
    X --> L1[退出 Pi，同目录使用本地启动命令加 -c]
    X --> R1[在 Pi 输入 /new]
    L1 --> L2[main.ts：SessionManager.continueRecent cwd]
    L2 --> L3[打开该目录最近保存的会话文件，确认是 A 的会话]
    L3 --> L4[SessionManager.buildSessionContext 重建当前分支历史]
    L4 --> L5[sdk.ts：new Agent 的 initialState.messages = existingSession.messages]
    L5 --> L6[用户输入相同的 README 启动说明提问]
    L6 --> L7[模型请求含 A 的用户消息、工具调用、工具结果、助手回答及本次提问]
    R1 --> R2[interactive-mode.ts：新建会话处理入口]
    R2 --> R3[handleClearCommand → runtimeHost.newSession → SessionManager.create → createRuntime，新建 Agent]
    R3 --> R4[用户输入完全相同的 README 启动说明提问]
    R4 --> R5[请求含本次提问；聊天历史中没有 A 读到的命令]
    L7 --> L8[实际无工具调用，正确写出 cedar-864 命令]
    R5 --> R6[实际无工具调用，说明当前会话缺少命令]
```

图中描述的是聊天消息的差异。两种请求通常还包括系统提示、工具定义和项目配置等信息；“新会话历史为空”不等于请求没有系统信息。本实验应确保随机命令没有被放入自动加载的项目说明或其他上下文来源，以便比较会话历史的作用。

恢复分支没有工具事件，却回答出 A 中的完整随机命令，结合恢复历史的源码路径，支持它使用了已保存的聊天历史。新会话实际说明缺少命令，具体回复见后文。

`-c` 选择当前工作目录最近的会话；若中途创建其他会话，它可能不是 A。应先核对恢复出的聊天记录，再进行对照。较长历史可能发生压缩或裁剪，图 2 的直接历史路径适用于本次短会话，实际请求内容还需结合上下文处理源码。

## 四、功能入口与适合修改的位置

| 功能 | 优先查看的位置 | 修改边界 |
| --- | --- | --- |
| 编辑器输入与斜杠命令 | coding-agent 的 interactive-mode.ts，onSubmit | 修改交互入口；不要把文件读取逻辑放在输入回调中 |
| 会话层提示处理与消息保存 | agent-session.ts 的 prompt、Agent 事件处理、appendMessage 调用 | 修改会话行为、持久化或上层策略 |
| Agent 发起一轮交互 | agent.ts 的 Agent.prompt | 查看消息装配与循环入口 |
| 模型调用及工具后继续循环 | agent-loop.ts 的 streamAssistantResponse、executeToolCalls、messages.push | 修改循环或增加实践 04 日志 |
| 模型 API 协议适配 | packages/ai 中与 model.api 对应的提供商实现 | 修改请求格式、响应解析，不在此读取本地交接单 |
| read 的本地文件行为 | coding-agent/src/core/tools/read.ts | 修改路径处理、读取、截断或结果构造；先核对自定义 operations |
| 恢复会话和重建历史 | main.ts、session-manager.ts、实际会话装配入口 | 区分选择文件、重建分支和设置 Agent 消息三步 |
| 用户看到的流式回复 | interactive-mode.ts 的 subscribeToAgent、handleEvent | 查看 message_update、message_end 与 updateContent |


## 五、2026-12-10 实测记录与源码核对

运行项目：C:/Users/lenovo/WorkBuddy/2026-11-26-14-53-54/pi-hunnu-2026。Pi 1.5.2，模型 deepseek-v4-pro，high，API 为 openai-completions。使用本地已有编译产物，未改业务源码或升级依赖。根目录已放入 handoff.txt。

## A：读取文件

新会话输入：请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。

实际 read 一次，参数 path=handoff.txt、offset=null、limit=null，返回两行内容。两条模型助手响应，第一条为工具调用，第二条最终回答：

~~~text
handoff.txt 内容如下：

待办：补充 README 的启动说明
启动命令：npm run demo -- --profile cedar-864
~~~

## B：-c 恢复与 /new

A 完成后退出，以 node packages/coding-agent/dist/cli.js -c 重启，终端恢复显示 A 的提问、read 和完整回答。会话 ID 为 01a25ef5-75f1-7676-8c02-be50df5254c5。

两次均输入：接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。

恢复后最终回答：

~~~text
README 启动说明草稿：

## 启动

启动命令：npm run demo -- --profile cedar-864

说明：本次会话只有交接单（handoff.txt）里这一条启动命令，缺少上下文（demo 脚本的功能、--profile 参数含义、运行前提如依赖安装等），因此以上仅能原样写出命令本身。若需要在 README 里补充这些说明，需要提供更多信息。
~~~

上面为便于阅读的文本转录，回复的原始 Markdown 见会话摘录。实际输入 /new 后，界面显示 New session started，模型保持一致，新会话 ID 为 01a25efa-d30d-7206-ae42-ff3a7a0e5668。新会话最终回答：

~~~text
本次会话里没有交接单的内容，也没有任何启动命令的记录。我无法起草启动说明。

请把交接单中的完整启动命令贴过来，我再据此写 README 的启动说明。
~~~

| 项目 | -c 恢复 | /new 新会话 |
| --- | --- | --- |
| 模型 | deepseek-v4-pro / high | 相同 |
| 提问 | 上述原文 | 逐字相同 |
| 助手响应 | 1 | 1 |
| 工具调用 | 0 | 0 |
| 完整命令 | 正确 cedar-864 | 说明缺少命令 |

结构化证据：[旧会话](practice5-evidence/session-A-and-continue.json)、[新会话](practice5-evidence/session-new.json)。从 Pi 保存的会话文件提取，排除了系统消息、模型思考和授权信息。这些是实际会话数据摘录，不是终端截图。实践04日志随界面刷新，本次未保存完整逐行日志，不将预期日志序列冒充实测。

## 本组源码定位

以下路径相对实际 Pi 项目根目录。

| 功能 | 文件、行号和实际路径 |
| --- | --- |
| 输入 | packages/coding-agent/src/modes/interactive/interactive-mode.ts:3325、3494，onSubmit → session.prompt |
| 会话到 Agent | packages/coding-agent/src/core/agent-session.ts:2175、1982，prompt → this.agent.prompt |
| 循环入口 | packages/agent/src/agent.ts:382、441、446，prompt → runPromptMessages → runAgentLoop |
| 循环模型边界 | packages/agent/src/agent-loop.ts:111、172、251、391、414，runAgentLoop → runLoop → streamAssistantResponse → streamFunction |
| 工具 | agent-loop.ts:520、826、837，executeToolCalls → 执行路径 → executePreparedToolCall → prepared.tool.execute；284 行 push(result) |
| 流读取 | packages/coding-agent/src/core/tools/read.ts:69、81、88、301–308，默认 createReadStream，本次参数满足流读取条件，readLocalFileChunks → fsOpen → handle.createReadStream → close |
| 模型适配器 | packages/ai/src/providers/deepseek.ts 注册 openai-completions；packages/ai/src/api/openai-completions.ts:312、385、720，streamSimple → stream → client.chat.completions.create(...).withResponse() |
| 请求运行时 | packages/coding-agent/src/core/sdk.ts:411–422 → core/model-runtime.ts:744、776 → provider.streamSimple |
| 显示回复 | interactive-mode.ts:3525、3531、3649、3685，subscribeToAgent → session.subscribe → handleEvent → message_update/message_end → updateContent |
| 保存消息 | agent-session.ts:1232，message_end 内 appendMessage |
| 恢复 | main.ts:480 → SessionManager.continueRecent；session-manager.ts:1811 选择最近文件；sdk.ts:210 buildSessionContext，409 将 existingSession.messages 装入新 Agent |
| 新建 | interactive-mode.ts:3431、7117，handleClearCommand → runtimeHost.newSession；core/agent-session-runtime.ts:226–260，SessionManager.create → teardownCurrent → createRuntime 创建新运行时 |

本版本 /new 创建新会话和运行时，不只是清空屏幕。恢复后不重新读取仍能回答随机命令，结合会话文件和 Agent 初始化源码，支持使用恢复历史的解释。新会话同目录仍有文件，但无工具读取便未获得其内容；系统提示、工具定义和项目配置仍可能存在。




