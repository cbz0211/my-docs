# 实践课4：Pi Agent模型调用与运行流程 bingzhu chen

> 小组仓库：https://github.com/star091221/pi-hunnu-2026  
> 本地项目目录（据终端截图）：`D:\projects\pi-hunnu-2026`  
> 分支：`main`  
> 实验代号：`P4-bingzhu-chen-20261208`  
> 当前状态：源码修改、离线构建、本地启动、会话 A 与会话 B 均已完成；S3—S6 证据已归档。

## 一、任务完成情况

| 任务 | 状态 | 说明 |
|---|---|---|
| 在模型调用前加日志 | 已完成 | `agent-loop.ts` 第 412 行，`streamFunction` 上方 |
| 在工具结果写入上下文后加日志 | 已完成 | `agent-loop.ts` 第 283–285 行，`for` 循环内 |
| 重新编译 | 已完成 | 使用 `npm run build:offline`，退出码 0，生成 coding-agent bundle |
| 启动编译产物 | 已完成 | `node .\packages\coding-agent\dist\cli.js`，界面版本 v1.5.2 |
| 会话 A：直接问答 | 已完成 | TUI 记录与打印模式日志均已归档，出现一次模型请求日志 |
| 会话 B：读取文件 | 已完成 | 读取项目根目录 `practice4.txt`，返回实验代号，日志顺序完整 |

## 二、源码修改

### 2.1 模型调用前日志

位置：`packages/agent/src/agent-loop.ts`，原第 412 行附近。

```diff
+console.error("[P4] Agent 即将请求模型"); // 新增
 const response = await streamFunction(config.model, llmContext, {
```

这行日志说明 Agent 已经准备好当前上下文、模型配置和工具定义，即将进入模型调用函数。它出现在调用之前，因此**不能单独证明远程模型已经收到请求**，只能证明本地 Agent 到达了请求模型的位置。

![S1 模型调用前日志与 streamFunction](lab4-evidence/S1-model-request-log.png)

### 2.2 工具结果加入上下文后日志

位置：`packages/agent/src/agent-loop.ts`，原第 284 行附近。

```diff
 for (const result of toolResults) {
   currentContext.messages.push(result);
+  console.error("[P4] 工具结果已加入上下文"); // 新增
   newMessages.push(result);
 }
```

这行日志位于 `for` 循环内，每写入一条工具结果就打印一次。它说明工具执行结果已经进入 Agent 的对话上下文，后续模型请求可以携带这条结果继续推理。

![S2 工具结果写入上下文后的日志](lab4-evidence/S2-tool-result-log.png)

## 三、重新编译与启动

### 3.1 编译

在包含根 `package.json` 的目录执行：

```powershell
npm run build:offline
$LASTEXITCODE
```

普通 `npm run build` 会联网更新模型目录，本次因 `models.dev` 连接超时失败；仓库提供 `build:offline`，使用已校验的本地模型数据完成编译。构建结束后的实际截图为：

![S3 构建成功与退出码 0](lab4-evidence/S3-build-success.png)

最终输出包含 `Built packages\coding-agent\dist\bundle`，且 `$LASTEXITCODE` 为 `0`。

### 3.2 启动编译产物

执行：

```powershell
node .\packages\coding-agent\dist\cli.js
```

实际成功打开 Pi 交互界面，显示版本 `v1.5.2`：

![S4 启动本地编译产物](lab4-evidence/S4-local-cli-start.png)

这里使用的是 `dist/cli.js`，不是第一次实践课安装的全局 `pi`，因此运行的是本次修改后重新构建的本地代码。

## 四、会话 A：直接问答

在新会话中输入：

```text
请直接用一句话解释什么是 Git 分支。
```

实际结果：

- 是否调用工具：未调用工具；
- 按顺序出现的 `[P4]` 日志：`[P4] Agent 即将请求模型`，共 1 次；
- 进入几轮模型调用：1 轮；
- 最终回复：Git 分支是指向某个提交记录的可移动指针，可在不影响主线的情况下独立开发、修复或实验，最后合并回主干。

TUI 记录：

![S5a 会话 A 的输入与回答](lab4-evidence/S5a-session-A-tui.png)

打印模式补充日志与回答：

![S5b 会话 A 的模型请求日志](lab4-evidence/S5b-session-A.png)

## 五、会话 B：读取文件

### 5.1 准备文件

在项目根目录创建 `practice4.txt`，只写入一行实验代号：

```text
P4-bingzhu-chen-20261208
```

本次第二条指令只给文件名，不直接告诉模型代号：

```text
请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。
```

### 5.2 完整运行结果

在项目根目录存在 `practice4.txt` 的情况下，打印模式实际输出如下：

```text
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
文件中的实验代号是：`P4-bingzhu-chen-20261208`
```

![S6 会话 B 的完整日志与实验代号](lab4-evidence/S6-session-B.png)

这说明第一轮模型请求后，Agent 调用本地 `read` 工具读取文件；工具结果写入上下文后，Agent 再次请求模型，模型根据文件内容生成最终回答。本次会话共发生 2 次模型请求、1 次工具结果写入。

## 六、运行流程分析

### 6.1 两次会话的预期差异

- **会话 A 是直接问答**：如果模型不调用工具，通常只到达一次模型调用位置，因此预期出现一条 `[P4] Agent 即将请求模型`，不出现工具结果日志。
- **会话 B 需要读取文件**：第一轮模型先产生 `read` 工具调用；Agent 执行工具后，把文件内容作为工具结果写入上下文；第二轮模型请求携带该工具结果，再生成最终回答。因此典型顺序是“请求模型 → 工具结果加入上下文 → 再次请求模型”。

最终记录必须以本人终端实际输出为准；如果模型没有按预期调用工具，或调用多次工具，应按实际次数记录。

### 6.2 谁实际读取了文件

`read` 工具由 `coding-agent` 一侧提供并执行。模型服务本身不能直接访问本机文件；模型只负责根据工具定义发出工具调用请求，真正的文件读取由本地 Agent 运行时完成，再把读到的内容作为工具结果消息返回给后续模型请求。

### 6.3 下一轮模型请求多带了什么

下一轮请求多带了工具结果消息，其中包含 `practice4.txt` 的文件内容，也就是实验代号 `P4-bingzhu-chen-20261208`。这条结果与之前的用户消息、模型发出的工具调用一起构成新的对话上下文，模型据此生成最终回答。

### 6.4 模块调用图

```mermaid
flowchart LR
    U["用户"] -->|输入指令| C["coding-agent<br/>CLI / 会话管理 / read 工具"]
    C -->|Agent 配置与消息上下文| A["agent<br/>Agent 循环"]
    A -->|模型、消息、工具定义| AI["ai<br/>streamFunction / Provider 适配"]
    AI -->|API 请求| R["远程模型服务"]
    R -->|流式响应：文本或工具调用| AI
    AI -->|流式事件| A
    A -->|执行工具调用| C
    C -->|工具结果消息| A
    A -->|把工具结果写入上下文并继续循环| A
    A -->|最终回复| C
    C -->|显示回复| U
```

可编辑图源：`LAB4-flow.mmd`。

图中的职责边界：

1. `coding-agent`：面向用户的 CLI、会话管理、工具注册与执行，负责显示最终回复。
2. `agent`：维护对话上下文和 Agent 循环，决定何时请求模型、何时执行工具、何时把工具结果写回上下文。
3. `ai`：封装 `streamFunction` 和不同 Provider 的请求/流式响应适配。
4. 远程模型服务：接收模型请求，返回文本或工具调用，不直接读取本机文件。

## 七、提交前待补清单

- [x] S1：模型调用前日志；
- [x] S2：工具结果加入上下文日志；
- [x] S3：构建结束、返回命令提示符、`$LASTEXITCODE=0`；
- [x] S4：`node .\packages\coding-agent\dist\cli.js` 启动成功；
- [x] S5：会话 A 输入、回复、日志；
- [x] S6：会话 B 输入、read 记录、实验代号、回复、完整日志；
- [x] 将 `practice-04.md` 与截图提交到个人仓库（提交 `f1700ff`）；
- [ ] 创建 Issue：`实践课4：Pi Agent模型调用与运行流程 bingzhu chen`，正文附个人报告链接和小组仓库链接。
