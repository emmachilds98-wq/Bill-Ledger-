# Tally — household bills

A small, private bill tracker for a shared home. Track every bill in your pay cycle, who chips in for what, and what you can actually spend. Tally works offline and keeps all your data on your own device: no accounts, no servers, no tracking.

## What it does

- **Now**: shows what's *free to spend*, including money housemates still owe you, with a reminder of when it lands. It also has a paid/left progress bar, **Big bill days** cards and a to-pay list grouped by day. You can tick bills, tick a whole day at once, skip a bill for this cycle, and undo any of it.
- **Bills**: edit any name, amount or day in place. Tap a person's initial to split a bill with them equally, or set a custom % split. Bills can be marked *one-off* (this cycle only), *set aside*, or given a category and note.
- **People**: add a partner or housemates. Each person gets a pay-you rule (last Friday of the month or a set day) that you can override per cycle, and you can log what they've sent. Each person also has a table of their shared bills, a **Share** button that sends them a plain-text summary of just those bills, and an estimated take-home based on their salary and pension (2026/27 England rates).
- **Summary**: your take-home, your share of the bills, what's left, who pays what, and where the money goes.
- **Settings**: your name, take-home pay, payday (when your cycle starts), the Big bill day threshold, and the theme (Dark by default, plus Light and Auto). This is also where you **Export / Import backup**, reset the cycle, or erase everything.
- **Each payday** ticks, skips, the balance and payments clear on their own, and one-off bills disappear.

## Privacy

This repository contains **only the app**, with no personal data. Everything you enter is stored in your browser's local storage on your device. A backup file (`tally-backup-YYYY-MM-DD.json`) is the only copy anywhere else, so keep backups somewhere private such as iCloud Drive or Files. **Never commit a backup to this repo.** `.gitignore` blocks `*.json` backups by default.

## Publish it (GitHub Pages)

1. In this repo, go to **Settings → Pages**.
2. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
3. After a minute your app is live at `https://<your-username>.github.io/<repo-name>/`.

## Install on iPhone

1. Open the Pages link in **Safari**.
2. Tap **Share → Add to Home Screen** and keep **Open as Web App** on.
3. Open Tally from the Home Screen, then go to **Settings → Import backup**, or start fresh.

Once Tally has been opened once, it works with no signal.

> Each device keeps its own copy. To move to a new phone, **Export backup** on the old one and **Import backup** on the new one.

## Updating the app

After changing any file, bump `VERSION` in `sw.js` (for example `tally-1.0.1`). The next time the app is opened online it will show **"A new version of Tally is ready → Update"**.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (HTML, CSS, JS, no build step) |
| `sw.js` | Offline cache (service worker) |
| `manifest.webmanifest` | Name, colours and icons for "Add to Home Screen" |
| `icons/` | App logo (SVG) and PNG icons |
