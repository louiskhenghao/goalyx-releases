# Bringing your own design

You already designed the screens, in Claude Design, Figma or by hand, and you want the result to look like them, not like something the agents imagined. This page says how to hand that design to a goal, and what Goalyx does with it.

## A link, or the files

A design can come as a link or as files. Goalyx reads a Figma link itself, with a Figma token ([Figma links](#figma-links)), and photographs a public page itself: a shared Claude chat or published artifact, or a Figma Make file or Site once it is published at `figma.site` ([Design links](#design-links)). It cannot open a Claude page behind a sign-in, or an Ardot, Canva or Framer page. The sessions that build your goal never open a design link at all: they read only the files Goalyx made from it, or the ones you attached. A link gets a card that says which it is as soon as you add it: see [Design links](#design-links).

For a page Goalyx cannot read, export the design from the tool: an HTML file or a zip (what Claude Design and Figma give you), or screenshots of every screen. Attach the files under the description, with **Files** or by dropping or pasting them, or with **Upload an export** on the link's card. A zip is unpacked when it arrives, so the sessions read every file in it.

The agent in Claude Code, Codex or Claude Desktop can also hand a design to Goalyx itself, starting the goal for you: see [Handing a design over from Claude](#handing-a-design-over-from-claude).

## Design links

![The Brief's Design links: a Figma frame read, a Claude page Goalyx cannot open, a public Claude page photographed, and a link to a whole Figma file waiting for its frames](images/design-links.png)

A link into Figma, Claude, Ardot, Canva or Framer, written in the description or added with **Link**, becomes a card for its tool in the attachments area, on the New goal form and on the goal page alike. A link from the description is marked **in the description**. The card shows the file's name and picture when the tool gives them, and how the link stands: a word in that state's colour, then what the link holds or why it cannot be read:

- **Checking the link…**, then **Reading … from Figma…**, or **Photographing the page…** for a public page (blue): Goalyx is reading the design in the background. The form stays usable and **Create** does not wait: a goal made meanwhile gets the design when the read ends, and its Clarify waits for it, 5 minutes at most.
- **Read** (green): the frames are the goal's design reference, with their version and when they were read. **Photographed at 1440 and 390 wide** for a public page, and **Read from the export …** when you gave an export instead.
- **Needs you** (yellow), with **A whole file: pick the frames to build from**: press **Pick frames** on the card.
- **Can’t read** (red), with why: Goalyx cannot read the link, and the card has **What to do**.
- **Going without this design** (grey): you chose to build without it.

The form checks a link about a second after you stop typing, and the goal page as soon as the link is added. Nothing on the form waits for a check or a read.

**Public pages are photographed.** A shared Claude chat (`https://claude.ai/share/…`), a published Claude artifact (`https://claude.ai/public/artifacts/…`) and a Figma Make file or Site published at `https://<name>.figma.site` need no sign-in. This computer opens the page in its own Chromium, photographs it whole at 1440 and 390 pixels wide and keeps the HTML it rendered: one zip, the goal's design reference. A page that leads to a sign-in, asks for a password, answers an error or says it is not found is unread. So is a page whose site stops the browser to make it prove it is a person (a bot check, which Goalyx never answers): claude.ai can do this to a published artifact. Then upload an export, or have Claude send the design itself ([Handing a design over from Claude](#handing-a-design-over-from-claude)). A public page is not watched: when it changes, press ↻ (**Photograph the page again**) on its card on the goal page. Before the work starts, the new photograph replaces the old one; after that, it waits as a Design update ([When the design changes](#when-the-design-changes)). Photographing needs Chromium ([Settings → Preview & self-check](./settings.md#preview--self-check)): without it the card says so, and installing it photographs every page it held back.

![The New goal form: a Figma frame read and a public Claude page photographed while the form is filled in, and a Claude page Goalyx cannot open](images/new-goal-design-links.png)

**What to do** opens why Goalyx cannot read the link, the steps, and a button for each fix Goalyx can make itself, **Go without this design** among them:

| The card says | What to do |
|---|---|
| No Figma token, or Figma refused it | **Add the token** or **Renew the token** opens Settings → Tools & keys → Figma. Once a token is saved, every Figma link it held back is read again |
| The token's account cannot open the file | Ask the file's owner to share it with that account, then press **Check again** |
| The plan or the seat allows too few calls | Export the frames and press **Upload an export** |
| Figma asked to wait | **Check again** after the time it names |
| The frame is gone from the file, or there are too many | **Pick frames** |
| A Figma Make file or Site | Figma's API cannot read it: publish it and add its `figma.site` link instead, or **Upload an export** |
| A Figma Slides deck | Figma's API cannot read it: **Upload an export** |
| A Claude page behind a sign-in | **Upload an export**, or share it publicly and add that link instead. Or, on the goal page, **Add Goalyx to Claude**, then paste the sentence the card gives into the chat that made the design ([Handing a design over from Claude](#handing-a-design-over-from-claude)) |
| A public page that did not open | It asked for a sign-in or a password, answered an error, or is gone: make it public again (with no password), then press **Check again** |
| A site that asked for a person | The page's site asked the browser to prove it is a person (a bot check), which Goalyx does not answer: **Upload an export**. For a Claude page, on the goal page, **Add Goalyx to Claude**, then paste the sentence the card gives into the chat that made the design |
| No Chromium on this computer | **Install Chromium** opens Settings → Preview & self-check; once it is installed, the page is photographed by itself |
| Ardot, Canva or Framer | Goalyx does not read them (Ardot not yet): **Upload an export** |
| A team member added it | **Check again** reads it with your Figma token |

An export uploaded on a card becomes the design reference and stands for that link. On the goal page and the Brief, **Or use a design already attached** lets a file you attached earlier stand for it.

![The ! of a Claude link on the Brief: why, what to do, and the fixes](images/design-link-fix.png)

**The Brief waits for every link.** The Brief has a **Design links** block with the card of every link, the read ones too. While a link is unread or waits for its frames, **Approve & run** waits and says how many links are not resolved: read each, upload an export, or choose **Go without this design** under the card's **What to do**. When a link is read after the Brief was written, the block offers **Re-run Clarify with the design**: the Brief is written again from the design, and the Decisions you answered are kept.

A goal whose Brief Goalyx approves itself (a Schedule, a Delegated goal, `--auto-approve`) asks before its first task starts instead: one Inbox Request names the links and why each is unread, and takes an export, or **Continue without it**.

A link added while the goal is being built is checked and read at once. Running tasks are left alone, and the new design waits as a Design update ([When the design changes](#when-the-design-changes)). A Figma link a team member adds through the cloud is not read with your token until you press **Check again** on its card. While your computer is away, the team's cloud shows the Brief's links as cards: a member may go without one there, and the Brief waits for its links there as it does here ([Working as a team](./working-as-a-team.md#while-a-computer-is-offline)).

Every session is told each link with what became of it (read, an export given, gone without, or unread and why), and never to open one or call a design tool's MCP server for it.

## Figma links

With a Figma token in Settings, Goalyx reads a Figma design itself, through Figma's API, and a Figma link in a goal becomes its design reference, on the New goal form or added later. The sessions still never open Figma: they read what Goalyx took from it.

**The token.** In Figma, open Settings → Security → Personal access tokens and press Generate new token. Give it read-only access to file content, file metadata, file versions and current user. On a team, add write access to webhooks too, so Figma tells the team of a new version at once ([Working as a team](./working-as-a-team.md)). In Goalyx, open Settings → Tools & keys, open the **Figma** card under **Design handoff — out of a goal’s reach**, paste the token into **Figma token** and press **Save**: the card tries it at once and says **Connected as** your Figma handle, or why Figma refused it. **Test** tries the saved token again; **Remove** forgets it. The token stays on this computer: no coding session gets it, and a Transfer leaves it behind. Figma lets a personal token live 90 days at most, and its API does not say when a token expires, so Goalyx keeps the day itself: when you paste a token, the card's **Expires** field holds today + 90 days; if you chose a shorter time when you made the token, pick the day Figma showed. The card then says **Expires on** that day. From 7 days before, and once it has passed, Goalyx reminds you to renew the token, since a goal's Figma file is watched for new versions only while the token works: a banner at the top of each page, yellow and then red, until you dismiss it (dismissed while the token is about to expire, it comes back once when it has expired), and a dot on the ⚙ button, on its **Settings** item and on **Tools & keys** in Settings' menu (a **Renew** plate), which stay until the token is renewed. The card itself says **Replace soon**, then **Expired**, and its [MCP tools](#handing-a-design-over-from-claude) say so when they read a Figma link. The reminder is for whoever may change this Goalyx's Settings: through the cloud, a member who does not own the computer sees none of it. Make a new token and save it over the old one. A token set only through the environment (`GOALYX_FIGMA_TOKEN`) gets no reminder unless its day is given too (`GOALYX_FIGMA_TOKEN_EXPIRES_AT`). The day only reminds: Goalyx still tries the token, and Figma's refusal is what says it no longer works.

**A frame or the whole file.** Write the link in the description, or add it with **Link** under it. A link to a frame or a page (Figma's **Copy link to selection** gives one, with `node-id` in it) is read at once, in the background, and its card says so. A link to the whole file waits for its frames: **Pick frames** on its card opens **Pick the frames to build from**, each page of the file with its top-level frames, their names and sizes. Tick the screens the goal builds (**Tick all** ticks a page's frames; at most 50 in one snapshot) and press **Take a snapshot**. A FigJam board is read like a design.

**The snapshot is a Design version.** The link becomes two attachments. The first, shown as **Figma ·** and the version (its name, when the version was named in Figma), is the design reference: each frame as a picture at 2x, and `structure.md` with the frames' sizes, auto layout, colours, type, radii and spacing, all at the version the file had when you added the link. The result follows that version, whatever changes in Figma afterwards, and the reviewers compare the screens with it. A newer version reaches the goal once it is marked Ready for dev or named in Figma: see [When the design changes](#when-the-design-changes).

**The assets.** The second attachment, **Figma assets** with the same version, holds the pictures and icons the frames use: the layers marked for export in Figma and the images in the frames. Unlike the design reference, they may go into the code: the workers copy the ones it uses into the repository instead of redrawing them. It has no **Design reference** chip, since it is not the design, and it is there only when the frames use any.

**When Figma refuses.** Figma allows a file on its Starter plan, or a person with a View seat, only a handful of the calls a snapshot needs each month. A token runs out or is revoked, and a file may not be shared with the token's account. The card's **What to do** says which, and what to do: see [Design links](#design-links). Without a token, the card says so and offers **Add the token**.

## Handing a design over from Claude

Goalyx answers MCP itself, so the agent in Claude Code, Codex or Claude Desktop can hand it a design and start a goal from it. The agent does the handing over, from where the design is, so nothing needs a sign-in that Goalyx's sessions do not have.

**Add Goalyx once.** Open Settings → Tools & keys and the **Goalyx MCP** card under **Design handoff — out of a goal’s reach**. It shows the address Goalyx answers MCP at, and a row each for Claude Code, Codex and Claude Desktop: press **Add** on the ones you use (one that is not on this computer says so). Claude Code and Codex get it over HTTP; Claude Desktop gets it in its `claude_desktop_config.json`, as `goalyx mcp`, so restart Claude Desktop afterwards. What the add did is shown under its row. With [Access](./settings.md#access) on, the client carries your own token: Claude Code and Claude Desktop keep it in their config files, in plain text, and Codex reads it from `GOALYX_TOKEN` in the environment it starts in, which you set there. A goal's own sessions never reach this server, and Antigravity is not offered it, since it gives every session every server it has.

**Then ask for a goal.** Export or hand off the design so its files are on this computer, then ask the agent, in Claude Code, Codex or Claude Desktop, to start a Goalyx goal from it, naming the repository the code goes into, for example: "start a Goalyx goal that builds this design into ~/code/shop". The agent calls Goalyx's `start_from_design` tool with a description, the repository folder (a git repository with at least one commit) and the design: its files or its folder by path (a folder is zipped, leaving out links, `.git`, `node_modules` and `.env` files, and refused past 2,000 files or 25 MB), a Figma link (read with the Figma token, as above), or, for a small design on no disk, the HTML page itself. Paths must be inside the folders Goalyx may open (**Folder browser roots** under [Safety](./settings.md#safety)). Handed over by path, the design never passes through the model.

**A public page works too.** A design can be handed over by the link of its public page: a shared Claude chat (`https://claude.ai/share/…`), a published Claude artifact (`https://claude.ai/public/artifacts/…`), or a Figma Make file or Site published at `https://<name>.figma.site`. This computer opens the page in its own Chromium, photographs it whole at 1440 and 390 pixels wide and keeps the HTML it rendered, and the zip of the three becomes the design reference. Any other link is refused, and so is a page that leads anywhere but its own site, that answers with an error, that says *Page not found* (a link mistyped, deleted or not public), or that asks for a password. So is a page whose site asks the browser to prove it is a person (a bot check): Claude then sends the design's files, or its `html`, instead. One page is photographed at a time; with three more waiting, another is refused as busy, to send again in a few minutes. It needs Chromium installed ([Settings → Preview & self-check](./settings.md#preview--self-check)).

**With no folder, it waits in the Design inbox.** When the agent names no repository folder, no goal starts: the design waits in the **Design inbox**, at the top of the [Inbox](./when-goalyx-needs-you.md) page, with its description, who sent it and when, and its files. **Start a goal** opens the New goal form filled in with it (the description, the folder if one was named, the design's files): choose what is missing and create the goal, which takes the design out of the inbox. **Remove** deletes it and its files. A design a team member sends to your computer through the team's cloud waits there too ([Working as a team](./working-as-a-team.md#what-a-design-from-a-chat-app-becomes)): the folder they named is shown under the folder field as their suggestion, for you to copy in, and a Figma link they sent is put under the description, where its card reads it with your token. At most 50 designs wait; a full Design inbox is said to the sender at once.

**The goal waits for you, like any other.** The design becomes its design reference, and the goal goes through Clarify: its Brief waits on the goal page for your approval, so nothing is built before you have read it. The agent answers with the goal's page. To follow it from there, ask how it stands: `list_goals` lists your goals with their pages, and `goal_status` says whether a goal's Brief or its questions wait for you, how many tasks are done and what it has cost so far. A later version of the design goes to the same goal with `send_design_version`: see [When the design changes](#when-the-design-changes).

## The design reference

A picture, an HTML page or a zip is marked **Design reference** when you attach it to a code goal (a goal of another kind keeps its pictures as references or Subjects; click the chip to mark one anyway). The chip on the attachment says so; click it to make the file an ordinary reference again, and click it again to make it the design. Documents and links cannot be the design. You can attach a design later: with **Upload an export** on a link's card, or on the goal page, then press **Re-run Clarify with the design** in the Brief's Design links (or **Re-run Clarify** on the Brief page), so the Brief is written from it; the Decisions you already answered are kept. A Brief written before this release may still ask about a link as a question of its own, with its own drop zone.

A design reference is the law for the goal: what it shows is built as it shows it, pages, sections, layout, copy, colours, type, components and the states it draws. An HTML export is read as source material, so the sessions port its markup, styles and tokens into your project instead of guessing them from a picture.

## What the Brief does with it

With a design attached, the Clarifier does not propose style directions for you to pick from. The Brief shows one card, **From your design**, already picked: the colours and typefaces the Clarifier read from your files. The design itself, not the card, is what the workers follow.

The Clarifier opens every design file, writes an inventory of it (each page, its sections and components, the states it shows, the copy) into its notes for the planner, and gives every page the design shows a goal-level check named **Matches the design: &lt;page&gt;**, judged by the goal reviewer. What your design does not show but the work needs, an empty list, a loading or error state, a phone width, is listed as an assumption saying how it will be done in your design's language; change any of them on the Brief page. The planner gives each page its own task, naming the design file it follows, with a check against it.

## What the workers do with it

Every worker on a page sees the design reference right after its task, before any style direction, with the rule that the design wins wherever a style direction or a design skill would say otherwise. The design skill of the goal (see [Settings explained](./settings.md#skills)) is still there, for what the design leaves open: states it does not show, how the page behaves on a phone, accessibility, motion. It fills those gaps in your design's language; it never re-chooses the direction.

The reviewers compare, too. Before a page task is reviewed, Goalyx starts the task's app from its own worktree, photographs it at 1440 and 390 pixels and hands the pictures to the task reviewer beside your design files; the goal reviewer gets the same pictures of the merged result. The rule is the same for both: a section, element or state your design shows that is missing or re-designed is a blocker, a drift of a few pixels or a shade is a note. Goalyx also checks by content that none of your design files was committed into the project (a port is fine, a copy is not). **Compare the screens with the attached design** under Settings → New goal defaults turns the pictures off; the reviewers then judge from the code alone and say so.

## Design skills per goal

The design skill set a goal's UI tasks follow comes from Settings → Skills → **Design skills**. A code goal may pick another on the New goal form, under the kind of goal: **Design skills** lists the packs, with Settings' pack first and the ones not installed for your coding agent marked. From the command line, `goalyx goal new … --design-pack bencium` does the same. With a design attached, the pack only fills what the design leaves open, whichever you pick.

## If the result still differs

Look at the result against your design page by page. Where it differs, use **Adjust the result** (beta, Settings → Beta) on the goal page and name the page and the design file it should match. The goal carries the change out itself, and the design reference stays attached for the sessions to read: the card says the goal follows the attached design, and an adjustment is made in the design's language and compared with it, the way the first build was. For a bigger change, or once the work was merged, press **Continue with a follow-up…**: the new goal gets copies of the attachments, the design reference among them, unless you leave them behind on its form. **Revise with answers** is not for this: it rewrites a Brief that waits for approval, and a goal that has run has none left to rewrite.

## When the design changes

The design goes on changing after the goal starts. A new version reaches the goal by itself, from Figma or from Claude, and nothing is built from it until you say so.

**From Figma.** While a Figma token is saved, Goalyx looks at the Figma files your goals were built from every 5 minutes (**Watch for new design versions (minutes)** on the Figma card in [Settings](./settings.md#tools--keys); 0 turns the watch off). Two changes count:

- a frame the goal builds is marked **Ready for dev** in Figma and differs from the goal's version of it;
- a newer named version is saved in the file's version history, and a frame the goal builds differs in it.

Any other edit counts for nothing, and so does a Ready for dev mark on a frame that did not change. The first look at a file only notes where it stands. A cancelled goal is not watched, and of a goal and its Follow-ups only the latest is.

**From Claude.** Ask the agent in Claude Code, Codex or Claude Desktop to send the new version to the goal, for example: "send this new version of the design to the Goalyx goal for the shop". It calls Goalyx's `send_design_version` tool with the goal, the new version as for `start_from_design` (its files or folder by path, a Figma link, or a small HTML page) and, if it likes, a note on what changed. A version handed over always counts; when Follow-ups came after the goal, it goes to the latest of them. A cancelled goal, a delegated goal and one brought over from another computer refuse it.

**It waits on the goal.** The new version, its snapshot and its assets, is attached beside the design the goal has, and its chip reads **Other design version** while it is not the design. The goal's Activity notes it. When the goal can take it, an Inbox item, *New design version*, puts the two versions side by side (one above the other on a phone): each by its name or version, its frames as pictures with the changed ones first (click one for its full size), and its pages, which open running in a new tab. Under them are the frames that changed, the note the version came with, and what a task of this goal has cost, the median of the tasks it finished: a rough price for building the change, left out until a task has finished. Only the newest version is offered, and each version once.

**Apply** makes the new version the design reference; the old one stays as an ordinary attachment, with the **Other design version** chip. What follows depends on where the goal is:

- **Its Brief waits for approval and no task has started:** Clarify runs again with the new version; the Decisions you answered are kept.
- **It finished (done, delivered or failed):** an Adjustment builds the new version, naming both versions and the frames that changed. When the result cannot be adjusted in place (**Adjust the result** is off or not in your licence, the work was merged, or its progress folder is gone), Apply starts a Follow-up instead, whose Brief waits for your approval.
- **Anything else:** the version waits on the goal, and the Inbox item comes when the goal gets to one of the two. If the goal has moved on since the item came, Apply says so and changes nothing.

**Ignore** keeps the design the goal has. The new version stays attached, and it is not offered again.

Each version takes up to two of a goal's 20 attachments. When there is no room left, the version is not attached and the goal's Activity says so: remove old versions of the design to make room.
