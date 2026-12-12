CRYPTO AI DEMO BOT V1 — ANDROID SETUP

WHAT THIS IS
- A mobile-friendly installable web app (PWA) for educational SPOT paper trading.
- Starting virtual balance: 10,000 USDT.
- 20 preselected USDT pairs.
- Public Binance market data only. No API key, no exchange login, and no real orders.
- Strategy example: 15m candles, EMA 21 + RSI 14, simulated stop loss 2%, take profit 4%.
- Positions and trade history are stored in this browser on this device.

IMPORTANT LIMITATIONS
- This is V1 starter code, not a proven or profitable AI system.
- The strategy is rule-based, not machine-learning AI.
- Public API access may be blocked or rate-limited in some networks/regions.
- A PWA must be hosted over HTTPS to install reliably. Opening index.html directly will show the app, but install/offline features may not work.
- Paper results do not predict real trading results. Keep it demo-only.

HOW TO USE ON ANDROID
1. Upload the contents of this ZIP to a static HTTPS host (for example, a GitHub Pages site or another static hosting provider).
2. Open the HTTPS site in Chrome on Android.
3. Open Chrome menu (three dots) and choose "Install app" or "Add to Home screen" if offered.
4. Open the app, allow internet access, and press "Start Auto Demo".
5. Press "Stop Bot" to stop automatic scanning. "Reset Demo" clears the simulated account.

FILES
- index.html: complete app
- manifest.json: installable app metadata
- sw.js: basic offline shell cache

No private keys or exchange credentials should ever be entered into this V1 app.
