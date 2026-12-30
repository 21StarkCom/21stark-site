---
title: "Control one tab from the terminal"
sidebar:
  label: "Huginn commands"
  order: 16
---

Use `huginn` or `slp huginn`. These examples use a macOS shell. Work in a clean folder outside Sleipnir’s data folder. Use a test installation with only sample tabs. Keep the same terminal open for each step.

## Identify the browser and tab

1. Open [Example Domain](https://example.com/) in Chrome.
2. Run `huginn list`. Match **Browser ID** in the popup to an online row.
3. Note the existing grants. Replace the example ID below with yours.
4. Allow the five reads for this exercise.

```sh
ID=slp-huginn-default-63f55c
huginn allow "$ID" tabs read observe find screenshot
huginn tabs "$ID" --json
```

5. Find `https://example.com/` in the result. Check the window and `incognito` if several rows match.
6. Replace the number below with the tab’s `id`. The `windowId` selects a different object.

```sh
TAB=2116831726
huginn read "$ID" --tab "$TAB"
huginn observe "$ID" --tab "$TAB"
huginn find "$ID" --tab "$TAB" --input '{"query":"Learn more","role":"link"}'
huginn screenshot "$ID" --tab "$TAB" --out example.png
```

| Result | What to check |
| --- | --- |
| `read` | Title, address and page text. Look for **Example Domain**. |
| `observe` | Roles, names and references to elements in this document. |
| `find` | `total` is 1 for the link. Zero matches can also give exit code 0. |
| `screenshot` | Open `example.png`. The default picture covers the viewport. Add `--input '{"fullPage":true}'` for the whole page. |

A `ref` identifies one element. After navigation, run `find` or `observe` again. A `locator` describes what to find each time. Check the target again if a page changes while you work.

## Verify a click

Open [Pickup orders](/guides/huginn-manual/record/#open-the-practice-page) with all rows closed. Run `huginn tabs "$ID" --json` again. Set `TAB` to that tab’s ID. Check that the search finds one match before you grant access.

```sh
huginn find "$ID" --tab "$TAB" --input '{"query":"Pickup for 105"}'
huginn allow "$ID" click
```

Give the click a result to check. The locator names the row. The expectation requires the shelf text inside the open row.

```sh
INPUT='{
  "locator":{"text":"Pickup for 105","exact":true},
  "expect":{"kind":"element","selector":"details[open] p",
            "text":"South desk · Shelf 7","exact":true}
}'
huginn click "$ID" --tab "$TAB" --input "$INPUT" --yes
```

Without `--yes` the command refuses the click with exit code 2. With it, look for `verified` under `outcome`. Run `huginn read "$ID" --tab "$TAB"` to see the shelf. A second click closes the row.

**If the check fails**, inspect the tab before another attempt. `possiblyApplied` means the action may have taken effect. See outcomes, including popups.

## Replay a journey

Keep the practice server running. Use your [saved lookup](/guides/huginn-manual/record/#replay-and-verify). Use a disposable sample tab for `TAB`. Replay navigates that tab to the recorded address.

1. Replace the example path with the full path to your recording.
2. Preview the requirements.

```sh
FILE="$HOME/Documents/Huginn/journeys/$ID/127.0.0.1-2026-12-30-175515.json"
slp cap journey-replay --huginn "$ID" --tab "$TAB" --journey "$FILE"
```

3. Check `origins`, `parameters` and `missingGrants`. Stop if you see an unexpected site or action.
4. Allow only the missing actions. The click example below needs `navigate` and `wait` in addition to `click`. For the keyboard recording, also run `huginn allow "$ID" key` if the preview lists `key`.
5. Run the replay once.

```sh
huginn allow "$ID" navigate wait
slp cap journey-replay --huginn "$ID" --tab "$TAB" --journey "$FILE" \
  --yes --out report.json
```

Check `report.json` for `"status": "passed"`. Verify the shelf in the browser. If replay stops, review the report and resume rules before you continue.

## Remove temporary access

Omit any grants you had before this exercise. If you added `key` for the keyboard recording, run `huginn deny "$ID" key` first. For a test installation that started with none, finish with these commands.

```sh
huginn deny "$ID" tabs read observe find screenshot click navigate wait
huginn list
```

Check the original grant list. Remove the sample picture and report. [Finish the recording exercise](/guides/huginn-manual/record/#finish-or-recover).

[Manual](/guides/huginn-manual/) · [Collect data](/guides/huginn-manual/harvest/) · [Annotate a row](/guides/huginn-manual/annotate/) · [Connect an agent](/guides/huginn-manual/agents/) · [Command index](/guides/huginn-manual/reference/)
