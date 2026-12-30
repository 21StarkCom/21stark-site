---
title: "Connect a coding agent"
sidebar:
  label: "MCP and the bridge"
  order: 17
---

For a conversation inside the browser, start with [Chat](/guides/huginn-manual/chat/). For an agent in a terminal, choose how it gets access.

| I want to… | Use | Where to check access |
| --- | --- | --- |
| Use named profiles, caps or the same browser actions as the CLI | Sleipnir’s Model Context Protocol (MCP) server | `slp profiles` or `huginn list` |
| Approve access for one client session on specific tabs and sites | Huginn bridge | **Agent connection** in Chrome |

## Add the MCP server

After you connect, try this request. The tool reads the installed guide. It needs no browser or profile grant.

> Use search_guide to find data harvesting. Give me the first step and the command to open that section.

Use one installation. The server runs locally over standard input and output. Your agent can send the data it reads to its provider. Start with a [test profile](/guides/huginn-manual/sleipnir/#give-one-permission) that has just `run`.

Use the examples below for Homebrew on Apple silicon. For the Mac package, replace the command path with `/usr/local/bin/sleipnir-mcp`. See other launch options for a source checkout.

**Codex.** Add this section to `~/.codex/config.toml`. Update the existing section if present.

```toml
[mcp_servers.sleipnir]
command = "/opt/homebrew/opt/sleipnir/bin/sleipnir-mcp"
```

**Claude Code.** Merge this entry into your MCP configuration. Preserve the other servers and settings. Run `claude mcp list` to check the connection.

```json
{
  "mcpServers": {
    "sleipnir": {
      "command": "/opt/homebrew/opt/sleipnir/bin/sleipnir-mcp"
    }
  }
}
```

Start a new agent session. Ask for the Sleipnir tools. If the connection closes, run the installed command with `--help` in a terminal. Check the path and remove any duplicate entry.

## Test a read

These are tool names and arguments. Use them in your MCP client. The server does not grant actions.

1. Call `list_profiles` with `{}`. Check that `field-guide` exists.
2. Call `list_caps` with `{"profile":"field-guide"}`. Check the allowed and denied tasks.
3. Call `run` with the arguments below.

```json
{"profile":"field-guide","url":"https://example.com"}
```

Check for exit code 0 and **Example Domain**. Use `smoke` to check browser identity. For a named capability, use `run_cap` with its `name`, target and `args`. Keep a [debugging window](/guides/huginn-manual/caps/#keep-a-signed-in-session-open) open for caps that need an existing sign-in.

**To read a Chrome tab**, call `list_huginns` first. Check the installation’s `tabs` and `read` grants. Use the `huginn` tool for each call below. Substitute the installation ID in both calls and the returned tab ID in the second.

```json
{"huginn":"slp-huginn-default-63f55c","action":"tabs"}
```

```json
{"huginn":"slp-huginn-default-63f55c","action":"read","args":{"tab":2116831726}}
```

Check the returned URL and title. `huginn_batch` stops at the first failure. Earlier actions still count. `list_huginn_native_caps` lists the host’s separate native actions and grants.

## Review changes

By default, MCP requires `confirm: true` for changes and credential entry. Check the account, recipient, amount, files and exact action as applicable. A grant still applies.

- For a cap with a dry run, leave `yes` out of `args` to preview. The server can still require `confirm: true` for the call. Only set `args.yes` to `true` for the intended write.
- A Huginn action such as `click` can act immediately with confirmation. Require a result check.
- A long or streaming cap needs both `confirm: true` and an explicit `timeoutMs`. On a timeout, inspect the site before another attempt.

Use MCP options for the full configuration. Remove the server entry and restart the client to disconnect it. Revoke temporary grants separately.

## Share one title

On a Mac with the bridge bundle, open Example Domain in Chrome. Run the bridge’s `status` command to find the installation ID. Use a tab ID that you already know. From the bundle folder, replace `MY_BROWSER_ID` and the example tab number.

```sh
bun --no-env-file --config=/dev/null apps/huginn-bridge/bin/huginn-bridge.mjs title-once \
  --huginn MY_BROWSER_ID \
  --input '{"client":"Claude Code","tab":12,"url":"https://example.com/"}'
```

1. Open **Agent connection**. Check the site, tab number and displayed title. The client supplies its own name.
2. Choose **Allow once** to return only the displayed title. Choose **Decline** to share nothing.
3. Check the result for **Example Domain**. The connection ends after this decision. There is no session to disconnect.

## Approve one bridge session

Use a session when the client needs several actions. A session has its own permission list. For a read-only example, open [Example Domain](https://example.com/). From the bridge bundle folder, run this command.

```sh
bun --no-env-file --config=/dev/null apps/huginn-bridge/bin/huginn-bridge.mjs session \
  --url 'https://example.com/' --grants read
```

1. Open **Agent connection** in the intended browser.
2. Check the client, tab and site. Reject an unexpected request.
3. Check that only **Read the page text** is on. Choose **Allow**.
4. In the same terminal, enter `{"id":"page","action":"read"}` on one line.
5. Check the result for **Example Domain**. If you see `WRONG_TARGET`, check the tab and address again.
6. Choose **Disconnect** when finished. Check that the connection has ended.

For [Drive](/guides/huginn-manual/drive/), use the full host. Pair the terminal conversation only after you check the provider, session ID and start time. The provider can see the pairing request and reply.

[Manual](/guides/huginn-manual/) · [Use the Claude app or terminal](/guides/huginn-manual/claude/) · [Troubleshooting](/guides/huginn-manual/help/)
