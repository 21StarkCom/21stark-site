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
  Sleipnir, through Chrome's native messaging. On Windows it comes from 21Stark's public Scoop bucket: see
  [Connect it on Windows](#connect-it-on-windows). On a Mac it comes from 21Stark's Homebrew tap, or from its
  installer package. For help, write to [contact@21stark.com](mailto:contact@21stark.com).
- **Claude Code or Codex, signed in.** The chat runs the agent you pick on your computer, under your own Anthropic or
  OpenAI account. Install the `claude` or `codex` command and sign in to it once in a terminal.

## Connect it on a Mac

1. Install Sleipnir: `brew install 21StarkCom/tap/sleipnir`, or open the Sleipnir installer package.
2. Run `slp huginn install` in a terminal. It registers Sleipnir's native host with Chrome on this Mac. The
   installer package runs this step for you.
3. Install Huginn Chat from its Chrome Web Store link, and pin it to the toolbar.
4. Open Huginn Chat from the toolbar. Its header says **Connected** once it reaches the Sleipnir app. If it says
   **No host**, press **Reconnect**; Huginn Chat also tries again every minute.
5. Press **Open chat**, pick Claude Code or Codex, and write your message.

## Connect it on Windows

1. Open PowerShell as yourself, not as an administrator, and run these lines. The first three install
   [Scoop](https://scoop.sh), a package manager for Windows, and Git, which Scoop needs. Skip what you already have.

   ```powershell
   Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
   irm get.scoop.sh | iex
   scoop install git
   scoop bucket add 21stark https://github.com/21StarkCom/homebrew-tap
   scoop install 21stark/sleipnir
   ```

   The last line also registers Sleipnir's native host with Chrome for your Windows account.
2. Install Huginn Chat from its Chrome Web Store link, and pin it to the toolbar.
3. Read the data notice and press **I understand**. Then open Huginn Chat from the toolbar. Its header shows a green
   dot once it reaches the Sleipnir app. If it says **No host**, press **Reconnect**.
4. Press **New chat**, pick Claude Code or Codex, and write your message. If Claude Code is not signed in, the panel
   shows a **Sign in** button.

To update Sleipnir, close Chrome, then run `scoop update sleipnir`. Scoop skips the update while Chrome runs
Sleipnir's native host. Chrome updates Huginn Chat by itself.

If you removed or moved Sleipnir, run `slp huginn install` to register the native host again.

## Choose what the agent may do

The chat's agent acts on a tab only through the actions you grant this installation. Run `slp huginn list` to see its
installation ID, then grant the actions you want, for example every read:

```sh
slp huginn allow <installation id> 'read:*'
```

## Install for review

To review Huginn Chat on Windows x64, follow [Connect it on Windows](#connect-it-on-windows): each download there is
public, and no account is needed.

To review it on a Mac with Apple silicon, install Sleipnir from its public installer package. The package is signed
and notarized by Apple.

- [Download the Sleipnir installer package for review (PKG, 56 MB)](https://github.com/21StarkCom/21stark-site/releases/download/sleipnir-review-0.78.0/Sleipnir-Review_0.78.0_darwin_arm64.pkg).
  The [sleipnir-review-0.78.0 release](https://github.com/21StarkCom/21stark-site/releases/tag/sleipnir-review-0.78.0)
  also holds its `.sha256` file.
- Its SHA-256 is `dd4166d9b0739da1bc715c7044e3ffa7d304120a15d7e6e083066266bbe3813f`. To check it, run
  `shasum -a 256 ~/Downloads/Sleipnir-Review_0.78.0_darwin_arm64.pkg` in a terminal.

1. Open the package, and finish the installer. It asks for an administrator's password, and it registers Sleipnir's
   native host with Chrome for you.
2. When the installer finishes, it can open a **Set up Huginn** page, `chrome://extensions` and a Finder window. They
   are for Huginn, a different extension. Huginn Chat does not need their steps, so you can close them.
3. Open Chrome, with Huginn Chat installed from its Chrome Web Store item.
4. Open Huginn Chat from the toolbar. Read the data notice and press **I understand**.

Huginn Chat's popup then says **Connected**. Press **Open chat**, and the chat panel opens in Chrome's side panel.

A chat needs your own Claude Code or Codex, installed and signed in on the computer, as [What you need](#what-you-need)
says. The installer package has no agent account of its own. For a chat that acts on a tab, also grant actions, as
[Choose what the agent may do](#choose-what-the-agent-may-do) shows. The video in the Chrome Web Store listing shows a chat, and so do the
videos in [Watch it work](#watch-it-work).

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
- the grant of one more action: `slp huginn allow <installation id> click`;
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
