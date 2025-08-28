
# News Scalp Bot (Finnhub-powered)

Finds U.S. stocks priced **$2–$20** that are:
- **Up ≥ 10%** today
- Have **relative volume ≥ 5×** (approximation vs. 10‑day avg volume, time-adjusted)
- Have a **recent news catalyst** (last 120 minutes)

Designed for fast scalp discovery (pre, regular, post). Prints: ticker, price, %chg, rVol, headline, targets.

## Quick Start
1. Your Finnhub API key is read from `.env` (already included in this zip).
2. Install deps:
   ```bash
   pip install -r requirements.txt
   ```
3. Run:
   ```bash
   python bot.py
   ```

## Notes
- Relative volume is approximated as:
  ```
  rVol ≈ today_volume / max(1, 10_day_avg_volume * session_progress)
  ```
  where `session_progress` is fraction of the regular session elapsed (0.0–1.0). In pre/post hours we set `session_progress=0.2` as a conservative divisor.
- Free API tiers have rate limits; adjust SCAN_BATCH and SLEEP_SECONDS in `config.py`.
- Universe: pulls **all US symbols** once and caches to `data/symbols_us.json`, then filters by price/percent change in the current scan.
