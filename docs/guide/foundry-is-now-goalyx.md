# Foundry is now Goalyx

> English · [中文](./foundry-is-now-goalyx.zh.md)

From version 4.0.0 Foundry is called Goalyx. It is the same product, and your goals, settings and history come along. This page is for people who ran Foundry 3.x: what the update does, what you will notice, and the way back.

## The update does it by itself

Update as you always did: **Update to X** on the page, or **Update to …** in the menu bar. Nothing is done by hand.

The first start of 4.0.0 moves this install to the new name, then goes on as after any update: goals that were at work carry on, and the page is at the address it had.

## What moves

| What | As Foundry | As Goalyx |
|---|---|---|
| The app on a Mac, and its start at login | `Foundry.app` | `Goalyx.app`, in the same folder (Applications) |
| The data folder | `~/Library/Application Support/Foundry` on a Mac, `~/.local/share/foundry` on Linux | `~/Library/Application Support/Goalyx`, `~/.local/share/goalyx` |
| The home folder, with the licence and the choices of this install | `~/.foundry` | `~/.goalyx` |
| The app's log | `~/Library/Logs/Foundry` | `~/Library/Logs/Goalyx` |
| The command in a terminal | `foundry` | `goalyx` |
| A binary install's background service | `foundry.service` on Linux, `dev.foundry.server` on a Mac | `goalyx.service`, `ai.goalyx.server` |
| A binary install's own folder | `~/.local/share/foundry` | `~/.local/share/goalyx` |

The data is copied to the new folder, not moved. The copy is checked first: it must hold as many goals and events as the original. Only then does Goalyx open it.

A data folder you chose yourself, under **Settings → Engine (install) → Data folder** or with `FOUNDRY_DATA_DIR`, stays where it is.

## What stays as a backup

Nothing is deleted.

- **The old data folder**, whole. Once Goalyx has opened its copy, the old folder gets a note, `MOVED.md`: where the data went, and how to go back. A Foundry does not open a folder that holds this note, so the same goals never run twice.
- **The old home folder**, `~/.foundry`.
- **The app you had**, on a Mac: `Foundry.app`, kept in the old data folder under `data/updates/previous/`.
- **A binary install's old folder**, `~/.local/share/foundry`, with its earlier releases.

Once Goalyx shows your goals and you no longer want the way back, you can delete the old data folder (on Linux, the `data` folders inside `~/.local/share/foundry`). Two things still use the old places until then:

- A goal that is not finished may hold links into the old data folder. Delete it after those goals are done.
- Tools the Setup page unpacked (the GitHub CLI, Node.js) are still run from `~/.local/share/foundry`. Leave that folder, or install them again from the Setup page first.

## What you will notice

- **macOS takes Goalyx for a new app.** It asks again for the permissions Foundry had, such as access to your Documents folder: allow them again. **Start at Login** is set as you had it.
- **`foundry` still works in a terminal.** It says that the command is now `goalyx`, and runs it. It works until version 6.
- **`FOUNDRY_…` variables still work.** One such as `FOUNDRY_PORT` or `FOUNDRY_TOKEN` is read while its `GOALYX_…` twin is not set, and a line in the output names the new one. They are read until version 6, so rename them in your shell profile or service when it suits you. A hook of your own gets the variables Goalyx sets on a session under both names for as long.
- **Goals you already have keep their folders.** A progress folder under `<project>-foundry/` stays where it is and keeps working. New goals go under `<project>-goalyx/`. See [The progress folder](./while-it-runs.md#the-progress-folder).
- **Names Foundry wrote into your repositories and onto your servers stay** until they are next written: the marks in `AGENTS.md`, the `foundry-learnings` skill, a server's `~/foundry` deploy folder. Goalyx reads both forms, and makes no commit for the rename alone.
- **An added Claude account may ask you to sign in again**, on a Mac. Claude Code keeps such a sign-in in the Keychain under the account's folder, and that folder has a new path. Sign in again on the **Accounts** page. See [Several accounts](./costs-and-usage.md#several-accounts).

## The licence key

From 4.0.0, Goalyx installed as the app or the binary works only with an active licence. Foundry 3 has no place to enter a key, so have yours at hand before you update.

Until the key is entered, Goalyx starts no new work (no new goal, no Follow-up, no scheduled run, no Adjustment), and a goal that was at work when you updated waits. Everything you made stays readable.

Enter your key under **Settings → Licence**. The same field is on the Setup page while this computer holds no licence. See [Licence](./settings.md#licence). A member of a team enters, in the same field, the pairing code the team's page gives them, and needs no key of their own: see [Working as a team](./working-as-a-team.md#pairing-a-computer).

## If something went wrong

A step that fails undoes itself:

- **The data could not be moved** (no room on the disk, say): nothing changes. Goalyx starts on the old folders, **Settings → Engine (install)** says what failed, and the next start tries again.
- **A binary install's new service does not answer**: the installer puts the old service back, and Goalyx runs from the old folder as before. Settings says why, and a later start or version tries again.
- **The new app does not start**, on a Mac: a dialog says where the app you had is, and that its data is untouched.

To go back to Foundry yourself, open `MOVED.md` in the old data folder. It says how: quit Goalyx, delete that note, then start Foundry again. Its goals are as they were on the day of the move; what Goalyx did since is in the new folder only.

After going back, a later update does not move the data again while the Goalyx folder is still there. Decide which of the two folders you keep, and remove the other first.
