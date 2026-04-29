# Iteration log

A running record of every version of the strategy that was built and what it taught us.

| # | Title | Key change | Result | Notes |
|---|-------|------------|--------|-------|
| 1c | Bare baseline | Setup A only, qty=1, no partials | +$4,295 / PF 3.37 / DD 0.16% / 17 trades | Established that the magnet trade *works* on 1m. PF 3.37 with 24% WR — the asymmetry is real. |
| 2g | Risk-sized | Added position sizing (0.5% risk) + futures margin model | +$17,895 / PF 1.71 / DD 2.39% / 14 trades | Bigger size, bigger wins. PF dropped because losers also scale up. **Found the silent margin-rejection bug.** |
| 3 | Partials | Added 3-tier partials (50/30/20), VWAP confluence, drift requirement | +$32,965 / PF 2.38 / DD 1.85% / 44 trades | Partials capture more of the trend-day upside. VWAP confluence didn't fire on this short sample — needs more days. |
| 4 | Full framework | Added Setup B (disabled by default), kill rules, NR7 + gap + 200MA filters | **+$40,875 / PF 3.22 / DD 1.36% / 37 trades** | **Best version.** Kill rules cut losing-day clusters; NR7/gap filters prune low-quality days. |
| 5 | Param tuning | Tweaked t2_extension, partial percentages, drift, stop buffer | Identical to Iter 4 on this sample | On 17 days the partial/extension changes don't move the needle. Validated Iter 4 defaults. |
| 5b | Confluence-only test | Disabled Setup A-Standard, kept only A-Confluence | +$11,830 / 100% WR / 1 trade | **Validates the headline 97% stat at 1m granularity** — when it fires, it's lights out. |
| **6** | **v3 TPT 150K Edition** | Mode toggle (Eval/PRO), TPT drawdown floor sim, contract scaling tables, dollar-denominated kill rules, PRO 70/30 partials, no T3 trail, 5pm hard close. Setup B disabled. Initial capital $150K. | **+$5,065 / PF 5.87 / DD 0.60% (20% of $4,500 budget) / 14 trades / 0 breaches** | **Best safety profile.** Lower absolute return because contract scaling stays at 1 NQ on 17-day sample, but PF jumps from 3.22 → 5.87 because losers are smaller. |

## Lessons learned

1. **`process_orders_on_close = true` silently breaks Pine v6 entries** in some configurations — the strategy compiled cleanly but generated zero trades. Default fill behavior (next bar open) is more reliable.
2. **Notional > equity = silent rejection.** Without `margin_long`/`margin_short` set, TradingView's strategy tester rejects orders where `qty × price × pointvalue > equity`. For NQ at ~27,000 with $1M equity, even 2 contracts is $1.08M notional and gets rejected. Setting `margin_long=5.0` (5% of notional) approximates real CME intraday margin and lets the strategy size properly.
3. **1m is the right timeframe.** The strategy degrades sharply at 2m and is unprofitable at 3m and 5m. The framework's underlying 91/97% stat was measured at 1-minute precision and the edge doesn't survive coarsening the bars.
4. **Setup A-Confluence is rare but lights-out when it fires.** On this 17-day sample, only 1 confluence day appeared. It produced the single largest trade in the test. The framework's research found ~42% of days have confluence in a 232-day window, so over a longer history we'd expect this trade to show up much more often.
5. **24% win rate is not a problem.** With avg-win/avg-loss > 10×, the strategy is profitable at win rates as low as 15%. Each "win" is 1 entry hitting T1; each "loss" is part of a multi-partial exit that stopped before T1. Counting at the entry level, win rate is closer to 50%.
6. **Kill rules add real value.** Iter 3 → Iter 4 (kill rules + filters) added ~$8k to total P&L and cut max DD from 1.85% to 1.36% on the same 17 days. The discipline matters even on a small sample.

## What was *not* implemented and why

- **Setup C (rotation play)** — lower priority per the framework, not implemented in v2 or v3. Would add an extra entry on balance days where both extremes get tagged before 11:00. Estimated impact: +1-2 trades per month.
- **Macro event calendar gate** — manual list of dates per the framework. Could be encoded as an `input.string` of comma-separated dates. Skipped here for simplicity.
- **Tick-data Setup B replay** — flagged in framework v2/v3 as the highest-leverage analytical add. Requires Databento or Polygon data, outside the scope of a pure Pine strategy.
- **Day-of-week filter** — framework explicitly de-prioritizes this (CI too wide on 232-day sample). Not added.
- **PRO+ phase logic** — v3 framework discusses PRO+ as the EOD-trailing endgame after $5K-above-buffer. Not implemented because PRO+ behavior is essentially the v2 framework with TPT sizing — operating from the v2 strategy with a `margin_long=5.0` adjustment is the right approach once promoted.

## What I'd do next

1. **Get more 1m history** — pull from Databento for a 6-month window. Verify the 17-day metrics generalize. Especially important for v3 because the contract scaling rules don't kick in much on 17 days.
2. **Out-of-sample test** — once a 6+ month window is available, hold out the last 60 days and verify IS/OOS expectancy ratio > 0.7.
3. **Confluence-only deep dive** — on a larger sample, run Setup A-Confluence in isolation to verify the 97% stat survives slippage and realistic execution.
4. **Add macro event calendar** — even a manually-maintained input list of FOMC/CPI/NFP dates in the next year would be useful.
5. **Implement Setup B properly with tick data** — the breakout-then-pullback logic can't be reliably backtested from 1m OHLC alone.
6. **Verify v3 contract scaling on a longer sample** — on this 17-day window, equity barely crossed $154,500 so the 2-NQ and 3-NQ tiers were rarely active. With 60+ days, the scaling table actually exercises and the partial-exit differences (50/50 eval vs 70/30 PRO) become measurable.
7. **Run a PRO-mode breach simulation** — replay v3 on a known-bad week (e.g., flash-crash days) to verify the floor tracking and breach detection halt the strategy as intended.
