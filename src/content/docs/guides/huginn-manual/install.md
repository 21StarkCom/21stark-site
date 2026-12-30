---
title: "Install and update"
sidebar:
  label: "Installation"
  order: 1
---

Choose one installation method. The local **host** connects Chrome to the tools on your computer. Keep the extension and host together when you update.

## Choose a package

| Computer | What you need | Route |
| --- | --- | --- |
| Apple silicon Mac, mainly for chat | Google Chrome and the store extension | [Huginn Chat](#get-huginn-chat) |
| Apple silicon Mac, for the full tools | Chrome or Canary and Homebrew | [Homebrew](#homebrew) |
| Windows x64 PC | Chrome, PowerShell, Scoop and Git | [Windows](#windows) |

Sleipnir can use a dedicated profile without any extension. For chat, you also need an agent and an account with its provider. You can [set up the agent later](/guides/huginn-manual/chat/#set-up-an-agent).

### Get Huginn Chat

On Windows, [install Sleipnir with Scoop](#windows) first. On a Mac, you can start in Chrome.

1. Open the [official Huginn Chat listing](https://chromewebstore.google.com/detail/huginn-chat/bidgpmlfodcgbfilelldoncpejebjclb) in the Chrome profile you want to use.
2. Check for **Huginn Chat** and **Offered by 21 Stark**.

![The Chrome Web Store shows Huginn Chat with the violet bird icon and Add to Chrome.](/huginn-manual/images/store.png)

3. Choose **Add to Chrome**. Review the permissions before you confirm.
4. Read **Before you start Huginn Chat**. Check what the extension reads and where the agent sends it.

![Huginn Chat’s data notice lists page data, recipients, scripts and software installation. The privacy link appears above I understand.](/huginn-manual/images/notice.png)

5. Choose **I understand** only if you accept the notice. Huginn Chat can then connect to the local host.
6. On a Mac, continue to the [Mac installer](#mac-installer) if the host is missing. On Windows, [check the connection](#check-the-connection).

The agent can receive form values, including passwords. Keep private tabs and sign-in forms out of practice sessions. Read the [Huginn Chat privacy policy](https://gh.21stark.com/policies/huginn-chat/privacy/) before you share data.

### Mac installer

1. If the panel shows **Install Sleipnir**, open the [Mac installer](https://gh.21stark.com/install/sleipnir/).
2. Run the package on your Mac.
3. Return to the popup. Give it up to a minute to connect.

**Update Sleipnir** means the installed host is too old. Install the update. Restart Chrome after you save your work. Chrome handles updates to the store extension. This route needs no Developer mode. The public Mac package supplies the axe engine for accessibility checks.

### Homebrew

Use the full formula name. The short name also identifies an unrelated Homebrew cask.

```sh
brew install 21StarkCom/tap/sleipnir
brew list --versions 21StarkCom/tap/sleipnir
slp browser
slp doctor
```

Check the browser path and version. `slp doctor` checks the local installation, profiles, ports and optional tools. A warning about a tool you never use can wait. See install options for Goldfinger and the full Mac package for a Mac without Homebrew.

For dedicated profiles, continue to [Sleipnir](/guides/huginn-manual/sleipnir/). For the unpacked extension, continue below.

### Load Huginn from a folder

1. Run `huginn setup`. Keep the guide and the folder it shows open.
2. Check the Chrome profile in the window where you want Huginn.
3. Open `chrome://extensions` in that profile.
4. Turn on **Developer mode**.
5. Choose **Load unpacked**.
6. Select the **extension** folder from the guide. The folder contains `manifest.json`.
7. Open **Huginn** from Chrome’s Extensions menu.
8. Check for **Connected** in the guide. Check the installation with `huginn list`.

The usual Mac folder is `~/Library/Application Support/sleipnir/huginn/extension`. Repeat the load in each profile you choose. If an administrator blocks Developer mode, use an approved installation method.

On macOS, **bun** can ask for access to Documents. Allow access if you want the host to use `~/Documents/Huginn`. If you decline, check `huginn list` for the current location. A synced Documents folder can copy your captures to iCloud.

**Optional extensions.** The full installation also prepares **Sleipnir Huginn Scan** and **Sleipnir Huginn Secrets**. Use **Load unpacked** for each one you need. Select the printed `scan` or `secrets/extension` folder. Each has its own toolbar button. [Scan](/guides/huginn-manual/inspect/#check-accessibility) needs no agent. [Secrets](/guides/huginn-manual/secrets/) uses Mímir.

### Windows

Use PowerShell with [Scoop](https://scoop.sh) and Git installed. Skip the first line if Scoop already has this bucket.

```powershell
scoop bucket add 21stark https://github.com/21StarkCom/homebrew-tap
scoop install 21stark/sleipnir
slp browser
slp doctor
```

Scoop registers the host. Follow [Get Huginn Chat](#get-huginn-chat) in Chrome. Check `slp huginn list` for an online installation. Keep the desktop session open for browser work. Check the **Platforms** column in the cap catalog before you use a Mac example.

## Check the connection

Run `huginn list` or `slp huginn list`. Look for `online`, the browser label, the running version and the grants. An online installation with no grants is ready for [your first screenshot](/guides/huginn-manual/huginn/). An empty list means that no installation has registered in this home.

## Update or remove

| Installation | Update | Remove |
| --- | --- | --- |
| Homebrew | `brew upgrade 21StarkCom/tap/sleipnir` | `brew uninstall 21StarkCom/tap/sleipnir` |
| Mac package | Run the newer package. | Run `sudo /usr/local/sleipnir/opt/sleipnir/uninstall.sh` in Terminal. |
| Scoop | Close Chrome first. Run `scoop update sleipnir`. | `scoop uninstall sleipnir` leaves the profile data. |
| Chrome extension | Chrome updates store copies. For unpacked copies, check **Settings → Updates**. | In `chrome://extensions`, choose **Remove** for the intended extension in that profile. |

The Mac package uninstaller removes the commands and native host registrations. It keeps your browser profiles and saved work in `~/Documents/Huginn`. Remove the disconnected extension separately.

Save your work before reloading. Check `huginn list` again after an update. If it says `STALE`, follow [the recovery steps](/guides/huginn-manual/help/#connection-and-updates). Removal of the extension loses its installation identity. A new copy needs new grants. Review saved files and offline records separately.

[Manual](/guides/huginn-manual/) · [Capture an open page](/guides/huginn-manual/huginn/) · [Start a dedicated profile](/guides/huginn-manual/sleipnir/)
