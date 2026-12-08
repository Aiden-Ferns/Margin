# Margin

An offline PDF reader and reading tracker. Import your own PDFs, read them in a book-style view, and see how much you actually read: time per page, time per session, streaks, goals and plain-language feedback.

No account. No server. No tracking. Your books and stats stay on your device.

**Live site:** https://YOUR-USERNAME.github.io/margin/

## Features

**Reading**
- Import your own PDFs and read them inside the app
- Swipe left or right to turn pages, tap the page edges, pinch or double-tap to zoom
- Automatic margin trimming, measured separately for each PDF, so text fills the screen
- Four looks: Plain, Book (paper grain, page border, stacked edges), Sepia and Night
- Resumes on the page you left
- Bookmarks with optional typed notes on any page
- Screen stays awake while a book is open
- Tap the middle of the page to hide the bars for full-screen reading

**Tracking**
- Time per page and per session (pauses when you leave the app or stop touching the screen)
- Daily goal, streak, 7-day graph, average session length, average time per page
- Slowest pages per book and an estimate of reading days left
- Written feedback that praises real improvement and points out what to fix, with varied wording

**Reminders**
- Set reading times and get a notification while the app is open

**Interface**
- Minimal neo-brutalist design, light and dark
- Optional plain system font for fully offline use

## Install on your phone

1. Open the live site in Chrome while online and let it load once.
2. Tap the three dots, then **Install app**.
3. After that it works with no internet.

An Android APK can also be generated from the live site with [PWABuilder](https://www.pwabuilder.com).

## Privacy

All data is stored in your browser storage (localStorage and IndexedDB) on your device. Nothing is uploaded. The only optional network request is the Schibsted Grotesk font from Google Fonts, which is skipped when you choose the plain font.

## Limitations

- Reminders fire only while the app is open. Use a phone alarm for background nudges.
- Kindle books cannot be opened directly. Only DRM-free PDFs you import yourself work.
- Clearing the app's storage erases your shelf and stats. Back-ups are not built in yet.
- Scanned PDFs with grey backgrounds may not crop much.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app in a single file, with PDF.js built in |
| `manifest.json` | Makes the site installable |
| `sw.js` | Service worker that caches the app for offline use |
| `icon-192.png`, `icon-512.png` | App icons |

## Updating

Edit `index.html`, commit, and open the app online twice. The service worker updates itself in the background.

## Credits

Includes [PDF.js](https://mozilla.github.io/pdf.js/) by Mozilla, licensed under the Apache License 2.0.
