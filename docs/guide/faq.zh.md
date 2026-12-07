# 常见问题

> [English](./faq.md) · 中文

## 为什么停下来了？

goal 运行起来后，Goalyx 只在少数几种情况下停下来问你：一个失败了好几次的任务、两个改了同一段代码的任务、最终审查没通过、一条会离开你电脑的命令、一个被拒绝的工具、预算用完、一个里程碑要看，或者设计的一个新版本要做。每一种都会出现在 **Inbox**（顶栏上的数字）里，带着继续用的按钮。只有你能回答的问题来得更早，在 Brief 页面上。

![只有一项的 Inbox：一个用完了所有尝试次数的任务，带 Suggest a hint 和 Retry with hint](images/inbox.png)

每一种是什么意思、该按什么：[Goalyx 什么时候需要你](./when-goalyx-needs-you.zh.md)。如果 Inbox 里没有这个 goal，但什么都没在动，看下一个问题。

## 看起来卡住了。真的卡住了吗？

多半没有。按这个顺序检查：

1. **有写着"*Claude Code* 用量达到上限——新会话已暂停"的黄色横幅吗？** 横幅点名的编码智能体到了用量上限，其他编码智能体仍可继续。横幅写着 Goalyx 什么时候重试：按报告的时间；没有重置信号时延后重试，重试时间不保证额度已经恢复。横幅上的 **立即继续** 会马上重新开始会话。这个编码智能体的另一个账号可用时，点横幅上的 **切换到 *账号* 并继续** 就在那个账号上继续（[多个账号](./costs-and-usage.zh.md#多个账号)）。
2. **Inbox。** **New goal** 旁边的托盘图标上有数字，说明有事在等你。
3. **任务的实时日志**（goal 页面 → **任务**（Tasks）→ 点正在运行的任务）。Claude 会话可能显示 `⏱ sub-agent still working · 5m 10s`；Codex 使用 Goalyx 单独管理的 Planner 会话，不会发出这种原生子代理心跳。规划常常要 2 到 8 分钟，期间输出很少。
4. **Agents 页面。** Goalyx 自己运行的会话显示已知活动；外部 Codex 历史可能显示 **status unknown**，不能用它判断进程是否正在运行。
5. 顶栏右侧的 **⚙ 菜单**显示 **Live**。如果 ⚙ 按钮上有红点、菜单里显示 **Reconnecting…**，说明页面和 Goalyx 失去了联系；刷新页面，并检查 Goalyx 是否还在运行。

看似卡住的任务尝试默认 45 分钟后会被停止并续接（Settings 里的 **Attempt timeout**；effort 为 xhigh 或 max 时每一轮更慢，上限再多一半，即 67 分钟），所以真正的卡死不会一直持续；worker 会被告知这个上限，好自己掌握节奏。没有任何工具调用在进行、却 5 分钟没有输出的会话会更早被停止——在 Claude Code 和 Codex 里，正在跑的测试、编译或子代理不算沉默。Antigravity 只在工具做完后才报告，所以对它来说，5 分钟没有输出就够了。Clarify 会话 15 分钟后停止，最终审查 30 分钟后停止，复核失败的最终审查的 Challenger 10 分钟后停止。

## 批准后还能改计划吗？

Brief 本身不能改：一经批准就固定了。但你可以调整方向：

- **在里程碑时**，写下你想改的，按 **变成计划**（Turn into a plan）。它会变成一条提示、修复任务或一个新决定。
- **任务受阻时**，**带提示重试**（Retry with hint）告诉它换个做法。
- 在 **概览** 标签上**添加附件**；新会话会收到。
- 从选定的任务 **重启…**（Restart…）一个已停止的 goal。
- 如果真要换方向，取消这个 goal，新建一个。已经做完的工作留在它的分支上。

批准之前，一切都可以改：[批准 Brief](./approving-the-brief.zh.md)。

## Fast mode、Delegated goals 勾错了，或者文件夹选错了，要重新开一个 goal 吗？

不用。这两个开关在 goal 页面上（Overview 的 **验收** 下面，叫 **快速模式** 和 **委派 goal**），Brief 上也有。**快速模式** 在 goal 结束之前都能改，影响之后才开始的任务和审查。**委派 goal** 在你批准 Brief 之前都能改；planner 开始之后再改，Clarify 会从头来，你的 Decisions 保留。旁边的 **仓库文件夹** 在你批准 Brief 之前也能用 **更改…** 换；Clarify 已经看过原来的文件夹时，会在新文件夹里从头来。已经不能改的设定会写明原因。详见 [Repository](./your-first-goal.zh.md#repository)、[Fast mode](./your-first-goal.zh.md#fast-mode) 和 [Delegated goals](./your-first-goal.zh.md#delegated-goals)。

## 怎样更省钱？

- 选 **Economy** 或 **Balanced** 模型预设（New goal 表单上的 **Models**，或 [Settings → Models & limits](./settings.zh.md#preset-per-goal-type)）。
- 常规 goal 勾选 **Fast mode**。
- 小 goal 把 **Effort** 设为 **low**。
- 在 Brief 上把简单任务标成 **simple**；它们用预设里的 **Simple tasks** 模型运行，Codex 还使用该角色的推理强度。Sonnet／Opus 示例只适用于 Claude 预设，Codex 预设名称不保证价格。
- 设置时间和尝试次数限制。Claude 还支持美元预算；Codex 和 Antigravity 不报告美元费用，也不执行美元上限。

更多见 [费用与用量](./costs-and-usage.zh.md#怎样少花钱)。

## 我的文件在哪里？

- **你自己的项目文件夹**在 goal 运行期间从不改动。goal 的 pull request 合并后，Goalyx 会（在安全时）把工作带进它，并删掉进度文件夹。
- **工作成果**在它旁边的进度文件夹 `<project>-goalyx/<goal>/` 里，也在你项目里一个名为 `goal/…` 的分支上。在 goal 页面上用 **打开 ▾** 打开。
- **图片、视频和 CAD 导出件**放在你选的输出文件夹里，或者留在进度文件夹的 `artifacts` 文件夹里。
- **附件**由 Goalyx 自己保存，从不放进你的项目。

见 [拿到结果](./getting-the-result.zh.md)。

## 我不懂 git 怎么办？

不需要懂。git 的活全由 Goalyx 来做。你需要知道的是：

- 你的文件夹保持原样。结果是一个单独的文件夹，你可以打开、使用、从中复制。
- 如果 Goalyx 请求 **Initialize git here**，同意就好。它只是开始为这个文件夹记录历史。
- 交付方式保持 **仅本地**（Local only），直到有用 GitHub 的人和你一起设置。

## 它会不问就推送吗？

不会。默认的 **仅本地** 把成果保留在本地分支；原生模型推理和已连接的工具仍会联系各自的服务。只有你选了 **推送分支**、**开 PR** 或 **PR + 自动合并**，它才会推送或开 pull request，而且严格按 **交付** 标签上显示的步骤来。做任务的 AI 完全不能推送或部署：它要是试图这样做，Goalyx 会拦下并在 Inbox 里问你。见 [拿到结果](./getting-the-result.zh.md#交付方式)。

## 怎么撤销？

- **批准之前**：**取消 goal…**。什么都还没做。
- **运行中或结束后**：你自己的文件夹从没被改过，所以那里没什么要撤销的。删除 goal（**⋯ → 删除 goal…**）并勾选 **同时从仓库删除分支 …**，就能丢掉这些工作。
- **通过 Goalyx 合并之后**（**开 PR** 或 **PR + 自动合并**）：在 **交付** 标签上按 **撤销…**。Goalyx 会开一个撤销这次合并的 pull request，你要求的话还会把它合并；见 [撤销已合并的 goal](./getting-the-result.zh.md#撤销已合并的-goal)。你自己合并的 goal：像撤销其它改动一样撤销它，比如在 GitHub 的 pull request 上按 **Revert**。
- **某个任务出了错**：打开它按 **从这里重启**，或者从那个任务重启 goal。

## 为什么任务是 "standard"？

Goalyx 写计划时，会把每个任务评为 **simple**、**standard** 或 **complex**，**standard** 是常规情况：典型的功能开发。评级决定用哪个模型：简单任务用预设里的 **Simple tasks** 模型（Claude 的 Production 使用 Sonnet；Codex 使用保存的模型和推理强度），复杂任务用它的 **Complex tasks** 模型。你可以在批准前在 Brief 上改。见 [Difficulty](./approving-the-brief.zh.md#difficulty)。

## 能在手机上用吗？

能，只要运行 Goalyx 的电脑保持开机，并且你让它可以被访问，比如通过 Tailscale：见 [remote-access.md](../operate/remote-access.md)。页面在手机宽度下也能用。在 Settings 里设好 **Link base URL**，通知就会直接链接到 goal（[Notifications](./settings.zh.md#notifications)）。有了团队许可证，还有第二种方式：app.goalyx.ai 上云端的网页应用，手机上就有团队的 Inbox、goal 和通知，你的网络上什么都不用设置（[团队协作](./working-as-a-team.zh.md)）。

## 能关掉浏览器或关机吗？

浏览器随时可以关：工作会继续。电脑必须保持开机、不休眠，因为工作在它上面运行。如果 Goalyx 重启了，被中断的工作会自己续接，不占用重试次数。

## 能同时运行几个 goal 吗？

能。所有编码智能体的 goal 共用 **Concurrent agent sessions** 这个上限（默认 3，在 [Settings → Models & limits](./settings.zh.md#limits) 里），所以同时跑的 goal 越多，每个就越慢。同一个项目上的两个 goal，在你合并之前看不到彼此的工作。

## Claude 和 Codex 可以共用一个实例吗？

可以。在 New goal 选择 **Coding agent**（编码智能体），规划、执行、重试和审查都会保持这个编码智能体。**Accounts** 分别登录两种编码智能体，退出一个不会影响另一个。Codex 只使用 ChatGPT 设备登录。Settings 中的模型预设独立，Extensions 中的 MCP 权限也独立。

## 为什么我的 Codex 只有每周限额？

这是正常情况。Goalyx 只显示你的账户实际返回的窗口，没有五小时限额就不会补上。**Refresh quota** 只读账户元数据，不运行推理；**Goalyx activity · last 7 days** 是本机活动历史，不是另一个账户限额。见[费用与用量](./costs-and-usage.zh.md#codex-用量)。

## "over-delivered" 是什么意思？

goal 上的 **超额交付**（over-delivered）表示所有 **must** 检查都通过了（你要求的），**stretch** 检查也通过了（你在 Brief 上接受的额外项）。**完成** 只表示 must 检查通过了。

## goal 开始后还能补充信息吗？

能。在 goal 的 **概览** 标签的 **附件** 下添加文件或链接；每个新会话都会收到。要改变做出来的东西，用里程碑或提示（见 [批准后还能改计划吗？](#批准后还能改计划吗)）。

## 安装成应用后页面是旧的，也没有刷新按钮

把 Goalyx 安装成应用（Chrome 的 **Install**、Safari 的 **Add to Dock**、手机的主屏幕）后，它在自己的窗口里运行，没有浏览器的刷新按钮，窗口休眠时实时连接也会断。现在连接恢复、或窗口离开一阵子再回到前台时，Goalyx 会自己把所有内容重新拉取一遍；如果某个页面看起来还是旧的，打开 ⚙ 菜单按 **Refresh page**，页面会重新加载。只是页面：正在运行的 goal 照常继续。

## 浏览器一直自己打开 Antigravity 的登录页

为了顶栏的用量、Setup 和 Accounts，Goalyx 会在后台运行 `agy` 读取 Antigravity 的额度和登录状态。agy 的登录过期、又没能悄悄续上时（比如登录刚好过期而网络正好断了一下），agy 会打开 Google 的登录页要你重新登录，以前每读一次就可能打开一次。现在 Goalyx 运行这些读取、以及 goal 里的 agy 会话时，agy 没办法打开浏览器：Setup 和 Accounts 会改为显示 **not signed in**，goal 的会话会立刻结束并说明 Antigravity 没有登录，在重新登录之前，顶栏每十分钟才再问 agy 一次。要重新登录，在 Setup 按 **Sign in**，或在 Accounts 按 **Sign in to Antigravity**：这次会打开 Google 的登录页，因为是你要求的。请在一分钟内完成，或者把页面给的授权码贴进来。在终端里运行一次 `agy` 也可以。

## 许可证到期后会怎样？

从版本 4 起，以应用或二进制方式安装的 Goalyx 在没有有效许可证时不再开始新的工作：不能新建 goal，不能开始 Follow-up、定时运行和 Adjustment。别的都不会停：进行中的 goal 会跑完，停下的 goal 可以恢复，你做出来的东西都还能看。在最后 14 天里，Goals 页面顶部的提示会写明到期日；到期前 14 天和 3 天，各有一条消息发到你的通知渠道。在 Settings 的 [Licence](./settings.zh.md#licence) 里输入另一个密钥，或者在许可证延期后按 **再检查一次**（Check again）。

## Foundry 去哪了？

从 4.0.0 版起它叫 Goalyx。更新会自己把 app、数据和命令搬到新名字下，旧文件夹留作备份。`foundry` 命令和 `FOUNDRY_…` 变量可以用到第 6 版。哪些东西会搬、你会注意到什么、怎么退回去，见 [Foundry 现在叫 Goalyx](./foundry-is-now-goalyx.zh.md)。
