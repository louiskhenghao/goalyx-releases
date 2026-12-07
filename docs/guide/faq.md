# FAQ

> English · [中文](./faq.zh.md)

## Why did it stop?

Once the goal runs, Goalyx stops and asks you only for a short list of reasons: a task that failed several times, two tasks that changed the same lines, a failed final review, a command that would leave your computer, a tool that was denied, a budget reached, a milestone to look at, or a new version of the design to build. Each one appears in the **Inbox** (the number in the top bar) with the buttons to continue. Questions only you can answer come earlier, on the Brief page.

![The Inbox with one item: a task that used all its attempts, with Suggest a hint and Retry with hint](images/inbox.png)

What each one means and what to press: [When Goalyx needs you](./when-goalyx-needs-you.md). If the goal is not in the Inbox but nothing moves, see the next question.

## It looks stuck. Is it?

Probably not. Check in this order:

1. **A yellow banner "*Claude Code* usage limit — new sessions paused"?** The coding agent it names reached its usage limit. Goals on the other coding agents can continue. The banner says when Goalyx retries: at the reported time, or after a delay when no reset is supplied; a retry time does not guarantee recovered quota. **Resume now** on the banner starts sessions again at once. With another account of that coding agent free, **Switch to *account* and continue** on the banner goes on there ([Several accounts](./costs-and-usage.md#several-accounts)).
2. **The Inbox.** A number on the tray icon next to **New goal** means something waits for you.
3. **The task's live log** (goal page → **Tasks** → click the running task). Claude sessions can show `⏱ sub-agent still working · 5m 10s`; Codex uses separate Goalyx-managed Planner sessions and does not emit that native sub-agent heartbeat. Planning often takes 2 to 8 minutes with little output.
4. **The Agents page.** Goalyx-owned running sessions show known activity. External Codex history can show **status unknown**; it cannot prove a process is running.
5. **The ⚙ menu** at the right of the top bar says **Live**. A red dot on the ⚙ button and **Reconnecting…** in the menu mean the page lost contact with Goalyx; reload it, and check that Goalyx is still running.

A task attempt that seems stuck is stopped after 45 minutes by default (**Attempt timeout** in Settings; half as long again, 67 minutes, at xhigh or max effort, whose turns take longer) and resumed, so a real hang does not last; the worker is told its cap so it paces itself. A session that has been silent for five minutes while no tool call is under way is stopped sooner — with Claude Code and Codex, a long test run, a build or a sub-agent at work is never silence. Antigravity reports a tool only once it is done, so for it five silent minutes are enough. A Clarify session stops after 15 minutes, the final review after 30, and the Challenger of a failing final review after 10.

## Can I change the plan after approving?

Not the Brief itself: it is fixed once approved. But you can steer:

- **At a milestone**, write what you want changed and press **Turn into a plan**. It becomes a hint, fix tasks or a new decision.
- **When a task is blocked**, **Retry with hint** tells it what to do differently.
- **Add attachments** on the Overview tab; new sessions receive them.
- **Restart…** a stopped goal from a chosen task.
- For a real change of direction, cancel the goal and create a new one. The work already done stays on its branch.

Before approving, everything is editable: [Approving the Brief](./approving-the-brief.md).

## I ticked Fast mode or Delegated goals, or picked a folder, by mistake. Do I have to start over?

No. The switches sit on the goal page, under **Acceptance** on the Overview, and on the Brief. **Fast mode** changes until the goal is over, for the tasks and reviews that start afterwards. **Delegated goals** changes until you approve the Brief; once the planner has started, the change makes Clarify start over, keeping your Decisions. The **Repository folder** beside them changes until you approve the Brief too, with **Change…**; once Clarify has looked at the first folder, it starts over in the new one. A setting that can no longer change says why. More in [Repository](./your-first-goal.md#repository), [Fast mode](./your-first-goal.md#fast-mode) and [Delegated goals](./your-first-goal.md#delegated-goals).

## How do I make it cheaper?

- Pick the **Economy** or **Balanced** model preset (**Models** on the New goal form, or [Settings → Models & limits](./settings.md#preset-per-goal-type)).
- Tick **Fast mode** for routine goals.
- Set **Effort** to **low** for small goals.
- Mark easy tasks **simple** on the Brief; they run on the preset's **Simple tasks** model and, for Codex, its role effort. Sonnet/Opus examples apply to Claude presets; Codex preset names do not promise a price.
- Set time and attempt limits. Claude also supports a USD budget; Codex and Antigravity do not report or enforce dollar cost.

More in [Costs and usage](./costs-and-usage.md#ways-to-spend-less).

## Where are my files?

- **Your own project folder** is never changed while a goal runs. After a pull request of the goal merges, Goalyx brings the work into it (when that is safe) and removes the progress folder.
- **The work** is in the progress folder next to it, `<project>-goalyx/<goal>/`, and on a branch named `goal/…` in your project. Open it with **Open ▾** on the goal page.
- **Images, videos and CAD exports** go to the output folder you chose, or stay in the progress folder's `artifacts` folder.
- **Attachments** are kept by Goalyx itself, never in your project.

See [Getting the result](./getting-the-result.md).

## What if I don't know git?

You do not need to. Goalyx does all of the git work. What you need to know:

- Your folder stays as it was. The result is a separate folder you can open, use and copy from.
- If Goalyx asks to **Initialize git here**, say yes. It only starts keeping history for the folder.
- Leave delivery on **Local only** until someone who uses GitHub sets it up with you.

## Does it push without asking?

No. With the default **Local only**, Goalyx keeps the result on a local branch; native inference and connected tools still contact their services. It pushes or opens a pull request only if you chose **Push branch**, **Open a PR** or **PR + auto-merge**, and then exactly the steps shown on the Delivery tab. The AI working on tasks cannot push or deploy at all: if it tries, Goalyx blocks it and asks you in the Inbox. See [Getting the result](./getting-the-result.md#delivery-modes).

## How do I undo?

- **Before approving**: **Cancel goal**. Nothing was built.
- **While it runs or after**: your own folder was never changed, so there is nothing to undo there. Delete the goal (**⋯ → Delete goal…**) and tick **Also delete the branch** to throw the work away.
- **After it merged through Goalyx** (**Open a PR** or **PR + auto-merge**): press **Revert…** on the Delivery tab. Goalyx opens a pull request that undoes the merge, and merges it when you ask; see [Reverting a merged goal](./getting-the-result.md#reverting-a-merged-goal). A goal you merged yourself: undo it like any other change, for example with **Revert** on the pull request in GitHub.
- **One task went wrong**: open it and press **Restart from here**, or restart the goal from that task.

## Why is a task "standard"?

Goalyx rates each task **simple**, **standard** or **complex** when it writes the plan, and **standard** is the normal case: typical feature work. The rating picks the model: simple tasks run on the preset's **Simple tasks** model (for Claude, Sonnet in Production; Codex uses its captured model and effort), complex ones on its **Complex tasks** model. You can change it on the Brief before approving. See [Difficulty](./approving-the-brief.md#difficulty).

## Can I use it from my phone?

Yes, if Goalyx's computer stays on and you make it reachable, for example over Tailscale: see [remote-access.md](../operate/remote-access.md). The pages work at phone width. Set **Link base URL** in Settings so notifications link straight to the goal ([Notifications](./settings.md#notifications)). With a team licence there is a second way: the cloud's web app at app.goalyx.ai, with the team's Inbox, its goals and notifications on the phone, and nothing to set up on your network ([Working as a team](./working-as-a-team.md)).

## Can I close the browser or turn off the computer?

Close the browser any time: the work continues. The computer must stay on and awake, since the work runs there. If Goalyx is restarted, interrupted work resumes by itself without using up a retry.

## Can I run several goals at once?

Yes. Goals on every coding agent share the limit **Concurrent agent sessions** (3 by default, in [Settings → Models & limits](./settings.md#limits)), so more goals at once means each one moves slower. Two goals on the same project do not see each other's work until you merge it.

## Can Claude and Codex share one instance?

Yes. Choose **Coding agent** on New goal. The goal keeps it through planning, work, retries and reviews. **Accounts** signs each coding agent in separately; signing out one leaves the other unchanged. Codex uses ChatGPT device sign-in only. Settings has independent model presets, and Extensions keeps MCP permissions separate.

## Why do I see only a weekly Codex limit?

That is valid. Goalyx shows only windows returned for your account. It does not add a five-hour limit when none is returned. **Refresh quota** reads account metadata without inference; **Goalyx activity · last 7 days** is local history, not another account limit. See [Costs and usage](./costs-and-usage.md#codex-accounting).

## What does "over-delivered" mean?

All the **must** checks passed (what you asked for) and the **stretch** checks too (extras you accepted on the Brief). "Done" means only the must checks passed.

## Can I add information after the goal started?

Yes. Add files or links under **Attachments** on the goal's Overview tab; every new session receives them. To change what gets built, use a milestone or a hint (see [Can I change the plan after approving?](#can-i-change-the-plan-after-approving)).

## The installed app shows old data and has no reload button

When Goalyx is installed as an app (Chrome's **Install**, Safari's **Add to Dock** or a phone's home screen) it runs in a window of its own, without the browser's reload button, and its live connection drops while the window sleeps. Goalyx now fetches everything again by itself when the connection comes back and when the window returns to the front after a while away; when a screen still looks stale, open the ⚙ menu and press **Refresh page**, which loads the page again. Only the page: the goals that are running carry on.

## My browser keeps opening the Antigravity sign-in page

Goalyx reads Antigravity's quota and sign-in by running `agy` in the background, for the usage in the top bar, Setup and Accounts. When agy's sign-in has lapsed and it cannot renew it silently (an expired sign-in while the network blinks, say), agy asks for a new one by opening Google's sign-in page, which used to happen on every read. Goalyx now runs those reads, and the agy sessions of a goal, so that agy cannot open a browser: Setup and Accounts say **not signed in** instead, a goal's session ends at once saying Antigravity is not signed in, and the top bar asks agy again only every ten minutes until it is signed in. To sign in again, press **Sign in** on Setup or **Sign in to Antigravity** on Accounts: that one does open Google's page, because you asked for it. Finish within a minute, or paste the code the page gives you. Running `agy` once in a terminal works too.

## What happens when my licence ends?

From version 4, Goalyx installed as the app or the binary starts no new work without an active licence: no new goal, no Follow-up, no scheduled run, no Adjustment. Nothing else stops. A goal at work finishes, a goal that stopped can be resumed, and everything you made stays readable. In the last 14 days a notice at the top of the Goals page names the day, and a message goes to your notification channels 14 days and 3 days before. Enter another key, or press **Check again** once the licence was extended, under [Licence](./settings.md#licence) in Settings.

## Where did Foundry go?

It is called Goalyx from version 4.0.0. The update moves the app, the data and the command to the new name by itself, and keeps the old folders as a backup. `foundry` and `FOUNDRY_…` variables keep working until version 6. What moves, what you will notice and the way back: [Foundry is now Goalyx](./foundry-is-now-goalyx.md).
