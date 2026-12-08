<div align="center">

<img src="apps/web/public/logo.png" alt="Goalyx logo" width="96">

# Goalyx

**Write the goal in one sentence. Get back finished, checked, reviewed work.**

Goalyx runs on your own computer and drives your Claude Code, Codex or Antigravity CLI from a web page:<br>
it asks what only you can decide, shows you the plan once, then builds, tests, reviews and delivers on its own.

English · [中文](./README.zh.md)

[Quick start](#quick-start) · [How it works](#how-it-works) · [User guide](docs/guide/) · [Operator docs](docs/operate/)

<br>

<img src="docs/guide/images/goals.png" alt="Goalyx goals across Claude Code and Codex: progress, coding agent, and the controls available for each goal" width="900">

</div>

> Goalyx is the new name of Foundry, from version 4.0.0. Coming from Foundry 3.x? The update does the move by itself:
> [Foundry is now Goalyx](docs/guide/foundry-is-now-goalyx.md).

## Why Goalyx

Claude Code, Codex and Antigravity can carry out a request. Keeping a real piece of work on track is the part left to you: saying what
you actually mean, splitting it up, checking every step, noticing when it drifts, and not letting it burn your plan.
Goalyx does that part.

- **One sentence in**  
  *"Add CSV export to the orders page."* *"A landing page for our studio."* *"Posters for the new drink."*
- **It asks before it plans**  
  It reads your repository first and asks only what the code can't answer — each question with a recommended answer.
- **One plan to approve**  
  The Brief: what it understood, the tasks, how the result will be checked, what it may cost. Edit anything, then approve.
- **You see it before it's done**  
  At milestones it pauses, starts a live preview and waits for your look.
- **Checked, not guessed**  
  Every task has acceptance checks; the whole result is reviewed against them before it is handed over.
- **Your code stays yours**  
  Goalyx runs locally and uses the selected CLI's account: Claude login or ChatGPT sign-in for Codex. Agent inference needs no API key. Work happens on its own branch; your checkout stays unchanged while it runs.
- **You control the spend**  
  Independent model presets pick which model does each job. Time, attempt and concurrency limits apply to both coding agents; USD cost caps apply only to Claude.
- **Built from your design**  
  A Figma link, or a design handed over from Claude, becomes the goal's design. When the design changes, the goal hears of it.
- **On your own or as a team**  
  A team answers each other's goals from a browser or a phone, while every goal still runs on the computer that made it.

## How it works

One workflow for **Claude Code, Codex and Antigravity**. Connect the native accounts independently in **Accounts**, then choose the coding agent for each new goal. The screenshots below use demonstration data.

<table>
<tr>
<td width="50%" valign="top">

**[1 · Describe it](docs/guide/your-first-goal.md#the-new-goal-form)**<br>
Press **New goal**, choose **Claude Code** or **Codex**, select its model preset, and describe the result. Pick a project folder when you are ready to start.

The workflow suite, TDD and Ponytail start from that folder's newest goal, or Settings if there is none. Fields you edit keep your choices.

<img src="docs/guide/images/new-goal.png" alt="New goal with the shared coding agent selector, Codex selected, goal types and view options">

</td>
<td width="50%" valign="top">

**[2 · Answer a few questions](docs/guide/answering-the-interview.md)**<br>
Only what the repository can't settle, each with the reason and a recommendation. Or press **Accept all recommended**.

<img src="docs/guide/images/interview.png" alt="Round 1 of the interview: three questions about a dark mode toggle, each with a recommended option and the reason">

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[3 · Approve the Brief](docs/guide/approving-the-brief.md)**<br>
Review the plan, tasks and acceptance checks. Change what you want, then **Approve & run**. Codex uses time and attempt limits; Claude also supports USD budgets.

<img src="docs/guide/images/brief.png" alt="A Codex goal’s Brief with its understanding, pull request title and approval controls">

</td>
<td width="50%" valign="top">

**[4 · Have a look at milestones](docs/guide/while-it-runs.md#milestones)**<br>
The goal pauses, the preview is already running. Press **Continue**, or say what to change.

<img src="docs/guide/images/milestone.png" alt="A milestone waiting for a look: what Goalyx saw, as a video and two screenshots, and the preview running">

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[5 · Let it run](docs/guide/while-it-runs.md)**<br>
Tasks run in parallel when they can, each checked before it joins the rest. **Agents** brings both coding agents’ sessions together; **Usage** keeps their limits separate.

<img src="docs/guide/images/goal-running.png" alt="A running goal: Clarify and Brief done, Run in progress, acceptance checks and the folder where the work is">

</td>
<td width="50%" valign="top">

**[6 · Only interrupted when it matters](docs/guide/when-goalyx-needs-you.md)**<br>
A blocked task, a conflict, a budget reached: it lands in the **Inbox** with the buttons to fix it — also on Telegram or Discord.

<img src="docs/guide/images/inbox.png" alt="The Inbox with a task that used all its attempts, and the Suggest a hint and Retry with hint buttons">

</td>
</tr>
</table>

When it is done you get the work on its own branch, and — if you chose it — pushed, or as a pull request. See [Getting the result](docs/guide/getting-the-result.md).

## Codex coding agent

Use your Codex CLI with ChatGPT sign-in: tick Codex when the installer asks (or pass `--agent codex`), then sign in.

```sh
curl -fsSL https://raw.githubusercontent.com/louiskhenghao/goalyx-releases/main/install.sh | bash -s -- --agent codex
codex login                   # or Accounts → Sign in to Codex
```

The Codex launch profile defaults to `data-codex/`; the Claude profile defaults to `data/`. Either instance can run both coding agents: choose **Coding agent** on each new goal. The data directory belongs to the instance, not to each goal. Accounts, presets and MCP permissions stay independent. Codex supports ChatGPT sign-in only, and its quota display follows the account's actual windows, including weekly-only accounts.

Goalyx needs a hooks-capable Codex CLI: `goalyx setup` installs one and Setup checks it. See [Codex setup and differences](docs/operate/codex.md) for prerequisites and current limits. Before upgrading an existing instance, read [backup and rollback](docs/operate/updates-and-backup.md#upgrading-to-mixed-provider-goals). The Claude quick start follows below.

## Quick start

What each release brings: [changelog](https://github.com/louiskhenghao/goalyx-releases/blob/main/CHANGELOG.md).

**One line** (macOS, Linux):

```bash
curl -fsSL https://raw.githubusercontent.com/louiskhenghao/goalyx-releases/main/install.sh | bash
# skip the coding-agent question:  … | bash -s -- --agent codex   (or agy for Antigravity, claude,agy, all)
```

It asks which coding agents to use: Claude Code, Codex or Antigravity, and on a Mac whether you want the app or the binary.
**The app** (macOS) puts `Goalyx.app` in Applications: Goalyx runs from the menu bar and starts when you log in.
**The binary** (Linux) runs the compiled `goalyx` from the newest release as a background service. Both are the
release itself, checked against its `SHA256SUMS`, and `goalyx setup` installs what is missing (git, uv, graphify, the
coding agents' CLIs, the GitHub CLI, Node.js, Bun and the optional tools you tick). Since version 3.0 there is no Docker image
and no install from source (ADR-0108): when the
installer finds an earlier install on the computer, it offers to move its goals
([how](docs/operate/install.md#moving-an-earlier-install)). It offers to sign in, opens <http://127.0.0.1:4111> (or
the port it chose), and leaves a `goalyx` command: `goalyx status | logs | stop | start | update | uninstall`, and
Goalyx's own commands too (`goalyx ask`, `goalyx usage`…). Run the line again, or `goalyx update`, to update.

**The app, downloaded** (macOS): `Goalyx-<version>-mac-universal.dmg` from the
[releases](https://github.com/louiskhenghao/goalyx-releases/releases); drag Goalyx onto Applications. It is not
notarized, so the first open needs **System Settings → Privacy & Security → Open Anyway**
([how](docs/operate/install.md#the-app-macos)). Its Setup page installs the tools.

**Your licence key.** Goalyx works with a licence key. Until one is entered, the Setup page asks for it (so does
Settings → Licence): paste it and press **Enter key**. A team's owner enters the team key once, with their email; a
member pairs their computer with a code from the team page ([Working as a team](docs/guide/working-as-a-team.md)).

Open <http://127.0.0.1:4111>, press **New goal**, point it at a repository and describe what you want. The
[Setup](docs/guide/your-first-goal.md#check-the-setup-page) page checks that everything is in place and installs what is missing with one click. Full steps and
remote access from your phone: [Install](docs/operate/install.md).

## Learn more

| I want to… | Read |
|---|---|
| **use Goalyx** — goals, the interview, the Brief, the Inbox, costs | [User guide](docs/guide/) · [中文](docs/guide/README.zh.md) |
| **install and run it** — the app and the binary, remote access, notifications, updates, every setting | [Operator docs](docs/operate/) |
| **build from a design** — a Figma link, a design from Claude, a new version of it | [Bringing your own design](docs/guide/bringing-your-own-design.md) · [中文](docs/guide/bringing-your-own-design.zh.md) |
| **work as a team** — the team's web app, pairing computers, who may do what | [Working as a team](docs/guide/working-as-a-team.md) · [中文](docs/guide/working-as-a-team.zh.md) |
| **update from Foundry 3.x** — what moves, what you will notice, the way back | [Foundry is now Goalyx](docs/guide/foundry-is-now-goalyx.md) · [中文](docs/guide/foundry-is-now-goalyx.zh.md) |

The words Goalyx uses (Goal, Brief, Milestone, Model Preset …) are explained in the [user guide](docs/guide/README.md#words-you-will-meet).
