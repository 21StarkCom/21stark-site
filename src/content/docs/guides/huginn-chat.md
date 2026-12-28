---
title: Get started with Huginn Chat
description: What Huginn Chat needs, how to connect it or install it for review, videos of what it does, and what Chrome's debugger bar means.
---

Huginn Chat is a Chrome extension with a chat in Chrome's side panel. You talk to an AI agent, Claude Code or Codex,
about the tab you are on, and the agent can read that tab and act in it. Huginn Chat does this work through the
Sleipnir app on your computer: without the app, the chat cannot start, and the extension's popup says **No host**.

## What you need

- **A Mac with Apple silicon, or a Windows x64 computer.** The Sleipnir app does not run on Windows on ARM.
- **Google Chrome**, version 125 or later.
- **The Sleipnir app, with its native host.** The native host is the program Chrome starts to let Huginn Chat talk to
  Sleipnir, through Chrome's native messaging. [Install Sleipnir](/install/sleipnir/) gets you the app. For help, write to
  [contact@21stark.com](mailto:contact@21stark.com).
- **Claude Code or Codex, signed in.** The chat runs the agent you pick on your computer, under your own Anthropic or
  OpenAI account. Install the `claude` or `codex` command and sign in to it once in a terminal.

## Connect it on a Mac

1. Install Huginn Chat from its Chrome Web Store link, and pin it to the toolbar.
2. Read the data notice and press **I understand**.
3. Open Huginn Chat from the toolbar and press **Install Sleipnir**. The [install page](/install/sleipnir/) opens and
   the download starts. If your version has no such button, open the [install page](/install/sleipnir/) yourself.
4. Open the downloaded file and follow the installer. macOS asks for an administrator's password.
5. Open Huginn Chat again. It shows a green dot once it reaches the Sleipnir app, within a minute. If it says
   **No host**, press **Reconnect**.
6. Press **Choose what Huginn may do**, pick a choice, and press **Save**: see
   [Choose what the agent may do](#choose-what-the-agent-may-do).
7. Press **New chat**, pick Claude Code or Codex, and write your message.

To update Sleipnir, download it again from the [install page](/install/sleipnir/), open the newest file, then restart
Chrome.
Chrome updates Huginn Chat by itself.

## Connect it on Windows

1. Install Sleipnir with Scoop: see [Homebrew and Scoop](#homebrew-and-scoop). Sleipnir has no installer file for
   Windows yet.
2. Install Huginn Chat from its Chrome Web Store link, and pin it to the toolbar.
3. Read the data notice and press **I understand**. Then open Huginn Chat from the toolbar. It shows a green dot once
   it reaches the Sleipnir app. If it says **No host**, press **Reconnect**.
4. Press **Choose what Huginn may do**, or open **Settings** and then **Grants**. Pick a choice, and press **Save**: see
   [Choose what the agent may do](#choose-what-the-agent-may-do).
5. Press **New chat**, pick Claude Code or Codex, and write your message. If Claude Code is not signed in, the panel
   shows a **Sign in** button.

## Choose what the agent may do

A new installation refuses every action in your tabs until you allow it. You choose on Huginn Chat's **Settings**
page, under **Grants**. The gear in the toolbar popup opens it:

- **Read only:** the agent reads your tabs and takes screenshots. It does not click, type or change a page.
- **Read and act:** the agent also clicks, types, opens pages, uploads files and runs scripts in the page.
- **Everything:** every action, closing tabs and actions added later included.

Press **Save** to apply your choice. The switches below the choices turn single actions on or off. If your version shows
no choices, use the switches: `read:*` is every read. No agent reaches this page. A program that runs commands on your computer can still change grants with
`slp huginn allow`, and a chat with **Full access** can run any command.

## Homebrew and Scoop

These are other ways to install Sleipnir, for people who use a package manager. Each one runs in a terminal.

**Homebrew, on a Mac with Apple silicon.** Do not use it beside the installer: each refuses the other.

```sh
brew install 21StarkCom/tap/sleipnir
slp huginn install
```

The second line registers Sleipnir's native host with Chrome. To update Sleipnir, run
`brew upgrade 21StarkCom/tap/sleipnir`, then restart Chrome.

**Scoop, on Windows x64.** Open PowerShell as yourself, not as an administrator. The first three lines install
[Scoop](https://scoop.sh), a package manager for Windows, and Git, which Scoop needs. Skip what you already have.

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
irm get.scoop.sh | iex
scoop install git
scoop bucket add 21stark https://github.com/21StarkCom/homebrew-tap
scoop install 21stark/sleipnir
```

The last line also registers Sleipnir's native host with Chrome for your Windows account. To update Sleipnir, close
Chrome, then run `scoop update sleipnir`. Scoop skips the update while Chrome runs Sleipnir's native host.

If you removed or moved Sleipnir, run `slp huginn install` to register the native host again.

You can also change grants with a command: `slp huginn list` shows the installation ID, and
`slp huginn allow <installation id> 'read:*'` allows every read.

## Install for review

To review Huginn Chat on a Mac with Apple silicon, install Sleipnir from its public installer package, which Apple
notarized: [download the Sleipnir installer (PKG)](https://github.com/21StarkCom/21stark-site/releases/latest/download/Sleipnir-macOS.pkg).
Its `.sha256` file is [beside it](https://github.com/21StarkCom/21stark-site/releases/latest/download/Sleipnir-macOS.pkg.sha256).

1. Open the package, and finish the installer. It asks for an administrator's password, and it registers Sleipnir's
   native host with Chrome for you.
2. Open Chrome, with Huginn Chat installed from its Chrome Web Store item.
3. Open Huginn Chat from the toolbar. Read the data notice and press **I understand**. A green dot then says that it
   is connected.
4. Press **Choose what Huginn may do**, or open **Settings** and then **Grants**. Pick **Read and act**, and press
   **Save**. If your version shows no choices, turn on the switches `read:*`, `write:*` and `update:*`.
5. Press **New chat**, and the chat panel opens in Chrome's side panel.

To review it on Windows x64, follow [Connect it on Windows](#connect-it-on-windows): each download there is public,
and no account is needed.

A chat needs your own Claude Code or Codex, installed and signed in on the computer, as [What you need](#what-you-need)
says. The installer has no agent account of its own. The video in the Chrome Web Store listing shows a chat, and so do
the videos in [Watch it work](#watch-it-work).

## Watch it work

Each video below shows one real chat with Claude Code, connected to the Sleipnir app. Each one uses a throwaway
Chrome profile and W3C's public "Before and After Demonstration" test pages. The videos have no sound, so the text
under each video says what it shows. A long chat plays faster than real time, and its captions say so.

### Read a page, click and check it

This 55-second video shows the whole start: the data notice, **Open chat**, and one chat.

<video controls preload="metadata" width="1280" height="800" src="/videos/huginn-chat.mp4"></video>

In order, the video shows:

- the data notice, and the **I understand** button;
- **Open chat**, and the start of a chat;
- the agent as it reads the page and clicks a link;
- one script that the agent runs in the page (`evaluate`), and one accessibility check (`audit`);
- the agent's answer, and the script that it ran.

To watch it in another player, [download the Huginn Chat video (MP4, 1.5 MB)](/videos/huginn-chat.mp4).

### Fill in a form, and stop before Submit

In this 46-second video, you ask the agent to fill in a survey with sample answers. The agent fills
in the form and stops before **Submit**, so you check the answers and send the form yourself.

<video controls preload="metadata" width="1280" height="800" poster="/videos/huginn-chat-fill-form.png" src="/videos/huginn-chat-fill-form.mp4"></video>

In order, the video shows:

- the request in the side panel;
- the agent as it reads the form;
- each field as the agent fills it: a park, a city, a title, a name, and an email address in both email fields;
- the agent's answer, which lists what it filled in and says that it did not press **Submit**.

To watch it in another player, [download the form video (MP4, 1.0 MB)](/videos/huginn-chat-fill-form.mp4).

### Only the actions you allow

In this 42-second video, the installation may only read pages: its one grant is `read:*`. The agent
asks for a click, and Huginn refuses it. Then you allow one more action, and the agent's next try works.

<video controls preload="metadata" width="1280" height="800" poster="/videos/huginn-chat-grants.png" src="/videos/huginn-chat-grants.mp4"></video>

In order, the video shows:

- the agent as it reads the page, with its one grant;
- Huginn's refusal of the agent's click, and the agent's answer, which names the grant that it needs;
- the grant of one more action, here with the command `slp huginn allow <installation id> click`. The **Grants**
  switches in Settings do the same;
- the agent's second try, which clicks the **Tickets** tab, and its answer.

To watch it in another player, [download the grants video (MP4, 1.2 MB)](/videos/huginn-chat-grants.mp4).

### Turn a page into a table

In this 20-second video, you ask the agent for the ticket prices on a page. The agent reads the
page and answers with a table that you can copy.

<video controls preload="metadata" width="1280" height="800" poster="/videos/huginn-chat-page-to-table.png" src="/videos/huginn-chat-page-to-table.mp4"></video>

In order, the video shows:

- the request in the side panel;
- the agent as it reads the page;
- the agent's answer: a table with each ticket type, its show and its price range.

To watch it in another player, [download the table video (MP4, 0.6 MB)](/videos/huginn-chat-page-to-table.mp4).

## Chrome's debugger bar

When the agent reads a page or acts in it, Huginn Chat uses Chrome's Debugger API. While it does, Chrome shows a bar
at the top of the window that says Huginn Chat "started debugging this browser". The bar means that Huginn Chat is
working in a tab of this window, as you or your agent asked. It is not an error. The agent also uses the Debugger API
to run its own scripts in the page.

- To stop it, press **Cancel** on the bar. Chrome removes the bar when Huginn Chat stops using the debugger.
- Reads made with **Quiet reads** turned on do not use the debugger, so they show no bar.

## Your data

What Huginn Chat reads, where it goes and what it keeps are in the
[Huginn Chat privacy policy](/policies/huginn-chat/privacy/). In short: it sends what it reads to the Sleipnir app on
your computer and to the agent you chat with, which sends it to Anthropic or OpenAI under your own account. It sends
nothing to 21Stark or Evinced.
