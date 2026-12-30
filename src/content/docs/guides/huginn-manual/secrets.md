---
title: "Use Huginn Secrets"
sidebar:
  label: "Huginn Secrets"
  order: 13
---

**Sleipnir Huginn Secrets** has its own toolbar button, local host and grants. It works with Mímir on the Mac. You can use Huginn chat, screenshots and Scan without it.

## Check the connection

Use the [full installation](/guides/huginn-manual/install/#load-huginn-from-a-folder). Open **Sleipnir Huginn Secrets** in the intended Chrome profile. Use **Settings → All settings** to inspect this browser.

- **General** identifies the installation. Check the label and the host. `huginn secrets list` shows this installation separately from `huginn list`.
- **Mímir** shows the vault connection. **Connected** to the host alone does not mean the vault permits access to an account.
- **Grants** controls requests from commands and agents. Leave these off for manual use.

![Secrets settings shows Grants under This browser. All six command grants are off. Approvals and Mímir are separate panes.](/huginn-manual/images/secrets.png)

## Connect to Mímir

**Scope first.** The browser connection serves all Secrets installations on this Mac. It can read credentials that Mímir shares through its **Browser** door. Review what you share. Codes need separate access.

1. Open **All settings → Mímir** under **This Mac**.
2. Choose **Connect**.
3. Compare the four digits on the settings page and in Mímir’s own prompt.
4. Approve with Touch ID only if you started this connection and the digits match.
5. Check the connected name and shared credential count.
6. In Mímir, check the exact login host and the **Browser** permission for the account you intend to use.

If the digits differ, dismiss the prompt. Start again from the extension. Never put passwords, codes or a connection token in chat, a screenshot or a ticket.

## Choose what happens on the login page

| Goal | Control | Effect |
| --- | --- | --- |
| Sign in once | **Sign in** beside the matched account in the page prompt | Can fill and submit several steps. It creates no automatic rule. |
| Review fields first | **Fill** in the popup | Fills the matching form. Inspect the site, account and fields before you submit. |
| Use a one-time code | **Codes** or the code prompt | Uses the account for the login host. Keep the code private. |
| Save information | **Save** | Choose the correct kind of item. Check the destination in Mímir before and after the save. |
| Use an emailed link or code | **Sign in** tab | Requires a configured account and connected inbox. Check the setup and mailbox effects first. |

On an HTTPS sign-in page, check the full host and username. **Esc** dismisses the offer. A redirect to an identity provider can require a new choice. Check the signed-in account on the site after the last step. Finish an additional factor yourself if the site requests it.

## Control automatic sign-in

Open **All settings → Sign in automatically → This browser**. Changes here take effect immediately. Check the browser label before you change them.

- **Off** prevents automatic sign-in for this browser. A Sleipnir profile starts here. A regular browser can use the default identity.
- **Offer to sign in** controls the prompt separately. It starts on in regular browsers and off in Sleipnir profiles. Incognito tabs get no offer.
- **Marked sites** limits a chosen identity to the sites you marked. **Every matched site** also includes hosts from the identity’s Mímir query. Review those matches before expanding access.

If a run fails, inspect **Fill** for the last outcome. **Resume** ends a pause. **Sign in now** starts a new attempt. Check the current account before you retry.

## Review command access and requests

Turn on only the required switch in **Grants**. Choose **Save**. The popup also has switches under **Settings → Command line**. A command can remove a grant with `huginn secrets deny`. It cannot give itself one. Secrets accepts no wildcards.

**Requests** shows pending actions. Check the vendor, signed-in account, scope and proposed effect. Approve only a request you recognize. Leave both confirmation switches in **Approvals** on. A vendor switch affects other Secrets installations in the same home.

To withdraw access, turn off the relevant grants. Check `huginn secrets list` again. **Disconnect** in the Mímir pane affects the shared vault connection across this Mac.

[Manual](/guides/huginn-manual/)
