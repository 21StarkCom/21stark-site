---
title: Get started with Huginn Chat
description: What Huginn Chat needs, how to connect it, set up an agent or install it for review, videos of what it does, and what Chrome's debugger bar means.
---

Huginn Chat is a Chrome extension with a chat in Chrome's side panel. You talk to an AI agent, Claude Code, Codex or
Antigravity, about the tab you are on, and the agent can read that tab and act in it. Huginn Chat does this work
through the Sleipnir app on your computer: without the app, the chat cannot start, and the extension's popup says
**No host**.

The [illustrated manual](/guides/huginn-manual/) shows how to use [Claude Desktop and Claude Code](/guides/huginn-manual/claude/), [save rows as CSV](/guides/huginn-manual/harvest/), or [compare two models](/guides/huginn-manual/models/). You can also [download the manual as a PDF](/huginn-manual/Sleipnir-and-Huginn.pdf).

## What you need

- **A Mac with Apple silicon, or a Windows x64 computer.** The Sleipnir app does not run on Windows on ARM.
- **Google Chrome**, version 125 or later.
- **The Sleipnir app, with its native host.** The native host is the program Chrome starts to let Huginn Chat talk to
  Sleipnir, through Chrome's native messaging. [Install Sleipnir](/install/sleipnir/) gets you the app. For help, write to
  [contact@21stark.com](mailto:contact@21stark.com).
- **An agent, signed in: Claude Code, Codex or Antigravity.** The chat runs the agent you pick on your computer, under
  your own Anthropic, OpenAI or Google account. You need one of the three. Huginn Chat's page **Set up an agent**
  installs it and signs you in: see [Set up an agent](#set-up-an-agent).

## Connect it on a Mac

1. Install Huginn Chat from its Chrome Web Store link, and pin it to the toolbar.
2. Read the data notice and press **I understand**.
3. Open Huginn Chat from the toolbar and press **Install Sleipnir**. The [install page](/install/sleipnir/) opens and
   the download starts. If your version has no such button, open the [install page](/install/sleipnir/) yourself.
4. Open the downloaded file and follow the installer. macOS asks for an administrator's password.
5. Open Huginn Chat again. It shows a green dot once it reaches the Sleipnir app, within a minute. If it says
   **No host**, press **Reconnect**.
6. If this computer has no agent, the tab of the data notice becomes the page **Set up an agent**. Press **Install** on
   the card of Claude Code, Codex or Antigravity. Then press **Sign in**, and approve on the page that opens: see
   [Set up an agent](#set-up-an-agent).
7. Open Huginn Chat from the toolbar. Press **Choose what Huginn may do**, pick a choice, and press **Save**: see
   [Choose what the agent may do](#choose-what-the-agent-may-do).
8. Press **New chat**, pick a model of your agent, and write your message.

To update Sleipnir, download it again from the [install page](/install/sleipnir/), open the newest file, then restart
Chrome.
Chrome updates Huginn Chat by itself.

## Connect it on Windows

1. Install Sleipnir with Scoop: see [Homebrew and Scoop](#homebrew-and-scoop). Sleipnir has no installer file for
   Windows yet.
2. Install Huginn Chat from its Chrome Web Store link, and pin it to the toolbar.
3. Read the data notice and press **I understand**. Then open Huginn Chat from the toolbar. It shows a green dot once
   it reaches the Sleipnir app. If it says **No host**, press **Reconnect**.
4. If this computer has no agent, the tab of the data notice becomes the page **Set up an agent**. Press **Install** on
   the card of Claude Code, Codex or Antigravity. Then press **Sign in**, and approve on the page that opens. If Claude
   Code's page shows a code, paste it in the card and press **Send code**: see [Set up an agent](#set-up-an-agent).
5. Open Huginn Chat from the toolbar. Press **Choose what Huginn may do**, or open **Settings** and then **Grants**. Pick
   a choice, and press **Save**: see [Choose what the agent may do](#choose-what-the-agent-may-do).
6. Press **New chat**, pick a model of your agent, and write your message.

## Set up an agent

A chat runs an AI agent on your computer. Huginn Chat's page **Set up an agent** installs one and signs you in. It has a
card for each agent: Claude Code from Anthropic, Codex from OpenAI, and Antigravity from Google. Each card says which plan
or account the agent needs.

The page opens from three places:

- **After the data notice:** you press **I understand**, and Huginn Chat finds no agent on this computer. The tab of the
  notice then becomes the page, as soon as Huginn Chat reaches the Sleipnir app.
- **In a chat with no agent:** the chat panel says that a chat needs an agent. Press **Set up an agent** there.
- **In Settings:** open **Settings** and then **Chat**, and press **Set up an agent**. Use this to add another agent.

On the card of the agent that you want:

1. Press **Install**. The Sleipnir app downloads the vendor's own installer from the vendor and runs it under your
   account. Then it checks that the vendor signed the program. No step asks for an administrator's password. If the
   agent is on this computer already, the card shows its version and has no **Install** button.
2. Press **Sign in**. The vendor's own sign-in page opens in a new tab. Approve there with your own account, and the card
   goes on by itself. If Claude Code's page shows a code, as it does on Windows, paste the code in the card and press
   **Send code**. After you sign in to Codex, close the tab **Sign into Codex**: its address holds a sign-in token.
3. The card now says **Ready**. Press **Start a chat**, or first
   [choose what the agent may do](#choose-what-the-agent-may-do).

Nothing installs until you press **Install**. If a step fails, the card says why and shows **Try again**.

If the page says **Update Sleipnir first**, update Sleipnir in the same way that you installed it, then restart Chrome.
If your version of Huginn Chat has no such page, Chrome has not updated Huginn Chat yet. For help, write to
[contact@21stark.com](mailto:contact@21stark.com).

After an update, Huginn Chat can show the data notice again, because the notice changed. Huginn Chat then waits until you
press **I understand** once more.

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

A chat needs an agent: Claude Code, Codex or Antigravity. If the computer has none, install one from Huginn Chat's page
**Set up an agent**, which opens in the tab of the data notice, or from **Settings** and then **Chat**. Press
**Install** on a card, then **Sign in**, and approve with your own account: see [Set up an agent](#set-up-an-agent).
Neither Sleipnir nor Huginn Chat has an agent account to give you. The video in the Chrome Web Store listing shows a
chat, and so do the videos in [Watch it work](#watch-it-work).

## Watch it work

Each video below shows one real chat with Claude Code, connected to the Sleipnir app. Each one uses a throwaway
Chrome profile and W3C's public "Before and After Demonstration" test pages. The videos have no sound, so the text
under each video says what it shows. A long chat plays faster than real time, and its captions say so.

### Read a page, click and check it

This 49-second video shows the whole start: the data notice, **New chat**, and one chat.

<video controls preload="metadata" width="1280" height="800" src="/videos/huginn-chat.mp4"></video>

In order, the video shows:

- the data notice, and the **I understand** button;
- **New chat** in the toolbar popup, and the start of a chat;
- the agent as it reads the page and clicks a link;
- one script that the agent runs in the page (`evaluate`), and one accessibility check (`audit`);
- the agent's answer, and the script that it ran.

To watch it in another player, [download the Huginn Chat video (MP4, 1.3 MB)](/videos/huginn-chat.mp4).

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
your computer and to the agent you chat with, under your own account: Claude Code sends it to Anthropic, Codex sends it
to OpenAI, and Antigravity sends it to Google. It sends nothing to 21Stark or Evinced.
