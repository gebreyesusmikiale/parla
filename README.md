# Parla – learn Italian

Learn Italian one postcard at a time. Each unit is a postcard from an Italian city, and every finished unit becomes a stamp in your passport.

- 11 A1 units, 55 lessons: picture choice, word tiles, listening, typing, matching pairs
- Spaced repetition: each word gets a "half-life" (based on Duolingo's 2016 half-life regression paper), and review sessions practise the words you're closest to forgetting
- Streaks, daily goal, caffè lives, punti, weekly chart
- Add your own photo to each unit's postcard
- Installable and works offline (a PWA)

## Files

| File | What it does |
|---|---|
| `index.html` | The whole app (HTML, CSS, JS in one file) |
| `manifest.json` | App name, icons and colours, so phones can install it |
| `sw.js` | Service worker: caches the app so it opens offline |
| `icons/` | App icons for Android, iPhone and the browser tab |

## Updating the app

1. Edit `index.html`.
2. In `sw.js`, change `VERSION` (for example `parla-v1` to `parla-v2`). This tells phones to download the new version.
3. Commit and push. The phone picks up the update the next time the app is opened online.

Progress is saved in the browser on each device (localStorage). Syncing between devices comes in Phase 2.
