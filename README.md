# ChainLive – Live Bitcoin screen powered by the CoinMarketCap API

Solo project for the **Build with CMC: API Hackathon (Round 2)**, by Rock ([@rockmonde229](https://x.com/rockmonde229)), Benin.

**Live demo:** https://chainlive.github.io/chainlive/
On first load the page asks for your own CoinMarketCap API key. It is stored only in your browser and is never committed to this repository.

## What it is
A broadcast-style market screen (16:9) made to be streamed: Bitcoin price and chart in the center, a Fear & Greed gauge, and a scrolling ticker at the bottom. It also adapts to phone screens.

## What makes it different
- **Plain-language summary in French**, generated from live API data (BTC moves, altcoin breadth, dominance, sentiment).
- **Market shock alert**: the whole screen flashes when BTC moves 0.5% or more within 5 minutes (a test button is included for demos).
- **Price in CFA francs (FCFA)**, useful for francophone Africa.
- **Fear & Greed gauge** using the CMC index, with the source labelled.
- **Ticker**: BTC, ETH, SOL, BNB, XRP, BTC dominance, sentiment, plus an editable list of manual announcements (e.g. CPI releases).

## CoinMarketCap API endpoints used
| Endpoint | Used for | Refresh |
|---|---|---|
| `/v2/cryptocurrency/quotes/latest` | Prices and 1h/24h/7d changes (BTC, ETH, SOL, BNB, XRP) in USD; BTC in EUR | 60 s / 5 min |
| `/v2/cryptocurrency/quotes/historical` | Chart history (5-min points over 24 h, hourly over 7 d) | 5 min |
| `/v1/global-metrics/quotes/latest` | BTC dominance | 5 min |
| `/v3/fear-and-greed/latest` | Fear & Greed index | 5 min |

All calls are real and made directly from the browser (see `cmc()`, `tick()` and `loadHist()` in `index.html`). No mock data.

## What the API made possible
One API gave prices, history, dominance and sentiment, so a full market screen runs as a single static HTML file. Browser calls worked without any proxy.

## Friction I hit
- `convert=XOF` is rejected (HTTP 400). Workaround: BTC price in EUR times the fixed CFA parity (1 EUR = 655.957 FCFA).
- Data refreshes about once a minute, so no per-second ticks. I did not use the WebSocket.
- No news endpoint: the ticker shows market data and manual announcements.
- The CMC Fear & Greed index differs from other indices (e.g. Alternative.me), so the source is shown on screen.

## Run it
Open the page, paste your API key. No server and no build step. Never commit your key.

## Résumé en français
ChainLive est un écran de marché Bitcoin en direct, conçu pour être diffusé : prix, courbe, phrase d'explication en français, alerte de choc de marché, prix en FCFA, jauge peur/avidité et bandeau défilant. Tout repose sur l'API CoinMarketCap, sans serveur.
