---
title: "Try a design and check accessibility"
sidebar:
  label: "Mock and Scan"
  order: 12
---

**Mock** lets you work on a page in your tab. **Huginn Scan** checks the page for accessibility issues. You can use either without a chat.

## Try a change in Mock

Start with [Pickup orders](/guides/huginn-manual/record/#open-the-practice-page) or a test page. In **Live**, the page keeps running. A site update can replace your changes. In **Preview**, a control on a live site can submit real data.

1. Open the Huginn popup.
2. Choose **Mock**.
3. Check for **Live** on the toolbar.
4. Select the heading. Check that the inspector names `h1`. Use **Select parent** if you selected a child.

![Live Mock shows a selection around Pickup orders. The h1 inspector offers Quick style, Layout and Size. Freeze is in the upper toolbar.](/huginn-manual/images/mock.png)

5. Choose **Freeze** in the Mock toolbar to work on a separate copy.
6. Select the heading on the copy.
7. Double-click the text. Replace it with “Orders ready for pickup”. Press **Enter**.
8. Choose **Compare**. Check that only the heading changed. Press **Esc** to return.
9. Open the project menu, initially **Untitled**. Choose **Save** if you want to reopen the work.

For keyboard selection, choose **Select**. Use **Alt+↑** or **Alt+↓** for a parent or child. Use **Alt+←** or **Alt+→** for siblings. Press **I** for the inspector. Move with **Tab** and **Shift+Tab**. Press **Enter** to use a control.

Use **Preview** to hide the controls. Use **Export** for a picture of the design. Include notes only when the recipient should see them. Open the original page again to check the source. A saved Mock project holds your design locally. See projects, draft recovery and exports.

## Check accessibility

Use the separate [Sleipnir Huginn Scan extension](/guides/huginn-manual/install/#load-huginn-from-a-folder). It needs no native host or installation grants. Keep the page active until Scan takes the picture.

1. Open the test page at the state you want to inspect.
2. Choose **Sleipnir Huginn Scan** in Chrome.
3. Check the page title and host.
4. Choose **axe-core**. Some packages also offer **Evinced**.

![Huginn Scan names Pickup orders. The selected engine is axe-core. Scan page and Scan an element have separate buttons.](/huginn-manual/images/scan.png)

5. Choose **Scan page** for a first pass. For one component, use **Scan an element**. Point at it, then press **Enter**. **↑** selects the parent. **↓** returns. **Esc** cancels.
6. Open the results tab if it stays in the background.
7. Read the engine, scope and time at the top. Check **Issues** and **Needs review** separately.

![The report shows one Serious issue on three elements. The finding names minimum color contrast. The picture marks its locations.](/huginn-manual/images/report.png)

*This run used a low-contrast version of the sample. The supplied page uses darker text.*

The **Serious** tile shows one issue. Its row lists three **Ready** labels with the same contrast problem. A count of issues can differ from a count of affected elements.

8. Select the severity to filter the list. Select it again to clear the filter.
9. Expand a finding. Use **Show on the page** to locate the element. Read **How to fix**.
10. After the change, scan again with the same scope and engine. Check the flagged elements by hand.

**Limits.** Check the report for excluded frames. If you switch tabs during capture, the scan can finish without a picture. Results expire at the time shown or when Chrome closes. A clean scan cannot establish full accessibility. Check keyboard use, focus order and the meaning of labels too.

[Manual](/guides/huginn-manual/)
