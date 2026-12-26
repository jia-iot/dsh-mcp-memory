# dsh-mcp-memory

这是一个给 DeepSeek Harness（DSH）使用的**配置型 bundle**，用于把 MCP Memory Server 接入 DSH，提供持久化记忆能力。本文面向初次接触 DSH 插件的用户，按步骤说明如何修改配置、安装和验证。

## 这是什么

本仓库本身不包含 Memory Server 程序，只包含两份配置文件：

- `package.json`：声明这是一个 DSH bundle，并指向下面的配置补丁；
- `cordis.patch.yml`：告诉 DSH 启动哪个 MCP 服务器、使用什么命令，以及记忆文件保存在哪里。

DSH 读取这份配置后，会通过 DSH 自带的 MCP 客户端（`@deepseek-ai/dsh-mcp-client`）启动 Memory Server，并把它的工具提供给模型使用。记忆数据会保存到配置指定的本地文件中。

## 安装前：先改好记忆文件路径

### MEMORY_FILE_PATH 是什么

`MEMORY_FILE_PATH` 是传给 MCP Memory Server 的环境变量，用来指定记忆数据的保存位置。Memory Server 会把实体、关系等记忆内容写入这个 JSONL 文件，并在后续会话中从这里读取。

- 需要填写本机上的完整绝对路径；
- 文件扩展名使用 `.jsonl`，例如 `memory.jsonl`；
- 建议先手动创建一个专门存放记忆的目录（例如 `C:\Users\你的用户名\memory`），再把路径指向该目录下的 `memory.jsonl`；
- 这个文件可能记录你的个人记忆内容，不要公开，也不要提交到 Git 仓库。

### 当前路径是原作者电脑上的示例

当前 `cordis.patch.yml` 中写的是：

```yaml
env:
  MEMORY_FILE_PATH: 'D:\dsh-lab\mcp-memory-data\memory.jsonl'
```

这是**原作者电脑上的示例路径**，在你的电脑上通常并不存在，直接安装会导致 Memory Server 无法使用正确的记忆文件。请把它改成你自己电脑上的 `memory.jsonl` 绝对路径，例如：

```yaml
env:
  MEMORY_FILE_PATH: 'C:\Users\你的用户名\memory\memory.jsonl'
```

修改时注意：

- 保留单引号；
- 使用完整绝对路径，不要只写文件名或相对路径；
- 路径中的目录最好已经存在；
- 建议在安装前改好。如果安装后再修改，需要重新加载或重新安装该 bundle，让新路径生效。

本 bundle 的配置不包含、也不需要任何密钥。请不要把密钥、token 或密码写进配置文件，也不要公开它们。

## 安装方法

下面两种方式任选其一。两种方式都需要提供本仓库目录的绝对路径，也就是包含 `package.json` 和 `cordis.patch.yml` 的这个目录。

### 方式一：通过 DSH 侧边栏插件功能

1. 打开 DSH 侧边栏的插件功能。
2. 添加插件。
3. 选择本地 bundle 的绝对路径，指向本仓库目录。
4. 按界面提示完成添加。

### 方式二：在 DSH 创造模式中使用 plugin_manager

1. 进入 DSH 创造模式。
2. 调用 `plugin_manager` 工具，使用其中的 `install_bundle` 操作。
3. 按工具提示提供本仓库目录的绝对路径，完成安装。

插件管理操作可能需要你先确认或授权，按 DSH 的提示操作即可。

## 如何验证

1. 安装完成后，**新开一个 DSH 会话**，让 DSH 重新加载插件配置。
2. 在新会话中发送：

> 列出 mcp__memory__ 开头的工具

3. 查看回复中的工具列表。当前配置里的 `serverName` 是 `memory`，因此 Memory Server 提供的工具会带有 `mcp__memory__` 前缀。
4. 只要列表中出现以 `mcp__memory__` 开头的工具，就说明 MCP Memory Server 已成功加载并接入 DSH。

如果没有出现这些工具，可以依次检查：

1. `MEMORY_FILE_PATH` 是否已改成自己电脑上的有效绝对路径，上级目录是否存在；
2. 是否已安装 Node.js，`npx` 是否可以正常使用；
3. 首次运行时能否联网下载 `@modelcontextprotocol/server-memory`；
4. 插件是否已启用，以及 DSH 是否显示了启动错误。当前配置设置了 `failOnStartupError: true`，MCP 服务器启动失败时会报告启动错误，可据此排查。

## 依赖与注意事项

- **需要 Node.js**：配置通过 `npx` 启动 Memory Server，因此本机需要安装 Node.js（通常自带 npm 和 npx）。可以用 `node -v` 和 `npx -v` 检查。
- **首次运行需要联网**：第一次执行 `npx` 时，需要联网下载 `@modelcontextprotocol/server-memory`。命令中的 `-y` 表示自动确认安装，无需手动输入确认；下载完成后会使用本地缓存。
- **使用 stdio 通信**：当前配置的 `transport` 是 `stdio`。DSH 会把 Memory Server 作为子进程启动，通过标准输入/输出通信，不会为此单独监听网络端口。
- **当前命令面向 Windows**：配置中使用 `command: cmd` 和 `cmd /c npx ...` 的写法。如果在其他操作系统使用，需要按该系统调整启动命令。
- **保护好凭据和个人数据**：不要提交密钥、token、密码，也不要提交 `memory.jsonl` 等包含个人隐私或记忆内容的文件。如果使用 Git，建议在自己的 `.gitignore` 中忽略记忆文件。
- **工具以实际加载结果为准**：本 bundle 负责接入 Memory Server；具体能列出和使用哪些记忆工具，以安装后 MCP 工具列表中实际出现的为准。
