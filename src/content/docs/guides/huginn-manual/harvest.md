---
title: "Harvest data you can check"
sidebar:
  label: "Data harvesting"
  order: 3
---

You need a list of orders ready for pickup. The page shows the order names. Each shelf stays hidden until someone opens the row. Start by deciding which fields you can collect without touching the page.

| What you need | Start with | Keep for verification |
| --- | --- | --- |
| The orders in an open filtered view | Huginn `read` or `observe` | Tab title, filters, visible count and sample rows |
| Text from a single address | [Sleipnir `page-markdown`](/guides/huginn-manual/sleipnir/#save-a-copy) | Markdown, source URL and companion JSON |
| A documentation section | [`docs-harvest`](#save-a-documentation-site) | Index, manifest and per-page files |
| Invoices from a signed-in service | A site-specific [receipt cap](/guides/huginn-manual/caps/#keep-a-signed-in-session-open) | Account, date range, currency, count and file list |

Collect only data you have permission to use. Keep the original read separate from derived files. Use a fresh output folder for each independent run.

## Turn a filtered tab into rows

1. Open [Pickup orders](/guides/huginn-manual/record/#open-the-practice-page). Keep all rows closed.
2. Give your test installation `tabs` and `read`. Check the installation and tab IDs.
3. In [Claude](/guides/huginn-manual/claude/#ask-about-the-open-tab) or Huginn, replace both IDs in this request. Send it to the agent.

> Use Huginn read on MY_BROWSER_ID, tab MY_TAB_ID. Stop unless the title is Pickup orders. Return CSV with order_id, title, status and shelf. Keep one row per visible order, in page order. Leave unknown values empty. Report duplicate IDs and truncation separately. Do not expand a row.

Compare the result with these three rows.

```csv
order_id,title,status,shelf
104,Field guides,Ready,
105,Travel journals,Ready,
106,City maps,Ready,
```

4. Open **Pickup for 105** yourself. Ask for the same read again.
5. Check that only row 105 gained a shelf. Its location reads **South desk · Shelf 7**.

**A useful test.** Close the row and ask for a fresh read. If the answer still includes the shelf, ask which line in this read contains it. A remembered value can be correct and still misrepresent the current page.

## Save a repeatable extract

For a local check, use a Mac shell with Bun. Work in an empty folder. [Set `ID` and `TAB`](/guides/huginn-manual/commands/#identify-the-browser-and-tab) for the sample. Close all three rows.

```sh
huginn read "$ID" --tab "$TAB" --json > orders.json
```

Open `orders.json`. Check the tab number, title and `truncated`. Stop on a failed command. This small parser expects the English sample with three closed rows. It rejects a different layout.

```sh
bun --no-env-file --config=/dev/null -e '
const page = await Bun.file("orders.json").json()
if (page.title !== "Pickup orders" || page.truncated !== false)
  throw Error("Check the tab and read length")
const rows = [...page.text.matchAll(
  /^Ready\nOrder (\d+) · ([A-Za-z ]+)\nPickup for \1$/gm
)]
if (rows.length !== 3 || new Set(rows.map(r => r[1])).size !== 3 ||
    page.text.includes("Shelf")) throw Error("Check all three rows")
console.log("order_id,title,status,shelf")
for (const [,id,title] of rows) console.log([id,title,"Ready",""].join(","))
' > orders.csv
```

Check the exit status before you use `orders.csv`. Compare the first and last rows with Chrome. Remove the two files after practice. Revoke the grants you added.

**On a longer list**, use the site’s own export when it provides all requested columns. Otherwise, work in small batches.

- Save the filter, page number, date and first and last IDs with each batch.
- Watch for a table that replaces rows as you scroll. A successful read can still cover only part of the list.
- Stop if the next page repeats the last IDs. Compare unique IDs with the site’s total before combining files.
- Keep conflicting values for review. For receipts, reconcile totals separately for each currency. A blank amount is different from zero.

## Save a documentation site

Use a dedicated profile. This first run archives a small public page. Check `slp profiles` first. Use another name if `catalog-demo` already exists. A browser window can appear behind your work.

```sh
slp new catalog-demo
slp allow catalog-demo docs-harvest
slp cap docs-harvest -p catalog-demo --url https://example.com/ --out ./archive --limit 3
```

Open `archive/index.md`. The sample says **1/1 discovered pages saved**. Follow the link to `page.md`. Check for **Example Domain**. Inspect `metadata.json` next to it.

Open `archive/manifest.json`. The important fields for this run were as follows.

```json
{
  "complete": 1,
  "failed": 0,
  "truncated": false,
  "remaining": 0
}
```

**Resume the same archive.** Repeat the last command. The tool skips complete pages. A complete page has both a nonempty `page.md` and a nonempty `metadata.json`.

![The index lists one saved page. On the second run, the manifest shows skipped-existing for this page.](/huginn-manual/images/archive.png)

Check the page status in the manifest. `skipped-existing` means Sleipnir reused the local files. The page count alone cannot tell you whether the tool fetched a new copy.

## Keep a larger harvest under control

Replace the example URL with a documentation root you may archive. Use a new output directory for a different root. The tool checks `llms.txt`, the sitemap and page links within the root path. It prefers published Markdown when available.

1. Start with `--limit 3`. Inspect the first files and the list of excluded paths.
2. On exit 4, check `failed`, `truncated` and `remaining`. Reaching the limit can cause this exit.
3. Keep the same URL and folder to continue. Raise the limit to the new total, including complete pages.
4. Use `--reharvest` only to fetch completed pages again. Use a different folder if you need both versions.
5. Verify a page near each end of the index. Compare the coverage with the site navigation.

**Ask Claude Code to check the files.** Start in the folder above the archive. Use a local session with permission to read those files.

> Read archive/manifest.json and archive/index.md. Report failures, exclusions and pages still missing. For each saved page, give its title, source and one sentence about its purpose. Cite the local file. Do not browse or change files.

To finish, remove the sample archive. Preview `slp rm catalog-demo`. Check the name and path before `slp rm catalog-demo --yes`. Remove only the test profile you created.

[Manual](/guides/huginn-manual/) · [Review uncertain rows](/guides/huginn-manual/annotate/) · [Capture one page](/guides/huginn-manual/sleipnir/#save-a-copy)
