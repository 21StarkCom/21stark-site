---
title: "Ask about a tab"
sidebar:
  label: "Chat and context"
  order: 9
---

You can point to an element, name another tab or attach a file. Start with a question you can check against the page.

## Set up an agent

Huginn runs an agent on your computer. The agent’s provider can receive your messages, page data and attachments. Review them before you send. For this exercise, keep **Full access** off.

1. Open the Huginn gear.
2. Select **Chat**.
3. Choose **Set up an agent**. This page also opens from a chat with no available agent.
4. Choose Claude Code, Codex or Antigravity. Use the account and plan for that agent.

![Set up an agent shows Installed and Not signed in for the first two agents. Antigravity still offers Install.](/huginn-manual/images/agents.png)

**Installed** means the program is present. **Not signed in** means you still need the provider’s sign-in step.

5. If necessary, choose **Install** on that agent’s card. This installs the vendor’s program under your account.
6. Choose **Sign in**.
7. Complete the provider’s instructions in the new tab. If Claude gives you a code on Windows, use **Send code** on its card.
8. Close the final sign-in tab. Its address can contain a token.
9. Choose **Start a chat**. If setup fails, use **Try again** or **Install it yourself**, then **Check again**.

## Ask a question you can verify

Use [the practice page](/guides/huginn-manual/record/#open-the-practice-page) or another page with harmless sample data. For the text exercise, [grant](/guides/huginn-manual/huginn/#give-a-command-access) `tabs` and `read`. An agent may also request `observe` to inspect controls.

1. Open the Huginn popup over the page.
2. Choose **New chat**.
3. Check the agent and the **Full access** switch below the message.
4. Type “Which orders are ready on @” in the message field.
5. Choose **Pickup orders** under **Tabs**. Check the site as well as the title.

<img src="/huginn-manual/images/mention.png" width="424" alt="The @ menu lists Pickup orders as this tab. The message is still a draft and Full access is off.">

*This example uses a scripted agent. The screenshot shows an unsent question.*

6. Add “? Read only. List the order numbers. Do not open any controls.”
7. Choose **Send**.
8. Compare the answer with the three **Ready** labels. The sample numbers are **104, 105 and 106**.

If a tab name occurs twice, check the address. To choose from the keyboard, use the arrow keys and **Enter**. **Esc** closes the menu. Starting a message with `@` can also show people and terminal sessions. A message addressed to one of them goes to that recipient.

## Supply just enough context

| What matters | What to do | Check before you send |
| --- | --- | --- |
| Another tab | Type `@` at the start of a word. Select the tab in this window. | Check each title in the message. You can name up to four tabs. |
| One part of the page | Choose **Pick an element**. Point at the control. Use **↑** for its parent, **↓** to return and **Enter** to attach it. | Check the thumbnail, text and role. **Esc** stops picking. You can attach up to five elements. |
| A picture or document | Choose **+ → Attach files**. Remove unwanted attachments before sending. | Each file can be up to 10 MB. A message can carry up to ten files and 20 MB total. |
| Project files | Choose **Add repos**. Select only the folder the work needs. | Check the folder and the agent’s access. |
| A sequence | Choose **+ → Show Codex** or **Show Claude**. Demonstrate the steps. Choose **Stop recording**. | Review the recording attached to your next message. Remove it if it contains private data. |

Picking attaches a picture and element details. The page does not receive that click. You can also type the control’s exact label and location. A file reaches the local host once chat is ready. Removing it before sending removes the pending copy.

## Control a conversation

- **Interrupt a turn.** Choose **Stop** in the message field. **Esc** also stops a running turn when no menu handles it. Check for `Stopped.` Inspect any change that already reached the site.
- **Answer a question.** Read **Needs you**. Check the pending action, account and site before you answer.
- **Return later.** Open **Recents** from the chat header. Select the saved chat. Closing the panel lets a running turn finish. **Put to sleep** ends the agent process and keeps the conversation.
- **Try a different approach.** Use **Fork from here** under a finished reply. Going back in the conversation cannot undo a site change.
- **Check the work.** Open the chat’s tabs or cited sources. Use **More → Open the debugger** for commands, results and timing. Close the debugger after the check.
- **Clean up.** Use the row menu in **Recents** to delete a sample chat. This removes its local chat data. Check saved recordings and downloads separately.

In **Settings → Chat**, **Keep each chat with its tab** makes switching tabs switch the panel. A group identifies related tabs. It grants no access.

## Know what runs locally

Standard access varies by agent. For example, standard Codex can read local files and limits where it can write. **Full access** lets the agent run local commands and change files without further approval. Changing access starts a new chat. **Full access by default** can affect new chats in other Chrome profiles that share this Sleipnir home.

The **Terminal** control opens a local shell. A leading `!` in a supported chat runs a shell command. Check the recipient before you paste a command. Terminal sessions can also receive a message in an existing conversation.

[Manual](/guides/huginn-manual/) · [Compare models](/guides/huginn-manual/models/) · [Use Claude](/guides/huginn-manual/claude/) · [Open the Debugger](/guides/huginn-manual/debugger/) · [Take over and hand back](/guides/huginn-manual/drive/)
