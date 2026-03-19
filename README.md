# 🟢 CryptoTerminal — Real-Time Financial Dashboard

A professional Bloomberg-terminal-style crypto dashboard built with React. Based on your real-time financial analysis notebook.

---

## 🚀 Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Start development server
npm start

# Opens at http://localhost:3000
```

---

## 📊 Features

| Feature | Description |
|---|---|
| **Live Candlestick Chart** | TradingView Lightweight Charts — real OHLCV from Binance |
| **Technical Indicators** | SMA 20, EMA 20, EMA 50, Bollinger Bands (toggleable overlays) |
| **RSI Panel** | RSI-14 with overbought/oversold zones + signal badge |
| **MACD Panel** | MACD line, Signal line, Histogram — buy/sell divergence |
| **Bollinger Bands** | Price vs upper/lower bands visualized |
| **Live Ticker** | BTC, ETH, BNB, SOL, XRP — updates every 5s from Binance REST |
| **WebSocket Stream** | Binance aggTrade stream — tick-level live price |
| **Market Overview** | CoinGecko top-20 coins by market cap with 7d sparklines |
| **Fear & Greed Index** | Gauge + 7-day history from Alternative.me |
| **Recent Trades** | Live order flow — buy/sell color coded |
| **Price Alerts** | Set above/below alerts — triggers from live price |
| **Symbol Switcher** | BTC, ETH, BNB, SOL, XRP, ADA, DOGE |

---

## 🌐 APIs Used

| Source | Endpoint | Auth |
|---|---|---|
| **Binance REST** | `/api/v3/klines`, `/ticker/24hr`, `/trades` | None (free) |
| **Binance WebSocket** | `wss://stream.binance.com:9443/ws/{symbol}@aggTrade` | None (free) |
| **CoinGecko** | `/coins/markets`, `/global` | None (free) |
| **Alternative.me** | `/fng/` (Fear & Greed Index) | None (free) |

> ⚠️ **Note:** Binance may be geo-restricted in some regions (India, US). Use a VPN or proxy if needed. CoinGecko and Fear & Greed work globally.

---

## 🧮 Technical Indicators (computed client-side)

All indicators are computed from OHLCV data — no external indicator APIs needed:

- **SMA** — Simple Moving Average (period: 20)
- **EMA** — Exponential Moving Average (periods: 20, 50)
- **RSI** — Relative Strength Index (period: 14)
- **MACD** — Moving Average Convergence Divergence (12, 26, 9)
- **Bollinger Bands** — 20-period SMA ± 2σ

---

## 📁 Project Structure

```
src/
├── services/
│   └── api.js              # All API calls + indicator math
├── hooks/
│   └── useMarketData.js    # React hooks (WebSocket, chart data, etc.)
├── components/
│   ├── Header.jsx          # Top bar with live ticker
│   ├── CandlestickChart.jsx # Main chart (lightweight-charts)
│   ├── IndicatorsPanel.jsx  # RSI / MACD / BB tabs
│   ├── MarketOverview.jsx   # CoinGecko top coins table
│   └── SidePanels.jsx      # Fear & Greed, Trades, Alerts
└── App.jsx                 # Layout and state
```

---

## ⚙️ Customization

**Change default symbol:**
```js
// App.jsx
const [symbol, setSymbol] = useState('ETHUSDT');
```

**Add more symbols to the picker:**
```js
// App.jsx
const POPULAR = ['BTCUSDT', 'ETHUSDT', 'LINKUSDT', ...];
```

**Change chart interval:**
```js
// Use interval buttons in the chart toolbar: 1m, 5m, 15m, 1h, 4h, 1d
```

**Add indicator periods:**
```js
// services/api.js — adjust calcSMA, calcEMA, calcRSI params
```

---

## 🛠 Tech Stack

- **React 18** — UI framework
- **lightweight-charts 4** — TradingView candlestick engine
- **Recharts** — RSI / MACD / Bollinger charts
- **Lucide React** — Icons
- **date-fns** — Date formatting

---

## 📌 Requirements

- Node.js 16+
- npm or yarn
- Internet connection (for live API data)
