---
title: "Command and settings index"
sidebar:
  label: "Command index"
  order: 19
---

Use `slp --help` or `huginn --help` to check the tools on this machine. Add `--help` after a command or cap name to see its inputs. `sleipnir` and `slp` name the same CLI. `slp huginn` also runs `huginn`.

## Sleipnir

| After `slp` | Use it to… |
| --- | --- |
| `doctor`, `browser`, `ua` | [Check the setup](/guides/huginn-manual/install/), select a browser and list user agents. |
| `profiles`, `profile`, `new`, `use`, `rename`, `rm` | [Manage named profiles](/guides/huginn-manual/caps/#maintain-a-profile). |
| `allow`, `deny`, `caps`, `cap` | [Review permissions](/guides/huginn-manual/caps/#read-a-cap-before-you-run-it) and run a task. |
| `run`, `smoke`, `open`, `cdp`, `login` | [Choose a browser session](/guides/huginn-manual/caps/#choose-the-browser-command). |
| `tui` | [Select a task from a menu](/guides/huginn-manual/sleipnir/#try-the-terminal-menu). |
| `skills` | List the agent skills. `slp skills install` links them into Claude Code and Codex. |
| `huginn`, `gungnir` | Work in existing tabs or admin consoles. |

**Find a capability.** The catalog of 76 caps lists platform support, requirements, effects and inputs. Use the cap notes for site-specific limits. `slp caps -p NAME` checks your profile. `slp cap NAME --help` explains a single cap.

**Admin consoles.** Start with `slp gungnir adapters`. Check the adapter, account and grants. Use `read` or `check` before planning a change. Change sets have a separate review, approval, apply and verification process. Use `show` to inspect one.

## Huginn

| After `huginn` | Details |
| --- | --- |
| `guide [chapter]` | Open the [manual](/guides/huginn-manual/) or a chapter. Use `--json` for the local address. |
| `setup`, `install`, `list`, `auto-update`, `reload`, `forget` | [Installation](/guides/huginn-manual/install/) and updates |
| `allow`, `deny`, `tabs` | Grants and targeting, incognito |
| `read`, `observe`, `find`, `wait` | Element references, frames, expected results |
| `screenshot`, `pdf` | Region, element, whole page and PDF |
| `click`, `scroll`, `hover`, `drag`, `gesture` | Locators, pointer input, touch and pen |
| `type`, `key`, `set-value`, `dialog` | Typing, keyboard, fields, dialogs |
| `open`, `navigate`, `history`, `focus`, `resize`, `group`, `ungroup`, `close` | Tabs and windows. Check `reused` before closing a tab. |
| `upload`, `download` | Local files and download copies |
| `console`, `network`, `evaluate`, `probe` | Diagnostics, page scripts and control tests. Scripts and presses can change page state. |
| `audit`, `audit-dropdown`, `annotate` | Page audit, dropdown checks, review cards |
| `mock`, `mock-tokens` | Design tools |
| `batch`, `record` | Ordered actions, frames, traces and journeys |
| `native-caps`, `native`, `secrets` | Host capabilities and Mímir operations |
| `chat post`, `chat wait`, `session-remote` | Chat panel. A remote chat starts the SSH helper. |

## Settings and limits

- **Permissions.** Grants and the browser label belong to one installation. Installations in one Sleipnir home share settings such as **Full access by default**. Quiet reads changes how supported reads access a page. It grants no action. [Secrets](/guides/huginn-manual/secrets/) has separate permissions.
- **Focus.** Browser work usually stays in the background. `focus` and `inBackground: false` can bring a window forward. Review background input.
- **Images.** For Huginn full-page and element captures, each side can reach 16,384 device pixels. Reduce `scale` from 1 toward 0.1 or select a smaller area. Sleipnir’s `page-screenshot` splits pages over 15,000 px into at most ten parts. Check the last part for missing content.
- **Text.** `page-markdown` splits at 60,000 tokens by default. Check the manifest for the part names. `--max-tokens 0` keeps the text together.
- **Recordings.** See journey formats, parameters and exports before you move a recording to another machine. A recording can carry private input. It may require a separate sign-in.

[Manual](/guides/huginn-manual/) · [Troubleshooting](/guides/huginn-manual/help/)
