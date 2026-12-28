---
title: Install Sleipnir
description: Download the Sleipnir app that Huginn Chat works through, and connect it to Chrome with no terminal.
---

Huginn Chat works through the Sleipnir app on your computer. This page gets you the app.

<p id="install-status" role="status"></p>

## On a Mac

Sleipnir runs on a Mac with Apple silicon (M1 or later). It does not run on an Intel Mac.

[Download Sleipnir for Mac](https://github.com/21StarkCom/21stark-site/releases/latest/download/Sleipnir-macOS.pkg)

1. Open the file **Sleipnir-macOS.pkg** from Chrome's downloads. If you downloaded it before, open the newest one: its
   name can end in a number, such as **Sleipnir-macOS (1).pkg**.
2. Follow the installer. macOS asks for an administrator's password.
3. Go back to Chrome and open **Huginn Chat**. It connects by itself within a minute.
   If you updated an older Sleipnir, restart Chrome first.

Then choose what Huginn may do: press **Choose what Huginn may do** in Huginn Chat, or open its **Settings** and then
**Grants**. Until you choose, it refuses every action in your tabs.

Apple signed and notarized the package. Its SHA-256 is in
[the .sha256 file beside it](https://github.com/21StarkCom/21stark-site/releases/latest/download/Sleipnir-macOS.pkg.sha256).

## On Windows

Sleipnir runs on Windows x64. It has no installer file for Windows yet. Follow
[the steps for Windows](/guides/huginn-chat/#connect-it-on-windows) in the guide.

## If it does not connect

- Press **Reconnect** in Huginn Chat.
- If the installer says that Sleipnir is installed with Homebrew, you have the app, and Homebrew updates it. Run
  `brew upgrade 21StarkCom/tap/sleipnir` and then `slp huginn install` in a terminal. Then restart Chrome.
- For help, write to [contact@21stark.com](mailto:contact@21stark.com).

[Get started with Huginn Chat](/guides/huginn-chat/) says what the app does and what else a chat needs.

<script>
	// Starts the Mac download once for each visit. With no script, the link above does the same.
	(async () => {
		const status = document.querySelector('#install-status');
		const link = document.querySelector('a[href$="/Sleipnir-macOS.pkg"]');
		const mac = /^Mac/.test(navigator.platform) && navigator.maxTouchPoints < 2;
		if (!mac || !status || !link) return;
		// Only Chrome says which chip the Mac has. When it does not say, the package itself refuses an Intel Mac.
		const chip = await navigator.userAgentData?.getHighEntropyValues?.(['architecture']).then((seen) => seen.architecture, () => '');
		if (chip === 'x86') {
			status.textContent = 'This Mac has an Intel processor, and Sleipnir needs Apple silicon.';
			return;
		}
		let started = false;
		try {
			started = sessionStorage.getItem('sleipnir-download') === '1';
			sessionStorage.setItem('sleipnir-download', '1');
		} catch {
			// No storage: the download starts on each load.
		}
		if (started) {
			status.textContent = 'To download Sleipnir again, use the link below.';
			return;
		}
		status.textContent = 'The download of Sleipnir starts now. If it does not, use the link below.';
		link.click();
	})();
</script>
