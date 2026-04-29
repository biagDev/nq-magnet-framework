# Design notes — Pine v6 implementation of v2 framework

## Goal
Translate every layer of `reference/v2_NQ_Magnet_Framework.md` into Pine v6 such that:
- Every framework parameter is an input (no magic numbers)
- Each setup (A-Confluence, A-Standard, B, C) can be enabled/disabled independently
- Kill rules and time stops are mechanical, not discretionary
- Default values match the framework defaults so out-of-the-box backtests test the *framework*, not a custom variant

## Key implementation decisions

### Session anchoring (NY cash session)
All time gates use `chart.timezone` + explicit ET hours. The framework specifies 9:30–11:00 ET. We use:
- `session_start = 9:30 ET`
- `or_close = 9:45 ET` (5×3m = 15min, 15×1m, etc — relies on bar close at 9:44/9:45)
- `setup_arm_time = 10:00 ET` (when VWAP confluence is evaluated)
- `time_stop = 11:00 ET`

Detection uses `hour(time, "America/New_York")` and `minute(...)` rather than session strings to avoid DST pitfalls.

### Opening range capture
Capture `OR_H`, `OR_L`, `OR_M`, body color, and "wide-body" flag (body > 0.6 × range) at 9:45 ET on whichever timeframe is in play. On 1m/2m/3m/5m we capture the *first 15 minutes* of the cash session as a single rolling tracker — `OR_H = high(9:30..9:45)`, `OR_L = low(9:30..9:45)`, body color from the *9:30 candle on the 1-minute resolution* (computed via `request.security` to keep semantics stable across host TFs).

### VWAP confluence
Session VWAP is `ta.vwap` resetting at session start. At 10:00 ET we snapshot VWAP and test:
- `confluence_high = abs(OR_H - vwap_at_10) <= 0.001 * vwap_at_10` (0.1%)
- `confluence_low  = abs(OR_L - vwap_at_10) <= 0.001 * vwap_at_10`

### Setup classification
At 10:00 ET (or earliest evaluation bar after that) we set:
- `setup_a_active`: untouched extreme exists AND we have not been stopped/killed
- `setup_a_confluence`: setup_a_active AND confluence on the *untouched* extreme
- `setup_a_standard`: setup_a_active AND not confluence
- `setup_b_long_active`: wide-body green 9:30 AND above-200MA AND VWAP ≤ OR_H (long-only)
- `setup_b_short_active`: wide-body red 9:30 AND below-200MA AND VWAP ≥ OR_L
- `setup_c_active`: both extremes already tagged before 11:00 (rotation play)

Setups are mutually exclusive priority-wise: A-Confluence > A-Standard > B > C.

### Entry triggers
Per Layer 3:
- **Setup A**: wait for momentum stall *away from* the magnet, enter on reversal candle in magnet direction. Practical Pine encoding: after price moved away from magnet by ≥ `entry_pull_atr * ATR(14)`, enter on the first close back toward the magnet that closes through a short EMA (3-5 bar). For Setup A-Confluence specifically, simply enter on the first 1m close in the magnet direction after 10:00.
- **Setup B**: 1m close beyond OR_H (or below OR_L) by ≥ 2 ticks with body ≥ 60% of range, then *wait* for pullback to within 1-2 ticks of the broken level, enter on rejection candle.
- **Setup C**: fade OR_H short to OR_M, fade OR_L long to OR_M (max 2 attempts).

### Stops
- **Setup A**: opposite extreme of the 9:30 candle + 4-tick buffer
- **Setup B**: below the retest swing low + 4-tick buffer (or above for shorts)
- **Setup C**: outside broken extreme by `range × 0.25`

### Targets / partials (Layer 4)
For Setup A-Confluence:
- T1 (50% off): the magnet (untouched extreme)
- T2 (30% off): 0.5 × range past magnet
- T3 (20% trail): time-stop at 11:00 ET

For Setup B:
- T1 (50%): 1R favorable
- T2 (30%): 1.2 × 9:30 range past broken extreme
- T3 (20%): time-stop at 11:00 ET (HARD)

For Setup C:
- T: opposite extreme or OR_M

### Position sizing
Pine `strategy()` `default_qty_type = strategy.percent_of_equity` is the cleanest default. We expose:
- `risk_pct_a_conf = 1.0`
- `risk_pct_a_std = 0.5`
- `risk_pct_b = 0.25`
- `risk_pct_c = 0.25`

But Pine's `strategy.entry` doesn't natively size by stop distance, so we compute:
```
qty = floor((account_equity * risk_pct / 100) / (stop_distance_in_$_per_contract))
```
where `stop_distance_in_$_per_contract = stop_distance_points * 20` (NQ point value $20).

### Kill rules (Layer 6)
- 2 consecutive losses → halt for the day
- 1 full R loss before 10:00 → halt
- Daily P&L ≤ −2R → halt
- NR7 day + wide-range 9:30 → halt
- Macro event in 9:30–11:00 window → manual gate (calendar input)

### Filters (Layer 0)
- 200MA daily filter for Setup B only (Setup A explicitly does NOT use it per v2)
- NR7 detector: yesterday's range narrowest of last 7 days → expansion expected, opening range unstable
- Overnight gap detector: |open - prior close| > 0.5% × prior close → skip
- Macro gate: user-supplied date list of FOMC/CPI/NFP days

## Pine v6 specifics
- Use `strategy()` declaration with `process_orders_on_close = true` for cleaner backtests on bar close logic
- Use `calc_on_every_tick = false` to keep deterministic behavior on the 1m chart
- All time logic uses `time(timeframe.period, "0930-1100", "America/New_York")` patterns
- All higher-timeframe lookups (200MA daily) via `request.security(syminfo.tickerid, "D", ...)` with `lookahead_off`
- Visual debugging: plot OR_H, OR_L, VWAP, magnet flags, kill-rule status

## Backtest plan
1. **Iteration 1**: bare bones — Setup A only (Confluence + Standard merged, no fancy entry trigger), 1m chart, default sizing
2. **Iteration 2**: split A-Confluence vs A-Standard, add VWAP confluence detection, verify confluence days behave better
3. **Iteration 3**: add Setup B (retest) — measure how often it triggers, what its expectancy is
4. **Iteration 4**: add Setup C and full kill-rule logic
5. **Iteration 5**: add 200MA filter, NR7 filter, gap filter
6. **Iteration 6+**: parameter tuning — entry trigger sensitivity, partial percentages, stop buffer
7. **Final**: sweep across 1m / 2m / 3m / 5m, pick the timeframe with the best expectancy that still has ≥ 30 trades / sample
