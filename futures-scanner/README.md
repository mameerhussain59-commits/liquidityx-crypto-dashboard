# PerpScope Futures Scanner

Mobile-friendly signals-only dashboard for public USDT perpetual market data.

## Markets
- Binance USD-M Futures
- Bybit Linear USDT Perpetuals
- OKX USDT Swaps

## Method
- 15-minute candles; excludes the currently forming candle.
- Separate LONG and SHORT heuristic scores (0-100).
- EMA20/EMA50, RSI14, momentum, relative quote volume, 20-candle breakout/breakdown, funding and OI change when available.
- Volatility-based stop and target references; not executable orders.
- BTC, ETH and stablecoins excluded from altcoin signal lists.
- 60-second refresh, venue filter, search and sorting.

## Data limitations
Uses unauthenticated public exchange REST APIs in the browser. No API keys, account connection, user data, or order placement. Public APIs may rate-limit, change, or be blocked by network/CORS policy. Missing feeds are shown as errors; no demo data is substituted. Open-interest history availability differs by venue.

## Deploy
GitHub Actions workflow at .github/workflows/deploy-perpscope.yml publishes futures-scanner/ to GitHub Pages. In repository Settings > Pages, select GitHub Actions as the build and deployment source if Pages has not previously been configured.
