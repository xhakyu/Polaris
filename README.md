# Polaris for macOS

![Polaris: your Mac's vitals, sound and focus, one click from the menu bar](https://github.com/xhakyu/polaris-releases/releases/latest/download/hero.png)

Polaris lives in your menu bar: system stats, fans, sound and cleanup in the **stat panel**, and your agenda, Lock In
timer and notes in the **island panel** that drops out of the notch.

![A short tour of Polaris: the island panel, the stat panel and Clean](https://github.com/xhakyu/polaris-releases/releases/latest/download/demo.gif)

Watch it in full quality: [Polaris-demo.mp4](https://github.com/xhakyu/polaris-releases/releases/latest/download/Polaris-demo.mp4).

![The stat panel: live system stats, per-app sound and fan curves](https://github.com/xhakyu/polaris-releases/releases/latest/download/stat-panel.png)

![The island panel: agenda, tasks and a Lock In timer from the notch](https://github.com/xhakyu/polaris-releases/releases/latest/download/island-panel.png)

![Clean: find caches, logs and leftovers, then watch the Polaris star sweep them away](https://github.com/xhakyu/polaris-releases/releases/latest/download/clean.png)

![Sticky notes: checklists, stacks and pins, synced with Apple Notes](https://github.com/xhakyu/polaris-releases/releases/latest/download/notes.png)

![The glance: your next event, task or Lock In timer, right in the menu bar](https://github.com/xhakyu/polaris-releases/releases/latest/download/glance.png)

![A 7-day free trial, then buy once and keep it](https://github.com/xhakyu/polaris-releases/releases/latest/download/welcome.png)

Polaris keeps itself up to date: when a new version is out, Update installs it and restarts Polaris. And when you
delete an app, Polaris finds the files it left behind and opens Clean with them ready to delete.

This repository holds only the downloads and the installer. Polaris's source is not public.

## Install

In Terminal:

```bash
curl -fsSL https://raw.githubusercontent.com/xhakyu/polaris-releases/main/install.sh | bash
```

The installer downloads the latest Polaris, checks it against its published checksum, puts it in Applications and
opens it. Or download the `.dmg` from [Releases](https://github.com/xhakyu/polaris-releases/releases) and drag
Polaris into Applications. macOS may ask you to allow it the first time: System Settings › Privacy & Security ›
Open Anyway.

**Needs:** a Mac with Apple silicon and macOS 14 or later.

## Free trial and license

The stat panel's System and Sound tabs are always free. Start the 7-day free trial in the app whenever you're ready
(once per Mac), and a license key unlocks everything for good.

**[Buy Polaris: $19.99, once](https://polaris-license.polaris-app.workers.dev/buy)**, or click Buy Polaris in the
app. Checkout is by Stripe; your license key shows on the page after paying. Enter it in Polaris › Settings ›
License.

A key works on one Mac at a time: to move it, deactivate it in Settings › License on the old Mac first. Keep your
key safe: a lost key, or a key left on a lost Mac, can't be recovered or freed, and purchases aren't refunded.

## Uninstall

Quit Polaris, then move it from Applications to the Trash. Its settings and notes are in
`~/Library/Application Support/Polaris` and `~/Library/Preferences/com.polaris.Polaris.plist`.
