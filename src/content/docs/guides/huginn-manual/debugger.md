---
title: "Turn a problem into a bug report"
sidebar:
  label: "Debugger"
  order: 6
---

You open order 105 and the pickup location seems wrong. Reproduce the lookup once. Use the Debugger to separate what you did, what the agent did and what the server returned.

| Question | Pane | Evidence |
| --- | --- | --- |
| What did the agent ask the browser to do? | **Agent** | Commands, targets, results and timing |
| What did I do just before the problem? | **Activity** | Actions, marks and steps to reproduce |
| Did the page send a request? | **Network** | Requests, responses and timing during a recording |

## Start before the mistake

Use [Pickup orders](/guides/huginn-manual/record/#open-the-practice-page) in a regular Chrome window. Collapse all three orders. Open a [new Huginn chat](/guides/huginn-manual/chat/) on that tab. You can trace your own actions before sending a message.

1. Choose **More → Open the debugger**. You can also enter `/debugger` in the Huginn composer.
2. If you see a small bar at the bottom of the tab, select it to open the drawer.
3. Select **Activity**.

<img src="/huginn-manual/images/more.png" width="424" alt="The chat’s More menu offers Record session and Open the debugger as separate actions.">

**The drawer is missing.** Check the last tab the chat addressed. On a protected Chrome page, a PDF or a busy tab, look for a separate Debugger window. **Settings → Debugger → Show on each action** controls automatic display.

## Trace the lookup

The trace can contain text you type, addresses and page errors. Use only the sample page. Check **Keep the page errors** before you start.

![Activity says nothing has been traced. Start trace appears below the three closed pickup rows.](/huginn-manual/images/activity-new.png)

1. Choose **Start trace**. Wait for the tracing timer.
2. Click **Pickup for 105** once.
3. Check for **South desk · Shelf 7**. If the drawer covers the row, drag the drawer’s top edge down.

![Activity records the press, release and click on Pickup for 105. The page shows South desk and Shelf 7.](/huginn-manual/images/tracing.png)

A single click can create several lines. In this run the initial page, mouse press, release and click made four steps. They represent one lookup.

**Mark a short-lived problem.** Choose **Mark** while you can still see the problem. Check the note and capture settings first. A mark can save pictures or page files. Skip marks for this exercise.

## Make the report useful

1. Choose **Stop** in Activity. Check **Steps to reproduce**.
2. Review the target and the order of actions.
3. Choose **Download .md** to keep the report locally. Inspect it before sharing.

![The stopped trace lists four steps. Steps to reproduce opens on the right with Markdown and Download .md.](/huginn-manual/images/trace.png)

The generated report leaves room for the actual and expected results. Write what you observed. For the working sample, the check reads as follows.

- **Start** — Three closed orders. Order 105 is Travel journals.
- **Action** — Open Pickup for 105 once.
- **Expected** — Only 105 opens. Its location is South desk, Shelf 7.
- **Actual** — The sample matches. No fault reproduced.

On a real failure, record the exact different text. Include the filter, account type and build when relevant. A local `127.0.0.1` URL will work only while that server runs. Give another tester the practice file and [startup instructions](/guides/huginn-manual/record/#open-the-practice-page).

**Send with trace** sends the trace and references to the files from marks to the agent. Check the recipient first. **New trace** starts another investigation.

## Check a claim from an agent

Suppose the agent says “I opened 105”, but the row is closed. Select **Agent**. Expand the turn, then the command.

1. Check the command’s tab ID. Compare it with `huginn tabs ID --json`.
2. Inspect the locator and input. Did the agent target the summary for 105 or the whole article?
3. Check the full result. A dispatched click can still lack a verified result.
4. Look for another click on the same row. A second press closes it.
5. Ask for a fresh `read`. Do not repeat a change until you know its effect.

> Check the last command against the current tab. Tell me what was requested, what the result proves and what remains unknown. Use reads only. Do not repeat the click.

**Failed** and slow-call counts filter the log. A call over 1.5 seconds receives the slow marker. **Follow** returns to the latest line. **Clear** clears the view. A copied command can include `--yes`. Review it before you run it.

## Did the click contact a server?

Try this on [Pickup orders](/guides/huginn-manual/record/#open-the-practice-page). The shelf is part of the original HTML. The page can reveal it without a second lookup.

1. Use a regular tab. **Network** requires Quiet reads. Check the requested site access first.
2. Open **Network**. Leave **Full** off. Check **Kept** before recording.
3. Choose **Record and reload**. This loads the page without its cache. If the drawer closes, select the **Recording** bar.
4. Wait for the initial requests to finish. Note the count.
5. Open **Pickup for 105** once. Wait for the shelf to appear. Compare the request count with the first count.
6. Choose **Stop**. Check **Summary**.

![Network shows the page and its icon. The open row shows South desk and Shelf 7. The count remains at two requests.](/huginn-manual/images/network.png)

In this run Chrome requested `/orders` and `/favicon.ico`. Both returned 200. The count stayed at two. Chrome can omit the icon request. Check which requests the action added.

## Isolate a network failure

Suppose a real order page keeps showing a spinner. Start with **Record** just before a safe lookup. This leaves earlier page loads out of the recording. Choose **Stop** after the problem appears.

1. Filter by **Fetch/XHR** and the relevant host. Check failed and blocked requests separately.
2. Open a request. Check status, timing, initiator and the action under **after**.
3. Use **Show all** to clear the filters. Check for a redirect or an earlier failed request.

A slow response and a failed response need different fixes. A nearby action gives a timing clue. It cannot prove the cause. Headers, URLs and response bodies can contain private data. Share the smallest useful excerpt.

**Save the recording before you close the chat.** Choose **Download HAR** to keep a local copy. If you sent no messages, Huginn removes its copy when the chat ends. **Send with recording** shares the recording and index with the agent. Review both first.

Stop any recording or trace before closing the drawer. Closing the Debugger leaves a running agent active. Use **Stop** in chat to interrupt the turn. Restore the original Quiet reads setting after practice. Remove your practice downloads.

[Manual](/guides/huginn-manual/) · [Verify a click](/guides/huginn-manual/commands/#verify-a-click)
