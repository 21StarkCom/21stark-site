---
title: "Compare answers from two models"
sidebar:
  label: "Multiple models"
  order: 7
---

One model says the list has three orders. Another gives three shelf numbers. The second answer looks more complete. Use the page to decide which answer has evidence.

## Choose a model for the next turn

Use the [agent setup](/guides/huginn-manual/chat/#set-up-an-agent) for each provider you want. Open a new Huginn chat. Keep **Full access** off. The pictures use local test agents. The names and effort levels on your computer depend on your accounts.

1. Wait until the current turn finishes.
2. Choose the model name under the message box. You can also enter `/model` in Huginn.
3. Search for a model. Check the provider heading and any **Starts a new chat** notice.
4. Move with the arrow keys. Press **Enter** to select or **Esc** to cancel.

<img src="/huginn-manual/images/models.png" width="424" alt="Search models groups Claude Code and Codex separately. The Claude choice says Starts a new chat. A check marks the current Codex model.">

| What you change | What happens |
| --- | --- |
| Model under the same provider | The next message uses the new model in this chat. It can see the earlier answer. |
| Effort | The slider offers levels for this model. Pause after moving it. Check the new value before sending. |
| Provider, before the first turn | Huginn starts a new chat with that provider. |
| Provider, after a turn | Review the warning. Choose **Start new chat** or **Cancel**. Find the old chat under **Recents**. |
| **Full access** | Changing access starts a new chat. It also changes what the agent can do locally. |

## Adjust effort without losing the question

Select the effort beside the model. Move the slider. Wait for the value under the message to change. The example shows **Low**.

<img src="/huginn-manual/images/effort.png" width="424" alt="The Effort slider is open above the model name. Low is the selected setting. Full access is off.">

Try a short read at a lower level first. For a discrepancy, give the agent the two conflicting rows and ask for the missing evidence. Extra effort cannot reveal a closed row or supply a missing grant.

**Only one provider appears.** Check **Settings → Chat → Set up an agent**. Check installation and sign-in separately. A configured model list can limit the choices. The host also remembers model lists briefly. Check again in a new chat.

**Antigravity.** If you use Google’s agent, select it under its own heading. Its chats have no agent-specific slash commands or skills. The context display omits cost. Deleting a chat also removes the corresponding Antigravity conversation.

## Run a fair comparison

Use the same [practice page](/guides/huginn-manual/record/#open-the-practice-page) and the same visible state. Close every row. Give the test installation only the reads it needs. Check that you can share this sample with both providers.

1. Choose the first model. Send this question.

> Read the visible text of Pickup orders. Return the number, title, status and shelf for each order. Use “unknown” when the shelf is absent. Quote the exact line supporting each shelf. Do not open rows or use outside sources.

2. Save the answer separately. Note the model and effort.
3. Start a fresh chat. Choose the second model. Check the page state again.
4. Send exactly the same question. Keep the first answer out of that chat.
5. Compare both answers against the table below.

| Check | All rows closed | Only 105 open |
| --- | --- | --- |
| Unique order IDs | 104, 105, 106 | 104, 105, 106 |
| Status | Three Ready labels | Three Ready labels |
| Known shelf locations | None | 105 only, South desk · Shelf 7 |
| Missing locations | Three | Two |

Open **Pickup for 105** yourself. Repeat with fresh chats. If a result differs, compare the tab IDs and the latest [Debugger](/guides/huginn-manual/debugger/) reads. Record the exact error, such as “invented a shelf for 104”. The length of an answer tells you little about its accuracy.

## Choose a second opinion or a continuation

- **Independent check.** Start a new chat with the same input. For a changing site, give both models the same reviewed text file.
- **Continue the first answer.** Change models within the same provider. Ask which lines support each claim.
- **Try two revisions.** Use **Fork from here** below a finished reply. The fork keeps the conversation up to that point. Both chats still see changes on the live site.
- **Move work to another provider.** Review the short handoff below. Paste only the parts the next provider needs.
- **Keep a project conversation.** [Address the existing terminal](/guides/huginn-manual/claude/#send-a-note-to-a-running-terminal) with a **To** chip.

> Goal — verify the pickup list. Evidence — three visible orders, 104–106. Only 105 is open. Its shelf line reads “South desk · Shelf 7”. Unknown — locations for 104 and 106. Next step — check the list for unsupported claims. Do not change the page.

For a task with side effects, give control to one agent at a time. Let a second chat review a saved result. Check **Activity** before you start another action.

## Split the work between two models

Suppose you need a short report from a table that changes throughout the day. Give one model the [extraction task](/guides/huginn-manual/harvest/#turn-a-filtered-tab-into-rows). Save the original page text and the proposed CSV together. Review both for private data before sharing them.

Start an independent chat with the second model. Choose **+ → Attach files**. Select the page text and the CSV. Check both file names before sending. Leave the live tab out of the request.

> Check the CSV against the attached page text. List missing or duplicate IDs first. For each unsupported value, quote the CSV cell and its nearest source line. Leave the files unchanged. Do not open the website.

Check each disagreement yourself. If a shelf has no source line, leave the cell empty. If two reads disagree, record their times. Decide whether you need a new extraction before editing any rows.

[Manual](/guides/huginn-manual/) · [Use Claude](/guides/huginn-manual/claude/) · [Drive a task](/guides/huginn-manual/workflows/)
