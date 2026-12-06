# Goalyx Office

> [English](./office.md) · 中文

**Goalyx Office** 是一个附加组件：一间 3D 办公室，Goalyx 的会话在里面的工位上干活，它有自己的服务器和自己的数据。它单独出售，许可证带它或者不带：**Settings → Licence** 在 **Add-ons** 下列出它。Goalyx 负责安装它，在这台电脑上和自己一起运行它，让它保持最新，并从顶栏打开它。许可证不带它的电脑永远不会下载它。

## 安装

这台电脑的许可证带 Goalyx Office，或者 Office 已经装上时，**Settings → Office** 才会出现。按 **Install**。Goalyx 用许可证密钥和这台电脑的指纹，像检查许可证时那样，向许可证服务要这台电脑用的版本（macOS，或者 x64、arm64 上的 Linux）。它先检查回答是不是许可证服务签过名的、这个版本是不是给这个平台的、能不能和这个 Goalyx 一起用，然后下载，再检查大小和 SHA-256。全部通过后，才把它解开到数据文件夹的 `office/<version>/` 下。任何一项检查没通过，什么都不会解开，卡片会说明原因。

![Settings 的 Office：还没有安装 Goalyx Office，显示 Run Office、它的状态和 Install](images/settings-office.png)

## 运行

**Run Office**（默认打开，也就是设置项 `office.run`）让 Office 在 Goalyx 运行时一直运行。Goalyx 只在这台电脑上（`127.0.0.1`）启动它，用它上次的端口，没有就用 4123，再不行就往上找空闲的端口，最多到 4142；Goalyx 停下时它也停下，Goalyx 被强行结束时它也会自己退出。Goalyx 把自己的地址和一个 Office 专用的应用令牌交给它，这样 Office 可以在 Goalyx 允许的范围内查看和操作 goal；Office 停下时这个令牌就作废。

如果 Office 自己停了，Goalyx 会在 5 秒后重新启动它，下一次在 10 秒后，十分钟内停了三次就放弃。卡片上这时显示 **Stopped**，附上原因和日志的最后一行；把 **Run Office** 关掉再打开，会再试一次。

卡片显示 Office 的状态、版本、端口和地址，以及 Goalyx 上次启动它以来日志的最后 40 行（数据文件夹里的 `office/server.log`；超过 10 MB 后，下次启动时它会改名为 `server.log.1`）。

## 打开

Office 运行时，顶栏 Inbox 旁边有一个 **Office** 按钮。它在新标签页里打开 Office，地址是这个页面所在的主机加上 Office 的端口：在这台电脑上就是 `http://127.0.0.1:4123`。卡片上的 **Open** 也一样。

Goalyx 通过 `tailscale serve` 在你的 tailnet 上提供时（[远程访问](../operate/remote-access.md)），也会把 Office 的端口放上 tailnet，所以在 tailnet 上的其他设备上按这个按钮也能打开；卡片在 **On the tailnet** 下显示那个地址。Goalyx 不再在 tailnet 上提供后，一分钟内 Office 的端口也会从 tailnet 上撤下；它从不单独出现在 tailnet 上。通过云端网页应用打开的页面（[团队协作](./working-as-a-team.zh.md)）既没有这个按钮，也没有 **Settings → Office**：Office 只在它自己的电脑上管理。

## 更新

Goalyx 每次启动时和每天一次向许可证服务询问最新版本。有更新的版本时，卡片上出现 **Update to …**。更新和安装一样要经过检查，然后一步替换正在运行的版本：Office 停下，新版本启动，上一个版本保留在旁边（更早的版本会被删除）。

每个版本都写明了它能和哪些 Goalyx 版本一起用。Goalyx 不会启动和自己不兼容的 Office：卡片这时会说明它需要哪个 Goalyx。

## 许可证不再带它时

这时 Goalyx 不再安装或更新 Office，但会让它继续装着、继续运行，数据也保留。卡片会说明这一点。Office 自己会锁住，直到许可证重新带上它。

## 移除

**Remove…** 停下 Office，并把它从这台电脑上删除。它的数据（数据文件夹里的 `office/data`）会保留，留给以后再装时用，除非你勾上 **Remove its data too**。
