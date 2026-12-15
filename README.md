<p align="center"><img src="icons/logo.svg" width="96" alt="Tally logo"></p>

<h1 align="center">Tally</h1>
<p align="center"><b>A private, offline bill tracker for shared homes.</b><br>
See what's due, who owes you what, and what you can actually spend before payday.</p>

<p align="center"><a href="https://emmachilds98-wq.github.io/Bill-Ledger-/"><b>▶ Open Tally</b></a></p>

<p align="center"><img src="docs/preview.png" alt="Tally screens: Now, Bills, People, Summary and light mode" width="100%"></p>

---

## Why Tally?

- **No sign-up, no servers.** Your bills never leave your phone. There's nothing to hack and nothing to sell.
- **Works offline.** Once it's open, it loads with no signal, like a normal app.
- **Built for sharing a home.** Split bills equally, **by income** (whoever earns more pays more) or by a custom %, and send each person a tidy list of what they owe.
- **However your household pays.** Each bill can come out of your account, a joint account or a housemate's account, mixed however you like. Tally works out who owes whom and when.
- **Follows your pay cycle, not the calendar.** Everything runs from payday to payday and clears itself when you're paid.

## Get started (2 minutes)

1. Open **[Tally](https://emmachilds98-wq.github.io/Bill-Ledger-/)** on your phone.
2. Install it:
   - **iPhone:** in Safari tap **Share → Add to Home Screen**.
   - **Android:** in Chrome tap **⋮ → Install app**.
   Tally shows these steps on its first screen too, matched to your phone.
3. Enter your name, take-home pay, payday, currency, where you live and how your bills are paid, then tap **Start fresh**. Or tap **Try it with example bills** to look around first.
4. A **Getting started** checklist walks you through the rest and disappears once you're set up.

## What it does

| Screen | Highlights |
|---|---|
| **Now** | **Free to spend**, including money people still owe you, with a reminder of when it lands · paid/left progress · **Big bill days**, picked automatically from your heaviest days · a to-pay list by date: tick, **Tick all**, **Skip**, **Undo** · weekend & bank-holiday warnings |
| **Bills** | A compact list (search, sort by date, amount or A–Z); tap any bill to open it and edit amount, day, who it's split with, category, note, **paid by** (direct debit, manual, PayPal, cash, other), **comes out of** (your account, joint, or someone else's), **custom split %**, **repeats** (monthly, quarterly, yearly…), **one-off** (this cycle only), **set aside** |
| **People** | **How you split**: equally or in proportion to everyone's take-home · **Accounts**: turn on a joint account, set where new bills come from, move shared bills in one go · any number of housemates · each one's payday (last Friday of the month or a set day) · log what they've sent · their shared-bills table · **Share** sends them only their part · optional UK take-home estimate |
| **Summary** | Your take-home, your share, what's left · **who pays what** · **where it goes** by category |
| **Settings** ⚙ | Currency (14 options) · UK bank holidays (England & Wales, Scotland, Northern Ireland, or weekends only) · dark/light/auto theme · **Export / Import backup** · **Export CSV** for spreadsheets · built-in help |

## Your data & backups

Tally stores everything in your browser on that device. Nothing is uploaded, and this repository contains only the app code.

- Tap **⚙ → Export backup** now and then, and keep the file somewhere safe such as iCloud Drive, Google Drive or email to yourself. The gear shows a dot when you haven't backed up for 30 days.
- To move to a new phone, **export** on the old one and **import** on the new one.
- Deleting the app or clearing your browser's website data removes your bills, which is what backups are for.

## Make your own copy (optional)

Want your own link, or to change the app? Fork this repository, then go to **Settings → Pages → Deploy from a branch → `main` / root**. After a minute, your copy is live at `https://<your-username>.github.io/<repo-name>/`.

There's no build step. It's plain HTML, CSS and JavaScript in `index.html`. After changing anything, bump `VERSION` in `sw.js` so installed copies offer the update. People tap **↻** at the top of the app to get it.

**Never commit a backup file to a public repo.** `.gitignore` blocks `*.json` backups for you.

## Good to know

- Built for people paid **monthly**. Weekly or four-weekly pay isn't supported yet.
- **Free to spend** counts bills from your own account plus money you still need to move, and adds what others owe you. Bills from the joint account are tracked on their own card.
- The take-home estimate uses **2026/27 UK** tax and National Insurance rates and is only a rough guide.
- Bank holidays are calculated for any year and checked against GOV.UK for 2026–2028.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `sw.js` | Offline support (service worker) |
| `manifest.webmanifest` | Name, colours and icons for installing |
| `icons/` | Logo and app icons |
| `docs/` | Screenshots for this page (example data only) |

## Licence

[MIT](LICENSE): free to use, copy and change.
