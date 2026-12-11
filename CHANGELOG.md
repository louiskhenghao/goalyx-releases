# Goalyx releases

## 4.7.1 — 2026-12-11

**Dictation's Local engine uses the model you installed, and Settings → Dictation shows what it hears.**

- fix: With no model chosen, Local used the one recommended for your languages even when another was installed: installing SenseVoice with English ticked left the microphone asking for Parakeet v3. While the recommended model is not installed, Local now uses an installed one that hears your languages, and Settings shows that one in use
- feat: The languages the model in use cannot hear are greyed, and a ticked one it cannot hear gets a line naming the model that hears every language ticked. Your ticks stay as they were
- feat: The Model beside Who tidies is a list of that agent's models, as in Models & limits, with its Write with AI model first and Another model id… for one typed. Changing the agent clears the model
- fix: Two changes made in one click on the Settings page both stay

## 4.7.0 — 2026-12-11

**Voice dictation, a licensed add-on: talk into a text field of Goalyx, and what goes in is clear writing.**

- feat: Goalyx Dictation is an add-on on the licence, beside Goalyx Office; Settings → Licence lists it under Add-ons. Without it no microphone shows anywhere
- feat: A microphone and a wand by the focused text field of Goalyx's pages: a goal's description, a Conversation reply, an Inbox or interview answer, a title. Never by keys, passwords, links, numbers, search or code. On this computer, on another device over the tailnet, and in Goalyx Office. Click it, or hold right ⌥ (right Alt) on its own; Esc stops and puts nothing in; ten minutes at most
- feat: The words as said go in greyed at once. Goalyx's rules take out the ums, the repeats and the slips you corrected, then Tidy with AI writes them for the field (paragraphs and lists, a short reply, a title) in the language you spoke, usually within two seconds. Show original puts back the words as said. A tidy that adds a number, a link or a name you did not say is refused, and the rules' text goes in
- feat: Voice commands, with the wand or right ⌥ + ⇧: "make it shorter", "turn it into a list", "write a reply saying Friday works". A command acts on the selection, the whole field, or writes new text from what the page is about
- feat: Settings → Dictation chooses the speech engine. Local is the default: it runs on this computer for free, with Parakeet v3, SenseVoice or Whisper turbo from sherpa-onnx, downloaded only when you press Install and checked before use. Or a cloud engine with your own key: OpenAI, Groq or another OpenAI-compatible endpoint, ElevenLabs, Gemini, Deepgram (a new key in Tools & keys). Each card shows its price per minute, how the service handles audio, and a Test
- feat: Settings → Dictation also holds the languages you speak, the hold key, Tidy with AI and who tidies, and Your words: names and terms to spell right, with the current goal's own added by Goalyx. It lists the last 20 texts, with Copy and Clear all. Audio is never kept
- feat: Usage and Reports show dictation's model runs as dictation; a cloud engine's minutes stay out of an account's usage windows
- docs: a Dictation page in the guide, in English and Chinese, and ADR-0165 to ADR-0167

## 4.6.3 — 2026-12-08

- fix(engine): Revise with answers has up to twenty minutes, as Clarify has, instead of the five minutes of a one-task draft: a revision that rewrites a large Brief is no longer cut off just before its answer, which the page reported as "the draft session did not return a usable proposal". A draft or Revise that does run out of time, turns or budget now says which
- fix(web): On the Brief page, a change made while the page was reloading the goal (a Revise or Second opinion proposal applied, a note added) is no longer replaced by the saved Brief when the reload lands, which left Save edits on with the change gone
- docs: the guide in English and Chinese: how long a Revise may take, and what the card says when one could not finish

## 4.6.2 — 2026-12-08

- fix(preview): A preview start installs the packages again when a task changed them since they were installed (package.json or a lockfile newer than node_modules), so an app no longer dies with Cannot find module after a task added a package. An install that found nothing to change is not run again at the next start
- fix(preview): An app that stops right after it starts because a command such as Bun is not on this computer, or a package is not installed, gets it installed (the command with Setup's installer) and is started once more; pressing Stop meanwhile keeps it stopped. An install by a package manager this computer lacks (bun install without Bun) installs it first
- docs: the guide in English and Chinese, and ADR-0164: a preview installs what its apps lack

## 4.6.1 — 2026-12-08

- fix(engine): A check or a milestone recording that finds something missing on this computer installs it and runs again, instead of failing: Bun, Node.js, uv, the GitHub CLI or ffmpeg (with Setup's installers), the repository's packages as its lockfile has them, or a milestone script's Chromium. A recording installs the goal's packages before every run, so a package a later task added (Cannot find module …) no longer fails it
- fix(engine): A milestone script that could not load says why, such as the import that is not installed, instead of "the script has no tests"
- feat(setup): goalyx setup and the installer install Bun on Intel and Apple silicon Macs and on Linux, for projects that run on it; the Setup page shows Bun for projects with an Install button
- feat(web): A recording's script and runner log open in a window over the page, the log at its end where a failure is; ⌘-click or Ctrl-click still opens a tab
- docs: the guide in English and Chinese, the install and CLI docs, and ADR-0163: a check installs what this computer lacks and runs once more

## 4.6.0 — 2026-12-07

- fix(engine): Every prompt names each design link of the goal, the ones typed in the description too, with what became of it, and says never to open one or call a design tool's MCP server: a task no longer stops halfway because a Figma MCP server is not allowed in goals
- feat: A design link is checked when it arrives, on the New goal form a second after typing stops and on the goal page, and becomes a card for its tool (Figma, Claude, Ardot, Canva, Framer). The card says in one coloured word whether Goalyx can read it (Read, Needs you, Can't read) and what it holds or why not; What to do gives the reason, the steps and a button for each fix Goalyx can make (a Figma token, Pick frames, Upload an export, Go without this design)
- feat: Goalyx reads a Figma frame itself, in the background, so Create never waits; a whole file asks you to pick the frames to build from, and an export uploaded on a card stands for its link
- feat: The Brief has a Design links section, and Approve and run waits until each link is read, given as an export, or gone without; a goal Goalyx approves itself asks through a Request before its first task instead
- feat: A public design page is photographed when its link arrives, at 1440 and 390 wide with its HTML: a shared Claude chat or published artifact (claude.ai/share/…, claude.ai/public/artifacts/…) and a published Figma site (*.figma.site). A page whose site asks the browser to prove it is a person says so, and offers an export instead
- feat(cloud): The team cloud shows a Brief's design links, read only; any member who may approve can Go without a link, and the cloud holds the approval while a link is unresolved
- docs(guide): Design links as cards, public pages, the Brief waiting for its links, and design links in the team cloud, in English and Chinese, with new pictures
- docs(adr): ADR-0160 to ADR-0162: design links checked when they arrive, read by Goalyx and never opened by a session; reading Ardot recorded and deferred

## 4.5.1 — 2026-12-07

- fix(markitdown): Install built wheels only, so markitdown installs on an Intel Mac: cryptography 49 and later ship no Intel Mac build, and building it from source needed Rust

## 4.5.0 — 2026-12-07

- feat: A goal's Fast mode changes after it is created, until the goal is over: on the goal page (under Acceptance on the Overview), on the Brief, or with `goalyx goal set <id> --pace fast|thorough`. Attempts and reviews that start afterwards run at the new pace; turned off again, the goal gets back the TDD it had
- feat: Delegated goals, and the approval of their Briefs, change until the Brief is approved. Before the planner starts the change simply holds; once it has started, Goalyx asks, then Clarify starts over with the setting and the Decisions you made so far
- feat: A goal's repository folder changes until its Brief is approved (Change… beside the switches, or `goalyx goal set <id> --repo <path>`). Before Clarify made anything in the old folder the change simply holds; afterwards Clarify starts over in the new folder with your Decisions and interview answers, and the old progress folder goes to the Trash (never deleted) with its branch, unless a commit of yours is on it
- feat(web): The New goal form speaks Chinese: its cards, the repository and companion folders, the budget, the Schedule… dialog, the interview depths and Follows
- docs(guide): Changing Fast mode, Delegated goals and the folder after creating a goal (Your first goal, While it runs, Approving the Brief, FAQ), and the Chinese first-goal guide names the form's controls by their Chinese labels

## 4.4.3 — 2026-12-07

- feat(web): The Disclosure card stays short however much the agents said: one row per task with how many lines it has in each list; a row opens the task's lines in a window, and the arrows (or ← and →) step through the other tasks
- feat(web): The Disclosure card moves under Skills on the Overview, so the goal, its review and the cards after them are no longer pushed down by it
- docs(guide): The Disclosure card under Skills, its rows and its window, with a picture of the window

## 4.4.2 — 2026-12-07

- fix(web): A member handed the team key is told it is the owner's alone, and where the pairing code for their own computer comes from (Team → Computers in the cloud's web app)
- fix(cloud): A team key's email refusals tell a member that a pairing code from Team → Computers pairs their computer
- fix(cloud): A new member is told how to pair their computer: in the invitation mail, and by the page joining opens (Team → Computers)
- docs(guide): A member pairs with a code and never the team key, as the invitation, the join page and the licence field now say

## 4.4.1 — 2026-12-07

- fix(setup): An Intel Mac installs nothing through Homebrew, which builds nothing for Intel Macs since its 7.0: the GitHub CLI, Node.js, Codex and Antigravity come from their own downloads, ffmpeg and ffprobe from evermeet.cx, so Setup no longer compiles them from source for an hour or more
- fix(install): Get Docker Desktop without installing Homebrew, whose installer refuses Intel Macs: Docker's own disk image for this Mac's chip, unless an Apple silicon Mac already has Homebrew
- docs: ADR-0157, and the guide's Setup page says how the Install buttons work on an Intel Mac
- docs(credits): FFmpeg on an Intel Mac comes from evermeet.cx's static build

## 4.4.0 — 2026-12-06

- fix(escalation): Refuse an answer the engine would refuse before recording it
- fix(usage): Mark the token-renewing /usage run as Goalyx's session
- fix(office): Refuse Install while Office is installed
- fix(office): Stop an Office download past its size, and fetch only http(s)
- fix(office): Hand Office the address Goalyx's server is bound at
- fix(web): Show a licence without add-ons from an older Instance
- fix(office): Look for a newer Office once the kept licence is read
- fix(office): Release the app token and tailnet port when Office crashes
- fix(office): Serve Office on the tailnet only while Goalyx is served there
- fix(test): Let the env guard tell a list of names from a read
- fix(memory): Read the crash log line as the Hindsight server: <what happened>
- fix(office): Read the crash log line as Goalyx Office: <what happened>
- feat(cloud): Hand each Goalyx the newest Office build its version can run
- docs(office): Goalyx Office in the guide, CONTEXT and ADR-0155
- feat(web): Settings → Office and the header's Office button
- feat(office): Office's state, Install, Update and Remove over HTTP
- feat(office): Run Goalyx Office beside Goalyx
- feat(office): Install and update Goalyx Office from the licence service
- docs(cloud): How Goalyx Office's builds are handed out and uploaded
- feat(cloud): Hand Goalyx Office's latest build to a licence that carries the add-on
- refactor(cloud): Find a licence by its key, or a paired computer by its device token, in one place each
- feat(licence): The contract for fetching Goalyx Office's build from the licence service
- fix(licence): The signed entitlement goes to an app token only
- docs: Add-on in the glossary, and ADR-0154 accepted
- docs(guide): Settings → Licence names the add-ons a licence carries
- docs: App token in the glossary, ADR-0156 accepted
- feat(cloud): the console ticks a licence's add-ons and the service signs them
- feat(access): App tokens, held to the Office line while Access is on
- feat(licence): GET /api/licence/entitlement gives the signed entitlement held
- feat(web): Settings → Licence lists the add-ons under the early features
- feat(licence): the entitlement and GET /api/licence carry add-ons
- feat(engine): Every session carries GOALYX_SESSION, the goal's id or goalyx
- docs: The Office line includes the folder picker a new goal needs
- docs(adr): ADR-0154 to ADR-0156 for Goalyx Office, proposed
- docs(prd): Goalyx Office as a licensed add-on, settled with the maintainer

## 4.3.0 — 2026-12-06

**A tidier team web app, and Settings without what you do not need.**

- **The team's Goals can be filtered by computer.** **Filter by computer** sits under the title whenever there are goals, with each computer's online dot and goal count.
  - **Working** and **Finished** show 20 goals a page, with previous and next under each board.
  - The filter and the pages stay in the address, so a refresh or the back button keeps them.
- **The team page is in tabs.**
  - **Members**: seats, invitations and inviting.
  - **Computers**: pairing a computer, then the list.
  - **Connected apps**: the team's MCP address, now with a copy button, and the design recipient.
  - **You**, **The team** and **This device** sit at the top on the right.
- **Who is signed in shows in the top bar.** Your initial and your name open a menu with your email, the team switch when you belong to more than one team, and **Sign out**. A phone shows the initial alone.
- **Access leaves Settings while nobody holds a token.** One person on their own computer and tailnet needs no lock, and a team signs in to its cloud. For a tailnet or a LAN you share, turn it on with `goalyx access add <name>`, or open `/settings#access`. Once someone holds a token, the section is listed again.

**Also**

- A copy button says "copied" once the text is on the clipboard.
- Menu rows are 44px tall on a touch screen.

## 4.2.0 — 2026-12-05

**Design links: build a goal from a Figma or Claude design, and hear when the design changes.**

- **A Figma link becomes the goal's design.** Save a Figma personal access token under Settings → Tools & keys → Figma. A Figma link on the New goal form then becomes a snapshot of the design:
  - each frame as a picture at 2x, with its sizes, colours and type;
  - the images and icons the frames use.

  The link can point at a frame, a page, or the whole file, where you pick the frames. The coding sessions build from the snapshot and never open Figma.
- **When the design changes, the goal hears of it.** Goalyx watches the Figma files that goals were built from, every 5 minutes by default.
  - A change counts when a frame is newly marked Ready for dev, or a newer named version arrives, and it differs from the goal's version. Ordinary edits count for nothing.
  - It arrives in the Inbox as a **Design update**: both versions side by side, the frames that changed, and an estimate.
  - **Apply** re-runs Clarify while the Brief is waiting, or adjusts a finished goal. **Ignore** closes it.
- **Goalyx's own MCP server.** Claude Code, Codex or Claude Desktop can hand Goalyx a design and start a goal from it, send a goal a new version of its design, or ask how goals stand. Add it with one click under Settings → Tools & keys → Goalyx MCP. A goal's own sessions never reach it, and it cannot approve anything or spend money.
- **On a team, connect claude.ai or Figma to the team's cloud** as a custom connector, signed in with your Goalyx account.
  - A design sent from there goes to the computer the owner picked as the team's design recipient.
  - The owner's own design starts a goal. A member's design waits in the owner's **Design inbox**.
  - If the Figma token may also write webhooks, Figma tells the team about a new version right away.
- **Renew the Figma token in time.** A Figma token lasts 90 days at most. Goalyx keeps the day it expires, and from 7 days before, reminds whoever may renew it: a banner at the top of each page, and a dot on the ⚙ menu that stays until the token is renewed.

**Also**

- Escape closes a dialog, and focus goes back to where it was.
- Signing in to the team's web app no longer forwards you to another site.
- In Chinese, "worker" stays "worker", and judgement calls read 自行判断.

## 4.1.0 — 2026-12-05

**Teams: a few people answer for each other's goals, from a browser or a phone.** Every goal still runs on the computer that made it.

- **A team licence** is entered once, by the team's owner, with their email: this makes the team in Goalyx's cloud and pairs that computer. Members pair their own computers with a one-time **pairing code** from the team page. A seat is a person, however many computers they pair.
- **At <https://app.goalyx.ai>** members sign in with a link sent by email and see every goal of every paired computer: an Inbox of what needs someone, the Goals, and the Briefs and interviews to answer. A computer's own pages open through the cloud while it is online. An answer given while a computer is offline waits and reaches it once, when it is back.
- **What the cloud keeps** is what those pages show, without the computer's file paths and with secrets taken out. Every member answers and approves; starting a goal on a computer, a deploy or a delivery is for that computer's owner; and a change to the computer itself (its settings, accounts, folders, updates) also asks for a **passkey** confirmed on that computer, good for 30 minutes.
- **Notifications on your phone**, the same as Telegram's and Discord's, from the web app (on an iPhone, add it to the Home Screen first).
- **Leave a team, hand it over, remove a member or unpair a computer** from Settings → Licence and the team page. The guide's new page, **Working as a team**, walks through all of it.
- **A solo licence works exactly as before**: nothing but the licence check leaves the computer.

**API keys as accounts.**

- Where the licence allows it (**Connects by** in Settings → Licence), add an Anthropic API key to Claude Code, or an OpenAI key to Codex, under **Accounts**. A key may bring its own endpoint (OpenRouter, a LiteLLM, a provider's Anthropic-compatible API), with a model for each tier and a price for each model.
- Goalyx prices a key's sessions and stops them at the goal's budget. Each key shows what it spent today, in 7 days and this month, and takes a monthly cap. The Budget & time card tells what was billed by use apart from the subscriptions' equivalent.
- A key is used after the subscriptions only when **Fallback after subscriptions** is ticked. A key out of credit rests until it is topped up.
- A licence issued before this version connects by subscription sign-in. Ask whoever issued yours to add API keys to it.

**Also**

- **Chinese.** Settings → Appearance → Language (or the guide's switch) shows Goalyx in Chinese. The pages a phone uses come first: the Inbox, the Brief and interview, the goal page, Settings → Licence and Cloud, and the team's web app and its mails. The other pages follow.
- **Draft with AI, Revise, a Suggestion and the other calls that take minutes** now answer at once, and the page follows the goal until the result is there, so none of them times out.
- `goalyx --version` and `goalyx -v` print the version.

## 4.0.0 — 2026-12-04

**Foundry is now Goalyx, and from this version it works only with a licence key.**

- **Have your licence key at hand before you update.** After the update, enter it under **Settings → Licence**. Without a key Goalyx starts no new goal, and a goal that was at work when you updated waits until the key is entered. This is the first version that asks for a key; no 3.x does.
- **The update moves everything to the new name by itself**: the app (`Goalyx.app`), the command (`goalyx`), the data folder, the home folder and the background service. Your goals, settings and history come along. Nothing is deleted: the old folders stay as the backup.
  - On a Mac, Goalyx is a new app to macOS: starting at login is registered again, and folder permissions are asked for again.
  - The `foundry` command and the `FOUNDRY_*` variables keep working until version 6, and each use says the new name.
  - An added Claude account may ask you to sign in again on a Mac, on the **Accounts** page.
- **A licence says which early features its holder may switch on** (the switches under Beta in Settings). One the licence does not allow is shown locked there.
- **New installs** use `curl -fsSL https://raw.githubusercontent.com/louiskhenghao/goalyx-releases/main/install.sh | bash`. The releases, the user guide and the operator docs are at <https://github.com/louiskhenghao/goalyx-releases>.
- A new mark and icon.
- The guide has a page for people coming from 3.x, **Foundry is now Goalyx**: what moves, what stays as a backup, and the way back.
