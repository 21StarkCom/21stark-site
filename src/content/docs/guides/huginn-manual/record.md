---
title: "Record and replay a lookup"
sidebar:
  label: "Record and replay"
  order: 11
---

The bookshop has three pickup orders. Find the shelf for order **105**. Then let Huginn repeat the lookup in a new tab. You need a connected host. The toolbar recorder needs no agent or command grants.

## Open the practice page

Download <a href="/huginn-manual/pickup.html" download="pickup.html">pickup.html</a>. If a browser opens the page, use **Save page as**. Choose **Webpage, HTML only**. Keep the name `pickup.html`. The sample contains three fictional orders and no scripts. You can open the file directly to read it. For recording and replay, serve it over local HTTP.

1. Open a terminal in the folder with `pickup.html`.
2. Run the block for your system with Bun on your path.

**macOS**

```sh
bun --no-env-file --config=/dev/null -e '
const page = Bun.file("pickup.html")
const server = Bun.serve({
  hostname: "127.0.0.1", port: 0,
  fetch() { return new Response(page) }
})
console.log(server.url.href + "orders")'
```

**Windows PowerShell**. Paste the entire block. The pipe sends the script to Bun through standard input.

```powershell
@'
const page = Bun.file("pickup.html")
const server = Bun.serve({
  hostname: "127.0.0.1", port: 0,
  fetch() { return new Response(page) }
})
console.log(server.url.href + "orders")
'@ | bun --no-env-file --config=NUL -
```

3. Open the printed address in Chrome. Leave the terminal running. The port varies.
4. Check for **Pickup orders** and three collapsed rows.

If you have no standalone Bun, use a harmless disclosure on an HTTP or HTTPS test page. Substitute its label and expected text below.

## Record one step

A recording can retain typed values and the addresses of pages you visit. Use only sample data. Avoid passwords, personal details and clipboard actions.

1. Open Huginn on **Pickup orders**.
2. Choose **Record steps**.
3. Check for the **REC** badge.
4. Close the popup if it stays open.
5. Activate **Pickup for 105**. With a keyboard, use **Tab** to reach it and **Enter** to open it.
6. Check for **South desk · Shelf 7**.

![Order 105 is the only expanded row. The pickup location reads South desk, Shelf 7.](/huginn-manual/images/pickup.png)

7. Open the popup again. Check the title after **Recording**.
8. Choose **Stop** where **Record steps** was.

![The timer and Stop control replace Record steps. The status line names Pickup orders.](/huginn-manual/images/recording.png)

9. Wait for **Saved**. Choose **Open recording**. Later, use **Recordings**.

## Replay and verify

**Replay acts on the live site.** It can repeat a submission or change your clipboard. Check the start page, sites and steps before you replay any file. Use only a recording you trust.

1. Find the new row by its time and site. The picture shows two steps, the initial navigation and the click. Our keyboard run had four steps, navigation, two **Tab** presses and **Enter**.
2. Choose **Replay**. A new tab opens beside **Recordings**.
3. Wait for the result. Use **Cancel** if the site or target is wrong.

![The recording row shows two steps, the local address and a Passed badge beside Replay.](/huginn-manual/images/passed.png)

4. Inspect the new tab. Check that **105** is open and the other two rows remain closed.
5. Check **South desk · Shelf 7** again.

**Why check twice?** A recording without another outcome can check just the final page address. Here the address stays the same when a row opens. **Passed** verifies the recorded checks. The shelf text verifies the lookup.

## Finish or recover

- **Nothing was recorded.** Start again from a collapsed row. Wait for **REC** before you act.
- **Incomplete** or a manual step. Review the reported reason. Record again and use **Stop** before you close the tab.
- **Failed** or **Interrupted.** Inspect the last step in the open tab. Cancel leaves earlier changes in place. A stopped sample server makes the old address unavailable.
- **Keep a copy.** The Mac folder is `~/Documents/Huginn/journeys/` under the installation ID. **Load** copies a trusted journey file of up to 2 MiB into the saved folder.
- **Remove the exercise.** Close the sample tabs. In **Recordings**, choose **Delete** on the sample row. Check the filename. The second **Delete** removes the file permanently. Press **Ctrl+C** in the sample server terminal. Remove your downloaded copy if you no longer need it.

## Choose the right recording

| I need… | Start here | What it keeps |
| --- | --- | --- |
| Steps I perform | **Record steps** | A journey file for replay. The toolbar recorder stops after 30 minutes. |
| A demonstration for chat | **+ → Show Codex** or **Show Claude** | A saved recording attached to the next message. |
| A review of agent activity | **More → Record session** | A session archive with pictures and activity. Review it before sharing. |
| Actions from a script | Huginn recording commands | Frames and a journey. An optional trace links requests and console events to actions. |
| A human workflow in a dedicated profile | Profile journeys | `journey-record` observes an existing tab in the profile’s debugging window. |
| A network capture for offline reproduction | Toolbar Freeze | Requests, bodies, cookies, actions and images. Protect this folder as you would a password. |

**Freeze** in the toolbar popup records network data. **Freeze** inside [Mock](/guides/huginn-manual/inspect/) makes a separate editable copy. Check which toolbar you have open.

[Manual](/guides/huginn-manual/) · [Replay from the terminal](/guides/huginn-manual/commands/#replay-a-journey)
