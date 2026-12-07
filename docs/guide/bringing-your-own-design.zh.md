# 带上你自己的设计稿

你已经在 Claude Design、Figma 里或者亲手把界面设计好了，想让结果长成它的样子，而不是 agent 自己想象出来的样子。这一页讲怎样把设计稿交给一个 goal，以及 Goalyx 会拿它做什么。

## 链接，或者文件

设计稿可以是一个链接，也可以是文件。Goalyx 有 Figma token 时会自己读取 Figma 链接（[Figma 链接](#figma-链接)），公开页面也会自己截图：分享的 Claude 聊天或发布的 artifact，以及发布到 `figma.site` 之后的 Figma Make 文件或 Site（[Design links](#design-links)）。要登录才能看的 Claude 页面，以及 Ardot、Canva 或 Framer 的页面，它打不开。给你的 goal 干活的会话从不打开任何设计链接：它们只读 Goalyx 从链接做出来的文件，或者你附上的文件。链接一加进来，就会有一张卡片说明它属于哪一种：见 [Design links](#design-links)。

Goalyx 读不了的页面，就从工具里导出设计：一个 HTML 文件或一个 zip（Claude Design 和 Figma 给的就是这个），或者每个页面的截图。在描述下面用 **Files** 附上，或者拖进来、粘贴进来，也可以按链接卡片上的 **Upload an export**（上传导出文件）。zip 一到就会解开，会话能读到里面的每个文件。

Claude Code、Codex 或 Claude Desktop 里的 agent 也可以自己把设计稿交给 Goalyx，并替你开好 goal：见[从 Claude 交接设计稿](#从-claude-交接设计稿)。

## Design links

![Brief 里的设计链接：一个已读取的 Figma 画框，一个 Goalyx 打不开的 Claude 页面，一个已截图的公开 Claude 页面，一个等着选画框的整个 Figma 文件的链接](images/design-links.png)

指向 Figma、Claude、Ardot、Canva 或 Framer 的链接，不管是写在描述里，还是用 **Link** 添加的，都会在附件区变成一张对应工具的卡片，New goal 表单和 goal 页面上都一样。来自描述的链接会标上 **in the description**（在描述里）。工具给出文件名和缩略图时，卡片会显示它们，并用一个对应状态颜色的词说明链接现在怎么样，后面跟着它读到了什么，或者为什么读不了：

- **Checking the link…**（正在检查链接），然后 **Reading … from Figma…**（正在从 Figma 读取），公开页面则是 **Photographing the page…**（正在给页面截图）（蓝色）：Goalyx 正在后台读取设计。表单照常可用，**Create** 也不用等：这期间创建的 goal 会在读取结束时拿到设计，它的澄清会等它，最多 5 分钟。
- **Read**（已读取）（绿色）：这些画框就是 goal 的设计稿，附带版本和读取的时间。公开页面显示 **Photographed at 1440 and 390 wide**（已按 1440 和 390 宽截图）；你改为给了导出文件时，显示 **Read from the export …**（已从导出文件读取）。
- **Needs you**（等你处理）（黄色），后面是 **A whole file: pick the frames to build from**（整个文件：选出要照着做的画框）：按卡片上的 **Pick frames**（选画框）。
- **Can’t read**（读不了）（红色），后面是原因：Goalyx 读不了这个链接，卡片上有 **What to do**（怎么办）。
- **Going without this design**（将不用这个设计）（灰色）：你选择了不用它。

表单会在你停止输入大约一秒后检查链接；goal 页面在链接一加进来时就检查。表单上没有任何东西要等检查或读取。

**公开页面会被截图。** 分享的 Claude 聊天（`https://claude.ai/share/…`）、发布的 Claude artifact（`https://claude.ai/public/artifacts/…`），以及发布到 `https://<名字>.figma.site` 的 Figma Make 文件或 Site，都不用登录。这台电脑用自己的 Chromium 打开页面，按 1440 和 390 像素宽各截一张整页图，并保存页面渲染出的 HTML：合成一个 zip，就是 goal 的设计稿。页面跳到登录、要求密码、返回错误或显示找不到，就算没读成。网站拦下浏览器、要它证明自己是真人（人机验证，Goalyx 从不应对这类验证）的页面也一样：claude.ai 可能会这样对待发布的 artifact。这时上传一份导出，或者让 Claude 自己把设计发过来（[从 Claude 交接设计稿](#从-claude-交接设计稿)）。公开页面不会被盯着：它变了的时候，在 goal 页面上按它卡片上的 ↻（**Photograph the page again**，重新给页面截图）。工作开始之前，新截图会替换旧的；开始之后，新截图会作为设计更新等着（[设计稿改了的时候](#设计稿改了的时候)）。截图需要 Chromium（[Settings → Preview & self-check](./settings.zh.md#preview--self-check)）：没有的话卡片会说明，装好之后，之前因此没截成的页面都会自动截图。

![New goal 表单：填表时已读取的一个 Figma 画框和已截图的一个公开 Claude 页面，以及一个 Goalyx 打不开的 Claude 页面](images/new-goal-design-links.png)

**What to do**（怎么办）会打开 Goalyx 读不了这个链接的原因、该怎么办，以及 Goalyx 自己能做的每个修复对应的按钮，**Go without this design**（不用这个设计）也在里面：

| 卡片说 | 怎么办 |
|---|---|
| 没有 Figma token，或者 Figma 拒绝了它 | **Add the token**（添加 token）或 **Renew the token**（换新 token）会打开 Settings → Tools & keys → Figma。存好 token 后，所有因 token 而没读成的 Figma 链接都会重新读取 |
| token 所属的账号打不开这个文件 | 请文件的所有者把它分享给那个账号，然后按 **Check again**（再检查一次） |
| 套餐或席位允许的调用次数太少 | 导出画框，按 **Upload an export** |
| Figma 要求等一等 | 过了它说的时间后按 **Check again** |
| 画框已不在文件里，或者画框太多 | **Pick frames** |
| Figma Make 文件或 Site | Figma 的 API 读不了它：发布它，改为加上它的 `figma.site` 链接，或者 **Upload an export** |
| Figma Slides 演示 | Figma 的 API 读不了它：**Upload an export** |
| 要登录才能看的 Claude 页面 | **Upload an export**，或者把它公开分享，改为加上那个链接。或者在 goal 页面上按 **Add Goalyx to Claude**（把 Goalyx 加到 Claude），再把卡片给出的那句话粘贴到做出这个设计的对话里（[从 Claude 交接设计稿](#从-claude-交接设计稿)） |
| 没打开的公开页面 | 它要求登录或密码、返回了错误，或者已经不在了：重新把它设为公开（不设密码），然后按 **Check again** |
| 网站要求证明是真人 | 页面所在的网站要求浏览器证明自己是真人（人机验证），Goalyx 不会应对这类验证：**Upload an export**（上传导出文件）。Claude 的页面还可以在 goal 页面上按 **Add Goalyx to Claude**（把 Goalyx 加到 Claude），再把卡片给出的那句话粘贴到做出这个设计的对话里 |
| 这台电脑没有 Chromium | **Install Chromium**（安装 Chromium）会打开 Settings → Preview & self-check；装好之后，这个页面会自动截图 |
| Ardot、Canva 或 Framer | Goalyx 不读取它们（Ardot 暂时还不读）：**Upload an export** |
| 团队成员加的 | **Check again** 会用你的 Figma token 读取它 |

在卡片上上传的导出文件会成为设计稿，并代表这个链接。在 goal 页面和 Brief 上，**Or use a design already attached**（或者用已经附上的设计稿）可以让你之前附上的文件代表它。

![Brief 上一个 Claude 链接的 !：原因、怎么办和修复按钮](images/design-link-fix.png)

**Brief 会等每一个链接。** Brief 有一个 **Design links**（设计链接）区块，里面是每个链接的卡片，已读取的也在。只要还有链接没读成、或者还在等选画框，**Approve & run** 就会等着，并说明有几个链接没解决：逐个读取、上传导出文件，或者在卡片的 **What to do**（怎么办）里选 **Go without this design**（不用这个设计）。Brief 写好之后才读到的链接，区块会提供 **Re-run Clarify with the design**（按设计稿重新澄清）：Brief 会按设计重新写，你已经回答的决定会保留。

Brief 由 Goalyx 自己批准的 goal（定时运行、委派的 goal、`--auto-approve`）则改为在第一个任务开始前询问：Inbox 里会有一个请求，列出这些链接和各自没读成的原因，接受一个导出文件，或者 **Continue without it**（不用它继续）。

goal 构建期间加进来的链接会马上检查和读取。正在运行的任务不受影响，新的设计会作为设计的新版本等着（[设计稿改了的时候](#设计稿改了的时候)）。团队成员通过云端加的 Figma 链接，在你按它卡片上的 **Check again** 之前，不会用你的 token 读取。你的电脑不在线时，团队的云端会把 Brief 的链接显示成卡片：成员可以在那里选择不用某个链接，Brief 在那里也和在这里一样，要等它的链接都解决（[团队协作](./working-as-a-team.zh.md#电脑离线时)）。

每个会话都会被告知每个链接的结果（已读取、给了导出文件、不用它，或者没读成以及原因），并被要求永远不要打开它，也不要为它调用设计工具的 MCP server。

## Figma 链接

Settings 里存了 Figma token 之后，Goalyx 会自己通过 Figma 的 API 读取 Figma 上的设计；goal 里的 Figma 链接，不管是在 New goal 表单上还是之后加的，都会变成它的设计稿。会话仍然从不打开 Figma：它们读的是 Goalyx 从 Figma 取回来的东西。

**token。** 在 Figma 里打开 Settings → Security → Personal access tokens，按 Generate new token。给它这几项的只读权限：file content、file metadata、file versions 和 current user。在团队里，再加上 webhooks 的写权限，这样 Figma 一有新版本就会立刻告诉团队（[团队协作](./working-as-a-team.zh.md)）。在 Goalyx 里打开 Settings → Tools & keys，在 **Design handoff — out of a goal’s reach**（设计交接——goal 自己的会话碰不到）下面打开 **Figma** 卡片，把 token 粘进 **Figma token**，按 **Save**（保存）：卡片会马上试一下，显示 **Connected as**（已连接为）你的 Figma 用户名，或者 Figma 拒绝它的原因。**Test**（测试）会再试一次已保存的 token；**Remove**（移除）会忘掉它。token 只留在这台电脑上：编码会话拿不到它，Transfer 也不会带走它。Figma 的个人 token 最长有效 90 天，而它的 API 不会告诉你 token 哪天到期，所以 Goalyx 自己记下这个日期：粘贴 token 时，卡片上的 **Expires**（到期日）一栏填的是今天起 90 天后；如果你新建 token 时选了更短的期限，就选 Figma 当时显示的那一天。之后卡片会写 **Expires on**（到期日）那一天。从到期前 7 天起，以及过期之后，Goalyx 会提醒你换 token，因为只有 token 还能用时，goal 的 Figma 文件才会被关注有没有新版本：每个页面顶部有一条横幅，先黄后红，直到你把它关掉（快到期时关掉的，过期后会再出现一次）；⚙ 按钮上、它的 **Settings** 项上，以及 Settings 菜单里的 **Tools & keys** 上（一块 **Renew**（换新）牌子）各有一个标记，一直留到 token 换新为止。卡片本身先显示 **Replace soon**（该换了），过期后显示 **Expired**（已过期），它的 [MCP 工具](#从-claude-交接设计稿)读取 Figma 链接时也会在回答里说。这个提醒只给能改这台 Goalyx 的 Settings 的人看：通过云端访问时，不拥有这台电脑的成员什么也看不到。新建一个 token，存进去替换旧的。只通过环境变量设置的 token（`GOALYX_FIGMA_TOKEN`）不会有提醒，除非也给出它的到期日（`GOALYX_FIGMA_TOKEN_EXPIRES_AT`）。这个日期只用来提醒：Goalyx 照样会用这个 token，Figma 拒绝它才说明它真的不能用了。

**一个画框，还是整个文件。** 把链接写进描述，或者在描述下面用 **Link** 添加。指向某个画框或某个页面的链接（Figma 的 **Copy link to selection** 给的就是这种，里面带 `node-id`）会马上在后台被读取，它的卡片会说明这一点。指向整个文件的链接会等着选画框：按卡片上的 **Pick frames** 会打开 **Pick the frames to build from**（选出要照着做的画框），列出文件的每个页面和页面顶层的画框，带名称和尺寸。勾选这个 goal 要做的画面（**Tick all**（全选）勾选一个页面的全部画框；一次快照最多 50 个），再按 **Take a snapshot**（拍一张快照）。FigJam 白板会像设计文件一样被读取。

**快照就是一个设计版本。** 链接会变成两个附件。第一个显示为 **Figma ·** 加上版本（如果这个版本在 Figma 里有名字，就显示名字），它就是设计稿：每个画框一张 2x 图片，外加一个 `structure.md`，写着这些画框的尺寸、自动布局、颜色、字体、圆角和间距，全都取自你添加链接那一刻文件的版本。结果照这个版本来做，之后 Figma 里怎么改都不影响它，审稿人也拿它来对照画面。更新的版本在 Figma 里被标为 Ready for dev 或者起了名字之后，会自己来到 goal 上：见[设计稿改了的时候](#设计稿改了的时候)。

**素材。** 第二个附件 **Figma assets**（Figma 素材），带着同样的版本，里面是画框用到的图片和图标：在 Figma 里标记为导出的图层，以及画框里的图片。和设计稿不同，它们可以进代码：工人会把代码用到的那些复制进仓库，而不是重画一遍。它没有 **Design reference** 小标签，因为它不是设计稿；只有画框用到了图片或图标时才会有这个附件。

**Figma 拒绝时。** Starter 套餐上的文件，或者在文件上只有 View 席位的人，Figma 每个月只给寥寥几次拍快照所需的调用。token 会过期或被撤销，文件也可能没有共享给 token 所属的账号。卡片上的 **What to do**（怎么办）会说明是哪一种、该怎么办：见 [Design links](#design-links)。没有 token 时，卡片会说明这一点，并提供 **Add the token**。

## 从 Claude 交接设计稿

Goalyx 自己就能应答 MCP，所以 Claude Code、Codex 或 Claude Desktop 里的 agent 可以把设计稿交给它，并据此开一个 goal。交接由 agent 在设计稿所在的地方完成，不需要 Goalyx 的会话没有的任何登录。

**先把 Goalyx 加进去，一次就好。** 打开 Settings → Tools & keys，在 **Design handoff — out of a goal’s reach**（设计交接——goal 自己的会话碰不到）下面打开 **Goalyx MCP** 卡片。它显示 Goalyx 应答 MCP 的地址，以及 Claude Code、Codex 和 Claude Desktop 各一行：在你用的那几行按 **Add**（添加）（不在这台电脑上的会注明）。Claude Code 和 Codex 通过 HTTP 接入；Claude Desktop 则写进它的 `claude_desktop_config.json`，以 `goalyx mcp` 运行，所以加完要重启 Claude Desktop。添加做了什么，会显示在那一行下面。[Access](./settings.zh.md#access) 开启时，客户端带着你自己的 token：Claude Code 和 Claude Desktop 把它以明文存在各自的配置文件里，Codex 则从它启动时所在环境里的 `GOALYX_TOKEN` 读取，你得在那里设好。goal 自己的会话永远碰不到这个 server；也不提供给 Antigravity，因为它会把自己有的每个 server 都交给每个会话。

**然后请 agent 开一个 goal。** 把设计稿导出或交接出来，让它的文件落在这台电脑上，然后在 Claude Code、Codex 或 Claude Desktop 里请 agent 据此开一个 Goalyx goal，并说明代码放进哪个仓库，比如：“开一个 Goalyx goal，把这个设计做进 ~/code/shop”。agent 会调用 Goalyx 的 `start_from_design` 工具，带上描述、仓库文件夹（一个至少有一次提交的 git 仓库）和设计稿：按路径给出它的文件或文件夹（文件夹会打包成 zip，不含链接、`.git`、`node_modules` 和 `.env` 文件；超过 2,000 个文件或 25 MB 的会被拒绝）、一个 Figma 链接（像上面那样用 Figma token 读取），或者，对于不在任何磁盘上的小设计，直接给出 HTML 页面本身。路径必须在 Goalyx 可以打开的文件夹里（[Safety](./settings.zh.md#safety) 下的 **Folder browser roots**）。按路径交接时，设计稿从不经过模型。

**公开页面也行。** 设计可以用它公开页面的链接交接：一个分享的 Claude 聊天（`https://claude.ai/share/…`）、一个发布的 Claude artifact（`https://claude.ai/public/artifacts/…`），或者发布到 `https://<名字>.figma.site` 的 Figma Make 文件或 Site。这台电脑用自己的 Chromium 打开这个页面，按 1440 和 390 像素宽各截一张整页图，并保存页面渲染出的 HTML，三者合成的 zip 成为设计稿。其它链接都会被拒绝；页面跳到它自己的网站以外、返回一个错误、显示 *Page not found*（链接打错了、已删除或没有公开），或者要求密码，也都会被拒绝；网站要求浏览器证明自己是真人（人机验证）的页面同样如此，这时 Claude 改为发送设计的文件或它的 `html`。一次只给一个页面截图；已有三个在等时，再来的会以忙为由被拒绝，过几分钟再发即可。这需要装好 Chromium（[Settings → Preview & self-check](./settings.zh.md#preview--self-check)）。

**没有文件夹时，它在 Design inbox 里等着。** agent 没有说明仓库文件夹时，不会开始任何 goal：设计稿在 [Inbox](./when-goalyx-needs-you.zh.md) 页面顶部的 **设计 Inbox** 里等着，附带它的描述、谁在什么时候发来的，以及它的文件。**开始一个 goal** 会打开填好它的 New goal 表单（描述、给出的文件夹、设计稿的文件）：补上缺的部分再创建 goal，设计稿随之离开 inbox。**移除** 会删掉它和它的文件。团队成员经由团队云端发到你电脑的设计，也在那里等着（[团队协作](./working-as-a-team.zh.md#聊天应用发来的设计会变成什么)）：他们给出的文件夹显示在文件夹一栏下面，作为他们的建议，由你复制进去；他们发来的 Figma 链接放在描述下面，由它的卡片用你的 token 读取。最多等着 50 个设计；设计 Inbox 满了时，发送的人会立刻被告知。

**goal 照样等你，和别的 goal 一样。** 设计稿成为它的设计参考，goal 先走 Clarify：它的 Brief 在 goal 页面上等你批准，你读过之前什么都不会开始做。agent 会回给你 goal 页面的地址。想在那里跟进，就问它进展如何：`list_goals` 列出你的 goal 及其页面，`goal_status` 说明某个 goal 的 Brief 或问题是否在等你、完成了几个任务、目前花了多少。设计稿之后的版本用 `send_design_version` 送给同一个 goal：见[设计稿改了的时候](#设计稿改了的时候)。

## 设计参考

图片、HTML 页面或 zip 附到代码 goal 上时会被标为 **设计稿**（Design reference；其他类型的 goal 把图片当参考或 Subject；要标的话点一下小标签就行）。附件上的小标签就是它；点一下，文件就变回普通参考；再点一下，又成为设计稿。文档和链接不能当设计稿。你也可以之后再附设计稿：按链接卡片上的 **Upload an export**，或者在 goal 页面附上，然后在 Brief 的 Design links 里按 **按设计稿重新澄清**（或者在 Brief 页面按 **重新澄清**（Re-run Clarify）），让 Brief 按它重写；你已经回答的 Decisions 会保留。这个版本之前写的 Brief，可能仍会把一个链接当成单独的问题来问，问题里带着自己的拖放区。

设计参考对这个 goal 就是法律：它画了什么，就照着做什么——页面、区块、布局、文案、颜色、字体、组件，以及它画出来的状态。HTML 导出件会被当作源材料来读：会话把它的标记、样式和 token 移植进你的项目，而不是看着图猜。

## Brief 会拿它做什么

附了设计稿之后，Clarifier 不再提几个风格方向让你选。Brief 只显示一张卡片，**From your design**，已经选中：那是 Clarifier 从你的文件里读出来的颜色和字体。worker 遵循的是设计稿本身，不是这张卡片。

Clarifier 会打开每个设计文件，把它的清单（每个页面、页面上的区块和组件、画出来的状态、文案）写进给 planner 的笔记，并为设计稿画出的每个页面加一条 goal 级别的检查，名为 **Matches the design: &lt;page&gt;**，由 goal reviewer 来判。设计稿没画、但工作需要的东西——空列表、加载中或出错的状态、手机宽度——会列成假设，写明会按你设计稿的语言怎么做；在 Brief 页面上随便改。planner 给每个页面一个自己的任务，写明它遵循的设计文件，并附一条对照它的检查。

## worker 会拿它做什么

每个做页面的 worker 都会在任务之后、任何风格方向之前看到设计参考，并附带规则：风格方向或设计技能与设计稿有出入时，设计稿说了算。goal 的设计技能（见[设置说明](./settings.zh.md#skills)）仍然在，用来补设计稿没定的部分：没画出来的状态、页面在手机上的表现、无障碍、动效。它用你设计稿的语言去补这些空缺，从不重新选方向。

审稿人也会对照。页面任务进 review 之前，Goalyx 会从它自己的 worktree 启动这个任务的应用，在 1440 和 390 像素宽度各拍一张，连同你的设计文件一起交给 task reviewer；goal reviewer 拿到的是合并后结果的同样两张。两边规则一样：设计稿画了而成品缺了或被重新设计的区块、元素、状态算 blocker，几个像素、一个色阶的偏差算备注。Goalyx 还会按文件内容检查你的设计文件有没有被提交进项目（移植可以，原样拷贝不行）。Settings → New goal defaults 里的 **Compare the screens with the attached design** 可以关掉拍照；关掉后审稿人只看代码，并会说明这一点。

## 每个 goal 自己的设计技能

一个 goal 的 UI 任务遵循哪套设计技能，来自 Settings → Skills → **Design skills**。代码 goal 可以在 New goal 表单上、goal 类型下面另选一套：**Design skills** 列出各个包，Settings 的包排在前面，没为你的编码 agent 安装的会标出来。命令行里 `goalyx goal new … --design-pack bencium` 效果一样。附了设计稿之后，不管选哪个包，它都只补设计稿没定的部分。

## 结果仍有出入时

把结果和你的设计稿逐页对照。有出入的地方，在 goal 页面上用 **调整结果**（Adjust the result；beta，Settings → Beta）说明是哪个页面、该对上哪个设计文件。goal 会自己把改动做完，设计参考也一直留在 goal 上供会话读：卡片会写明这个 goal 遵循所附的设计稿，调整会用设计稿的语言来做，并像第一次构建那样和它对照。改动更大，或者工作已经合并了，就按 **开一个后续 goal…**（Continue with a follow-up…）：新的 goal 会拿到附件的副本，设计参考也在其中，除非你在它的表单上不带上它们。**根据回答修订** 不适合这里：它改写的是等待批准的 Brief，已经跑过的 goal 没有还能改写的 Brief。

## 设计稿改了的时候

goal 开始之后，设计还会接着改。新版本会自己来到 goal 上，来自 Figma 或者来自 Claude；在你点头之前，什么都不会照它来做。

**来自 Figma。** 存了 Figma token 时，Goalyx 每 5 分钟看一次你的 goal 所依据的那些 Figma 文件（[Settings](./settings.zh.md#tools--keys) 里 Figma 卡片上的 **Watch for new design versions (minutes)**（每隔几分钟查看设计的新版本）；0 就是不看）。算数的改动有两种：

- goal 要做的某个画框在 Figma 里被标为 **Ready for dev**，并且和 goal 手上的那一版不同；
- 文件的版本历史里存了一个更新的、有名字的版本，并且 goal 要做的某个画框在里面不同。

别的编辑都不算，给没改过的画框标 Ready for dev 也不算。第一次看一个文件时，只记下它当时的样子。已取消的 goal 不看；一个 goal 和它的后续 goal 里，只看最新的那一个。

**来自 Claude。** 请 Claude Code、Codex 或 Claude Desktop 里的 agent 把新版本送给这个 goal，比如：“把这个设计的新版本送给做商店的那个 Goalyx goal”。它会调用 Goalyx 的 `send_design_version` 工具，带上 goal、像 `start_from_design` 那样给出的新版本（按路径给出的文件或文件夹、一个 Figma 链接，或者一个小的 HTML 页面），愿意的话再加一句改了什么。交过来的版本总是算数的；这个 goal 之后如果还有后续 goal，就送到最新的那一个。已取消的 goal、委派 goal，以及从另一台电脑带过来的 goal 会拒绝它。

**它在 goal 上等着。** 新版本（它的快照和素材）附在 goal 现有的设计旁边；在它成为设计稿之前，它的小标签显示 **设计的另一个版本**（Other design version）。goal 的 **活动** 标签会记下它。等 goal 能接手时，Inbox 里会出现一项 *设计的新版本*（New design version），把两个版本并排摆出来（手机上一上一下）：各自的名字或版本号、画框的图片（改动过的排在前面；点一张看原尺寸），以及它的页面，在新标签页里运行着打开。下面是改动的画框、版本附带的附言，以及这个 goal 的一个任务花了多少，也就是它已完成任务的中位数：做这次改动的大致价钱；还没有任务完成时不显示。只提供最新的版本，每个版本只问一次。

**应用**（Apply）把新版本设为设计稿；旧的留下当普通附件，小标签是 **设计的另一个版本**。接下来怎样，要看 goal 走到了哪一步：

- **Brief 在等批准，还没有任务开始：** 用新版本重新跑 Clarify；你已经回答的 Decisions 会保留。
- **已经结束（完成、已交付或失败）：** 由一次调整来做新版本，写明两个版本和改动的画框。结果没法原地调整时（**调整结果** 关着或者不在你的许可证里、工作已经合并，或者它的进度文件夹不在了），**应用** 会改为开一个后续 goal，它的 Brief 等你批准。
- **其他情况：** 版本在 goal 上等着，等 goal 走到上面两种情况之一，Inbox 事项才会出现。如果事项出现之后 goal 又往前走了，**应用** 会说明这一点，什么都不改。

**忽略**（Ignore）保留 goal 现有的设计。新版本仍然附着，也不会再来问你。

每个版本最多占一个 goal 20 个附件中的两个。没有空位时，版本不会附上，goal 的 **活动** 标签会说明这一点：移除设计的旧版本，腾出位置。
