# dsh-mcp-memory

这是一个给 DeepSeek Harness（DSH）使用的**配置型 bundle**，用于把 MCP Memory Server 接入 DSH，提供持久化记忆能力。本文面向初次接触 DSH 插件的用户，按步骤说明如何准备依赖、安装 bundle 和验证。

> **验证状态：** 依赖安装和命令可用性可以按本文检查；但这份新版 `cordis.patch.yml` 尚未在 DSH 桌面端完成实际加载验证。依赖安装成功不等于 DSH 已成功加载本 bundle，详见文末“验证状态”。

## 这是什么

本仓库本身不包含 Memory Server 程序。接入配置由以下两部分组成：

- `package.json`：声明这是一个 DSH bundle，并指向下面的配置补丁；
- `cordis.patch.yml`：告诉 DSH 启动哪个 MCP 服务器、使用什么命令，以及记忆文件保存在哪里。

DSH 读取这份配置后，会通过 DSH 自带的 MCP 客户端（`@deepseek-ai/dsh-mcp-client`）以 stdio 方式启动 Memory Server，并把它的工具提供给模型使用。记忆数据会保存到配置指定的本地 JSONL 文件中。

本 bundle 的配置不包含、也不需要任何密钥。请不要把密钥、token 或密码写进配置文件，也不要公开它们。

## 安装前：准备依赖

### 1. 安装 Node.js 24 或更高版本

Memory Server 需要 Node.js **24 或更高版本**。请先确认：

```powershell
node --version
```

macOS 和 Linux 也使用：

```bash
node --version
```

输出应以 `v24` 或更高版本开头。如果 `node` 不存在或版本过低，请先从 [Node.js 官网](https://nodejs.org/) 安装 Node.js 24+，然后重新打开终端确认。

### 2. 安装 Memory Server 2.2.4

本 README 使用的版本是 `@modelcontextprotocol/server-memory` **2.2.4**。

Windows PowerShell：

```powershell
npm.cmd install --global @modelcontextprotocol/server-memory@2.2.4
```

macOS / Linux：

```bash
npm install --global @modelcontextprotocol/server-memory@2.2.4
```

Windows PowerShell 使用 `npm.cmd` 是为了避免 PowerShell 执行 `npm.ps1` 时受到执行策略影响。安装时需要联网访问 npm 源；安装完成后，DSH 运行时不再通过 `npx` 下载或解析这个包。

### 3. 确保全局可执行文件目录在 PATH 中

Memory Server 的命令是 `mcp-server-memory`。它必须能被 DSH 进程找到。

查看 npm 的全局安装前缀：

```powershell
npm.cmd prefix --global
```

macOS / Linux：

```bash
npm prefix --global
```

- Windows 的可执行文件目录通常是 `%APPDATA%\npm`；
- macOS / Linux 的可执行文件目录通常是 `<prefix>/bin`。

确认 `mcp-server-memory` 所在目录已经加入 `PATH`。修改 `PATH` 后请重新打开终端；如果 DSH 是从图形界面启动的，还应完全退出并重新打开 DSH，让新环境生效。

## 当前启动配置

当前 `cordis.patch.yml` 的关键设置是：

- 使用 `command: mcp-server-memory` 直接启动 Memory Server；
- `transport: stdio`，由 DSH 作为子进程启动，通过标准输入/输出通信，不单独监听网络端口；
- `cwd` 使用 DSH 启动时的工作目录（`process.cwd()`）；
- 不在配置中写死某个固定记忆路径；默认路径和 `MEMORY_FILE_PATH` 覆盖方式见下一节；
- `failOnStartupError: true`，MCP 服务器启动失败时可报告启动错误。

`cordis.patch.yml` 中的 `command` 不带版本号，实际运行的 Memory Server 版本取决于系统中安装的 `mcp-server-memory`；本 README 指定使用 2.2.4。

当前配置**不再使用**旧版 `cmd /c npx` 启动方式，也不再要求用户手动修改 `cordis.patch.yml` 中的默认记忆路径。

请注意：本仓库只提供配置，不负责下载 Memory Server。DSH 会直接执行已经安装好的 `mcp-server-memory`；如果系统里没有这个命令，DSH 无法启动该服务。

## 记忆文件路径

`MEMORY_FILE_PATH` 是传给 MCP Memory Server 的环境变量，用来指定记忆数据文件的位置。Memory Server 会把实体、关系等记忆内容写入这个 JSONL 文件，并在后续会话中从这里读取。

### 默认路径

没有设置 `MEMORY_FILE_PATH` 时，默认文件是当前操作系统用户主目录下的：

```text
.dsh-mcp-memory.jsonl
```

具体为：

- Windows：`%USERPROFILE%\.dsh-mcp-memory.jsonl`
- macOS / Linux：`$HOME/.dsh-mcp-memory.jsonl`

这个路径由 DSH 在加载配置时根据当前用户主目录计算，不需要也不应该手动编辑 `cordis.patch.yml`。默认文件的父目录是用户主目录，已经存在；文件本身会在第一次写入记忆时创建。

### 使用环境变量覆盖

如果需要把记忆文件放到其他位置，请在**启动 DSH 之前**设置 `MEMORY_FILE_PATH`：

- 必须是**绝对路径**；
- 路径的**父目录必须已经存在**，Memory Server 只会创建记忆文件，不会自动创建上级目录；
- 变量未设置、为空或只含空白字符时，使用默认路径；
- 变量为非空值时，使用该值覆盖默认路径。

环境变量会在 DSH 读取插件配置时被读取。修改环境变量后，需要重新加载配置或重启 DSH。Windows 上，如果 DSH 从图形界面启动，仅在一个终端里临时设置的变量可能不会被它继承；建议使用系统/用户环境变量，并在修改后完全退出并重新打开 DSH。

示例路径（仅作说明，实际使用时父目录需要先创建好）：

```text
Windows：      D:\data\dsh-memory\memory.jsonl
macOS / Linux：/home/your-name/.local/share/dsh-memory/memory.jsonl
```

### 修改路径与迁移旧数据

**修改记忆文件路径不会自动迁移原有记忆数据。**

在切换路径前，请先备份原始 `memory.jsonl` 或 `.dsh-mcp-memory.jsonl`，再决定是：

- 将旧文件复制到新路径；或
- 保留旧文件，并让 `MEMORY_FILE_PATH` 继续指向旧路径。

不要在确认新路径可用之前删除旧文件。切换到不存在的文件会从空记忆图谱开始，已有记忆不会自动出现在新位置。

## 安装方法

下面两种方式任选其一。两种方式都需要提供本仓库目录的绝对路径，也就是包含 `package.json` 和 `cordis.patch.yml` 的这个目录。

### 方式一：通过 DSH 侧边栏插件功能

1. 打开 DSH 侧边栏的**插件**功能。
2. 点击**添加插件**。
3. 选择本地 bundle 的绝对路径，指向本仓库目录。
4. 按界面提示完成添加。

### 方式二：在 DSH 创造模式中使用 plugin_manager

1. 进入 DSH 创造模式。
2. 调用 `plugin_manager` 工具，使用其中的 `install_bundle` 操作。
3. 按工具提示提供本仓库目录的绝对路径，完成安装。

插件管理操作可能需要你先确认或授权，按 DSH 的提示操作即可。安装后如果 DSH 提示需要重启，应按提示完成重启。

如果 DSH 之前已经安装过另一个目录或旧副本的 bundle，单纯更新本仓库中的文件不会自动替换 profile 中已安装的版本。请通过 DSH 插件管理完成切换、重新安装或依赖刷新，并在后续验证中确认实际加载的是本目录的 bundle。

## 如何验证

### 1. 验证依赖安装

依赖安装验证只说明 Node.js、npm 包和命令已经安装，**不等于 DSH 已经加载本 bundle**。

Windows PowerShell：

```powershell
node --version
npm.cmd list --global @modelcontextprotocol/server-memory --depth=0
Get-Command mcp-server-memory.cmd
```

macOS / Linux：

```bash
node --version
npm list --global @modelcontextprotocol/server-memory --depth=0
command -v mcp-server-memory
```

检查结果应满足：

- `node --version` 显示 `v24` 或更高版本；
- npm 列表中出现 `@modelcontextprotocol/server-memory@2.2.4`；
- Windows PowerShell 使用 `Get-Command mcp-server-memory.cmd` 检查命令；macOS / Linux 使用 `command -v mcp-server-memory` 检查命令。

`mcp-server-memory` 是一个 stdio MCP 服务。不要通过直接双击它或在终端里长期运行它来“检查版本”；检查版本请使用上面的 npm 列表。如果找不到命令，请回到“确保全局可执行文件目录在 PATH 中”检查。

### 2. 验证 DSH Bundle 实际加载

在完成 bundle 安装或切换后：

1. 在 DSH 插件管理中确认当前 profile 实际加载的是本仓库目录的 bundle，而不是旧副本。
2. 如果需要，重新安装或切换 bundle，并按 DSH 提示重启。
3. 新开一个 DSH 会话，发送：

   ```text
   列出 mcp__memory__ 开头的工具
   ```

4. 查看回复中的工具列表。当前配置的 `serverName` 是 `memory`，因此 Memory Server 的工具应带有 `mcp__memory__` 前缀。

看到工具说明 Memory MCP 服务已经连接；但如果同时存在旧 bundle，仍需要确认当前 profile 加载的是本目录的配置，才能确认新配置已经生效。

如果没有出现这些工具，可以依次检查：

1. Node.js 是否为 24 或更高版本；
2. `@modelcontextprotocol/server-memory` 是否为 `2.2.4`；
3. `mcp-server-memory` 是否在 DSH 进程可见的 `PATH` 中；
4. 如果设置了 `MEMORY_FILE_PATH`，它是否为绝对路径、父目录是否存在、DSH 是否在正确环境中启动；
5. bundle 是否已启用，以及当前 profile 是否确实加载了本目录的 bundle；
6. DSH 是否显示了启动错误。当前配置设置了 `failOnStartupError: true`，MCP 服务器启动失败时会报告启动错误。

本 bundle 负责接入 Memory Server；具体能列出和使用哪些记忆工具，以实际加载结果为准。

## 验证状态

- **依赖安装验证：** 可以按本文“验证依赖安装”检查 Node.js、Memory Server 版本和 `mcp-server-memory` 命令。该检查只验证依赖安装和命令可用性。
- **DSH Bundle 实际加载验证：** 尚未完成。仅完成依赖安装、看到 npm 包或确认命令存在，不能证明新版 `cordis.patch.yml` 已经在 DSH 桌面端成功加载。
- **当前声明边界：** 在 DSH 桌面端实际完成本目录 bundle 的加载，并在新会话确认 Memory MCP 工具可用之前，请不要将本配置视为已在桌面端验证成功，也不要声称它已经生效。即使会话中仍能看到旧的 `mcp__memory__` 工具，也可能来自先前的旧 bundle。

## 依赖与注意事项

- **需要 Node.js 24 或更高版本**：Memory Server 2.2.4 的运行依赖。
- **需要预先安装 Memory Server**：本仓库不包含服务程序，配置直接执行 `mcp-server-memory`。
- **不再使用 npx**：当前 `cordis.patch.yml` 不使用 `cmd /c npx`，也不在 DSH 运行时临时下载依赖。
- **使用 stdio 通信**：DSH 会把 Memory Server 作为子进程启动，通过标准输入/输出通信，不会为此单独监听网络端口。
- **跨平台命令**：当前启动配置不依赖 Windows 的 `cmd`，Windows、macOS 和 Linux 都使用已安装的 `mcp-server-memory` 命令。
- **记忆文件路径由环境变量控制**：默认路径和覆盖规则见“记忆文件路径”；不要在 YAML 中手动改为某个固定电脑的路径。
- **工具以实际加载结果为准**：本 bundle 负责接入 Memory Server；具体能列出和使用哪些记忆工具，以安装后 MCP 工具列表中实际出现的为准。

## 安全与隐私

- 记忆文件可能包含个人隐私、偏好、关系和工作信息，不要公开、上传或提交到 Git 仓库。
- 不要把 token、密码、API key 或其他凭据写入记忆文件、配置文件或 README。
- 默认记忆文件位于用户主目录，不在仓库内；如果你通过 `MEMORY_FILE_PATH` 把记忆文件放到项目目录，请把对应文件名加入项目的 `.gitignore`，例如：

  ```gitignore
  .dsh-mcp-memory.jsonl
  memory.jsonl
  ```

- 在路径迁移、备份或清理记忆文件前，请先确认目标路径和备份文件，避免误删或误覆盖。

## License

本项目基于 [MIT License](LICENSE) 开源。
