# RitstaR-Algo — Custom Build v1.2

A **non-repainting**, bar-close confirmed trading indicator built with **Pine Script v5** for TradingView. It combines trend, momentum, volatility, and volume analysis into a unified scoring system to generate high-confidence BUY/SELL signals.

## Features

- **Multi-Timeframe Trend Analysis** — Dual EMA crossover system (Fast/Slow/Trend) with higher-timeframe bias confirmation
- **Confluence Scoring Engine** — Scores each bar from 0–6 across six dimensions: trend, structure break, RSI, MACD, volatility, and volume
- **Non-Repainting Signals** — All signals fire only on confirmed bar close; no lookahead bias
- **One-Leg State Machine** — Clean FLAT → LONG/SHORT → FLAT transitions with configurable cooldown to prevent overtrading
- **Auto TP/SL Levels** — ATR-based Take Profit (TP1 & TP2) and Stop Loss lines drawn on entry
- **Real-Time Dashboard** — On-chart table showing trade state, trend bias, momentum, volatility, volume, and bull/bear scores
- **Built-In Alerts** — Pre-configured alert conditions for BUY, SELL, Exit Long, Exit Short, and Any Signal

## Scoring System

Each signal is scored across **6 factors** (1 point each):

| # | Factor | Bull Condition | Bear Condition |
|---|--------|---------------|----------------|
| 1 | **Trend** | Fast EMA > Slow EMA, price > Trend EMA (LTF + HTF aligned) | Fast EMA < Slow EMA, price < Trend EMA |
| 2 | **Structure Break** | Close crosses above 20-bar swing high | Close crosses below 20-bar swing low |
| 3 | **RSI** | RSI > 50 (not overbought) or RSI surge from < 45 to > 50 | RSI < 50 (not oversold) or RSI surge from > 55 to < 50 |
| 4 | **MACD** | MACD > Signal, histogram rising & positive, or bullish cross | MACD < Signal, histogram falling & negative, or bearish cross |
| 5 | **Volatility** | ATR within active range + bullish candle body > 0.4× ATR | ATR within active range + bearish candle body > 0.4× ATR |
| 6 | **Volume** | Volume surge above threshold × average | Volume surge above threshold × average |

A signal fires when the score meets or exceeds the **Min Entry Score** (default: 4/6).

## Settings

### Trend Settings
- **Fast EMA** — Default: 21
- **Slow EMA** — Default: 55
- **Trend EMA** — Default: 200
- **HTF Bias Timeframe** — Default: 60min

### Momentum Settings
- **RSI Length** — Default: 14
- **RSI Overbought / Oversold** — Default: 65 / 35
- **MACD** — Default: 12 / 26 / 9

### Volatility & Volume
- **ATR Length** — Default: 14
- **ATR Multiplier (Signal Gate)** — Default: 1.5
- **Volume Threshold** — Default: 1.3× average
- **Volume MA Length** — Default: 20

### Signal Settings
- **Min Entry Score** — Default: 4 (out of 6)
- **Exit Score Threshold** — Default: 2
- **Cooldown Bars After Exit** — Default: 5

### TP / SL Settings
- **TP1 ATR Multiplier** — Default: 1.5
- **TP2 ATR Multiplier** — Default: 3.0
- **SL ATR Multiplier** — Default: 1.2

## Installation

1. Open [TradingView](https://www.tradingview.com/) and go to **Pine Editor**
2. Copy the contents of `RitstaR-Algo.txt` into the editor
3. Click **Add to Chart**
4. Customize settings via the indicator's settings panel

## Alerts Setup

The indicator includes 5 pre-built alert conditions:

- **BUY Entry** — Triggers on new long signal
- **SELL Entry** — Triggers on new short signal
- **Exit Long** — Triggers when long position should be closed
- **Exit Short** — Triggers when short position should be closed
- **Any Signal** — Triggers on any of the above

To set up: Right-click the indicator on chart → **Add Alert** → Select the desired condition.

## Disclaimer

This indicator is for **educational and informational purposes only**. It does not constitute financial advice. Trading involves significant risk of loss. Always do your own research and consult a qualified financial advisor before making trading decisions.

## License

MIT

---

*Built with Pine Script v5 for TradingView*
