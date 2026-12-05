# Foundry 现在叫 Goalyx

> [English](./foundry-is-now-goalyx.md) · 中文

从 4.0.0 版起，Foundry 改名为 Goalyx。产品还是同一个，你的 goal、设置和历史都会跟着过来。这一页写给用过 Foundry 3.x 的人：更新会做什么、你会注意到什么，以及怎么退回去。

## 更新会自己完成

像以前一样更新：页面上的 **Update to X**，或者菜单栏里的 **Update to …**。不需要手动做任何事。

4.0.0 第一次启动时，会把这个安装搬到新名字下，之后就和任何一次更新一样：正在工作的 goal 接着做，页面的地址也不变。

## 哪些东西会搬

| 什么 | 叫 Foundry 时 | 叫 Goalyx 后 |
|---|---|---|
| Mac 上的 app，以及它的开机启动 | `Foundry.app` | `Goalyx.app`，在同一个文件夹里（Applications） |
| 数据文件夹 | Mac 上是 `~/Library/Application Support/Foundry`，Linux 上是 `~/.local/share/foundry` | `~/Library/Application Support/Goalyx`、`~/.local/share/goalyx` |
| home 文件夹，里面有许可证和这个安装的各项选择 | `~/.foundry` | `~/.goalyx` |
| app 的日志 | `~/Library/Logs/Foundry` | `~/Library/Logs/Goalyx` |
| 终端里的命令 | `foundry` | `goalyx` |
| binary 安装的后台服务 | Linux 上是 `foundry.service`，Mac 上是 `dev.foundry.server` | `goalyx.service`、`ai.goalyx.server` |
| binary 安装自己的文件夹 | `~/.local/share/foundry` | `~/.local/share/goalyx` |

数据是复制到新文件夹，不是移走。复制好的那份会先检查：goal 和事件的数量必须和原来的一样多。检查通过后 Goalyx 才会打开它。

你自己选的数据文件夹（在 **Settings → Engine (install) → Data folder** 里选的，或者用 `FOUNDRY_DATA_DIR` 指定的）留在原处。

## 哪些东西留作备份

什么都不会被删除。

- **旧的数据文件夹**，完整保留。Goalyx 打开复制的那份之后，旧文件夹里会多一个说明 `MOVED.md`：数据去了哪里，怎么退回去。Foundry 不会打开带有这个说明的文件夹，所以同一批 goal 不会跑两遍。
- **旧的 home 文件夹** `~/.foundry`。
- **你原来的 app**（Mac 上）：`Foundry.app`，保存在旧数据文件夹的 `data/updates/previous/` 下面。
- **binary 安装的旧文件夹** `~/.local/share/foundry`，里面有以前的各个版本。

等 Goalyx 里能看到你的 goal、你也不再需要退路时，就可以删掉旧的数据文件夹（Linux 上是 `~/.local/share/foundry` 里的那些 `data` 文件夹）。在那之前，还有两样东西在用旧的位置：

- 还没做完的 goal 可能有链接指向旧的数据文件夹。等这些 goal 做完再删。
- Setup 页面解压安装的工具（GitHub CLI、Node.js）仍然从 `~/.local/share/foundry` 运行。留着这个文件夹，或者先在 Setup 页面上重新安装它们。

## 你会注意到什么

- **macOS 把 Goalyx 当成一个新 app。** 它会重新询问 Foundry 以前拿到的权限，比如访问你的"文稿"文件夹：再允许一次就行。**Start at Login** 保持你原来的设置。
- **终端里的 `foundry` 还能用。** 它会告诉你命令现在叫 `goalyx`，然后运行它。可以用到第 6 版。
- **`FOUNDRY_…` 变量还能用。** 像 `FOUNDRY_PORT`、`FOUNDRY_TOKEN` 这样的变量，在对应的 `GOALYX_…` 没有设置时照样会被读取，输出里会有一行写出新名字。它们会一直读到第 6 版，方便的时候在 shell 配置或服务里改掉就行。你自己写的 hook 也一样：Goalyx 给会话设置的变量，在这段时间里两种名字都有。
- **已有的 goal 保留原来的文件夹。** `<project>-foundry/` 下的进度文件夹留在原处，照常使用。新的 goal 放在 `<project>-goalyx/` 下。见[进度文件夹](./while-it-runs.zh.md#进度文件夹)。
- **Foundry 写进你的仓库和服务器的名字先留着**，等下次重写时才换：`AGENTS.md` 里的标记、`foundry-learnings` skill、服务器上的 `~/foundry` 部署文件夹。两种写法 Goalyx 都认，也不会只为改名提交一次。
- **额外添加的 Claude 账号可能要你重新登录**（Mac 上）。Claude Code 把这种登录按账号文件夹的路径存在钥匙串里，而这个文件夹的路径变了。在 **Accounts** 页面上重新登录即可。见[多个账号](./costs-and-usage.zh.md#多个账号)。

## 许可证密钥

从 4.0.0 起，以 app 或 binary 方式安装的 Goalyx 只有持有有效许可证才能工作。Foundry 3 里没有输入密钥的地方，所以更新之前先把密钥准备好。

输入密钥之前，Goalyx 不开始新的工作（不能新建 goal，不能开始 Follow-up、定时运行和 Adjustment），更新时还在进行的 goal 会等着。你做出来的东西都还能看。

在 **Settings → Licence** 里输入你的密钥。这台电脑还没有许可证时，Setup 页面上也有同一个输入框。见 [Licence](./settings.zh.md#licence)。团队成员在同一个输入框里输入团队页面给他的配对码，不需要自己的密钥：见 [团队协作](./working-as-a-team.zh.md#配对一台电脑)。

## 如果出了问题

失败的那一步会自己撤销：

- **数据没能搬过去**（比如硬盘空间不够）：什么都不会变。Goalyx 在旧文件夹上启动，**Settings → Engine (install)** 会写明哪里失败了，下次启动时再试。
- **binary 安装的新服务没有响应**：安装器把旧服务恢复回来，Goalyx 照旧从旧文件夹运行。Settings 会写明原因，之后的某次启动或下一个版本再试。
- **新的 app 启动不了**（Mac 上）：会有一个对话框告诉你原来的 app 在哪里，并说明它的数据没有被动过。

想自己退回 Foundry，就打开旧数据文件夹里的 `MOVED.md`。里面写着做法：退出 Goalyx，删掉这个说明，再启动 Foundry。它的 goal 还是搬迁那天的样子；Goalyx 之后做的事只在新文件夹里。

退回去之后，只要 Goalyx 的文件夹还在，以后的更新就不会再搬一次数据。先决定两个文件夹留哪一个，把另一个移走。
