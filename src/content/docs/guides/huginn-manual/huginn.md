---
title: "Save the page you have open"
sidebar:
  label: "Screenshots"
  order: 8
---

Use Huginn when the tab already shows the right account, filters or selection. This first task saves a PNG without sending anything to an agent.

## Capture the whole page

Start with [Huginn connected](/guides/huginn-manual/install/#check-the-connection). Use a regular Chrome window. The toolbar action can capture content below the visible area. Check the whole page for private information first.

The pictures below show the unpacked extension, **Huginn**. The [official Chrome extension](https://chromewebstore.google.com/detail/huginn-chat/bidgpmlfodcgbfilelldoncpejebjclb) shows **Huginn Chat**. Both use the same local host.

1. Open [Example Domain](https://example.com/) in the profile with Huginn.
2. Open Chrome’s **Extensions** menu.
3. Choose **Huginn** or **Huginn Chat**.
4. Check that the popup names **Example Domain**.

![The connected popup names Example Domain. The first-run message offers grants. Screenshot is at the lower left.](/huginn-manual/images/connected.png)

**“Huginn may do nothing in this browser yet.”** This describes command and agent access. You can still use **Screenshot** yourself. Leave the grants unchanged.

5. Choose **Screenshot**. The popup closes when the editor opens in another tab.
6. Check the site in the filename. Look for **Whole page** and the image dimensions.

![The editor shows the full PNG, selection size, Crop to visible area, Copy and the JPG and PDF controls.](/huginn-manual/images/editor.png)

Huginn has already saved the PNG. The default Mac location is `~/Documents/Huginn/screenshots/`. [Find the actual folder](/guides/huginn-manual/help/#find-your-files) if it differs.

## Keep only part of the picture

1. Press **V** for **Crop to visible area**, or enter **X**, **Y**, **Width** and **Height** in pixels.
2. Press **C** for **Crop** to work inside the selection.
3. Check all four edges. **Undo** steps back once. **Reset** returns to the original.
4. Choose an output below.
5. Open the result. Check the first and last lines you wanted to keep.

| Choose | Result |
| --- | --- |
| **Copy** | A full-resolution PNG of the selection on the clipboard. No additional file. |
| **Save as JPG** | A new file beside the PNG. **JPEG quality** accepts 50–100. |
| **Save as PDF** | **Fit to crop** makes one page. **A4** or **Letter** can split the selection over several pages. |

**Cropping leaves the original PNG on disk.** Keep the original private. To finish the exercise, close the editor and sample tab. Remove only the sample files with the time and site you just checked.

## Give a command access

Skip this section if you only need the picture. The `tabs` grant reveals tab titles and addresses across this installation. The `read` grant permits page text. Use a test profile with only sample tabs for this exercise.

1. Open Huginn in the intended Chrome profile.
2. Choose **Choose what Huginn may do** or the gear followed by **Grants**.
3. Select the **Reads** filter.
4. Switch on `tabs`.
5. Switch on `read`.
6. Check the count beside **Save**.

![Grants shows two unsaved changes. The tabs and read switches are on. The read wildcard stays off.](/huginn-manual/images/pending.png)

**Reads** filters the list. **Read only** changes grants and includes all read actions, including future ones. The two switches in the picture give narrower access.

7. Choose **Save**. **Undo** would discard the pending changes.
8. Run `huginn list`. Match the installation ID and check for `read, tabs`.

Use **Browser ID** to copy the installation ID. Change the label under **Settings → General** to distinguish similar browsers. The ID stays the same. To undo the exercise, turn off just the switches you added. Choose **Save** again.

[Manual](/guides/huginn-manual/) · [Ask about a tab](/guides/huginn-manual/chat/) · [Read the tab from a terminal](/guides/huginn-manual/commands/)
