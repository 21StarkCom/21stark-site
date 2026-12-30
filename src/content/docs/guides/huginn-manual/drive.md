---
title: "Take over and hand back"
sidebar:
  label: "Take over and hand back"
  order: 10
---

Three orders are selected. The export needs four. You can correct the selection without asking the agent to start again.

This walkthrough uses a sample flower shop and a scripted Codex agent. It shows one preview. No order leaves the page. For your own trial, choose a test site with a harmless preview.

## Review before you start

Use the full host with Claude Code or Codex. Give this test installation `observe` for the page preview and `click` for the two buttons. Keep standard access. If you only want a read, choose **Ask** with `observe`.

1. Open Huginn over the task tab.
2. Choose **On-page**. You can also use **Drive** in the panel.
3. Choose **Drive** in the bar.
4. Type “Preview the export for the selected orders.”
5. Check the agent, tab and account. If the account is unknown, check it on the site.
6. Expand **Page data for the agent**. Review the text and selection. Remove unrelated tabs.

![Drive shows the unsent instruction, target tab, account status, Page data for the agent and Go. Three orders are selected.](/huginn-manual/images/compose.png)

**Go** sends the instruction, any picked element and the reviewed page data. If the page changed, choose **Refresh preview** first.

## Interrupt at three

1. Choose **Go**.
2. Watch the site. Here, **Preview export** appears while the counter still says **3 selected**.
3. Choose **Take over** in the bar, panel or toolbar popup.

![Codex is driving. Three rows are selected and Preview export is open. Take over is at the bottom of the tab.](/huginn-manual/images/take-over.png)

## Correct the selection

1. Wait for **You are driving**.
2. Check whether the last action finished. In this example the menu opened, but the preview has not run.
3. Select **A-404**, the dahlias.
4. Check for **4 selected**. Leave **A-405** clear.

![The person has control. The fourth checkbox is selected and the bar offers Hand back to Codex.](/huginn-manual/images/hand-back.png)

Taking over starts no recording. Use **Show agent** only if you want to share a demonstration. Review the steps first.

## Check the result

1. Choose **Hand back to Codex**. The original agent receives the instruction and a fresh page check.
2. Wait for **Draft ready**.
3. Read the result on the site. It must say **Preview of 4 orders**.
4. Open **Draft** to review the evidence. After edits, wait for **Draft saved**.

![The shop confirms Preview of 4 orders. Huginn says Draft ready and offers Draft and Drive.](/huginn-manual/images/previewed.png)

The count on the page is the check. **Draft ready** alone tells you the agent finished its draft. Handing back does not send your private draft edits.

## When control is unclear

| Message or symptom | Safe next step |
| --- | --- |
| The bar is hidden | Use the toolbar popup or **Panel** to take over. |
| **Delivery pending** or **Waiting for browser control** | Wait for the named agent. Sending again can repeat work. |
| **Outcome unknown** or **Confirm Hand back** | Inspect the site and the conversation. Keep control until you know the last effect. |
| Wrong account or missing session | Choose **Stop**. Check **Activity**. Reconnect only to the intended session. |
| **Hand back** is unavailable | Finish manually or stop. Some clients cannot accept control again. |

**Stop** ends the browser task. Work outside Chrome can continue. **Disconnect** ends an agent’s connection. Neither action reverses an earlier change.

[Manual](/guides/huginn-manual/) · [Try three Drive tasks](/guides/huginn-manual/workflows/) · [Record your own steps](/guides/huginn-manual/record/)
