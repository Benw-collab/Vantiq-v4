# VANTIQ V4

**Understand the market. Master your strategy.**

Educational market simulator and strategy lab. Not a broker. Not investment advice. No real money.

## What's new in V4

- **Rebranded** to VANTIQ with modern icon incorporating the letter V
- **Live market focus** — crypto ticker (Coinbase public feed) starts connected by default when a crypto pair is selected
- **Intraday timeframes**: 1m · 5m · 15m · 1h · 4h (plus classic 1D / 1W / 1M / 3M / 1Y)
- **Chart annotations** — right-click (or long-press / double-tap on mobile) to open a context menu:
  - Marker lines
  - Auto-buy / Auto-sell (protective) lines
  - Range lines & zones
- **Multi-timeframe workspace** — optional split view showing several charts at once (desktop & full-screen mobile)
- **Academy upgrades**:
  - Visual demos that animate the concepts being taught
  - Full multi-question quizzes per topic
  - Interactive visualizations tied to quiz feedback

## Run locally

```bash
# quick preview
open index.html

# recommended for PWA + offline
npx serve .
# or
python -m http.server 8080
```

## GitHub Pages

1. Push these files to a repo root (or `/docs`).
2. Enable **Pages** from the main branch.
3. Open the HTTPS URL; optionally Install as an app.

## Files

| File | Purpose |
|------|---------|
| `index.html` | Full app |
| `manifest.webmanifest` | PWA |
| `sw.js` | Offline shell |
| `icon.svg` | Modern V icon |
| `README.md` | This file |

## Data limits

- Default prices are **synthetic** (especially for stocks/ETFs/forex and longer ranges).
- Crypto can use Coinbase’s public ticker WebSocket (live).
- Stocks/ETFs/forex need a secure backend for real quotes. Never put private API keys in a public frontend.

## Disclaimer

VANTIQ is for education only. Illustrative returns and paper P/L are not evidence you will profit in live markets. Do your own research and consider professional advice for real money decisions.
