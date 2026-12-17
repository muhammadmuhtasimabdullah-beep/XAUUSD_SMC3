# Gold SMC AI Pro (Android)

A manual-signal Android app for XAU/USD. It displays a live indicative quote, M5/M15/H1 candles, and a transparent rule-based technical analysis panel.

## Data source
- Public Biquote REST feed: `https://biquote.io/api`
- No API key or signup is required for public read endpoints.
- Quote: `/XAUUSD?allowStale=false`
- Candles: `/XAUUSD/ohlc?interval=5m&limit=220` (also 15m and 1h)
- The feed may differ from Exness quotes, spread, and execution prices.

## Build APK with GitHub (Android phone is enough)
1. Create a new GitHub repository.
2. Upload all files and folders from this project (keep `.github/workflows/build-apk.yml`).
3. Open the repository's **Actions** tab.
4. Select **Build Android APK** → **Run workflow**.
5. When it finishes, open the run and download the **Gold-SMC-AI-Pro-debug-apk** artifact.
6. Extract the ZIP on Android and install `app-debug.apk`. Allow installation from that source if Android asks.

## Build locally
Requires JDK 17 and Android SDK 35. Run `gradle assembleDebug`.

## Current analysis logic
EMA20/EMA50 direction, RSI(14), ATR(14), 24-bar swing break / sweep checks, M5 candle confirmation and M15 directional alignment. The displayed signal is a rules-based technical setup, not a machine-learning model or guaranteed prediction. It intentionally returns WAIT when confirmations are insufficient. The example SL/TP levels are volatility-derived technical estimates; check broker contract size and risk before trading.

## Limitations
- Not connected to an Exness account; it does not place or manage trades.
- Public feed availability, source broker, latency and quote freshness are outside this app's control.
- The current first version does not yet include push alerts, news sentiment, a full OB/FVG drawing engine, or historical backtesting.
