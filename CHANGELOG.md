# Goalyx releases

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
