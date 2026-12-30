---
title: "Manage profiles and run capabilities"
sidebar:
  label: "Profiles and caps"
  order: 15
---

Use a named profile for each identity. A profile keeps its sign-ins between runs. A running browser can also keep a session that ends when the browser closes.

## Choose the browser command

| Command | Use it for | What remains |
| --- | --- | --- |
| `slp run -p NAME URL` | Read the title and final address. | The browser closes. |
| `slp smoke -p NAME` | Check the user agent, Client Hints and extensions. | The browser closes. |
| `slp open -p NAME URL` | Inspect a page by hand. | A window stays open without a debugging port. |
| `slp cdp -p NAME` | Keep a session available to commands. | Chrome listens on the profile’s local debugging port while it runs. |
| `slp login -p NAME --email ADDRESS --item ID` | Sign in to Google. Supply the account address and its Mímir item ID. | This uses the `google-login` grant and can enter credentials immediately. |

Replace `NAME` with the exact profile name and `URL` with an address. Grant each browser command you need. Use `--headed` with `run` or `smoke` for a visible check. Windows normally open behind your work. Use `--front` where the command supports it.

Use `slp ua` to list user-agent choices. Use `-u` with `run`, `open` or `smoke` to choose one. Check the result with `smoke`. This changes what the browser reports to the site. It does not change your account.

## Keep a signed-in session open

A cap with the `session` requirement attaches to a running browser through the Chrome DevTools Protocol (CDP). On macOS a separate automated launch can lack access to cookies from your signed-in window.

**Terminal 1.** Choose an unused name after `slp profiles`. These examples use `receipts`.

```sh
slp profiles
slp new receipts
slp allow receipts cdp cdp-windows
slp cdp -p receipts
```

1. Find the new Chrome window. Leave the first terminal open.
2. Open the vendor site in that window.
3. Sign in with the intended account.
4. Confirm the account and organization on the page.

**Terminal 2.** Check the attached window and the profile’s permissions.

```sh
slp profiles
slp cap cdp-windows -p receipts
slp caps -p receipts
```

Check for `(running)` and the expected page title. If the window is wrong, stop here. Keep the right window open until the last cap finishes. Close only this profile’s browser when done.

One Chrome process can hold a profile. While `cdp` holds it, `run`, `open` and `smoke` refuse a second launch. Caps usually open a background tab and close it afterwards. For Mesh, keep one matching tab open and use `--reuse-tab`.

## Read a cap before you run it

1. Locate the task in the cap catalog. Check the platform and requirements.
2. Read `slp cap NAME --help`. Check its inputs, output files and confirmation rules.
3. Grant the exact cap with `slp allow PROFILE NAME`.
4. Check `slp caps -p PROFILE`. Look for `allowed` on that row.
5. Run the cap. Verify the saved file or the new state on the site.
6. Remove temporary access with `slp deny PROFILE NAME`.

A read can still write a local file or expose page data. A cap marked `n/a` needs no profile. It can still have effects. For example, `chrome-popups-dismiss` closes dialogs.

## Check a receipt before upload

Use this example only with the correct Mesh account and a real transaction you intend to check. The sample values below are placeholders. Replace the numeric transaction ID, exact amount and file path first. Leave one Mesh tab open in the `receipts` window.

```sh
slp cap mesh-receipt-upload --help
slp allow receipts mesh-receipt-upload
slp cap mesh-receipt-upload -p receipts --reuse-tab --tx 12345 --amount 42.50 --file receipt.pdf
```

Without `--yes` this cap checks the transaction and describes the attachment. Compare the ID, vendor, amount and file with the receipt. The cap accepts PDF, JPG, PNG or XML up to 10 MB.

**Adding `--yes` uploads the file.** Only repeat the checked command with that option when you intend to upload. Inspect the transaction for the attachment. If the result is uncertain, refresh the transaction before another attempt. The server may already have accepted it.

Do not assume a preview for every command. In profile mode, `google-login`, `gmail-open`, `grammarly-login` and `claude-ai-login` can start sign-in immediately. Read the individual help first.

## Maintain a profile

| Task | Command and check |
| --- | --- |
| See folders, ports and grants | `slp profiles --json`. The current profile is shared across terminals. Use `-p` in scripts. |
| Choose the current profile | `slp use NAME`. Check the star in `slp profiles`. With no choice, commands use `default`. |
| Locate the data | `slp profile NAME`. Keep each identity in its own folder. |
| Rename a closed profile | `slp rename OLD NEW`. Check that its port and grants moved. Update scripts that used the old name. |
| Check the browser | `slp browser` shows the source. `CHROME_BINARY` overrides the saved choice. A pin affects every profile. |
| Remove a profile | Preview with `slp rm NAME`. Check the exact path before `--yes`. The command cannot remove `default`. |

**Keep each profile on one Chrome channel.** Before a new setup, `slp browser register canary` pins Canary. `slp browser unregister` drops the pin. Check `slp browser` before the next launch. Avoid switching an existing data folder between Chrome versions.

**Check broad grants.** `default` can have `*`. A wildcard such as `read:*` includes future actions. Removing a named grant leaves access through any covering wildcard. Review the other tasks before you remove that wildcard. A local program able to run `slp allow` can change the list.

[Manual](/guides/huginn-manual/)
