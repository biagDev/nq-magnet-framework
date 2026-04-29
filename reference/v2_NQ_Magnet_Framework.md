# The NQ Opening-Range Magnet Framework — v2

A systematic intraday framework for NQ futures, built on the verified statistics in `biagDev/data-collection`, the conditional probability analyses commissioned after v1, and grounded in Auction Market Theory, Initial Balance methodology, and quantitative position-sizing.

> Reminder: This is a research framework, not financial advice. The numbers below are historical backtest statistics from a 232-day sample (and a 27-year sample for daily patterns) — past behavior does not guarantee future results.

---

## What changed from v1

Five concrete revisions, all driven by the conditional analyses:

1. **VWAP confluence is now the Tier 1 filter for Setup A.** 97% retest with confluence vs 85% without — an 11pp swing, the strongest filter in the entire repo.
2. **200MA is demoted from "framework-wide regime filter" to "Setup B only."** The new conditional analysis showed 200MA barely affects retest probability (90% vs 89%). It still matters for drift signals, but the magnet doesn't care.
3. **Setup B has been rebuilt from scratch.** The original "buy the breakout" version had average final R of −0.12 — i.e., it loses money with a realistic 1R stop. The MFE/MAE asymmetry (1.07R favorable vs 1.33R adverse) and "0 winners had no drawdown" stat tell us the path is structurally hostile to breakout entries. New Setup B is a retest entry with a time stop.
4. **Position sizing is revised upward for Setup A and downward for Setup B.** Setup A's magnet stat is *more* reliable than v1 assumed when VWAP confluence applies. Setup B is a hypothesis until tick data validates path order.
5. **Tick data is now an explicit prerequisite for full Setup B deployment.** All MFE/MAE-based reasoning has hidden path-order assumptions that 1m OHLC cannot resolve. Acknowledged and flagged.

---

## 1. Updated stat tier ranking

### Tier 1 — The Anchors (audited high confidence + actionable)

| Edge | Stat | Notes |
|------|------|-------|
| **VWAP confluence (9:30 hi/lo within 0.1% of session VWAP at 10:00) → retest by 10:00** | **96.91%** (n=97) | Strongest filter in the repo. +6.78pp over baseline. |
| **9am-1h candle retested by 11:00 ET** | **91%** | Holds across regimes |
| **9:30-9:45 candle retest within first 15min of forward window** | **91.03%** | Time-to-retest stat |
| **9am-1h candle retested by 10:45 ET** | **88%** | Tier 1 if you can wait 75 min |
| **NR7 next-day range expansion** | **84%** | Use as a NO-trade filter, not an entry signal |
| **6am-4h candle retested by 11:00 ET** | **81%** | Confluence layer |

### Tier 2 — Direction Filters (Setup B candidates only)

| Edge | Stat | Notes |
|------|------|-------|
| **9am-1h retest by 10:30 ET** | **78%** | |
| **Wide-body 9:30 → retest by 10:00** | **93.14%** (n=102) | +3.01pp; modest filter, useful as confluence |
| **Wide-body green 9:30 + high retested → close green** | **77%** | **Headline-only — does NOT survive 1R stop** |
| **Average follow-through past the retested high** | **1.2× range** | Average; distribution is wide |

### Tier 3 — Regime / Filter (Setup B only, not framework-wide)

- **200MA daily regime** — affects drift signals (`daily-patterns-v2`), does NOT affect magnet retest probability. Use for Setup B continuation logic, ignore for Setup A.

### Tier 4 — Diagnostics (Setup B reality check)

| Metric | Value | Implication |
|--------|-------|-------------|
| Setup B avg final R held to close | **−0.12R** | Not profitable as breakout entry |
| Stopped out at 1R MAE | 43.59% | Almost half stop out |
| Avg MFE | 1.07R | |
| Avg MAE | **1.33R** | Adverse excursion exceeds favorable on average |
| Winners with zero drawdown | **0%** | Every winner pulls back first |
| MFE reaches 0.5R | 82% | But path order unverified |
| MFE reaches 1R | 46% | |

This is what "probability ≠ profitability" looks like in numbers. The path is hostile to symmetric stops.

### Things explicitly de-prioritized

- **Per-day-of-week splits.** ±10pp 95% CI per DOW — directionally useful, not decision-grade.
- **Below-200MA conditional retest (89%, n=18).** Sample too small. Treat as "consistent with no effect" rather than a real finding.
- **Regime-change-day retest (75%, n=4).** Anecdotal. Avoid trading on regime-change days regardless.

---

## 2. Trading ideologies — unchanged but with one addition

The v1 synthesis still holds: AMT (Steidlmayer) + Wyckoff + systematic mean-reversion + momentum. What v2 adds is the **VWAP-as-fair-value lens**: VWAP is the institutional fair-value reference, and your data now shows that when an auction reference (the 9:30 extreme) coincides with the institutional reference (VWAP) at the same price, the magnet effect intensifies measurably. This is consistent with how anchored-VWAP traders and systematic mean-reversion books treat VWAP — as the price the day's flow agrees on. When two independent fair-value references stack, the gravitational pull of that level compounds.

The 200MA finding is also a clarification of the literature, not a contradiction. Mean-reversion within a session and trend continuation across sessions are different mechanisms. The same 232 days that show 90/89% retest regardless of regime show very different drift behavior across regimes. Both are true.

---

## 3. The framework — v2

### Layer 0 — Pre-market checks (before 9:30 ET)

1. **Daily 200MA position.** Note above/below. Used only for Setup B sizing.
2. **NR7?** If yesterday's range was the narrowest of the last 7 days → 84% expansion probability today. **Do not fade the opening range.** Setup A and B both at reduced size, or skip.
3. **Overnight gap?** Per repo: large gaps don't fill. If gap > 0.5% of price, the magnet stat may not apply within the cash session. Skip the day or wait for VWAP confluence to develop.
4. **Macro events 9:30–11:00?** Skip. Stats were collected on regular sessions.

### Layer 1 — Capture the opening range (9:30–9:45 ET)

Mark on the 1-minute chart:
- 9:30 candle high (`OR_H`)
- 9:30 candle low (`OR_L`)
- 9:30 candle midpoint (`OR_M`)
- 9:30 body color and width (wide if body > 0.6 × range)

At 10:00, confirm session VWAP and check **VWAP confluence**:
- Is `OR_H` within 0.1% of VWAP at 10:00? → Confluence-high day
- Is `OR_L` within 0.1% of VWAP at 10:00? → Confluence-low day
- Neither? → Standard day (lower-confidence magnet)
- Both? → Rare; treat as standard

### Layer 2 — Setup classification

**Setup A — Magnet Fade (mean-reversion to the untouched extreme).**
The dominant trade in the framework. Identify the untouched extreme of the 9:30 candle. Bias is for price to tag it.

- **Setup A-Confluence**: VWAP sits within 0.1% of the untouched extreme. **97% historical retest probability.** Highest-conviction trade in the framework.
- **Setup A-Standard**: No VWAP confluence at the untouched extreme. ~85-90% historical retest. Trade with reduced size.

**Setup B — Retest Continuation (rebuilt).**
Triggered only after `OR_H` (or `OR_L`) has been broken with a 1m body close and price has *pulled back* to the broken level. Entry is on the retest, not on the breakout.

Required conditions:
- Wide-body 9:30 in the breakout direction (+3pp filter)
- Above 200MA for long Setup B; below 200MA for short Setup B (drift filter)
- VWAP on the same side of `OR_H` as the trade (long: VWAP ≤ OR_H; short: VWAP ≥ OR_L)
- Time of entry between 9:45 and 10:45

**Setup C — Two-Sided Rotation (balance day).**
Both extremes get tagged before 11:00 (per `extended-stats` "both" partition). Rotational play between `OR_H` and `OR_L` with `OR_M` as magnet. Lowest size, lowest priority. Skip if VWAP is outside the range.

**Setup D — No Trade.**
- NR7 day (84% expansion probability — opening range is unstable)
- Large overnight gap
- Macro event in the 9:30–11:00 window
- Both extremes tagged before 9:45 (auction is too active to read)
- After 2 losses in the session
- Day is not a confluence day AND it's already past 10:30 without a clean setup

### Layer 3 — Entry triggers

**Setup A entry:**
- Wait for price to push *away* from the magnet
- Look for a momentum stall on the 30-second chart (two consecutive failed closes against the magnet direction at a lower-timeframe S/R or VWAP)
- Enter on the reversal candle confirmation in the magnet direction
- For Setup A-Confluence specifically: the trade is so high-probability you can take a wider entry tolerance — even without perfect 30s confirmation, a 1m close in the magnet direction is sufficient

**Setup B entry (rebuilt):**
- Step 1: Wait for a 1m close beyond `OR_H` (or `OR_L`) by ≥ 2 NQ ticks with body ≥ 60% of candle range
- Step 2: **Do not enter on the breakout.** The data says 0% of winners avoided drawdown — if you enter here, you eat the drawdown.
- Step 3: Wait for price to pull back to within 1-2 ticks of `OR_H` (the broken level)
- Step 4: Enter on the rejection candle (bullish for longs) at the retest
- Step 5: Stop is below the retest swing low, not at `OR_M`. Typical risk = 4-10 NQ points.

If price never retraces to `OR_H` and runs away, the trade is missed. That is correct behavior — chasing breakouts is the failure mode the data is screaming about.

### Layer 4 — Stops, targets, scaling

**Setup A — Confluence**
- Stop: opposite extreme of the 9:30 candle + 4-tick buffer
- T1 (50% off): the magnet (untouched extreme). At 97% probability, this is the trade's reason for being.
- T2 (30% off): 0.5× range past the magnet
- T3 (20% trail): time-stop at 11:00 ET

**Setup A — Standard (no VWAP confluence)**
- Same structure but reduce size 30-50%
- Same stop and target placement
- Skip entirely if you've already taken a Setup A-Confluence trade

**Setup B — Retest entry**
- Stop: below the retest swing low (or above for shorts) + 4-tick buffer. Typical risk 4-10 points.
- T1 (50% off): 1R favorable. Per the MFE distribution, 46% of (old version) trades reached 1R; with a retest entry, the path bias should improve this materially.
- T2 (30% off): 1.2× the 9:30 range past the broken extreme (the original follow-through stat)
- T3 (20% off): **TIME STOP AT 11:00 ET.** This is the single most important rule for Setup B. The 91% retest probability has fully resolved by 11:00. Holding past it is trading on faith, not on the documented edge.

**Setup C — Rotation**
- Stop: outside the broken extreme by `range × 0.25` (theme #3 says mean MAE ≈ 37.5%, so the stop sits inside the typical excursion)
- T: opposite extreme or `OR_M`
- Two attempts per session max

### Layer 5 — Position sizing (revised)

Using the new conditional retest stats:

**Setup A-Confluence (W ≈ 0.97):**
- Even at full Kelly with R=1: `f* = 0.97 − 0.03 = 0.94` → still mathematically reckless to size at full Kelly
- Practical sizing: **risk 1.0–1.5% of account per trade**. This is the largest sizing in the framework because it's the most reliable setup.

**Setup A-Standard (W ≈ 0.85, no confluence):**
- Risk **0.5–0.75% per trade**. Roughly half the confluence size.

**Setup B (re-engineered, W = unknown until backtested with retest entry):**
- **Hypothesis trade.** Until the retest-entry version is backtested, treat Setup B as a paper trade or risk **0.25% max per trade**.
- Even after backtesting, target risk no higher than 0.5% — the path-dependency uncertainty doesn't fully resolve without tick data.

**Setup C (W ≈ 0.55-0.65 depending on conditions):**
- Risk **0.25-0.5% per trade**. Smallest size. Two attempts max.

**Daily risk cap: 2R total loss → walk away.**

### Layer 6 — Failure conditions / kill rules

1. Two consecutive losses in the session
2. One full R loss before 10:00 — the magnet hasn't even resolved yet and you're wrong
3. Daily P&L = −2R hard stop
4. NR7 day + wide-range 9:30 — the data is contradicting itself, sit
5. Macro event hits the 9:30–11:00 window unexpectedly
6. **Setup B without a retest** — chasing the breakout is the failure mode the data exposed; if you take it without the pullback you're trading on tilt

### Layer 7 — Backtest plan (revised priorities)

In order of importance:

1. **Pull tick data for the 232-day window.** This resolves the path-dependency question for Setup B definitively. Until you have it, Setup B is a hypothesis.
2. **Backtest Setup A-Confluence as a standalone strategy** with the 97% retest stat as the underlying edge. Encode VWAP confluence detection in Pine. Verify expectancy in R, win rate, max drawdown over the in-sample window, then forward-test on 60+ days.
3. **Backtest Setup B with retest entry** (not breakout entry). Compare expectancy to the original breakout-entry version. Verify the time-stop at 11:00 doesn't materially degrade results.
4. **Backtest the full framework as a unified strategy.** Include the regime filters, the daily kill rules, and slippage assumptions (1-2 NQ ticks per trade for 1m execution).
5. **Out-of-sample test on 6+ months of forward data.** Track in-sample / out-of-sample expectancy ratio. Anything below 0.7 means overfit.

Targets:
- Expectancy ≥ +0.5R per trade across all setups
- Setup A-Confluence specifically should target ≥ +0.7R per trade
- Win rate 55–70% (your retest rate ≠ win rate after slippage, partials, missed entries)
- Max drawdown ≤ 20% of starting capital
- Sharpe ≥ 1.0

---

## 4. The path-dependency problem

The biggest open question after these conditional analyses is one I cannot resolve from 1m OHLC: **for any given setup, does the favorable excursion happen before the adverse excursion?**

This matters because every "MFE/MAE reaches X%" stat in the repo has the same hidden assumption: that the order of those excursions doesn't matter. It does. A trade with 1R MFE and 1R MAE that hit MAE first stops out. The same trade with the same MFE and MAE but in reverse order pays out at 1R.

Without tick data:
- **Setup A is mostly safe.** "Did price tag the magnet within window X?" is a yes/no question that 1m OHLC answers correctly. The stop at the opposite extreme is a discrete level. Path-order matters less.
- **Setup B is fundamentally uncertain.** The MFE distribution is a lower bound on what's achievable. Whether you can actually capture it depends on order of excursions, which 1m bars hide.

Concrete proposal: **pull Databento or Polygon tick data for the 232-day NQ window**, replay it through a simulated execution model that respects path order, and rerun the Setup B distributions. If the retest-entry version of Setup B holds up under tick-level path replay, deploy it. If not, drop it.

This is the single highest-leverage analytical add to the framework. Everything else is incremental.

---

## 5. What this framework is and isn't (v2)

**It is:**
- A research-grade framework where the headline trade (Setup A-Confluence) is anchored to the most robust stat in the entire repo (97% with n=97)
- Honest about which setups are validated (A) vs hypothetical (B)
- Built to map sizing to confidence — biggest size on the highest-confidence trade
- Aware of path dependency and the limits of OHLC data

**It isn't:**
- A guarantee of profitability — sample sizes are large enough for the headline stats but smaller for conditionals
- Robust without forward testing — even Setup A-Confluence needs OOS validation
- Complete without tick data — Setup B specifically is a placeholder until path order is verified
- A substitute for journaling and post-mortem review

## 6. Suggested next analyses (v2)

1. **Setup A-Confluence with retest entry vs immediate entry** — does waiting for a pullback before fading help or hurt? With confluence at 97%, marginal gains may not exist.
2. **Setup A-Confluence sub-conditional on time-of-day** — does the 97% rate hold for confluence detected at 10:00 vs intraday VWAP shifts later?
3. **Cross-validation on a different period** — split your 232 days into 3 windows of ~77 days and verify the VWAP confluence stat holds in each.
4. **Setup C explicit win/loss expectancy** — currently inferred from rotation logic, not measured directly.
5. **Tick-data Setup B replay** (the big one above).
