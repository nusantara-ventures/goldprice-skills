---
name: gold-historical-charting
description: Pull historical gold (or silver/copper) OHLC bars from goldprice.dev and build a price chart or backtest — knowing the per-tier history window (Free 30 days, Basic 1 year, Pro full back to 1996). Use when building a gold price chart, a historical series view, or a backtest against daily OHLC.
---

# goldprice.dev — historical + charting

Daily OHLC history for one symbol. A **30-day chart works on the Free tier** (free key, no card).

## Pull the series

```bash
curl -H "Authorization: Bearer ga_live_..." \
  "https://api.goldprice.dev/v1/prices/history?symbol=XAU-USD-SPOT&from=2026-01-01&to=2026-04-21&interval=1d"
```

Returns aggregated daily OHLC. MCP equivalent: `get_historical(symbol, from_date, to_date, limit)`.

## History depth is capped by tier — design for it

| Tier | Window | Notes |
|---|---|---|
| Free | last 30 days | enough to prove a chart |
| Basic ($10) | last 1 year (rolling) | |
| Pro ($30) | full | XAU **daily to 1996** (30 years); intraday bars from 2006 |

Request a range wider than your tier allows and you get only the permitted window back — clamp your `from` to the tier, or catch the short series and prompt an upgrade.

## Building the chart

The API returns **JSON OHLC** — there is no server-side CSV/download endpoint. Fetch the series, hand the array to your chart library (Recharts, Chart.js, lightweight-charts, etc.), and derive CSV client-side if you need an export.

```
[{ "date": "2026-01-02", "open": …, "high": …, "low": …, "close": … }, …]
```

## When to upgrade

Deeper than 30 days → Basic (1yr) or Pro (30yr). Silver/copper history (`XAG-USD-SPOT`, `HG-USD-FUTURES`) → Pro. Backtesting across decades → Pro's full 1996+ daily.
