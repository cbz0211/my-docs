# 实践课3：Pi Agent源码安装与编译 bingzhu chen

> 小组仓库：https://github.com/star091221/pi-hunnu-2026  
> 实际 clone 地址：https://github.com/star091221/pi-hunnu-2026.git  
> 早期源码目录（据终端截图）：`D:\projects\pi-hunnu-2026`  
> 当前构建目录：`C:\Users\lenovo\WorkBuddy\2026-11-26-14-53-54\pi-hunnu-2026-git`  
> 分析分支：`main`  
> 本报告根据实际终端截图整理；任务五已构建成功，任务六已完成本地源码会话。

## 一、任务完成情况

| 任务 | 当前状态 | 证据或待补内容 |
|---|---|---|
| 1 检查并准备 Node.js、npm、Git | 已完成 | Node.js v24.22.3、npm 11.19.1、Git 2.51.1.windows.1 |
| 2 下载课程仓库源码 | 已完成 | 当前 C 盘仓库的 origin、main、完整 HEAD 与干净状态已截图 |
| 3 阅读安装与构建配置 | 已完成 | 已截取根 `package.json` 的 `engines.node` 与 `scripts.build` |
| 4 安装项目依赖 | 已完成两轮真实安装 | Node 22 出现 EBADENGINE 与漏洞警告；Node 24 重装成功，输出 `found 0 vulnerabilities` |
| 5 本地编译与产物验证 | 已完成 | 构建退出码 0，入口检查 True，本地产物版本 1.5.2 |
| 6 启动本地源码并会话 | 已完成 | `pi-test.bat` 启动本地源码，版本 1.5.2，已收到模型回复 |

## 二、任务一：检查并准备开发工具

### 2.1 初始环境

最初终端显示 Node.js 为 `v22.23.2`，项目目录为 `D:\projects\pi-hunnu-2026`，Git 分支提示为 `main`。

![初始 Node.js 版本](lab3-evidence/S1-node22-before.png)

该版本满足仓库根 `package.json` 的 `engines.node: >=22.19.0`，但后续安装日志显示，依赖 `@earendil-works/gondolin@0.12.0` 要求 Node.js `>=23.6.0`。这说明根项目的最低版本不等于每个依赖都支持该版本。

### 2.2 切换到 Node.js 24 LTS

本机已经安装并配置 fnm，因此使用 fnm 切换，而不是重复安装 Node.js：

```powershell
fnm --version
fnm install 24
fnm use 24
fnm default 24
node -v
npm -v
```

实际切换结果为：

- Node.js：`v24.22.3`
- npm：`11.19.1`

![fnm 安装并切换 Node.js 24](lab3-evidence/S1-node24-switch.png)

`fnm install 24` 下载 24 系列，`fnm use 24` 切换当前终端，`fnm default 24` 设置默认版本。npm 使用 Node.js 官方发行版附带的版本，没有为了对齐教师截图而单独安装固定 npm 版本。

补充执行 `git --version`，实际输出为 `git version 2.51.1.windows.1`。

![S1 Git 版本与仓库来源信息](lab3-evidence/S1-S2-git-and-build.png)

## 三、任务二：下载课程仓库源码

本次使用第二次实践课已下载的小组组织仓库。早期截图中的终端提示符显示 `D:\projects\pi-hunnu-2026` 和 `main`；该目录后来无法访问，因此已改用实践课 2 克隆的同仓库目录 `C:\Users\lenovo\WorkBuddy\2026-11-26-14-53-54\pi-hunnu-2026-git` 继续安装和构建。为满足作业的源码来源核验要求，仍需在当前仓库根目录执行并截图：

```powershell
Get-Location
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
```

实际输出：

```text
当前目录：C:\Users\lenovo\WorkBuddy\2026-11-26-14-53-54\pi-hunnu-2026-git
origin  https://github.com/star091221/pi-hunnu-2026.git (fetch)
origin  https://github.com/star091221/pi-hunnu-2026.git (push)
main
c3cc91632d0a1950fb122605b190233f2aa0006e
```

`git status --short` 无输出，说明工作区干净。

![S2 当前目录、origin、main、完整提交编号与状态](lab3-evidence/S1-S2-git-and-build.png)

## 四、任务三：阅读安装与编译配置

### 4.1 Node.js 版本要求的来源

版本要求在仓库根目录 `package.json` 的 `engines` 字段中：

```json
"engines": {
  "node": ">=22.19.0"
}
```

这是根项目声明的最低 Node.js 版本，不是教师根据某张截图推测的版本，也不是本次使用 Node.js 24 的原因本身。本次升级到 Node.js 24 的直接原因是安装日志中有依赖要求 `>=23.6.0`。

### 4.2 `npm run build` 从哪里读取命令

`npm run build` 从当前目录的 `package.json` 的 `scripts.build` 字段读取命令。本仓库根脚本依次进入 11 个子包并执行各自的 `npm run build`：

```text
telemetry → schema → chord → tui → codemode → mcp
→ ai → durable → env → agent → coding-agent
```

命令之间使用 `&&`，前一个子包构建失败时后续步骤不会继续。因此它不是 npm 对所有项目统一执行的固定编译流程，而是本项目自己定义的构建链。

仓库使用 npm workspaces 管理多个包，根 `package.json` 中包含 `packages/*`、`apps/*` 以及若干示例 workspace。依赖应从根目录统一安装，不应再给每个子包分别创建锁定文件。

CLI 包 `packages/coding-agent/package.json` 的 `bin.pi` 指向 `dist/bundle/cli.js`，这是后面验证构建产物入口的依据。

`scripts.build` 已经在实际终端中显示：

![S3a scripts.build 定义](lab3-evidence/S1-S2-git-and-build.png)

`engines.node` 位于同一文件第 69–70 行，实际截图如下：

![S3b engines.node 定义](lab3-evidence/S3b-engines-node.png)

两张截图共同证明：根项目要求 Node.js `>=22.19.0`，根构建命令依次调用 11 个子包的构建脚本。

## 五、任务四：安装项目依赖

### 5.1 Node.js 22 下的首次安装

执行：

```powershell
npm install --ignore-scripts
```

输出显示：

- `@earendil-works/gondolin@0.12.0` 要求 Node.js `>=23.6.0`，当前为 `v22.23.2`，触发 `EBADENGINE`；
- `node-domexception@1.0.0` 与 `prebuild-install@7.1.3` 被标记为 deprecated；
- 安装汇总为 `added 320 packages, and audited 341 packages in 2m`；
- 审计报告 `14 vulnerabilities (2 low, 4 moderate, 7 high, 1 critical)`。

![Node.js 22 安装警告与漏洞审计](lab3-evidence/S4-node22-install-warnings.png)

这里没有执行 `npm audit fix --force`，因为它可能改变课程使用的依赖版本，引入破坏性变化。`deprecated` 只表示包已弃用或不再维护，不等同于安装失败；`EBADENGINE` 则确实说明当前 Node.js 不满足某个依赖的版本要求。

### 5.2 切换到 Node.js 24 后重新安装

切换 Node.js 24 后重新执行同一条命令，输出为：

- `added 333 packages, and audited 356 packages in 1m`；
- 仍有 `prebuild-install@7.1.3` 和 `node-domexception@1.0.0` 的弃用提示；
- `found 0 vulnerabilities`。

![Node.js 24 重新安装结果](lab3-evidence/S4-node24-install-success.png)

本轮输出没有显示导致安装失败的错误。`found 0 vulnerabilities` 只表示本次依赖树审计没有报告已知漏洞，不代表构建已经成功。由于分支和依赖内容可能变化，也不能把两轮结果直接解释为“仅升级 Node.js 就消除了所有漏洞”。

### 5.3 安装命令的作用

`npm install --ignore-scripts` 根据根 `package.json` 和 `package-lock.json` 解析、下载并安装依赖，在本地建立 `node_modules` 并关联 workspace 中的本地包。`--ignore-scripts` 跳过安装阶段的 `postinstall`、`prepare` 等生命周期脚本，但不影响之后主动执行 `npm run build`。命令没有 `-g`，因此安装的是项目依赖，不会把本地源码自动替换成全局 `pi` 命令。

## 六、任务五：本地编译与构建产物验证

### 6.1 首次构建过程

在仓库根目录执行：

```powershell
npm run build
```

构建过程中，根构建链依次进入多个子包并执行各自的 TypeScript 构建；`@earendil-works/pi-ai` 执行：

```text
npm run generate-models && npm run build:offline
```

![构建进行到 AI 包](lab3-evidence/S5-build-in-progress.png)

首次构建中的模型目录生成是获取模型名称、能力等配置数据，不是下载大模型权重。

### 6.2 构建完成与产物验证

构建结束后，在同一终端继续执行：

```powershell
$LASTEXITCODE
Test-Path .\packages\coding-agent\dist\bundle\cli.js
node .\packages\coding-agent\dist\bundle\cli.js --version
```

实际结果：

1. 构建最后输出 `Built packages/coding-agent/dist/bundle (84 files, 9.4 MiB)`；
2. `$LASTEXITCODE` 为 `0`；
3. `Test-Path` 输出 `True`；
4. 本地入口输出版本 `1.5.2`。

![S5 构建成功、退出码0、入口存在与版本输出](lab3-evidence/S5-build-success.png)

四项证据表明本次根构建成功，并生成了可运行的本地 CLI 产物。该入口来自 `packages/coding-agent/package.json` 的 `bin.pi: dist/bundle/cli.js` 配置。

### 6.3 后续重新构建

首次构建成功且模型目录数据仍有效时，可使用：

```powershell
npm run build:offline
```

它仍会重新编译相关包，但复用已有模型目录数据；不能替代首次安装或首次数据初始化。若提示数据缺失或过期，应恢复网络后重新执行 `npm run build`，或按错误提示补齐数据。

## 七、任务六：启动本地源码并完成一次会话

### 7.1 为什么使用 `pi-test.bat`

验证本地源码应使用：

```powershell
.\pi-test.bat --version
.\pi-test.bat
```

`pi-test.bat` 名称虽然包含 `test`，但它是运行本地源码的入口，不是执行整个项目测试套件。当前脚本调用 `pi-test.ps1`，由 Node.js 加载源码解析器并运行 `packages/coding-agent/src/cli.ts`。

直接输入 `pi` 可能启动第一次实践课安装的全局版本，不能单独证明运行的是本次下载的源码。本地源码版默认复用 `~/.pi/agent` 用户配置，因此通常无需再次登录；复用凭据不代表启动了全局安装版本。

### 7.2 会话验证

启动后发送：

```text
请用一句话说明源码和编译产物的区别。只回答问题，不修改文件。
```

需要确认收到实际模型回复。若模型调用失败，应将“本地源码程序启动成功”和“模型服务调用失败”分别记录，不能把网络、账户或模型服务问题当成编译失败。

退出后也可以运行编译产物进行比较：

```powershell
node .\packages\coding-agent\dist\bundle\cli.js
```

### 7.3 实际会话结果

通过 `pi-test.bat` 启动后，窗口标题为 `pi-hunnu-2026-git`，界面显示版本 `1.5.2`，与任务五构建产物版本一致。发送规定问题后，模型回复：

> 源码是开发者编写和维护的、人类可读的原始代码；编译产物是由编译器/构建工具转换生成的、机器可直接执行的输出（如二进制或打包后的文件），后者依赖前者且通常不可读、不便于直接修改。

![S6 本地源码启动、提示词与模型回复](lab3-evidence/S6-local-source-chat.png)

截图同时显示终端底部提示符位于 `C:\Users\lenovo\WorkBuddy\2026-11-26-14-53-54\pi-hunnu-2026-git`，分支为 `main`，进一步证明本次运行的是该仓库的本地源码，而不是第一次实践课安装的全局 Pi。

## 八、源码入口与构建产物入口的区别

- `.\pi-test.bat`：用于开发和调试，直接运行 `src` 下的 TypeScript 源码，改源码后通常不需要先完整打包，适合验证当前工作区代码。
- `node .\packages\coding-agent\dist\bundle\cli.js`：运行 `dist` 中已经构建的 JavaScript 产物，适合检查打包结果和模拟安装后的运行入口；修改 `src` 后必须重新构建，直接修改 `dist` 会在下次构建时被覆盖。

本次确保运行本地源码的方法是使用仓库自带的 `pi-test.bat`，并在报告中明确记录入口，而不是只输入无法区分全局/本地来源的 `pi`。

## 九、问题与解决记录

1. **根项目版本满足但依赖报 EBADENGINE**：Node.js v22.23.2 满足根 `>=22.19.0`，但 gondolin 要求 `>=23.6.0`。通过 fnm 切换到 Node.js 24 后重新安装，该警告消失。
2. **安装审计出现漏洞**：第一轮报告 14 个漏洞，没有执行破坏性自动修复；升级环境并重装后的本轮输出为 0，但只记录该次结果，不把分支变化造成的差异全部归因于 Node.js 升级。
3. **构建过程截图不能单独证明成功**：进行到 AI 包的截图只能说明构建已推进；随后补充最终退出码 0、入口存在性和版本输出，才确认任务五完成。
4. **早期 D 盘目录无法访问**：重新执行命令时 `cd D:\projects\pi-hunnu-2026` 报路径不存在，npm 随后在 `C:\Users\lenovo` 找不到 `package.json`。已改用实践课 2 克隆的同仓库 C 盘目录继续。
5. **退出 Pi 后回到用户主目录**：退出本地 Pi 后终端回到 `C:\Users\lenovo`，直接执行 Git 和 `Get-Content .\package.json` 均失败。退出交互程序不一定会保留启动时的工作目录，因此每次应先显式 `cd` 到仓库并核对 `Get-Location`。
6. **本地源码与全局 Pi 的区分**：后续使用 `pi-test.bat` 和完整本地 `dist/bundle/cli.js` 路径，避免只输入 `pi` 造成版本来源不清。

## 十、提交前待补清单

- [x] S1：Node.js、npm、Git 版本均已记录；
- [x] S2：仓库根目录的 `Get-Location`、`origin`、`main`、完整 HEAD、`git status --short`；
- [x] S3：`scripts.build` 与 `engines.node` 均已截图；
- [x] S5：构建结束、退出码 0、`cli.js` 存在、本地版本输出 `1.5.2`；
- [x] S6：`pi-test.bat` 启动本地源码、提示词和模型实际回复；
- [x] 将本报告与截图提交到个人仓库 `https://github.com/cbz0211/my-docs`；
- [ ] 在课程作业仓库创建 Issue：`实践课3：Pi Agent源码安装与编译 bingzhu chen`，正文填写个人报告链接。
