---
title: "Review an item on the page"
sidebar:
  label: "Annotation cards"
  order: 4
---

A teammate wants to know whether “Pickup for 105” identifies the right order. Put the question beside the control. Keep the reviewer’s answer separate from any change to the site.

## Ask from a chat

Open [Pickup orders](/guides/huginn-manual/record/#open-the-practice-page). Use the [Claude setup](/guides/huginn-manual/claude/) or a Huginn chat. Grant `annotate` to the test installation. Allow `tabs` and `read` if the agent must locate the page.

Check the installation and tab before you send the prompt. Huginn chat can show cards immediately. If your MCP client asks for approval, check the target again.

> Use Huginn annotate on Pickup orders. Show one guided verdict card on the summary in the second article. Ask if the label identifies order 105. Wait for Send. Return the item ID and verdict. Clear the marks. Do not activate the row or change its text.

The agent puts this card on the page. Keep private information out of the note.

![A guided card surrounds Pickup for 105. The question appears below the row. Correct has keyboard focus.](/huginn-manual/images/card.png)

1. Compare **Order 105 · Travel journals** with **Pickup for 105**.
2. Choose **Correct**. In this guided example, **Enter** activates the focused button.
3. Check **1 checked**. Review the selection before you send it.

![Correct is selected. The bar reports one checked item. Send has focus and the order remains closed.](/huginn-manual/images/send-card.png)

4. Choose **Send**. In this example, a second **Enter** activates the focused **Send** button.
5. Check the returned verdict. After cleanup, the card disappears. The row remains closed.

**Checked and sent are different.** An agent can see a provisional answer before you send it. Tell the agent to wait for `sent: true` and check every required verdict. **Skip** can leave an item unanswered.

## Run the same review from a terminal

Use a Mac shell. Set `ID` and `TAB` with [the tab lookup](/guides/huginn-manual/commands/#identify-the-browser-and-tab). Use the ID of the practice tab. Keep the sample at its original order.

```sh
huginn allow "$ID" annotate
CARD='{
  "op":"show","title":"Check pickup labels","guide":true,
  "tags":["Order link"],
  "items":[{
    "id":"order105","kind":"verdict",
    "selector":"article:nth-of-type(2) summary",
    "tag":"Order link","confidence":"medium",
    "why":"The label names order 105.",
    "question":"Does this label identify the correct order?"
  }]
}'
huginn annotate "$ID" --tab "$TAB" --input "$CARD" --yes --json
```

Look for `order105` in `shown` and an empty `missing` list. For a missing target, check the page and selector first. A new `show` replaces the previous cards.

1. Select **Correct** in Chrome. Leave **Send** alone for now.
2. Read the current answer.

```sh
huginn annotate "$ID" --tab "$TAB" --input '{"op":"answers","timeoutMs":0}' --yes --json
```

3. Check for `"verdict":"correct"` and `"sent":false`.
4. Choose **Send** in Chrome. Repeat the same command.
5. Check for `"sent":true` and the same item ID and verdict.

Use `"timeoutMs":60000` to wait up to one minute instead. A timeout can return partial answers. Read again without replacing the cards.

## Choose the right card

| What the reviewer needs to do | Card | What to check |
| --- | --- | --- |
| Confirm or reject a label | `verdict` | Verdict, tag and optional note |
| Decide between “Collect” and “Pick up” | `choice` | The selected option text |
| Rewrite the collection instructions | `draft` | The approved text after edits. An edit cancels the previous approval. |
| Discuss an item in place | `thread` with chat enabled | Replies in the thread. Keep a separate record of any decision. |
| Read findings without answering | `mode: "audit"` | Numbered marks on the page. Use a screenshot with `marks: true` to keep them. |

Use `guide: true` for one question at a time. The usual cards open on hover. For review near a live button, check what block mode covers. Use a test page when a press could submit real data.

## Clear the page

```sh
huginn annotate "$ID" --tab "$TAB" --input '{"op":"clear"}' --yes --json
```

Check `cleared`. The sample returns 1. Revoke temporary access with `huginn deny "$ID" annotate`. Remove only grants you added. Navigation removes the marks, so collect the answers before leaving the page.

[Manual](/guides/huginn-manual/) · [Record a problem](/guides/huginn-manual/debugger/)
