# Trading Chart

A TradingView-style chart system for **Gold (XAUUSD), US100 and S&P 500**, hosted as a
static site on GitHub Pages: https://shammashamza.github.io/trading-chart/

No server, no build step — `index.html` plus `manifest.json` / `icon.svg`.
Chart rendering uses the open-source
[Lightweight Charts](https://github.com/tradingview/lightweight-charts) library via CDN.
This is an independent project, not affiliated with TradingView, Deriv or OANDA.

## Features

- **Live feed (default): Deriv public WebSocket** — tick-by-tick forming candle, no token
  needed. If the stream is unreachable the chart shows an honest
  `FALLBACK · disconnected` state and retries; it never shows fake/delayed data as live.
- **OANDA feed option** — connect with a free OANDA practice (demo) API token for
  XAU_USD / NAS100_USD / SPX500_USD real-time bid/ask, real volume and deeper history.
  Data only; trading stays on Deriv. (API unavailable for OANDA Global Markets/TMS.)
- **Indicators:** EMA 9 thin red + VWAP thin green with no bands by default, volume,
  RSI and MACD toggles. Qatar time (Asia/Qatar), candle-close countdown.
- **Drawing tools:** trendline, ray, horizontal, Fibonacci, rectangle, measure, text —
  saved on your device (localStorage) per market, plus Entry/SL/TP lines with R:R.
- **Bar Replay:** future candles hidden, play/pause/step/speed, paper trading
  ($100, 1% risk), indicators computed only up to the replay point.
- **Strategy Tester:** SMC Sweep + FVG 3R, Trend A/A+, EMA 9/VWAP pullback.
  Net profit, win %, profit factor, max drawdown, equity curve, trades table.
  No lookahead; if SL and TP hit in the same candle, SL is counted first.
  Past results are not a promise of future performance.
- **Connect Deriv broker:** balance, open contracts, multiplier-contract trading panel
  for demo and live accounts, with a red LIVE badge and a REAL MONEY confirmation on
  every order/close. Manual trading only — nothing auto-trades.

## Security

- **No tokens or secrets are in this repo.** API tokens are typed into the page by the
  user, kept only in the browser's `sessionStorage`, and sent only to Deriv/OANDA.
  They are never stored on any server and are wiped on Disconnect / tab close.
- Use Deriv tokens with **Read + Trade** scopes only (never Payments/Admin).
- For OANDA chart data, a free **practice** token is enough.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy (GitHub Pages)

Push these files to the `main` branch of the `trading-chart` repo and enable
**Settings → Pages → Deploy from branch → main / (root)**.
