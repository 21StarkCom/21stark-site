---
title: "Sleipnir and Huginn"
sidebar:
  label: "Choose your first task"
  order: 0
---

[Download the illustrated manual (PDF)](/huginn-manual/Sleipnir-and-Huginn.pdf)

**Illustrated user manual · Sleipnir 0.150.0 · Huginn 0.103.0**

Ask Claude about an open tab, collect rows for a spreadsheet or review an agent’s work. [Try three tasks at work](#three-tasks-to-try-at-work).

| Where the work starts | Use | First result |
| --- | --- | --- |
| The right account and page are already open in Chrome. | [Huginn](/guides/huginn-manual/huginn/) | Save the page as a PNG. Check the image before you share it. |
| You want to repeat the task in a separate browser profile. | [Sleipnir](/guides/huginn-manual/sleipnir/) | Give one profile permission to read a page title. Save a copy from that profile. |

**First visit?** [Install the tools](/guides/huginn-manual/install/). [Huginn Chat](https://chromewebstore.google.com/detail/huginn-chat/bidgpmlfodcgbfilelldoncpejebjclb) is the official Chrome extension from 21 Stark. Both first tasks use `https://example.com`. Neither needs an agent account, a vault or a sign-in to the site.

## Find a task

Open the Huginn popup. Select **Help**. You can use the manual even when the host is offline. Press **/** to search. Select a screenshot to enlarge it. Use **Copy prompt** to copy an example. Check the text and the active tab before you send it.

In Huginn Chat, choose **More → Help Center** or send `/help` by itself. The **?** in Drive, Debugger and the model picker opens help for that tool.

In a terminal, run `huginn guide`. To start with an example, run `huginn guide harvest`. On Windows, open the local address that the command prints. An [MCP client](/guides/huginn-manual/agents/) can search the manual with `search_guide`.

| I want to… | Go to |
| --- | --- |
| Ask about an open tab from the Claude app or a terminal | [Claude Desktop and Claude Code](/guides/huginn-manual/claude/) |
| Harvest orders into CSV or resume an archive | [Data harvesting](/guides/huginn-manual/harvest/) |
| Put a review question beside an item on a page | [Annotation cards](/guides/huginn-manual/annotate/) |
| Compare tabs, reveal one field or stop before export | [Everyday Drive workflows](/guides/huginn-manual/workflows/) |
| Explain a failed action or capture a bug report | [Debugger, Activity and Network](/guides/huginn-manual/debugger/) |
| Switch providers or check an answer with a second model | [Working with multiple models](/guides/huginn-manual/models/) |
| Check the connection or set up Chrome on a Mac or Windows PC | [Installation and updates](/guides/huginn-manual/install/) |
| Capture the whole tab, crop it or save a PDF | [Your first Huginn screenshot](/guides/huginn-manual/huginn/) |
| Ask about a tab, attach a file or return to a conversation | [Chat and context](/guides/huginn-manual/chat/) |
| Stop an agent, change a selection and give it back | [The four-order walkthrough](/guides/huginn-manual/drive/) |
| Teach a sequence and check the replay | [Recordings and journeys](/guides/huginn-manual/record/) |
| Try a layout change or check accessibility | [Mock and Huginn Scan](/guides/huginn-manual/inspect/) |
| Choose a sign-in, control automatic sign-in or review a request | [Huginn Secrets](/guides/huginn-manual/secrets/) |
| Run a command or use the terminal menu | [Your first Sleipnir profile](/guides/huginn-manual/sleipnir/) |
| Keep a signed-in window open, collect receipts or check a write | [Profiles and capabilities](/guides/huginn-manual/caps/) |
| Read an exact tab from a script or verify a click | [Huginn commands](/guides/huginn-manual/commands/) |
| Connect a coding agent or approve a session | [MCP and the bridge](/guides/huginn-manual/agents/) |
| Fix an error, locate a file or remove access | [Troubleshooting](/guides/huginn-manual/help/) |
| Look up a command, permission, setting or limit | [Reference index](/guides/huginn-manual/reference/) |

## What can see the page?

A **profile** is a separate Chrome data folder. A **Huginn installation** is the extension in one Chrome profile. All its windows share the installation. A **tab** is one page in a window.

A **grant** permits an action, such as reading a page. A new named Sleipnir profile and a new Huginn installation each start with no grants. They keep separate lists, even when you load Huginn in a Sleipnir profile.

**Before you share a tab**, check its address and account. An agent can send the page text, files and images it receives to its provider. A URL can contain private information. Use a separate test profile for practice.

The pictures show real controls on macOS with sample data. The chat and Drive examples use a scripted test agent. Your labels, times, IDs and model choices will differ. [Practice with the sample orders](/guides/huginn-manual/record/#open-the-practice-page) or [start with a screenshot](/guides/huginn-manual/huginn/).

## Three tasks to try at work

Use pages and files you can share with the selected provider. Read the preview before you send any request.

### Compare two supplier quotes

Open the two quotes in separate tabs. Start [Ask](/guides/huginn-manual/workflows/#find-the-one-difference-between-two-tabs) in the first. Add the second tab. Check that the previews include the same product and quantity.

> Compare the two quotes in a table. Give the source, currency, quantity, unit price, shipping and delivery date. Quote the line for each discount. Mark omitted charges as unknown. Leave both pages unchanged.

Check the source lines before you compare totals. A per-unit price and a case price need the pack size.

### Review a page before publication

Open a test copy. Use [annotation cards](/guides/huginn-manual/annotate/) to put each question next to the wording it concerns. Keep the **Publish** button out of the review.

> Find up to three buttons whose labels do not explain the action. Show a guided draft card for each. Suggest a clearer label. Wait for Send. Return the old label and approved replacement for each item. Do not click the buttons or edit the site.

Edit one suggestion before approval. Check the final wording against your edits. Save the answer, then clear the cards.

### Find a test for a reported bug

Record one failure in [Debugger → Activity](/guides/huginn-manual/debugger/#trace-the-lookup). Download the steps. Remove private details and add the expected and actual results. Save the reviewed text as `repro.md` in the project folder.

> Read repro.md and the tests in this project. Find the nearest matching test. Cite its file and test name. Identify the first step it does not cover. Suggest one assertion. Do not change files or run commands.

Send this to [Claude Code](/guides/huginn-manual/claude/#claude-code-in-a-terminal) in that folder. Check the cited test yourself. Remove the temporary report before committing project changes.
