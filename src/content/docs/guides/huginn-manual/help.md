---
title: "Troubleshooting"
sidebar:
  label: "Troubleshooting"
  order: 18
---

**If a change may have happened, check the site first.** A lost reply can follow a successful upload, click or submission. Keep the tab open. Check its history or the saved result before any repeat.

## Read the result

Run `slp doctor`, `slp browser` and `slp profiles` for a profile problem. For an extension, start with `huginn list`. Use `--json` for a script. Remove account names, addresses, paths and page content before sharing diagnostics.

| Exit | Meaning | Next check |
| --- | --- | --- |
| 0 | Command completed | Check the result. A search can have zero matches. A preview makes no submission. |
| 2 | Bad arguments or refusal | Check the command’s `--help`, target, grants, confirmation and output path. |
| 3 | Resource unavailable | Check the host, session, sign-in and lock owner. On Windows, close any app that holds the output file. |
| 4 | Page changed or a check failed | Read the reason. Check for `dispatched` and `possiblyApplied`. Inspect the actual page. |

## Connection and updates

| What you see | What to do | Check |
| --- | --- | --- |
| **No host** or **Install Sleipnir** | Check the Chrome profile. Complete the [package installation](/guides/huginn-manual/install/). For unpacked copies, run `huginn install` from the installed CLI. Reconnect from the popup or restart Chrome after saving work. | `huginn list` shows the popup’s ID as `online`. |
| Online, no grants | Try the [toolbar screenshot](/guides/huginn-manual/huginn/). Add individual grants in **Settings → Grants** only for the commands you need. Choose **Save**. | Review the grants on that ID. |
| `STALE` or an unknown action | Finish active sessions. For an unpacked copy, use **Reload** on the extension card in `chrome://extensions`. For a store copy, check for an update. | Open the popup again. Compare the running version in `huginn list` with the installed one. |
| Wrong tab or stale element | Check `huginn tabs ID --json`. Match the URL, title and window. Run `find` or `observe` again. | The tab ID is current and the locator matches once. |
| No chat provider | Open [agent setup](/guides/huginn-manual/chat/#set-up-an-agent). Check installation and sign-in separately. | Start a new chat with the intended provider. |
| Old offline row after removal | Preview with `huginn forget ID`. Only add `--yes` to discard that installation’s grants and update state. | The offline row disappears. A returning browser needs new grants. |

Replace `ID` with the exact installation ID. Reload can close Huginn’s own tabs. For a connected unpacked copy with the `reload` grant, `huginn reload ID --yes` also reports the builds before and after. See stale workers.

## Profiles and caps

- **An unexpected grant or refusal.** Check the star in `slp profiles`. Use `-p NAME` explicitly. Check for `*` and other broad grants. Check spelling before you run a command. An unknown name can create an empty profile. Clear a raw `SLEIPNIR_PROFILE` setting for gated commands.
- **Profile in use.** A Chrome window already holds that data folder. Finish work in that profile before a second launch. Leave the window open for a cap that needs the existing session.
- **Busy.** Commands on one profile or installation take turns. Check which task holds it. Wait for that task. The default lock wait is 30 seconds. Use `--lock-wait 0s` where supported to return immediately. Never remove a lock by hand.
- **No session or signed out.** Check the account inside the [CDP window](/guides/huginn-manual/caps/#keep-a-signed-in-session-open). Check its profile name and port. A restored profile on another Mac can require a new sign-in.
- **Wrong browser.** Inspect `slp browser` and `CHROME_BINARY`. Check the saved choice before changing it. Keep one Chrome channel per profile.

## Find your files

Start with the exact path in the result. For toolbar output on a Mac, look under `~/Documents/Huginn/`. If macOS denied access, check `huginn list` and **Privacy & Security → Files and Folders** for **bun**. Documents may sync to iCloud.

| Folder | Contents |
| --- | --- |
| `screenshots/` | Original PNGs and saved JPGs and PDFs |
| `journeys/ID/` | Saved recordings for that installation |
| `downloads/` and `uploads/` | Host copies of completed downloads and the base folder for relative uploads |
| `exports/` and `chat-recordings/` | Agent exports and chat archives that could not download |
| `freeze/` | Site folders with network data, cookies and images. Keep these private. |

**CLI output.** For a relative `--out` path, check the terminal’s working folder. Use a new filename outside Sleipnir’s home. Keep companion files and numbered parts together. Read the flag help before replacing a file.

**Browser data.** Use `slp profile NAME` to find a profile. The usual home is `~/Library/Application Support/sleipnir` on macOS or `%LOCALAPPDATA%\sleipnir` on Windows. `SLEIPNIR_HOME` changes the data folder. The port and Huginn output have separate settings, `SLEIPNIR_PORT` and `SLEIPNIR_HUGINN_OUTPUT`.

[Manual](/guides/huginn-manual/) · [Command index](/guides/huginn-manual/reference/)
