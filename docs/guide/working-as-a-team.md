# Working as a team

> English · [中文](./working-as-a-team.zh.md)

With a team licence, a few people who each run Goalyx on their own computer see each other's goals and answer for them, from a browser or a phone, at <https://app.goalyx.ai>. Every goal still runs on the computer that made it, with that computer's coding agents and accounts. The team's cloud shows the goals, carries your answers to the computer, and sends notifications to your phone. It runs no model and holds no code.

![The team's Goals page in the cloud: the filter by computer under the title, then every goal of both computers, what needs someone at the top, each with the computer it is on and whether that computer is online](images/team-goals.png)

## What a team is

A team is made from a **team licence key**. Its licence says how many people it has room for (its **seats**) and how many computers each person may pair. A seat is a person: a member takes one seat however many computers they pair. A single person who wants the cloud has a team of one seat.

There are two kinds of owner, and this page keeps them apart:

- **The team's owner** entered the team key. Only they invite and remove members, and hand the team to another member.
- **A computer's owner** is the member who paired that computer. Only they start goals on it, and change it, from the cloud.

Everyone else is a **member**. Members are equal on goals: each sees every goal of every computer in the team, approves Briefs, answers interviews and the Inbox, and pauses and resumes goals. What a member does is recorded under their name on the goal.

## The owner's first step

The person who owns the team enters its key on their own computer: in **Settings → Licence**, or on the Setup page while the computer holds no licence. A key looks like a solo key, six groups of five letters and digits, so Goalyx first sends it as one. The licence service answers that it is a team key, and a second field appears: **The team owner's email**. Type your email and press **Enter key** again. From the command line: `goalyx licence <key> --email <your email>`.

This makes the team, takes its first seat for you, and pairs this computer as yours. The team is named after your email at first; rename it on the team page. A key may have been issued for one email only: another is then refused. Once the team is made, its key takes your email only. You never hand the key to members: they join by invitation and pair with codes of their own.

![Settings, Licence, on a team's computer: the team, your role, the seats taken, the cloud connected, Check again and Leave the team](images/settings-licence-team.png)

On a team's computer, Settings → Licence also shows the **Team**, **Your role** (Owner or Member), the **Seats** taken (to the team's owner only) and how the **Cloud** connection stands: **Connected**, **Connecting…**, **Not connected**, or that this Goalyx is too old for the cloud and which version to update to. See [Settings → Licence](./settings.md#licence).

## Inviting members

Sign in to the cloud's web app (below) and open **Team**. Under **Invite someone**, type their email, and their name if you like, then press **Invite**. They get a mail with a link that works once, for a week. Accepting it takes a seat, and an invitation holds its seat until it is accepted, withdrawn or a week old, so members and invitations together never pass the seats. When every seat is taken or held, **Invite** waits: remove a member or press **Withdraw** on an invitation first. Inviting the same email again sends a new link in place of the old one. The mail also tells them how their computer joins afterwards: with a pairing code, never with the team's key.

The person who is invited opens the link and presses **Join the team**: that signs them in too, and opens **Team → Computers**, where they get the pairing code for their computer ([below](#pairing-a-computer)).

## Pairing a computer

Each member pairs their own computers. Install Goalyx on the computer first ([install](../operate/install.md)). Then, in the cloud's web app, open **Team**, then its **Computers** tab, and press **Get a pairing code** under **Pair a computer**. The code is ten letters and digits, works once, and only for ten minutes. Enter it on the computer:

- in **Settings → Licence**, in the same field as a licence key, or on the Setup page of a fresh install, which says *Enter your licence key, or the pairing code your team gave you*;
- or in a terminal: `goalyx cloud connect <code>` (the same as `goalyx licence <code>`).

The computer joins the team as yours and connects to the cloud. A computer that held a solo licence becomes the team's: its goals stay where they are, and from then on the team sees them. A computer holds one licence at a time.

A member pairs as many computers as the licence gives each person (three unless it says otherwise). The team page's **Computers** tab lists every computer with its owner, its Goalyx version, its system, and whether it is **online** or **offline**.

## The cloud's web app

Open <https://app.goalyx.ai> in any browser. It works on a phone: add it to the Home Screen to have it as an app (on an iPhone that is also what notifications need, see [Notifications on your phone](#notifications-on-your-phone)).

### Signing in

![The sign-in page: an email, and a link mailed to it](images/team-sign-in.png)

There is no password. Type your email and press **Mail me a link**. If the email is a member's, a link arrives that works once, for 15 minutes, in the browser you open it in; the mail says it in Chinese and in English, and the page it opens has one button, **Sign in** (**登录** in a browser set to Chinese). Whoever asks is told the same, member or not. A sign-in lasts 90 days in that browser, until you press **Sign out**. Nobody signs up here: an account is a member of a team, and a team is made from its key.

Your initial and your name, at the right of the bar at the top, open your menu: your email, the teams you belong to when there are several (choose one to switch to it), **You and this device**, which leads to your own cards on the team page, and **Sign out**. On a phone the bar shows your initial alone. With a theme that puts the menu in a column at the side, the same button sits at the foot of that column.

The cloud holds back whoever asks too often in a short time: many sign-in links or pairing codes from one network, or many invitations from one member. The page then says how long to wait.

### The Inbox

![The team's Inbox: a milestone to look at and a command outside the workspace on one computer, a budget reached on another that is offline](images/team-inbox.png)

The Inbox is the home page: what waits for a person on every computer of the team, each item with the computer it is on and a dot for how that computer stands (green online, hollow offline). It is read from the cloud, so it opens whether the computers are on or not.

The answers are the Inbox's own: **Retry with hint**, **Skip task**, **Abort goal**, **Raise budget**, **Continue**, **Send feedback**, **Retry delivery**, **Mark as delivered**, **Send what I wrote**, **Continue without it**, **Apply**, **Ignore**, **Deny**. Your answer goes to that computer, at once when it is online, or as soon as it is back, and the item says how far it got: queued, sent, done on the computer, or refused there with its reason. Feedback on a milestone is read into a plan on the computer, which waits on the goal's page for someone to apply it: nothing changes unseen.

Two answers are not given here. **Resolve manually** is done on the computer's own pages. **Approve & run once**, for a command outside the workspace, is the computer owner's alone, with a passkey: see [Who may do what](#who-may-do-what).

### Goals

The Goals page lists every goal of every computer, as the Goals page on your computer does: what needs someone hangs as a sign at the top, then the goals at work, then the finished ones. **Filter by computer**, under the title, shows one computer's goals, or **Every computer**'s; each choice says how many goals it has, and with one chosen, the line under the title says how many of all the goals are shown. **Working** and **Finished** show 20 goals a page, with **Previous page** and **Next page** under a board that has more. The filter and the pages are kept in the page's address: a refresh keeps them, the browser's back button steps back through them, and a link you send opens the same view. A goal opens on its computer's own page while that computer is online; while it is offline, it opens from what the cloud last heard ([While a computer is offline](#while-a-computer-is-offline)).

### A computer's own pages

While a computer is online, **Open** beside it on the team page's **Computers** tab, or a goal of it, shows the pages that computer serves, the same as on the computer itself: the goal page with its live log, the Brief page, its Inbox. A strip above them says which computer it is and leads back to the team. Every call goes through that computer's own connection to the cloud and is answered by the computer; nothing of it is kept in the cloud.

On a goal of someone else's computer, **Follow** in that strip sends you its notifications too. A page that is the computer owner's (a new goal, Schedules, Agents, Extensions, Accounts, Settings) tells another member that it is the owner's, and leads back to the computer's goals.

A call that would take minutes (a Brief drafted with AI, a Revise, a hint suggested, a preview started) goes on on the computer, and the page shows it running and updates when it is done. Should a call be cut on its way, the page says that the computer took too long and may still be doing it.

### The team page

![The team page: the Members tab with the seats, two members and an invitation, beside the cards You, The team and This device](images/team-page.png)

**Team** keeps the team's parts in three tabs, each with an address of its own, so a link opens the tab it names:

- **Members**: the seats, the members and the invitations, with **Follow** beside a member; to the team's owner also **Invite someone**, **Make owner**, **Remove** and **Withdraw**.
- **Computers**: **Pair a computer** first, then every computer, with **Open**, **Passkeys** on your own, and **Unpair**.
- **Connected apps**: the team's MCP address with **copy**, the apps you connected, each with **Disconnect**, and for the team's owner **Design recipient** (see [Chat apps and Figma](#chat-apps-and-figma)).

Beside the tabs are your own cards: **You** (your name as the team sees it, the team you are in when you belong to several, **Sign out** and, for a member, **Leave the team…**), **The team** (its name and its licence, for the team's owner) and **This device** (notifications, the language and the look of this browser). On a phone they come after the tab's cards.

## While a computer is offline

A computer that is asleep, stopped or off the network is shown **offline**, with when it was last seen. The cloud still shows what it last heard from it:

- the Goals list and the Inbox;
- a goal's overview: its stage, tasks, milestones and budget;
- its interview, which you can answer;
- its Brief, which you can approve, with its design links.

![A Brief from a computer that is offline, approved from the cloud: the approval waits and is carried out when the computer is back](images/team-offline-goal.png)

What you do there waits for the computer and is carried out once, when it is back, under the same checks as on the computer itself: answers to the Inbox and to the interview, **Approve and run** on a Brief, **Go without this design** on a design link, **Pause** and **Resume**. Each says where it stands until it is done or refused. Changing a Brief is done on its computer. Every other page of an offline computer says it is offline and waits until it is back. A computer whose Goalyx is too old for the cloud shows **needs an update**: nothing is asked of it from the cloud until it is updated.

A Brief's [design links](./bringing-your-own-design.md#design-links) are shown as their cards, as the computer last said. Goalyx reads them on that computer, with its own tokens and sign-ins, so a fix is made there: a card's **What to do** says what to do on it. From the cloud, any member may choose **Go without this design** there. While a link is not resolved, the Brief is not approved from the cloud. **Approve and run** comes back once each link is read or gone without; a **Go without** still waiting for the computer counts, and the approval is carried out after it.

![A Brief from an offline computer with a Claude page Goalyx cannot open: the approval is held, and the card's ! says what to do on that computer, or offers to go without it](images/team-design-links.png)

## Who may do what

The computer decides, not the page: the cloud says who asks, and Goalyx on the computer refuses what that person may not do.

- **Every member**, on every computer: see every goal, open its pages, approve its Brief, go without one of its design links, answer its interview and its Inbox items, pause and resume it, give milestone feedback, follow it, and deny a command outside the workspace.
- **The computer's owner**, signed in: also start goals on that computer (with what the New goal form needs), its Schedules, the Agents page, resuming a coding agent a usage limit paused, and what reaches past a goal's workspace: opening a folder in an editor or a terminal, a push, a delivery, a revert, a deploy, a preview's start and its variables, deleting a goal.
- **The computer's owner, with a passkey**: everything that changes the computer itself, such as Settings and the keys in them, the coding agents' sign-ins, Access, installs of tools and skills, the folder browser and updates, and approving a command outside the workspace. Approving runs that command on the computer, so another member can deny it and never approve it.

A Transfer and a file over 95 MB never go through the cloud: make those on the computer itself. A request made on the computer itself, over your tailnet or from the command line needs no passkey, as before.

## Passkeys

A passkey is how the computer's owner confirms, from the cloud, a change to the computer itself. It lives on the phone or computer you make it on, unlocked by its fingerprint, face or PIN.

### Making one

On the team page's **Computers** tab, press **Passkeys** beside your computer (it must be online), name the passkey, and press **Make a passkey**. Your browser asks you to save it. The page then shows a short code, two groups of four letters and digits.

The passkey counts for nothing yet. Go to the computer itself, open **Settings → Cloud**, and under **Waiting to be confirmed** press **Confirm…** on the passkey whose code matches the one the cloud's page showed, then **Confirm passkey**. Remove one you did not make.

![Settings, Cloud, on the computer: a passkey waiting to be confirmed, a confirmed one, and what was confirmed with it lately](images/settings-cloud.png)

Why on the computer: you sign in to the cloud by a mailed link, so whoever reads your mailbox could sign in as you. A passkey they make waits on a page only you reach, at the computer, and changes nothing until it is confirmed there. Settings → Cloud also lists, newest first, what was let through with a passkey: each confirmation, with who asked and until when it held, and each change made while it held. **Remove** ends a passkey at once.

### Using it

![The passkey prompt on a computer's Settings page in the cloud: confirm with your passkey, one confirmation holds 30 minutes](images/team-passkey.png)

When a page asks something of the computer itself, Goalyx there asks for the passkey first: **Confirm with your passkey**. Press **Use passkey** and unlock it. One confirmation holds **30 minutes** for you on that computer: the changes you make meanwhile pass without another tap. The computer times it, nothing extends it, and restarting Goalyx there ends it. **Not now** changes nothing.

When no passkey is confirmed yet, the same prompt offers to make one, and **I confirmed it there** once you have. A browser without passkeys cannot make or use one: make the change on the computer itself.

## Notifications on your phone

The cloud's web app can show Goalyx's notifications on your phone or computer. On the team page, under **This device**, press **Turn on** beside **Notifications on this device**; the browser asks for permission then, never before. Each device is turned on by itself.

On an iPhone or an iPad, notifications work only for the app on the Home Screen: in Safari, tap Share, then **Add to Home Screen**, open Goalyx from there and turn them on.

What you are told follows the switches on the computer the goal is on, the same as for Telegram and Discord ([Settings → Notifications](./settings.md#notifications)), and the **Push to phones** switch of its **Web Push** card. You are told about the goals on your own computers. To hear about a colleague's, press **Follow** beside them on the team page (every goal they start) or above one of their goals (that goal). A notification about no goal, such as a usage pause, goes to the computer's owner alone. A tap opens the Inbox item, the Brief or the interview round it is about. A notification is sent only while its computer is online; one it decided on while offline is not sent later, and the Inbox shows what waits.

## Chat apps and Figma

A chat app such as Claude, or Figma, can work with your team's computers: list them, look at their goals, and hand a design to one of them, as you.

### Adding Goalyx to an app

1. Copy the address under **Team → Connected apps**: `https://app.goalyx.ai/mcp`.
2. In the app, add a custom connector with that address. On claude.ai it is under **Settings → Connectors**.
3. The app opens a Goalyx page. Sign in with your team's email if it asks, check the app's name and the site it sends you back to, and press **Allow**.

The app gets no key and no password of yours: what it holds lasts an hour and is renewed while you keep it connected.

### Which computer a design goes to

Each of the app's Goalyx tools takes a `computer`, and the chat may name one of the team's computers by its name. **list_computers** lists them, says which are online and which is the design recipient. A call that names no computer goes to the team's **design recipient**, which the team's owner chooses under **Team → Connected apps**, in **Design recipient**; with none chosen, the chat is told to name a computer. A computer that is offline is answered as offline: nothing waits for it.

What a call may do on a computer is that computer's to decide, as for a page you open through the cloud ([Who may do what](#who-may-do-what)): a design you send to a computer that is not yours waits in its Design inbox for its owner.

### What a design from a chat app becomes

**How it travels.** Through the cloud, a design is handed over as an HTML page (100 KB at most), a Figma link, or the public share link of a claude.ai chat or published artifact, which the computer opens and photographs whole at 1440 and 390 pixels wide. A call cannot name files or folders on a computer: those stay with its owner.

**A Figma link is read with the owner's token.** So on a computer that is not yours, a Figma link you send is taken only as a new version of a Figma file the goal was built from; any other file is refused, and its owner can add it to the goal. A Figma link you send with `start_from_design` waits in the Design inbox unread, and the owner reads it when they start the goal.

**On your own computer, with a folder, a goal starts.** Its Brief waits for you, as for a design handed over in Claude Code ([Handing a design over from Claude](./bringing-your-own-design.md#handing-a-design-over-from-claude)). With no folder, or on a computer that is not yours, the design waits in that computer's **Design inbox**, at the top of its Inbox page, and its owner is told on their chats and phones. A folder you name is shown to the owner as your suggestion, which they copy in if they agree. The owner presses **Start a goal**, which opens the New goal form filled in with it, or **Remove**.

**A new version of a design.** Any member can send a goal a newer version of its design (`send_design_version`). The Inbox item it makes is applied by the computer's owner alone: another member may press **Ignore**, and an **Apply** from them is refused, also when it was pressed while the computer was offline.

**When it takes a while.** A Figma snapshot or a share page photographed can take more than a minute. After 80 seconds the chat is told the design is still being prepared: do not send it again. `list_goals` shows the goal once it is made; if preparing it fails, the computer's owner is told.

**When the computer is busy.** A computer prepares three designs from chat apps at a time and photographs one share page at a time; past that, the chat is told the computer is busy, to try again shortly. A Design inbox holds 50 designs; when it is full, the chat is told at once.

**Following your goals from the chat.** `list_goals` and `goal_status` answer every member, and their links open the goal in the cloud's web app.

**Figma tells the team at once.** A computer that watches a Figma file registers Figma's webhooks for it, so a newer version is looked at as soon as Figma says so instead of at the next `figma.watchMinutes`. For that, its Figma token needs write access to webhooks (`webhooks:write`), and its Figma account edit access to the file; without them, the watch still looks every `figma.watchMinutes`.

### Disconnecting an app

**Team → Connected apps** lists the apps you connected, when, and when each was last used. **Disconnect** ends one at once; it asks you to allow it again the next time. Leaving the team, or being removed from it, disconnects them all.

## What leaves your computer

With a team licence, besides the licence check, your computer sends the cloud what the team's pages show while it is away: each goal's title, state, tasks, milestones, cost and budget, the name of its project folder, who started and approved it, its interview, its Brief whole with its design links (each link's address and tool, and how it stands and why, never its picture), and the Inbox items' facts. What looks like a secret is replaced with `[redacted]` first, and every folder of the computer is reduced to its name. A notification's text passes through the cloud while it is delivered and is kept nowhere.

Never sent: the code, diffs, transcripts, attachments, screenshots, the paths of your folders, Settings and the keys in them, the coding agents' sign-ins, Access tokens, the coding agents' settings files, your Conversations, Memory, and the output of commands. A page a member opens while the computer is online is served by the computer, through its connection, and kept nowhere.

The connection is the computer's own, made outward: nothing on your computer listens for the cloud and no port is opened.

## Leaving, handing over, unpairing and removing

There are two ways to leave, and they are not the same: one computer leaves its team, or a person leaves it.

- **Leave the team…** in Settings → Licence, on a computer, unpairs that computer and forgets its licence. Its goals stay; the cloud keeps what it showed of them for 30 days. A solo key or a new pairing code can be entered afterwards. You stay a member, with your other computers.
- **Leave the team…** under **You** on the team page, for a member: you leave the team yourself. The page asks first, and **Leave** confirms. Your seat is freed at once, every computer you paired is unpaired from the team, and you are signed out, in this browser and in every other. Your goals stay on your computers, and coming back takes a new invitation. In a second team you belong to, you stay: sign in again to reach it.
- **Make owner** beside a member (the team's owner only) hands them the team. The page asks first, and **Hand over** confirms. They become the team's owner: they invite and remove members, and the team key pairs a computer only with their email from then on. You stay a member, with your computers and your goals; only the new owner can hand the team back. Every connected computer of the team learns its new role at once, shown under **Your role** in Settings → Licence.
- **The team's owner cannot leave** the team while they own it, and cannot be removed: the **You** card says so. Hand the team to another member first.
- **Unpair** on the team page cuts a computer off at once: its goals no longer show, and nobody reaches it through the cloud. Its goals stay on it. A member unpairs their own computers; the team's owner, any.
- **Remove** a member (the team's owner only): their seat is freed, they are signed out, and their computers are unpaired. Their goals stay on their computers.

On a computer whose person left or was removed, the cloud connection ends at once. At its next licence check, within a day or at once with **Check again** in Settings → Licence, the computer holds no licence: Settings → Licence says so, with the reason that it is not paired with a team any more, and new goals wait until a key or a pairing code is entered. Goals at work finish, and every goal stays on the computer.

Some things only whoever issued the licence can do for a team: ask them, where you got the key, to put the owner's email right when it was mistyped, to hand the team over or remove a member when its owner cannot, to give the licence a new key, or to delete the team. When the owner's email is put right, a sign-in link arrives at the new address. A new key is for a key that leaked, or a team that changed hands while its former owner still knows the key: the old key pairs nothing any more, and every computer already paired keeps working, since it checks in with a pairing of its own; the new key goes to the team's owner. Deleting the team unpairs every computer and signs everyone out; the licence stays, and its key, entered again with an email, makes a new team.

When the team's licence stops, nobody is invited or paired, and its computers start no new work; the goals at work are still shown and answered.

## Solo mode

With a solo licence, none of this exists: there is no team, no Cloud section, and the Web Push card is locked. Nothing leaves the computer but the licence check. To reach Goalyx from your phone, use your tailnet ([remote access](../operate/remote-access.md)), which a team's computer can use as well.
