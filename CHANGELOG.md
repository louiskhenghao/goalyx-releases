# Goalyx releases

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
