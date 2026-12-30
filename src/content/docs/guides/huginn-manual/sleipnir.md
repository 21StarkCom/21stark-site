---
title: "Run a task in a dedicated profile"
sidebar:
  label: "Your first profile"
  order: 14
---

Sleipnir keeps a browser profile between runs. Each profile has its own cookies, site data and extensions. Use one identity per profile. This exercise needs Chrome and [the installed CLI](/guides/huginn-manual/install/). It uses no sign-in.

## Check before you start

Open a terminal in an empty work folder outside Sleipnir’s data folder. Run the commands one at a time.

```sh
slp browser
slp profiles
```

Check which Chrome Sleipnir will launch. The star marks the current profile. If `field-guide` already exists, choose an unused name throughout this exercise. Never use your everyday Chrome data folder.

## Give one permission

1. Create a profile. This leaves the current profile unchanged.

```sh
slp new field-guide
```

2. Try to read a page title. **Expect a refusal on this first attempt.**

```sh
slp run -p field-guide https://example.com
```

Sleipnir reports that `run` is not allowed and exits with code `2`. It starts no browser.

3. Grant only `run`.
4. Repeat the command.

```sh
slp allow field-guide run
slp run -p field-guide https://example.com
```

![The terminal refuses run, lists no policy, accepts the one grant, then prints title Example Domain and its final URL.](/huginn-manual/images/permission.png)

Check for `title: Example Domain` and `https://example.com/`. Chrome closes after the read. The profile and its grant remain. If the first run succeeded before the grant, [check the target](/guides/huginn-manual/help/#profiles-and-caps).

## Try the terminal menu

1. Run `slp tui` in an interactive terminal.
2. Select **field-guide** with the arrow keys.
3. Press **Enter**.
4. Select **run**.

![The Action menu for field-guide offers run and four actions that use no profile. It counts denied actions separately.](/huginn-manual/images/menu.png)

5. Press **Enter**.
6. Type `https://example.com` in **Arguments (optional)**.
7. Press **Enter**. Check the printed command and the page title.

The menu adds `-p` for you. It omits denied actions. It also hides commands that need to start Chrome while a window holds the profile. Press **Ctrl+C** at a prompt to cancel.

## Save a copy

A **capability**, or **cap**, runs a named task. The `run` grant covers the title check alone. Give the profile permission for the output you want. Each command below visits the URL again.

**For a picture**, use a new filename.

```sh
slp allow field-guide page-screenshot
slp cap page-screenshot -p field-guide --url https://example.com --out example.png
```

Open `example.png`. Check that it shows the page, including the final link. If a file already exists, choose a new name. `--overwrite` replaces the earlier file.

**For text**, save the Markdown and its companion JSON.

```sh
slp allow field-guide page-markdown
slp cap page-markdown -p field-guide --url https://example.com --out example.md
```

Check `title` and `source` at the top of `example.md`. Check for `example.json` beside it. Compare the link with the picture. A screenshot preserves layout. Markdown lets you search the words.

## Remove the sample

The files you saved remain separate from the profile. Keep them or remove those three files from your work folder.

1. Close any window you opened for `field-guide`.
2. Preview the removal.

```sh
slp rm field-guide
```

3. Check the name and folder. The next command deletes that profile’s sign-ins, browser data and grants. It keeps backups.
4. Run it only for the disposable profile you created.
5. Check that the profile has left the list.

```sh
slp rm field-guide --yes
slp profiles
```

To keep the profile instead, remove the grants you added with `slp deny field-guide run page-screenshot page-markdown`.

[Manual](/guides/huginn-manual/) · [Work with signed-in profiles](/guides/huginn-manual/caps/) · [Resolve a refusal](/guides/huginn-manual/help/)
