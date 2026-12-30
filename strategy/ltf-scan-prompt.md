# LTF signals: XAUUSD only (every 10 min)

Schedule: every 10 minutes, Europe/London (cron 0,10,20,30,40,50 * * * *). State file: `/workspace/strategy/last-ltf-scan.json`.

Lower-timeframe (1m/2m/5m, intrahour) scan of XAUUSD (gold) ONLY. Hunt both sides of price: BUY and SELL are equally valid when grade B or A criteria are met.

If the trading week has ended, or the market is in the 22:00–23:00 London daily break, or it is a weekend/holiday close: send nothing, switch tasks off, stay offline.

ALERT WHEN LTF CRITERIA ARE MET. The moment a setup meets the full LTF criteria (grade B or A), send the signal straight away.

HOURLY TARGET: aim for 2 SNIPES and 4 SCALPS in every clock hour, in all 4 sessions. GRADE B–A MINIMUM. Never C, never force or invent a sub-B trade. Track per-hour counts in the state file. Hunt actively every run, both directions. If an hour ends short, carry on next hour (no missed-quota messages).

LIVE DATA ONLY. Prices ONLY from the TradingView MC™ watchlist. At the start of each run, check that the latest XAUUSD 1m candle is the current minute and that the chart price matches the watchlist. If stale, reload the TradingView tab only, up to 3 reloads. If still stale, send ONE feed-issue line on that FIRST run. Alert once per outage, then "✅ Feed back" once when it recovers. Daily break, weekends, and holiday closes are not outages.

VOLUME: only MEDIUM (≥1.5x) or HIGH (≥2x) vs the prior ~10 candles counts. Grade B needs at least medium; Grade A needs high.

MAJOR-WICK ALERT (NO EMOJI) when a gold candle at a high/low prints a wick ≥50% of the order-block candle. Once per wick. If it also meets scalp/snipe criteria, send the full signal instead.

LAYOUT RULE: NEVER change the TradingView layout. Read only. Never Save.

TWO SIGNAL TYPES: exhaustion scalp (early, first-push TP, out or BE by :48) and snipe/confirmed (rejection wick closes back inside + 2 other confi, max hold 60 min). No chasing. No speculative limits. Skip 30-min USD high-impact news blackout.

HTF only hourly: check 15m/1h on the :50 run, save htf_bias, reuse.

Read running lessons and the user trade library before every signal.

Only one open scalp and one open snipe at a time. Send each item ONCE. If nothing new, send nothing.

Signal format as in `/workspace/strategy/toka-rules.md`.
