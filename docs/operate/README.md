# Operating Goalyx

This track is for the person who installs Goalyx, keeps it running, configures it, updates it and fixes it when
something goes wrong. You work with terminals and config files, but you do not change Goalyx's code.

Goalyx is a local orchestrator. It drives the Claude Code, Codex and Antigravity CLIs on one machine to plan and deliver goals in your
repositories. The web UI runs on `http://127.0.0.1:4111`. Goalyx runs as the macOS app or the Linux binary, from
its releases on GitHub; there is no Docker image and no install from source any more
(ADR-0108). Each release publishes these pages, the user guide and the installer in the public [releases repository](https://github.com/louiskhenghao/goalyx-releases); what each release brings is in its [changelog](https://github.com/louiskhenghao/goalyx-releases/blob/main/CHANGELOG.md).

Until version 4.0.0 Goalyx was called Foundry. An install of Foundry 3.x becomes Goalyx by updating:
[Updating from Foundry 3.x](./updates-and-backup.md#updating-from-foundry-3x).

## Pages

| Page | What it covers |
|---|---|
| [install.md](./install.md) | The app and the binary, the installer and `goalyx setup`, moving an earlier install, requirements, first-run checks. |
| [codex.md](./codex.md) | ChatGPT-only sign-in, independent model presets, native extensions, quota windows and capability limits. |
| [antigravity.md](./antigravity.md) | The Antigravity CLI (`agy`) as a third coding agent: terminal sign-in, one model and effort per goal, hooks-based guard, tokens not dollars, what is not verified. |
| [updates-and-backup.md](./updates-and-backup.md) | Where Goalyx keeps its data, backup and restore, updating from Foundry 3.x, self-update, release channel. |
| [remote-access.md](./remote-access.md) | Using Goalyx from your phone or laptop over Tailscale, or with a team licence through the team's cloud, keeping the machine running while you are away, and Goalyx's own MCP server. |
| [notifications.md](./notifications.md) | Setting up Telegram and Discord messages, and Web Push on a team's computer. |
| [troubleshooting.md](./troubleshooting.md) | Doctor checks, engine log lines, restarting safely, image-generation keys. |
| [configuration.md](./configuration.md) | Every setting and the environment variable that seeds it (generated from the code). |
| [cli.md](./cli.md) | Every `goalyx` CLI command (generated from the code). |

## Other tracks

- **Using Goalyx** (creating goals, answering questions, reading the Inbox, what each setting means for your goals):
  [docs/guide/](../guide/).

## Ground rules

- The web UI has no login until you give people tokens under Settings → Access ([remote-access.md](./remote-access.md#give-each-person-a-token)); keep it on `127.0.0.1` either way. A team licence adds the team's cloud, which the computer reaches by a connection of its own and which opens no port on it ([remote-access.md](./remote-access.md#the-cloud-with-a-team-licence)). To reach it from elsewhere, use [remote-access.md](./remote-access.md). Changes that a page on another website makes your browser send (a request marked cross-site, or with another site's Origin) are refused, so a web page you visit cannot drive Goalyx; tools without a browser, such as `curl`, are not affected. Goalyx also answers only to names of this computer (IP addresses, `localhost`, names without a dot or ending in `.local`, `*.ts.net`, and the Link base URL's host), so a page cannot point its own domain at `127.0.0.1` to read it (DNS rebinding). Another name, such as a tunnel's domain, goes in `GOALYX_ALLOWED_HOSTS`.
- Agent execution uses native accounts: Claude login or ChatGPT sign-in for Codex. Codex API-key inference is unsupported. Optional media services have separate credentials; they do not change the execution backend.
- Settings live in the instance’s data directory: `data/settings.json` for the default Claude launch profile, `data-codex/settings.json` for the Codex profile, under the folder chosen in **Settings → Engine (install) → Data folder** (`~/.goalyx/config.json` remembers it), or under `GOALYX_DATA_DIR`. For each value, a saved setting wins over an environment variable, and an
  environment variable wins over the default. The Settings page shows where each value comes from.
