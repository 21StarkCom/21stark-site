---
title: "Use Sleipnir from Claude"
sidebar:
  label: "Claude app and terminal"
  order: 2
---

You have a tab open and a question about it. Decide where you want the answer. For a first test, open [Pickup orders](/guides/huginn-manual/record/#open-the-practice-page) in a test profile. Leave the three rows closed.

| Start here | What to connect | Where the answer appears |
| --- | --- | --- |
| **Chat** in the Claude desktop app | [Desktop’s local server](#claude-desktop-chat) | Your desktop conversation |
| **Code** in the Claude app, on this Mac | [Claude Code in the same project](#claude-code-in-a-terminal) | The local Code session |
| `claude` in a terminal | [Claude Code’s local MCP server](#claude-code-in-a-terminal) | That terminal session |
| Huginn in Chrome | [Choose Claude Code in the panel](/guides/huginn-manual/models/) | The panel or the on-page bar |
| Huginn, with a project already open in Claude Code | [Address the running session](#send-a-note-to-a-running-terminal) | The reply returns to the Huginn chat |

The first three routes use Sleipnir’s MCP server. It gives Claude tools to use. Each browser still checks its grants. A web chat at `claude.ai` cannot start this local program.

## Prepare the right browser

1. Run `huginn list`. Match **Browser ID** in the extension to an online installation.
2. Open **Settings → Grants** in that test installation.
3. Enable `tabs` and `read`. Choose **Save**.
4. Check the grants with `huginn list`. Keep other accounts and private tabs out of this browser.

Use `command -v sleipnir-mcp` in a Mac terminal to check the installation. For Homebrew, use the stable path below. For the Mac package, substitute `/usr/local/bin/sleipnir-mcp`. Use the wrapper without extra arguments.

## Claude Desktop Chat

1. On the Mac menu bar, open **Claude → Settings**.
2. Select **Developer → Edit Config**. The file is `~/Library/Application Support/Claude/claude_desktop_config.json`.
3. Add the `sleipnir` entry inside `mcpServers`. Keep existing servers and other settings. For an empty file, use the entire example.

```json
{
  "mcpServers": {
    "sleipnir": {
      "command": "/opt/homebrew/opt/sleipnir/bin/sleipnir-mcp"
    }
  }
}
```

4. Save the file. Finish any running work before quitting Claude.
5. Quit Claude completely with **Command+Q**. Reopen the app.
6. Start a new **Chat**. Check the available tools for Sleipnir. Try the [tab question](#ask-about-the-open-tab).

If Claude asks for a server URL, you opened the remote connector setup. Return to the Developer settings. Check the JSON for a second `mcpServers` key or a trailing comma. A managed installation can restrict local tools.

**Test the connection without reading a page.** In a new conversation, try this first.

> Call Sleipnir’s list_huginns once. Report whether MY_BROWSER_ID is online and has tabs and read. Do not list tabs, open a page or run a shell command.

Replace `MY_BROWSER_ID` before sending. Compare the reply with `huginn list`. A missing tool points to the app connection. An offline browser points to the extension or host. A missing grant points to the installation’s settings.

To undo this setup, remove only the entry you added. Restart Claude. Check that the server has left the list.

## Claude Code in a terminal

Open the project folder first. Run `claude mcp get sleipnir`. Reuse a working entry. If none exists, register the server for this project and your account.

```sh
claude mcp add --scope local --transport stdio sleipnir -- /opt/homebrew/opt/sleipnir/bin/sleipnir-mcp
claude mcp get sleipnir
```

![Claude Code reports Local config, Connected, stdio and the Homebrew wrapper path.](/huginn-manual/images/claude-connected.png)

1. Check **Connected**, the command path and the scope. `claude mcp list` also checks the other servers.
2. Run `claude` in the same folder. Enter `/mcp` to check the session.
3. Paste the tab question below at the Claude prompt. Review the tool name, browser and arguments when Claude requests permission.

**In the app’s Code tab**, start a local session with the same project folder. Local Code sessions read Claude Code’s configuration. Desktop Chat has its own file. A remote session needs access to the tools on the computer where it runs.

To remove the project entry you created, run `claude mcp remove --scope local sleipnir` in that folder. Check the list again.

## Ask about the open tab

Start with a small question. Replace `MY_BROWSER_ID` with the ID you checked. Paste this into your Claude conversation.

> Use Sleipnir’s list_huginns. Use only MY_BROWSER_ID. List its tabs. Find the one titled Pickup orders on 127.0.0.1. If several match, stop and show the matching IDs. Read the tab. Give me each visible order number and title. Do not click, navigate or use a shell.

Check for **104 · Field guides**, **105 · Travel journals** and **106 · City maps**. The collapsed page hides the shelf locations. If Claude names a shelf, ask for the exact line from `read`. A blank or missing field is useful evidence.

**Try the other browser.** After [granting `run` to `field-guide`](/guides/huginn-manual/sleipnir/#give-one-permission), ask the following question.

> Use Sleipnir’s run tool with profile field-guide and URL https://example.com. Return the title and final URL. Leave my open tabs alone.

Check for **Example Domain**. This request starts a dedicated profile. It needs no Huginn grant. If Claude reports a different account, check which tool and profile it chose.

## Send a note to a running terminal

Suppose a Claude Code session already knows your project. You want its advice about the label on order 105. You can ask it directly from a Huginn chat.

1. Type `@` as the first character of an empty message.
2. Find **Sessions**. Check the host, agent and short ID. Select the project session.
3. Verify the **To** chip. Use **Esc** to remove a wrong recipient.
4. Type “Order 105 says Travel journals. Which test covers this label? Reply with a filename. Make no edits.”
5. Send once. Check for **Replied** under that message.

The terminal receives your words. A **To** chip routes the message to that session. It does not give the recipient control of the tab. For control, [pair a bridge session](/guides/huginn-manual/agents/#approve-one-bridge-session). To include a tab in the current agent’s question, type some words before `@` and select **Tabs**.

**Queued** can mean the terminal is busy. **Delivered** means the session received the message. For **Unknown**, inspect the terminal before sending anything else. Use **Retry** only when Huginn offers it.

## Finish the test

Remove the temporary `tabs` and `read` grants you added. Check `huginn list` again. Keep the server entry only where you need it. Closing a conversation leaves the entry in place.

[Manual](/guides/huginn-manual/) · [Harvest data](/guides/huginn-manual/harvest/) · [Desktop setup](https://modelcontextprotocol.io/docs/develop/connect-local-servers) · [Claude Code MCP](https://code.claude.com/docs/en/mcp) · [Local Code sessions](https://code.claude.com/docs/en/desktop#shared-configuration) · [Remote connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)
