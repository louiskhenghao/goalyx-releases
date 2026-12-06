# Remote access: run Goalyx at home, use it from anywhere

Goalyx drives Claude Code, Codex or Antigravity against repositories on **one machine** — that machine does the work, and the web UI
is how you steer it. This guide makes that machine reachable from your phone or laptop wherever you are, and
keeps it working while you are away, using [Tailscale](https://tailscale.com) (a WireGuard mesh: only devices
signed in to *your* tailnet can reach it — no port forwarding, no public exposure).

**Why not just open the port?** The UI has no login until you give people tokens ([below](#give-each-person-a-token)), and a token is a light lock, not a perimeter. Anyone who can reach port 4111 can create goals, approve
Briefs, push branches with your `gh` login and use either signed-in backend’s quota. So the rule is simple: Goalyx
stays on loopback, and Tailscale is the only door. Never publish it to the internet, never use `tailscale funnel`.

You need a machine that stays on (a Mac mini, a desktop, a home server, a VPS) with Goalyx already working on it,
the app on a Mac or the binary on Linux (both in [install.md](./install.md)), and a free Tailscale account.

**Two ways in.** The tailnet below works with any licence, and is the only way with a solo licence. With a team
licence there is a second: the team's cloud, where every member of the team opens the goals of every paired computer
from a browser or a phone at `https://app.goalyx.ai` ([The cloud](#the-cloud-with-a-team-licence) below). The two do
not exclude each other: a team's computer is still reached over its tailnet as before.

---

## 1. Put the machine and your devices on one tailnet

Install Tailscale on the Goalyx machine and on every device you will use it from, signed in to the same account:

- macOS / Windows / Linux: <https://tailscale.com/download> (Linux servers: `curl -fsSL https://tailscale.com/install.sh | sh && sudo tailscale up`)
- iPhone / Android: the Tailscale app from the store

Check from the Goalyx machine:

```bash
tailscale status        # lists every device on your tailnet; note this machine's name (e.g. mac-mini)
tailscale ip -4         # its tailnet address, 100.x.y.z
```

Enable **MagicDNS** and **HTTPS certificates** once in the admin console (<https://login.tailscale.com/admin/dns>) —
both are one toggle, and they give you a stable `https://mac-mini.<tailnet>.ts.net` name instead of an IP.

## 2. Expose Goalyx on the tailnet — and nowhere else

Goalyx keeps listening on `127.0.0.1:4111` exactly as it does today. Tailscale proxies it onto the tailnet with
HTTPS, using the machine's own certificate:

```bash
tailscale serve --bg 4111
tailscale serve status     # → https://mac-mini.<tailnet>.ts.net  proxy http://127.0.0.1:4111
```

That is the whole exposure step. `--bg` makes it persist across reboots. The app and the binary listen on
`127.0.0.1:4111`, which is what `serve` forwards to; when Goalyx chose another port because 4111 was taken, use that
one (**Settings → Engine (install) → Port** shows it). The live WebSocket goes through it too.

Open `https://mac-mini.<tailnet>.ts.net` on your phone (Wi-Fi off, to prove the point). The header's live dot
should be green.

> **Alternative without `serve`** — bind Goalyx to the tailnet address directly: Settings → Engine (install)
> → Host = `100.x.y.z` (takes effect after a restart). You get plain
> `http://100.x.y.z:4111` without a certificate, and the engine no longer listens on loopback: on that machine
> open the same address in the browser and give the CLI `GOALYX_URL=http://100.x.y.z:4111`. Only do this if
> `serve` is unavailable on your Tailscale plan; never use `0.0.0.0`.

To undo: `tailscale serve reset`.

### Give each person a token

One tailnet, two or three people? Turn on **Access** (`goalyx access add <name>` on the machine, or Settings at
`/settings#access`; Settings lists the section only while someone holds a token): each person gets a token, shown once. From then on every request to Goalyx needs one — the sign-in page
takes it in a browser and keeps it in a cookie for 90 days; the CLI reads `GOALYX_TOKEN` — and a goal, a Brief
approval or an Inbox answer is recorded under the person's name (the goal page says *asked by Ada, Brief approved by
Bob*). The first token signs in the browser that made it, so turning Access on locks no one out; revoke a token to
take it back, revoke them all to turn Access off. Tokens are kept as fingerprints in `access.json` beside the data,
never in the event log and never in a Transfer. It is a light lock for people you already share a tailnet with, not a
reason to open the port to the internet: everything in the checklist below still holds.

## 3. Keep it working while you are away

Remote access is only useful if the machine keeps running goals after you close the lid or the terminal.

### The engine as a service

The installer already runs Goalyx this way ([install.md](./install.md)):

- **The app (macOS)** starts at login (**Start at Login** in its menu, ticked the first time it opens) and starts the
  engine again if it stops. It runs in your user session, so the `claude` login in the Keychain is available.
- **The binary (Linux)** runs as a `systemd --user` service, `~/.config/systemd/user/goalyx.service`, which restarts it
  if it stops. The installer turns on lingering, so the service keeps running after you log out; when it could not, it
  says so, and `sudo loginctl enable-linger "$USER"` does it. Its log: `goalyx logs`, or
  `journalctl --user -u goalyx -f`.
- **The binary on macOS** (`--mode binary`) runs as a LaunchAgent, `~/Library/LaunchAgents/ai.goalyx.server.plist`,
  which starts at login and restarts it if it stops.

The app starts the engine with the `PATH` your login shell has. The binary's service keeps the `PATH` of the terminal
that installed it: after installing a coding agent's CLI somewhere new, run `goalyx restart` from a terminal that finds
it, which writes the service again with that `PATH`. The binary's service, systemd or launchd, sets
`GOALYX_SUPERVISED=1`, so a one-click update simply exits when it is done and the service manager brings the new
version up; the app swaps itself (see [updates-and-backup.md](./updates-and-backup.md#self-update)).

The binary's service starts with `GOALYX_PROVIDER` set to the first coding agent you chose at install, which picks its
data folder (`data-codex/` for Codex). To add Codex goals to an existing Claude-profile install, keep its profile and
data folder; sign into Codex in **Accounts** instead. Services do not inherit your interactive shell’s variables.

### The machine itself must not sleep

- **macOS**: System Settings → Energy (or Battery → Options) → *Prevent automatic sleeping when the display is
  off* — on; keep the machine on power. For a laptop that must work with the lid closed:
  `sudo pmset -a disablesleep 1` (`0` to undo). Turn on *Wake for network access* while you are there.
  If the machine may reboot on its own (updates, power), enable automatic login so the app starts without you,
  with the usual FileVault trade-off.
- **Linux**: on a desktop session, `sudo systemctl mask sleep.target suspend.target hibernate.target`; on a
  server there is nothing to do.

Check it is really alive after a reboot: `curl -s https://mac-mini.<tailnet>.ts.net/api/health` from another
device should answer `{"ok":true,…}`.

## 4. Make notifications point back at the tailnet URL

Goalyx can ping you on Telegram or Discord when a goal needs you, when the Clarifier asks you an interview round,
when a goal finishes or delivers, when a backend usage limit pauses that backend’s goals, or when a new version is out
(Settings → Notifications, one switch per kind; step-by-step in [notifications.md](./notifications.md)). With
Tailscale running on the machine, every message already links to the right page twice: on the machine itself and on
your tailnet (**Tailscale links** = auto finds the `ts.net` name and reuses the `tailscale serve` above, or adds one).
A milestone's preview gets a tailnet link too: Goalyx serves the preview's port while it runs. The proxy is pointed
at the loopback address the dev server really listens on (recent Node binds `localhost` to IPv6 only, which a proxy
to `127.0.0.1` cannot reach), and the preview's process gets the tailnet name in
`__VITE_ADDITIONAL_SERVER_ALLOWED_HOSTS`, so a Vite dev server answers to it; a server with an allow-list of its own
(Next's `allowedDevOrigins`, webpack's `allowedHosts`) needs the name in its config, or in the variable it reads, set
in the goal's Preview environment. Leave **Link base URL** empty unless you reach Goalyx at another address. Press
*Send test message* to confirm the channel.

That is the loop: the machine works, you get a ping, you tap it, you answer the question or approve the Brief,
the machine carries on.

## 5. What you can do remotely

Over the tailnet, everything — it is the same UI: create goals, answer the Clarifier, approve Briefs, answer Inbox escalations,
watch live logs, stop sessions from the Agents page, deliver PRs (the machine's own `gh auth login`), and
update Goalyx itself from the header pill when a new version appears. The UI is responsive; the header
collapses into a menu on a phone.

The repositories a goal works on must be on that machine, and delivery pushes with that machine's `gh` login. Set it
up once while you are at the keyboard: `gh auth login`, or **Sign in** under *GitHub CLI* on the Setup page.

## 6. Security checklist

- Goalyx is reachable only on `127.0.0.1` (or the `100.x.y.z` tailnet address): the app and the binary bind there;
  never set **Host** to `0.0.0.0`. No router port-forward or `tailscale funnel` points at it. `tailscale serve status`
  must show the listener as *tailnet only*, never *Funnel on*.
- The Goalyx machine holds your native backend logins, your repositories and a `gh` login that can push and open PRs.
  Treat it like your laptop: disk encryption on, screen lock on, only your own devices on the tailnet.
- Sharing the tailnet with other people (family, colleagues)? Restrict who can reach port 4111 with a
  Tailscale ACL (<https://login.tailscale.com/admin/acls>), e.g. only devices tagged as yours. Sharing the Goalyx
  itself with two or three of them? Give each a token ([above](#give-each-person-a-token)): what each does is then
  recorded under their name, and a lost phone is one revoked token.

## Goalyx's own MCP server

Goalyx answers MCP at `/api/mcp-server` on its own address (`http://127.0.0.1:4111/api/mcp-server` by default), so an
agent on this computer can hand it a design and start a goal: Claude Code with a design from Claude Design, for
example (ADR-0151). It speaks Streamable HTTP without sessions and offers four tools: `start_from_design` (a
description, the repository folder, and the design as absolute file or folder paths inside the folders Goalyx may
browse, a Figma link read with the Figma token in Settings (ADR-0150), or a small inline HTML page),
`send_design_version` (a goal id, a note, and a new version of its design handed over the same ways: a Design update
for the latest goal of its chain, which the Inbox offers to build once that goal can take it, ADR-0152; refused for a
cancelled goal, imported history and a Delegated goal), `list_goals` and `goal_status`. Nothing in it approves a Brief,
builds a design version or spends money:
a goal it starts goes through Clarify, and its Brief waits for the person on the goal page. A path inside Goalyx's own
data folder, or a folder that holds it, is refused (its settings hold the keys). A folder is zipped whole, up to 25 MB
and 2,000 files, without links, `.git`, `node_modules` or `.env` files, before Figma is read.

- **Adding it.** `GET /api/mcp-server/clients` says which MCP clients this computer has and which have it already;
  `POST /api/mcp-server/install` with `{"client": "claude"}`, `"codex"` or `"claude-desktop"` adds it: to Claude Code
  at user scope over HTTP, to Codex over HTTP, and to Claude Desktop's `claude_desktop_config.json` as `goalyx mcp`,
  the stdio bridge ([cli.md](./cli.md)). The desktop file is copied to `<data>/agent-config/claude-desktop/` first.
- **With Access on**, it needs a token like every other request, and the person who adds it gives it theirs. Claude
  Code keeps it as an `Authorization` header in `~/.claude.json` and Claude Desktop as `GOALYX_TOKEN` in its config
  file, both in plain text; Codex reads it from `GOALYX_TOKEN` in the environment Codex starts in, so set it there.
  Revoking the token stops the client.
- **Never inside a goal.** A goal's own sessions never reach it: Goalyx drops it from every MCP allowlist it hands
  Claude Code and Codex, whatever Settings say, and **Allowed in goals** refuses it. Every Claude Code session is also
  started with `--disallowedTools mcp__goalyx`, so an allow rule in your own Claude Code settings cannot let it in. Antigravity keeps no allowlist,
  so it is not offered there, and Antigravity's Doctor warns when `agy mcp list` names it.

## The cloud, with a team licence

With a team licence each paired computer keeps one outbound connection to its team's cloud, at `api.goalyx.ai`, and the
team opens its goals at `https://app.goalyx.ai`. Nothing on the computer listens for the cloud and no port is opened:
the connection is the engine's own, as for a Chat Answer. A solo licence opens no connection and sends nothing but the
licence check; it keeps the tailnet, which this page sets up, as its way in from elsewhere.

How a person pairs a computer and uses the cloud's web app is in the user guide,
[Working as a team](../guide/working-as-a-team.md). For whoever runs the machine:

- **What it needs.** A team licence on the computer (Settings → Licence, `goalyx licence <key> --email <owner's email>`
  for the team's owner, `goalyx cloud connect <code>` for a member) and outbound HTTPS to `api.goalyx.ai`. `goalyx
  licence` says how the connection stands; Settings → Licence shows it under **Cloud** (*Connected*, *Connecting…*,
  *Not connected*, or the version to update to).
- **While the computer is away** (asleep, stopped, offline), the team still sees its goals from the mirror: the Goals
  list, a goal's overview, its interview, its Brief and the Inbox. What a member does there is queued and carried out
  once, when the engine is back, under its own checks. Every other page of the computer waits until it is online. So the
  advice in [§3](#3-keep-it-working-while-you-are-away) holds here too: a computer that sleeps runs no goal.
- **What leaves the computer.** The licence check, and for a team the mirror's metadata: a goal's title, state, tasks,
  milestones and cost, the repository's folder name, the interview, the Brief whole, and the Inbox items' fields, with
  what looks like a secret redacted and this computer's folders reduced to their names. Never a diff, a transcript, an
  attachment, a screenshot, a repository path, Settings, a key, a sign-in, an Access token or a Conversation. A page a
  member opens while the computer is online is served live through its connection and kept nowhere.
- **Who may do what** is decided by the engine on the computer, whatever the cloud's page shows (ADR-0137). Every
  member works on goals; only the computer's owner, the member who paired it, makes goals there and uses what reaches
  past a goal's workspace (an editor or a terminal opened, a push, a delivery, a revert, a deploy, a preview's start, a
  deletion); and what changes the computer itself (Settings and the keys in them, the coding agents' sign-ins, Access,
  installs, the folder browser, updates) needs a passkey that owner confirmed on this computer's own page, Settings →
  Cloud, each confirmation holding 30 minutes (ADR-0138). Settings → Cloud also lists what was confirmed.
- **Access tokens are not asked for** on a request from the cloud: the cloud signs the member in, and the engine's
  lines decide. They still guard the computer's own address and the tailnet as below.
- **A Transfer never goes through the cloud**, and neither does a file over 95 MB: make those on the computer itself or
  over the tailnet.
- **Leaving the team.** Settings → Licence → **Leave the team…** unpairs the computer and forgets its licence; its goals
  stay, and the cloud keeps what it showed of them for 30 days.

### Chat apps and Figma, at the team's MCP address

The team's cloud answers MCP at `https://app.goalyx.ai/mcp`, so a member can add Goalyx to claude.ai or to Figma as a
custom connector by that address alone, signed in with their Goalyx account. How a member connects and what they see
is in the user guide, [Chat apps and Figma](../guide/working-as-a-team.md#chat-apps-and-figma). For whoever runs the
machine:

- **Which computer answers.** A call goes to the computer it names, or else to the team's **design recipient**, the
  computer the team's owner chose on the team page. A computer that is offline is answered as offline, and nothing is
  queued. On a computer with several Data folders open, the first that connected answers.
- **What a member may do on this computer** is decided by its engine, as for any page opened through the cloud. Only
  the computer's owner, naming a folder, starts a goal; any other design waits in the computer's **Design inbox**
  (the Inbox page, 50 at most), which only the owner starts a goal from or empties, and the owner is told on their
  chats. A member cannot name a path on this computer. A Figma link is read with the owner's own token, so a member's
  is read only for a file a goal already holds a design of; any other stays unread in the Design inbox until the owner
  reads it from the New goal form. A public claude.ai share link is photographed in this computer's Chromium. Only the
  owner applies a new version of a design; any member may ignore it.
- **A page a member hands over never runs as Goalyx**: an HTML or SVG file opened on its own is served sandboxed.
- **Revoking.** Each member sees the apps they connected under **Team → Connected apps** and disconnects each there;
  its tokens stop at once. A member who leaves or is removed takes theirs along.
- **Figma tells the team at once** when a watching computer's Figma token may write webhooks (the `webhooks:write`
  scope) and has edit access to the file: that computer registers Figma's webhooks for the file with its own token,
  and the cloud passes each change on to the computers that watch it. The cloud keeps no Figma token and no design.
  Without that scope or access, the watch still reads the file every `figma.watchMinutes`.

## Alternatives

- **SSH tunnel** (nothing to install, laptop only): `ssh -N -L 4111:127.0.0.1:4111 you@your-machine`, then open
  `http://127.0.0.1:4111` locally. Fine for a quick check; not for phones or for the notification links.
- **Cloudflare Tunnel** if you cannot use Tailscale: put **Cloudflare Access** (an identity check) in front of
  the tunnel — a bare tunnel is a public URL to an unauthenticated UI, which is exactly the thing to avoid. Goalyx
  refuses names it does not know (against DNS rebinding), so set the tunnel's URL as the Link base URL (§4) or add its
  domain to `GOALYX_ALLOWED_HOSTS`.

## Troubleshooting

| What you see | Why | Fix |
|---|---|---|
| Browser says the certificate is not ready / HTTPS times out | first `tailscale serve` provisions the `ts.net` certificate on demand | wait a minute, reload; check HTTPS is enabled in the admin DNS page |
| The header's live dot is red (*reconnecting…* on a wider screen) and nothing loads | the machine is asleep, or the engine stopped | `tailscale ping mac-mini` from another device; `curl …/api/health`; check the sleep settings and the service log |
| `curl …/api/health` works, but messages carry no link or the link opens nothing | Link base URL empty (no links at all) or set to `127.0.0.1` | Settings → Notifications → Link base URL = the `https://…ts.net` URL |
| A page that says *Goalyx does not answer to the name "…"* | the address uses a name Goalyx does not know as this computer's (a custom domain, a proxy) | Settings → Notifications → Link base URL = that address, or add the name to `GOALYX_ALLOWED_HOSTS` and restart |
| After a one-click update the service log shows a port-in-use crash loop | the service lacks `GOALYX_SUPERVISED=1` (one written by hand), so the engine restarted itself instead of letting launchd/systemd do it | `goalyx restart` writes the installer's service, which sets it (§3) |
| Goals start but sessions fail immediately after a reboot | the service `PATH` lacks `claude` / `codex`, or the Keychain login is not available (macOS, user not logged in) | `goalyx restart` from a terminal that finds them; enable automatic login |
| `tailscale serve` says the feature is not available | older client or plan without serve | update Tailscale, or use the bind-to-`100.x.y.z` alternative in §2 |
| A preview's tailnet link answers *502* while it works on the machine | the dev server listens on IPv6 loopback only and the proxy was made for `127.0.0.1` (an earlier version, or a serve you added by hand) | start the preview again: Goalyx points the proxy at the address that answers; by hand, `tailscale serve --bg --https=<port> http://[::1]:<port>` |
| A preview's tailnet link shows *Blocked request. This host ("…ts.net") is not allowed* | the dev server checks the Host header against an allow-list (Vite, Next) | Vite: start the preview again, Goalyx passes the name in `__VITE_ADDITIONAL_SERVER_ALLOWED_HOSTS`; another server: add the name to its allow-list, or set the variable it reads in the goal's Preview environment |
| Settings → Licence says **Cloud: Not connected** on a team's computer | the computer cannot reach `api.goalyx.ai`, or its pairing ended (unpaired, or its member removed) | allow outbound HTTPS to `api.goalyx.ai`, then **Check again**; a computer that was unpaired is paired again with a new pairing code |
| Settings → Licence says *This Goalyx is too old for the cloud* | the cloud no longer reads this version's protocol | update Goalyx; until then the team sees its goals as they last were, and nothing is asked of it from the cloud |
| In the cloud, a page of a computer says *This page is the owner's* | the page uses the computer itself (a new goal, Settings, Accounts, Schedules), which only the member who paired it may do from the cloud | ask that member, or do it on the computer or over the tailnet |
| The passkey prompt says no passkey is confirmed | a passkey made in the cloud counts only once confirmed on the computer | on the computer, **Settings → Cloud → Confirm…** the one whose code matches |
| A page in the cloud says the computer took longer than 100 seconds | a proxy in front of the cloud cut a call that was still running on the computer | look again in a little while: the computer may still be doing it |
| A chat app's Goalyx connector offers only `list_computers` | no computer of the team is online, or none answered | start Goalyx on one of the team's computers, then reconnect the connector or start a new chat |
| A chat app's call says it cannot name files on this computer | through the cloud a design comes as an HTML page, a Figma link or a public claude.ai share link, never a path | ask the chat to send the page itself (up to 100 KB), a Figma link or a share link |
| A design sent from a chat app started no goal | it was sent to a computer that is not the member's, or with no folder: it waits in that computer's Design inbox | its owner opens the Inbox and presses **Start a goal** |
| A chat app's call says the computer is busy | it prepares three designs from chat apps at once and photographs one share page at a time, with three waiting | try again in a few minutes |
| A member's Figma link is refused | the owner's Figma token reads for another member only a file the goal was built from | the owner adds the Figma file to the goal, or the member sends the version as an HTML page or a share link |
| A share link is refused although it opens in a browser | it is not a shared chat (`/share/…`) or a published artifact (`/public/artifacts/…`), or claude.ai shows it as *Page not found* to someone signed out | share or publish it publicly on claude.ai and send that link |
| **Apply** on a new version of a design is refused through the cloud | only the computer's owner applies one | ask the owner, or press **Ignore** |
| A chat app's call says the team has no design recipient | the call named no computer and the team's owner chose none | name a computer in the chat (`list_computers` lists them), or have the owner choose one under **Team → Connected apps**, in **Design recipient** |
| No notification arrives on a phone | the device was not turned on in the cloud's web app, an iPhone uses Safari instead of the app on its Home Screen, **Push to phones** is off, or the computer was offline when it happened | turn it on under **Team → This device**; add the app to the Home Screen on an iPhone; check Settings → Notifications on the computer |
