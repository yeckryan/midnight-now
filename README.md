# Midnight Now

A clean, plain-language directory and explainer for live Midnight Network apps.

**Live site**: https://yeckryan.github.io/midnight-now/ (GitHub Pages, once enabled). You can also open `index.html` directly in a browser.

## What’s included
- Cards for Nightshade DEX, Dominion Poker, Pulse Pump, Monument Bank deposits, midnight.fun, and wallets
- Short privacy explanations
- Simple “Start Here” path

Built as an Ambassador visibility project. Feel free to fork and improve.

## Editing cards
The whole site is one file, `index.html`. Each app is a `<div class="card">` inside the “Live Apps” grid, with:
- `<h3>`: the app name
- `<p>`: a one-sentence description
- `<div class="privacy">`: the privacy note shown in the highlighted box
- `<a class="btn">`: the link button (use `target="_blank"` for external sites)

To add an app, copy an existing card block, update those four parts, and paste it into the grid. To retire an app, delete its block. Keep the privacy note to one sentence so cards stay the same height.

## Deploy
- GitHub Pages: Settings → Pages → Deploy from `main` / root
- Or drop the folder on any static host (Vercel, Netlify)
