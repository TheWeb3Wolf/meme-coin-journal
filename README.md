# Meme Coin Trading Journal (PWA)

A simple, installable web app for documenting meme coin trades: entry, exit,
narrative, emotions, voice notes, amounts in/out, and whether each trade
followed your rules.

**Privacy:** there is no backend and no account. Every visitor's trades and
voice notes are stored only in their own browser on their own device
(IndexedDB). Use **Backup → Export** in the app regularly to save a backup
file (includes voice notes); **Import** restores it on any device.

## Deploy (pick one, both free)

### Netlify Drop (easiest)
1. Go to https://app.netlify.com/drop
2. Drag the `meme-journal-pwa.zip` file (or this folder) onto the page.
3. Netlify gives you a public URL like `https://something.netlify.app`.
   Sign up / log in when prompted so the site stays yours, and optionally
   rename it under Site settings → Change site name.

### Vercel
1. Go to https://vercel.com/new and log in.
2. Either import this folder from a Git repo, or install the Vercel CLI and run
   `vercel deploy --prod` inside this folder.
3. No build settings needed — it's a plain static site (framework preset: Other).

Any static host works (GitHub Pages, Cloudflare Pages, etc.). HTTPS is
required for voice recording and installability — Netlify/Vercel provide it
automatically.

## Add to your phone home screen

- **iPhone:** open the deployed URL in **Safari** → tap **Share** →
  **Add to Home Screen** → **Add**. It opens full-screen like an app.
- **Android:** open the URL in **Chrome** → menu → **Install app** /
  **Add to Home screen**.

Share the URL with anyone — each person gets their own private journal on
their own device.

## Files
- `index.html` — the whole app (HTML/CSS/JS, no build step)
- `manifest.webmanifest` — install metadata
- `sw.js` — service worker (offline app shell)
- `icons/` — app icons

## Notes
- SOL trades snapshot the SOL/USD rate at save time (entry and exit separately); USD values never float with later prices. Live price is fetched from Binance/Coinbase/CoinGecko for display and form prefill, with manual entry as fallback.
- Custom emotions can be added in the trade form and persist on-device.
