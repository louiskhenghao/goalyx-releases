# Notifications: Telegram, Discord and Web Push

Goalyx can send a short message to Telegram, Discord or both when something happens that you want to know about
away from the keyboard. You set it up once in **Settings → Notifications**. On a computer that holds a team licence
there is a third channel, Web Push, which needs no setting up here: see [Web Push](#web-push). This page covers the
setup. What each kind of message means for the person running goals is in [docs/guide/settings.md](../guide/settings.md).

- Every enabled kind of message goes to every configured channel.
- Leave a channel's fields empty to keep that channel off.
- The credentials are stored in `settings.json` under your instance’s data directory (`data/`, `data-codex/` or `GOALYX_DATA_DIR`).
- The engine sends the messages, never the model.
- Telegram also takes answers: a message about something that waits for you carries buttons, and a reply answers it
  in words. See [Answering from Telegram](#answering-from-telegram). Discord does too with a bot of yours beside the
  webhook: see [Answering from Discord](#answering-from-discord).

---

## Telegram

You need a **bot token** (who sends the message) and a **chat id** (where it lands).

### 1. Create a bot and copy its token

In Telegram, open a chat with [**@BotFather**](https://t.me/BotFather), Telegram's official bot for making bots.

1. Send `/newbot`.
2. Give it a display name (anything, for example *My Goalyx*), then a username that ends in `bot`
   (for example `my_goalyx_bot`).
3. BotFather replies with *"Use this token to access the HTTP API:"* and a token such as
   `123456789:AAExampleTokenStringHereDontShare`. Copy it.

Paste the token into **Settings → Notifications → Telegram bot token**.

### 2. Message your bot, then let Goalyx find the chat id

Telegram does not show the numeric chat id anywhere. Goalyx reads it back once you have messaged the bot:

1. Open your new bot in Telegram (the `t.me/<your_bot>` link from BotFather) and send it **any** message, for example
   `hi`. A bot cannot message you until you have messaged it first.
2. In Settings, press **Detect** next to *Telegram chat id*. Goalyx calls Telegram's `getUpdates` with the token in the
   field and fills in the chat that last messaged the bot. If it says *no messages yet*, send the bot a message and
   press **Detect** again.

**Detect** only fills the field. Press **Save** to keep it.

> **A group chat instead of a private one?** Add the bot to the group. Send a message in the group that mentions the
> bot, or make the bot an admin so it sees all messages. Then press **Detect**. A group's chat id is negative (for
> example `-1001234567890`). That is normal.

### 3. Save and test

Press **Save**, then **Send test message**. Telegram should show *"👋 Goalyx test notification — this channel
works."* within a second. The result is shown per channel. If it failed, you see why: a wrong token gives `401`.

---

## Discord

Discord uses a **webhook**: a URL that posts messages into one channel. That is all one-way messages need. For buttons
that answer, add a bot as well (step 3).

### 1. Create a webhook in your channel

You need the *Manage Webhooks* permission on the server. You have it on a server you own.

1. In Discord, hover the channel you want the messages in and click the gear (**Edit Channel**).
2. Open **Integrations → Webhooks → New Webhook**.
3. Name it (for example *Goalyx*), optionally pick an avatar, then **Copy Webhook URL**. It looks like
   `https://discord.com/api/webhooks/123456789/AbC-ExampleWebhookToken`.

### 2. Paste, save, test

Paste it into **Settings → Notifications → Discord webhook URL**, press **Save**, then **Send test message**. The test
line appears in that Discord channel.

Treat the webhook URL like a password: anyone who has it can post to that channel. To revoke it, delete the webhook in
the same Discord dialog.

### 3. Optional: a bot for buttons

A webhook can post but not listen, so buttons that answer need a bot. It posts the messages that wait for you in the
webhook's channel, and Goalyx reads the presses over Discord's gateway (a connection Goalyx opens; nothing on your
computer is reachable from the internet).

1. Open the [Discord Developer Portal](https://discord.com/developers/applications) and press **New Application**.
   Name it, for example *Goalyx*.
2. Open **Bot**, press **Reset Token** and copy the token. No privileged intents are needed: leave *Message Content
   Intent* off.
3. Open **OAuth2 → URL Generator**. Tick the scopes **bot** and **applications.commands**, and the bot permissions
   **View Channels**, **Send Messages** and **Read Message History**. Open the generated URL and add the bot to the
   server that holds the webhook's channel.
4. Paste the token into **Settings → Notifications → Discord bot token (buttons)**, press **Save**, then **Send test
   message**. The result shows *discord bot: ✓ sent* when the bot can post in that channel.

Treat the bot token like a password. To revoke it, press **Reset Token** again.

---

## Web Push

On a computer that holds a team licence, the same messages also go to the phones and browsers of the team's members,
as notifications of the cloud's web app (ADR-0139). The engine decides what to send exactly as for Telegram and
Discord, by the same switches; the team's cloud delivers it.

- **The switch.** **Settings → Notifications → Web Push** has one switch, **Push to phones**, on by default (`notifications.webPush`). It
  sends nothing with a solo licence, or none: the card then shows it locked, with a link to the Licence section.
- **It needs the computer online with its team.** A push leaves over the computer's connection to the cloud, so it is
  sent only while that connection stands (Settings → Licence says **Cloud: Connected**). One decided while the
  computer was offline is not sent later; the Inbox in the cloud's web app still shows what waits.
- **Each person turns it on for each device**, in the cloud's web app at `https://app.goalyx.ai`: the team page, **This
  device → Notifications on this device → Turn on**. The browser asks for permission then, never when a page loads.
  An iPhone or an iPad shows notifications only for the app added to the Home Screen (in Safari, Share → **Add to Home
  Screen**), and the switch says so in a Safari tab.
- **Who is told.** A push about a goal goes to the member who paired the computer it came from, and to the members who
  follow that goal or all of that member's goals (**Follow** on the team page, or above another member's goal). One
  about no goal, such as a usage pause or a new version, goes to the computer's owner alone.
- **What it carries.** The text of the chat message, with what looks like a secret redacted and this computer's
  folders reduced to their names; no link to this computer and no file (a milestone's screenshots go to the chats
  only). A tap opens the Inbox item, the Brief or the interview round it is about. The cloud holds the message only
  while it delivers it, and keeps nothing of it.
- **Not pushed**: the reminder that the licence ends, which is about this computer and goes to the chat channels only.

The cloud's side (the VAPID pair a push is signed with) is set up by whoever runs the cloud; without it no browser can
turn notifications on.

---

## Links

Every message that is about a page ends with links to it, sent as links (Telegram HTML, Discord masked links), since
the apps do not turn `localhost` addresses into links on their own: the Inbox for *Needs you*, the goal for *Interview
round*, *Goal finished*, milestones and most *Delivery* messages, the Usage page for *Usage pause*, and Settings for
*New version*. A message about an opened pull request carries the pull request's own URL too. A channel that refuses a
link gets the address written out instead.

A message's first line is its title and reads bold (Telegram HTML, Discord Markdown). Telegram drops a link to an
address only this computer can open (`localhost`, `127.0.0.1`, a bare host name) and leaves its label as plain text, so
such an address is written out as code instead: a tap copies it. For a link you can tap on your phone, set **Link base
URL** or use Tailscale.

- **Open in Goalyx**: **Link base URL** plus the page, or `http://localhost:<port>` when it is empty. Set it when you
  reach Goalyx at another address (a LAN address, a domain), scheme included.
- **Open on your tailnet**: added when Tailscale runs on this computer (**Tailscale links** = auto, the default). It is
  the HTTPS address `tailscale serve` gives Goalyx's port: the one you already serve (see
  [remote-access.md](./remote-access.md)), or one Goalyx adds (`tailscale serve --bg --https=<port>`). **Tailscale
  name** sets the machine's name when `tailscale status` should not be asked.
- A milestone also links to its preview, here and on the tailnet: Goalyx serves each running preview's port the same
  way and takes it down when the preview stops. Ports you serve yourself are never taken down.

**Tailscale links** = off: no tailnet links, and Goalyx never runs `tailscale serve`.

---

## The switches

Below the channels are **Answer from Telegram** (see [Answering from Telegram](#answering-from-telegram)) and nine
switches, one per kind of message. All are on by default. Turn off the ones you do not want. They apply to Web Push too, except **Licence ending**.

| Switch | Settings key | Sends a message when |
|---|---|---|
| **Needs you** | `notifications.onEscalation` | a goal is blocked until you answer (also a milestone's *Have a look*) |
| **Interview round** | `notifications.onInterview` | the Clarifier asks a round of questions before writing the Brief |
| **Brief ready** | `notifications.onBriefReady` | a Brief waits for your approval (never one the engine approves itself: an automatic Brief, a delegated goal's Brief its main goal approves, a scheduled run that approves its own) |
| **Schedule fired** | `notifications.onSchedule` | a Schedule fired: the goal it made, or why none was made (ADR-0054) |
| **Goal finished** | `notifications.onGoalFinished` | a goal ends done, over-delivered or failed (never when you cancel it) |
| **Delivery** | `notifications.onDelivery` | a pull request is opened or merged, a delivery fails, a deploy ends, its smoke passes or fails, or a revert of a merged goal is opened, merged, closed or fails (a stack of pull requests is told together, see below) |
| **Usage pause** | `notifications.onRateLimit` | a backend’s usage limit pauses its new sessions, and when retrying resumes; other backends can continue |
| **New version** | `notifications.onUpdateAvailable` | a newer Goalyx release is out (once per version) |
| **Licence ending** | `notifications.onLicence` | this Goalyx's licence ends in 14 days, and again in 3 (once each, ADR-0131) |

What each of these means for someone running goals, and what to do about it, is in
[docs/guide/settings.md](../guide/settings.md).

A stacked delivery (one pull request per task) does not send a message per pull request. When it builds a stack of two or more, the channels get *Opening N pull requests* with their titles, then one *N pull requests opened* message listing each with its link once all are open (or after 15 minutes, or when the delivery ends, with the ones open by then). Merges are gathered the same way and sent once none has come for two minutes: *3 pull requests merged* with their numbers. A delivery with one pull request keeps its usual messages.

A milestone sends two messages: *Have a look* (or *Milestone* when the goal does not pause for it) at once, then *What the milestone looks like* with the screenshots and the video of the walkthrough Goalyx recorded in the preview. Telegram gets them as an album (photos up to 10 MB, a video up to 50 MB); Discord as attachments of the webhook message (10 MB together). A file over the limit is left out and the message says it is on the goal page. A picture Telegram will not take as a photo (too many pixels, an odd shape) is sent again as a file, which has no such limits; only when Telegram refuses that too does the text go alone, saying the files could not be attached. Without a recording, the self-check's latest screenshot is attached when there is one. When screenshots of error pages were left out of the walkthrough, or no walkthrough could be planned, a ⚠️ line says so. The *Needs you* switch covers both.

---

## Answering from Telegram

With **Answer from Telegram** on (the default) and a Telegram bot set up, a message about something that waits for you
is answered where you read it. Goalyx reads your bot's messages for this with Telegram's long polling, so nothing has
to reach your computer from the internet.

| Message | Buttons | A reply in words |
|---|---|---|
| **Needs you**: a task ran out of attempts, or a tool was refused | **Retry**, **Retry with hint…**, **Skip task**, **Abort goal…** | retries the task with your words as its hint |
| **Needs you**: the final review failed | **Fix and review again**, **Retry with hint…**, **Accept as-is**, **Abort goal…** | the fix tasks carry your words |
| **Needs you**: the budget ran out | **Raise budget ×2**, **Abort goal…** | — |
| **Needs you**: a command outside the workspace | **Deny** | — |
| **Have a look** (a milestone) | **Continue**, **Give feedback…** | Goalyx says what it makes of it, then you **Apply** or **Drop** that |
| **Needs you**: the delivery stopped | **Retry delivery**, **Mark as delivered…** | — |
| **Needs you**: a new version of the design | **Apply**, **Ignore** | — |
| **Needs you**: a task needs something only you have (a file, a key, an account) | **Continue without it**, **Skip task** | your words are what it needed; files go through the web |
| **Interview round** | one message per question with its options, then **Accept all recommended**, **✍️ Add a note…**, **Send answers**, **Enough — write the Brief** | a reply to a question is your own answer; a reply to the round's last message is a note (what the questions missed), sent with the answers |
| **Brief ready** | **Approve and run…** | — |
| **Usage pause** | **Resume now**, and **Switch to …** when another account of that agent can take over | — |

- The buttons give the Inbox's, the interview's and the Brief page's own answers. The same checks apply, and what
  Goalyx refuses is shown as an alert under the button.
- A button ending in … asks before it acts. **Abort goal…** and **Mark as delivered…** ask you to confirm. **Approve
  and run…** says the budget it sets: for an Auto goal, the estimate ×2, as on the Brief page. **Retry with hint…**
  and **Give feedback…** ask you to reply with your words.
- A command outside the workspace is approved in the Inbox only. From a chat it can be denied, never run.
- Once something is answered, here or in Goalyx, its buttons turn into one line saying what happened, for example
  **✓ Skipped · 14:02**.
- The goal's activity records each answer and who gave it, for example *Skipped from Telegram by @ann*.
- Send **/inbox** to get everything that waits for you again, with its buttons. Any other message gets a short help.
- Only the chat in **Telegram chat id** is answered. In a group, anyone in it can press the buttons: use a private
  chat with your bot when others are in the group.
- Give each Goalyx its own bot. Telegram hands a bot's messages to one reader at a time, so two instances on one bot
  take turns and lose each other's presses. Make a second bot with @BotFather for a second instance, or turn **Answer
  from Telegram** off on one of them.
- While Goalyx reads the bot, **Detect** asks Goalyx, not Telegram, which chat wrote last: send the bot a message,
  then press **Detect**.

## Answering from Discord

With a **Discord bot token** beside the webhook, the messages in the table above are posted by your bot in the
webhook's channel, with the same buttons. The other messages still come from the webhook.

- A button that asks for words (**Retry with hint…**, **Give feedback…**, **✍️ My own answer…**) opens a form over the
  chat: type, then **Submit**. There is no reply in words in Discord: Goalyx reads no message text.
- What a press did is shown only to the person who pressed, under the message; the buttons turn into one grey line
  saying what happened, for everyone.
- **/inbox** is a command of the bot: it sends again everything that waits for you.
- Only presses in the webhook's channel are answered. Anyone who can see that channel can press the buttons.
- A command outside the workspace is approved in the Inbox only, as on Telegram.
- Without the bot token, Discord messages carry the same text and links, without buttons.

---

## Setting it from the environment

You can seed the channel fields from environment variables, for example in a drop-in for the binary's service:
`systemctl --user edit goalyx`, then `goalyx restart`. A drop-in stays when `goalyx update` writes the service
again. A value saved in the UI wins over the variable.

| Variable | Settings field |
|---|---|
| `GOALYX_TELEGRAM_BOT_TOKEN` | Telegram bot token |
| `GOALYX_TELEGRAM_CHAT_ID` | Telegram chat id |
| `GOALYX_DISCORD_WEBHOOK` | Discord webhook URL |
| `GOALYX_DISCORD_BOT_TOKEN` | Discord bot token (buttons) |
| `GOALYX_NOTIFY_BASE_URL` | Link base URL |
| `GOALYX_TAILSCALE` | Tailscale links (`auto` or `off`) |
| `GOALYX_TAILSCALE_HOST` | Tailscale name |

**Answer from Telegram** and the seven switches have no environment variables. Set them in the UI. The full list of variables is in
[configuration.md](./configuration.md).

---

## How sending behaves

- **Best effort.** A failed send is retried twice (after 2 and 10 seconds). Then it is dropped and noted as
  `notification via <channel> failed after 3 tries: …`. Nothing is queued or re-sent after a restart. A dead channel
  never blocks a goal.
- **Answers are fetched, not pushed.** With **Answer from Telegram** on, Goalyx keeps one request to Telegram open
  (about a minute each, then the next) to receive presses and replies. Nothing listens on your computer, and nothing
  runs while Goalyx is stopped: a press made then is acted on when it starts, if Telegram still holds it (a day).
- **Immediate.** Settings are read at send time. A new token or switch applies to the very next message, without a
  restart.
- **Plain text**, cut to 1,900 characters to stay under Telegram's and Discord's limits.
- **No pings.** A Discord message mentions no one: an `@everyone`, `@here` or user mention in a goal's title, a file
  name or a model's words is shown as text and notifies nobody.
- **Send test message** uses the values currently in the fields, saved or not.
- The doctor (**Setup** page) shows *Notifications (optional)* in amber until at least one channel is configured. It
  counts Telegram and Discord only, not Web Push.

---

## Troubleshooting

| What you see | Why | Fix |
|---|---|---|
| Test says `telegram 401` | wrong or revoked bot token | copy the token from @BotFather again, without spaces |
| Test says `telegram 400: … chat not found` | wrong chat id, or you never messaged the bot | message the bot, press **Detect** again, **Save** |
| **Detect** says *no messages yet* | the bot has not received a message from you | open the bot, send it anything, **Detect** again |
| Test says `discord 401` or `discord 404` | webhook URL wrong or deleted | create the webhook again, copy the full URL, **Save** |
| Test says *no channel configured* | neither a token and chat id nor a webhook URL is filled in | fill in one channel |
| Test works but later messages never arrive | the switch for that kind is off, or the channel was never saved | check the six switches; check the fields show a green *saved* badge |
| The links open nothing on your phone | no tailnet link (Tailscale not running here, or Tailscale links off) and the Link base URL is empty | start Tailscale here, or set Link base URL to an address your phone can reach ([remote-access.md](./remote-access.md)) |
| An engine note says *notification via telegram failed after 3 tries: …* | the channel was unreachable or rejected the message | check the error text; run **Send test message** |
| The buttons spin, then nothing happens | Goalyx is not reading the bot: **Answer from Telegram** is off, Goalyx is stopped, or another reader holds the bot | turn the switch on, start Goalyx, and check the notes below |
| An engine note says *Telegram buttons wait: something else reads this bot's updates* | another Goalyx, or another program, uses the same bot | give each Goalyx its own bot, or turn **Answer from Telegram** off on the other one |
| An engine note says *this bot sends its updates to a webhook* | the bot was set up with a webhook elsewhere | remove it (open `https://api.telegram.org/bot<token>/deleteWebhook`), or give Goalyx a bot of its own |
| A press says *Goalyx answers only the chat set in its Settings* | the button was pressed in another chat than **Telegram chat id** | press it in that chat, or **Detect** the other chat and **Save** |
| Test says `discord bot: … discord 403` | the bot is not on the server, or cannot see or post in the webhook's channel | add it with the URL from step 3, and give it View Channels and Send Messages there |
| An engine note says *Discord buttons are off: Discord refused the bot token* | the token is wrong or was reset | copy a new one (**Bot → Reset Token**), paste it, **Save** |
| A Discord button says *This interaction failed* | Goalyx is stopped, or was not connected when you pressed | start Goalyx; press again once it runs |
