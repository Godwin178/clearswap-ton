# ClearSwap TON

Free pre-swap safety checker for TON users, with STON.fi swap execution.

Paste a token or pool address → ClearSwap reads live STON.fi pool data
(`https://api.ston.fi/v1/pools`, public, no auth) and explains liquidity,
price impact and slippage risk in plain language with a
safe / caution / high-risk verdict. The swap itself executes on STON.fi —
ClearSwap never holds funds and never asks for a seed phrase.
If the API is unreachable or the pool is not found, demo data is shown
and labelled clearly on the page.

Also includes a GrantScope TON grant registry section and an 8-week roadmap.

Built by Godwin Okhiku (solo builder, Nigeria), maker of
[GrantScope](https://grantscope-live.vercel.app) and
[Glassbox](https://glassbox-opensource.vercel.app).

## Run locally
Open `index.html` in any browser, or `python3 -m http.server`.

## Deploy
Static site — GitHub Pages (Settings → Pages → deploy from `main`, root)
or Vercel (import repo, no build command).

## Roadmap
- Weeks 1–2: STON.fi Omniston widget + SDK quote integration
- Weeks 3–4: Safety engine + published test cases
- Weeks 5–6: GrantScope TON registry with deadline alerts
- Weeks 7–8: Quote-accuracy tests, docs, open-source release, launch

MIT licence (planned for safety-check code).
