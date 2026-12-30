---
title: "Use Drive for everyday tasks"
sidebar:
  label: "Drive workflows"
  order: 5
---

A good Drive instruction names the target, the evidence you need and the point where the agent must stop. Choose **Ask** for a question about visible information. Choose **Drive** when a control must change.

## Pick the smallest task

Start with the full host and a Claude Code or Codex chat. Open **On-page** from Huginn or **Drive** in the panel. **Ask** needs standard access and `observe`. Drive needs `observe` for the preview and grants for the actions it takes.

| Task | Mode and starting point | Stop condition |
| --- | --- | --- |
| Check a count | **Ask**, one filtered tab | Return the count and the visible labels. |
| Compare two pages | **Ask**, then **Add tab** | Report differences with the source of each value. |
| Reveal one hidden value | **Drive**, then **Pick element** | Stop after opening one row. Leave the others alone. |
| Fix the selection during a preview | **Take over** | Wait for **You are driving**. Check the last effect. |
| Explain an unfamiliar control | **Show me** | Follow the cue yourself. |
| Teach the agent a sequence | **Show agent** | Review the demonstration before attaching it. |

**Two different Activity views.** Drive’s **Activity** tells you which agent has the task and what it did recently. The [Debugger’s Activity pane](/guides/huginn-manual/debugger/#trace-the-lookup) records your own actions after you start a trace.

## Find the one difference between two tabs

Open [Pickup orders](/guides/huginn-manual/record/#open-the-practice-page) in two tabs. Leave all rows closed in the first. Open **Pickup for 105** in the second.

1. Start in the first tab. Choose **Ask**.
2. Expand **Add tab**. Select **Add tab** beside the second tab. Check both IDs in **Page data for the agent**.
3. Check for one visible shelf location across the pair. If both previews match, inspect the tabs again.
4. Enter the following request. Check the recipient and both tab IDs.

> Compare only these two tabs. For each, give the visible order IDs and any visible pickup location. Identify the one difference. Leave the pages as they are.

![Ask Codex shows two Pickup orders tabs with different IDs. The message above Send question says Read only.](/huginn-manual/images/compare.png)

5. Choose **Send question**. Check for three orders in each tab. Only the second tab should show **South desk · Shelf 7**.
6. Choose **Remove tab** beside the extra tab. Check that the next preview covers only the first tab.

**Same title, same URL.** A matching address cannot tell these views apart. Compare the visible text and selection. Choose **Refresh preview** before another question. Page data can list one label several times. Count unique order IDs.

## Reveal one value and stop

Return to the tab with all rows closed. Choose **Cancel** to leave the Ask editor. Choose **Drive**. Select **Pick element** and point to **Pickup for 105**. Check the selected label. For this exercise, allow `click` on the test installation.

> If the selected row is closed, open it once. If it is open, leave it open. Report the desk and shelf. Stop there. Leave the other orders closed.

The “if” matters. Pressing an open row hides the answer. Before **Go**, check the page data for unrelated tabs and private fields. At **Draft ready**, inspect the page. Confirm the shelf and both closed rows.

If the agent targets a different order, choose **Take over**. Wait for **You are driving** before you correct it. Hand back only when you want the original agent to continue. See [the illustrated four-order correction](/guides/huginn-manual/drive/#interrupt-at-three).

## Turn a vague instruction into a safe preview

Suppose you need a report for a manager. “Export all orders” leaves the account, filter, selection and delivery open. Start with a test site that offers a preview.

> Use only the displayed shop account and the current date filter. Show the selected IDs and the total. If there are exactly four, open the preview. Stop before export, download or send. If the count differs, stop and report it.

1. Use **Ask** first to check the account, filter and selected IDs.
2. Confirm the preview action has no submission effect on this site.
3. Switch to **Drive**. Check the instruction and the tabs again.
4. At the stopping point, compare the preview with your own list. Use the site’s result as evidence.
5. Open **Draft**. Add your private notes. Wait for **Draft saved**.

Hand back sends the original instruction and a fresh page check. It keeps private draft edits out of the message. If the instruction itself is wrong, stop the task. Start a new one with corrected wording.

## Keep control across views

- **The bar covers a field.** Switch to **Panel**. The task, unsent instruction and saved edits follow you.
- **The agent needs a decision.** Open **Activity**. Check the agent and site. Use **Answer** for the current task. For another task, use **Show tab** first.
- **You want to use a running terminal agent.** [Pair its approved connection](/guides/huginn-manual/agents/#approve-one-bridge-session). Check the computer, session ID and recipient. A chat addressed to the terminal alone gives it no control.
- **The result is uncertain.** Keep control. Inspect the page and the last action. A second submission can duplicate the first.
- **You are done.** Stop the task. Disconnect the approved session if its access should end. Close the practice tabs. Revoke any grants you added.

[Manual](/guides/huginn-manual/) · [Take over and hand back](/guides/huginn-manual/drive/) · [Compare models](/guides/huginn-manual/models/)
