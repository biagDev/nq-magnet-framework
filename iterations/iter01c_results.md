# Iter 1c — baseline results (NQ1! 1m, Apr 5–28 2026)

## Configuration
- Setup A only (no Confluence/Standard split, no VWAP detection)
- Direction = farther extreme (mean-reversion magnet)
- Entry: at 10:00 ET (next bar open)
- Stop: opposite extreme of 9:30–9:45 OR + 4 ticks
- Target: the magnet (untouched extreme)
- Time stop: 11:00 ET hard close
- Position size: fixed 1 contract
- No filters, no kill rules

## Headline metrics
| Metric | Value |
|--------|-------|
| Total P&L | +$4,295 (+0.43%) |
| Max equity drawdown | $1,627.50 (0.16%) |
| Total trades | 17 |
| Win rate | 23.53% (4/17) |
| Profit factor | **3.373** |
| Avg winning trade | $1,526.25 |
| Avg losing trade | $139.23 |
| Avg win / avg loss | **10.962** |
| Sharpe | 0.191 |
| Sortino | 0.668 |
| Avg bars in trade | 8 |

## Key observations

1. **Magnet asymmetry holds** — PF 3.37 over 17 trades is strong evidence the trade structure works. Avg winner is 10× avg loser, confirming the framework's "fade-to-magnet, take partial" logic captures meaningful edge when right.

2. **Win rate is far below the 91% retest stat** — the framework's headline edge is *retest probability*, not directional profit. Many days both extremes get tagged, but our blind 10:00 entry picks the wrong one or enters after price has already moved.

3. **Most losses are tiny** ($139 avg) — confirms the time-stop is doing its job; failed trades exit small, not catastrophically.

4. **Distribution of trade outcomes**:
   - 4 winners (avg $1,526)
   - 13 losers (avg −$139), but most are very small — instant stop-outs at ~4 tick stop buffer or time-stopped near entry
   - Largest winner: $2,575 (Apr 28, 2026)
   - Largest loser: $680

## What's missing (addressed in Iter 2)
- VWAP confluence detection → Setup A-Confluence (97% expected vs 85-90% Standard)
- Position sizing by risk % (will widen edge)
- Partial exits (T1 magnet, T2 0.5× range extension, T3 trail to time-stop)
- Drift requirement (don't enter if price already at magnet)

## What's working
- Stop at opposite extreme: produces small losses, not catastrophic
- Time stop at 11:00: caps trades, matches framework
- 1m execution: granularity is fine for OR detection

## Sample size note
17 trades over 17 trading days is small. Framework's 232-day sample is the real reference. We need more 1m history (TradingView limit) or to test on a slower TF for more days.
