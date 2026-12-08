<div align="center">

<img src="apps/web/public/logo.png" alt="Goalyx logo" width="96">

# Goalyx

**一句话写下目标，拿回做完、检查过、审查过的成果。**

Goalyx 在你自己的电脑上运行，从网页驱动你的 Claude Code 或 Codex CLI：<br>
先问只有你能决定的事，给你看一次计划，然后自己去做、测试、审查、交付。

[English](./README.md) · 中文

[快速开始](#快速开始) · [怎么运作](#怎么运作) · [用户指南](docs/guide/README.zh.md) · [运维文档](docs/operate/)

<br>

<img src="docs/guide/images/goals.png" alt="Goalyx 的 Claude Code 与 Codex 目标列表：进度、编码智能体和每个目标可用的操作" width="900">

</div>

> Goalyx 是 Foundry 的新名字，从 4.0.0 版开始。之前用的是 Foundry 3.x？更新会自己完成搬迁：
> [Foundry 现在叫 Goalyx](docs/guide/foundry-is-now-goalyx.zh.md)。

## Codex 编码智能体

现在也可使用 Codex CLI + ChatGPT 登录运行同一套 Goalyx 流程：安装器问编码智能体时勾选 Codex（或者传 `--agent codex`），然后登录。

```sh
curl -fsSL https://raw.githubusercontent.com/louiskhenghao/goalyx-releases/main/install.sh | bash -s -- --agent codex
codex login                   # 或者 Accounts → Sign in to Codex
```

Codex 启动配置默认使用 `data-codex/`，Claude 启动配置默认使用 `data/`。两种实例都可以运行两种编码智能体：创建 goal 时选择 **Coding agent**（编码智能体）。数据目录属于整个实例，不按每个 goal 分开；账户、预设和 MCP 权限则保持独立。Codex 只支持 ChatGPT 登录，用量窗口按账户实际返回显示，包括只有 weekly limit 的账户。

Goalyx 需要支持 hooks 的 Codex CLI：`goalyx setup` 会装好，Setup 页会检查。[完整安装与能力限制](docs/operate/codex.md)。升级现有实例前，请阅读[备份与回退](docs/operate/updates-and-backup.md#upgrading-to-mixed-provider-goals)（英文）。


## 为什么用 Goalyx

Claude Code 和 Codex 都能执行你的请求。可要让一件真正的工作不跑偏，剩下的活都落在你身上：把真正的意思说清楚、拆开、每一步都检查、发现它跑偏、别让它把额度烧光。
Goalyx 做的就是这部分。

- **一句话就开始**  
  *"给订单页加 CSV 导出。"* *"给我们工作室做个官网。"* *"新饮品的海报。"*
- **先问再规划**  
  它先读你的仓库，只问代码里查不到的事——每个问题都附一个推荐答案。
- **只批准一份计划**  
  Brief：它理解了什么、有哪些任务、结果怎么检查、大概花多少。想改哪里都行，改完再批准。
- **做完之前你就能看**  
  到了里程碑，它会暂停、启动实时预览，等你看过。
- **靠检查，不靠猜**  
  每个任务都有验收检查；交付前会按这些检查把整体结果再审查一遍。
- **代码始终是你的**  
  Goalyx 在本机运行，使用所选 CLI 的账户：Claude 登录，或 Codex 的 ChatGPT 登录。执行任务不需要 API key。工作在独立分支上进行，运行期间不改动你自己的 checkout。
- **花多少由你定**  
  两种编码智能体各有独立模型预设。时间、尝试次数和并发限制对两者都有效；美元费用上限只适用于 Claude。
- **从你的设计稿开始**  
  一个 Figma 链接，或者从 Claude 交过来的设计，就是 goal 的设计稿。设计稿改了，goal 会知道。
- **一个人用，也能团队用**  
  团队成员在浏览器或手机上处理彼此的 goal，每个 goal 仍然在创建它的那台电脑上运行。

## 怎么运作

**Claude Code 与 Codex 共用同一套流程**。先在 **Accounts** 分别连接原生账户，再为每个新目标选择编码智能体。以下截图均使用演示数据。

<table>
<tr>
<td width="50%" valign="top">

**[1 · 说出来](docs/guide/your-first-goal.zh.md#the-new-goal-form)**<br>
按 **New goal**，选择 **Claude Code** 或 **Codex** 及对应模型预设，描述想要的结果。准备开始时选好项目文件夹。

工作流套件、TDD 和 Ponytail 从该文件夹最新的 goal 继承；没有时使用 Settings。你改过的字段会保留你的选择。

<img src="docs/guide/images/new-goal.png" alt="New goal 表单：统一的编码智能体选择器选中 Codex，下方是目标类型和视图选项">

</td>
<td width="50%" valign="top">

**[2 · 回答几个问题](docs/guide/answering-the-interview.zh.md)**<br>
只问仓库里定不下来的事，每题附理由和推荐答案。也可以直接按 **Accept all recommended**。

<img src="docs/guide/images/interview.png" alt="访谈第 1 轮：关于深色模式开关的三个问题，每题都有推荐选项和理由">

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[3 · 批准 Brief](docs/guide/approving-the-brief.zh.md)**<br>
查看计划、任务和验收检查。想改就改，然后按 **Approve & run**。Codex 使用时间和尝试次数限制；Claude 还支持美元预算。

<img src="docs/guide/images/brief.png" alt="Codex 目标的 Brief：需求理解、PR 标题和批准按钮">

</td>
<td width="50%" valign="top">

**[4 · 在里程碑看一眼](docs/guide/while-it-runs.zh.md#milestones)**<br>
goal 暂停，预览已经跑起来了。按 **Continue**，或者说要改什么。

<img src="docs/guide/images/milestone.png" alt="一个等你查看的里程碑：Goalyx 看到的内容（一段视频和两张截图），以及正在运行的预览">

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[5 · 让它跑](docs/guide/while-it-runs.zh.md)**<br>
能并行的任务就并行，每个任务检查通过才合进来。**Agents** 汇集两种编码智能体的会话；**Usage** 分别展示各自的额度。

<img src="docs/guide/images/goal-running.png" alt="运行中的 goal：Clarify 和 Brief 已完成，Run 进行中，右侧是验收检查，下面是工作所在的文件夹">

</td>
<td width="50%" valign="top">

**[6 · 只在要紧时打扰你](docs/guide/when-goalyx-needs-you.zh.md)**<br>
任务受阻、改动冲突、预算到顶：都会进 **Inbox**，带着处理按钮——也可以推送到 Telegram 或 Discord。

<img src="docs/guide/images/inbox.png" alt="Inbox 里有一个用完所有尝试次数的任务，以及 Suggest a hint 和 Retry with hint 按钮">

</td>
</tr>
</table>

做完后，成果在独立分支上；如果你选了，还会帮你推送，或者开一个 pull request。见[拿到结果](docs/guide/getting-the-result.zh.md)。

## 快速开始

每个版本带来了什么：见 [更新日志](https://github.com/louiskhenghao/goalyx-releases/blob/main/CHANGELOG.md)。

**一行安装**（macOS、Linux）：

```bash
curl -fsSL https://raw.githubusercontent.com/louiskhenghao/goalyx-releases/main/install.sh | bash
# 跳过编码智能体的提问：  … | bash -s -- --agent codex   （或 agy 即 Antigravity、claude,agy、all）
```

它会问你要用哪些编码智能体：Claude Code、Codex 或 Antigravity；在 Mac 上还会问你要 app 还是 binary。
**The app**（macOS）把 `Goalyx.app` 放进 Applications：Goalyx 在菜单栏里运行，登录电脑时自动启动。**The binary**（Linux）
把最新发布的编译版 `goalyx` 作为后台服务运行。两者都是发布本身，按发布的 `SHA256SUMS` 校验过，再由 `goalyx setup`
装好缺少的东西（git、uv、graphify、各编码智能体的 CLI、GitHub CLI、Node.js、Bun 和你勾选的可选工具）。从 3.0 版起不再有 Docker
镜像，也不再从源码安装（ADR-0108）：安装器在这台电脑上
找到以前的安装时，会提出把它的 goal 搬过来（[步骤](docs/operate/install.md#moving-an-earlier-install)，英文）。它会问你要不要登录，
打开 <http://127.0.0.1:4111>（或它选的端口），并留下一个 `goalyx` 命令：`goalyx status | logs | stop | start | update | uninstall`，
Goalyx 自己的命令也走它（`goalyx ask`、`goalyx usage`……）。再跑一次这行命令，或者 `goalyx update`，就能更新。

**下载 app**（macOS）：从 [releases](https://github.com/louiskhenghao/goalyx-releases/releases) 下载
`Goalyx-<version>-mac-universal.dmg`，把 Goalyx 拖进 Applications。它没有经过 Apple 公证，所以第一次打开时要去
**System Settings → Privacy & Security → Open Anyway**（[步骤](docs/operate/install.md#the-app-macos)，英文）。它的 Setup 页会装好需要的工具。

**许可证密钥**：Goalyx 要有许可证密钥才能用。还没输入时，Setup 页面会要你输入（Settings → Licence 也可以）：粘贴后按
**输入密钥**（Enter key）。团队的密钥由团队所有者连同自己的邮箱输入一次；成员用团队页面给的配对码配对自己的电脑
（[团队协作](docs/guide/working-as-a-team.zh.md)）。

打开 <http://127.0.0.1:4111>，按 **New goal**，选一个仓库，写下你想要的。[Setup](docs/guide/your-first-goal.zh.md#检查-setup-页面)
页面会检查东西是否都装好了，缺什么可以一键安装。完整步骤和用手机远程访问：见 [安装](docs/operate/install.md)（英文）。

## 了解更多

| 我想要…… | 去看 |
|---|---|
| **使用 Goalyx** —— goal、访谈、Brief、Inbox、花费 | [用户指南](docs/guide/README.zh.md) |
| **安装和运行** —— app 和 binary、远程访问、通知、更新、所有设置 | [运维文档](docs/operate/)（英文） |
| **从设计稿开始** —— Figma 链接、从 Claude 交过来的设计、设计稿的新版本 | [带上你自己的设计稿](docs/guide/bringing-your-own-design.zh.md) |
| **团队协作** —— 团队的网页应用、配对电脑、谁能做什么 | [团队协作](docs/guide/working-as-a-team.zh.md) |
| **从 Foundry 3.x 更新** —— 哪些东西会搬、你会注意到什么、怎么退回去 | [Foundry 现在叫 Goalyx](docs/guide/foundry-is-now-goalyx.zh.md) |

Goalyx 用到的词（Goal、Brief、Milestone、Model Preset……）在[用户指南](docs/guide/README.zh.md#你会遇到的词)里有解释。
