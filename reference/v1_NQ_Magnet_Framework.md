# The NQ Opening-Range Magnet Framework

A systematic intraday framework for NQ futures, built on the verified statistics in `biagDev/data-collection` and grounded in Auction Market Theory, Initial Balance methodology, and quantitative position-sizing.

> Reminder: This is a research framework, not financial advice. The numbers below are historical backtest statistics from a 232-day sample (and a 27-year sample for daily patterns) — past behavior does not guarantee future results. Sample-size CIs are noted throughout.

---

## 1. Highest-probability stats from the repo

I went through every analysis listed in the README plus AUDIT.md. Ranked by signal strength and trade utility, here are the verified edges that should anchor the framework:

### Tier 1 — The Anchors (>85% hit rate, audited "High confidence")

| Edge | Stat | Source |
|------|------|--------|
| **9am-1h candle high/low retested by 11:00 ET** | **91%** | `9am-1h-candle-hit-stats` |
| **9am-1h candle retested by 10:45 ET** | **88%** | `9am-1h-candle-hit-stats` |
| **9:30-9:45 candle retest within first 15min of forward window** | **91.03%** | `extended-stats/02-time-to-retest` (v2) |
| **NR7 next-day range expansion** | **84%** | `daily-patterns-v1` |
| **6am-4h candle retested by 11:00 ET** | **81%** | `6am-4h-candle-hit-stats` |

The first row is the cleanest, highest-conviction stat in the repo. By 11:00 ET, 91% of days have already wicked back to either the 9–10am hourly high or low. That is your magnet.

### Tier 2 — The Direction Filters (75–85%, regime-conditional)

| Edge | Stat | Source |
|------|------|--------|
| **9am-1h candle retested by 10:30 ET** | **78%** | `9am-1h-candle-hit-stats` |
| **Wide-body green 9:30 + high retested → day closes green** | **77%** | `930-followthrough` |
| **Average follow-through past the high** | **1.2× the 9:30 range** | `930-followthrough` |
| **9am-1h candle retested by 10:15 ET** | **66%** | `9am-1h-candle-hit-stats` |
| **6am-4h candle retested by 10:30 ET** | **67%** | `6am-4h-candle-hit-stats` |

The 77% close-direction stat is the killer companion to the magnet. Magnet alone tells you where price is going next; this tells you what happens *after* the tag.

### Tier 3 — The Regime Filter (the most important meta-stat)

From `daily-patterns-v2`: the **200-day MA regime** is the most important filter in the entire repo. Drift signals (streaks, close-quartile follow-through, the bullish biases) only work above the 200MA. Below it, the same setups flip from edge to noise. This is consistent with 27 years of NQ daily data — about as robust as it gets.

### Tier 4 — Supporting context

- Theme #3 max excursion: mean ≈ 37.5% beyond the candle extreme — useful for stop placement
- Theme #4 conditional-on-color: high-confidence audit
- Theme #5 first-touch direction: high-confidence audit
- Theme #9 volume profile: high-confidence audit
- Theme #1 prior-day HL retest: medium-high confidence

### What I'm de-prioritizing and why

- **Per-day-of-week splits.** Per the audit, n≈45 per DOW yields ±10pp 95% CI. Directionally useful, not decision-grade. Don't size based on "Tuesdays do X."
- **Large-gap-fill stats.** The repo notes "large gaps don't fill" — this is a *negative* edge (don't fade big gaps), not a setup.
- **Themes 6, 7, 8.** Medium-high confidence, useful for context (mean-reversion to midpoint, HOD/LOD timing) but noisier per-bucket.

---

## 2. The trading ideologies this framework synthesizes

Your stats aren't operating in a vacuum — they're empirical confirmation of three well-established schools of thought. Knowing the lineage matters because it tells you *why* the edges exist and when they're most likely to break.

### Auction Market Theory / Market Profile (Peter Steidlmayer, CBOT)

Markets are continuous two-sided auctions. The first hour ("Initial Balance") is where the day's value gets established. The IB high and low become the gravitational levels that price returns to during balance-day rotations and breaks decisively on trend days. NinjaTrader's published 6-month NQ research found IB single-break = **82.17%** — strikingly close to your 9am-1h retest stat of 88-91% by 10:45-11:00. Different windows, same phenomenon: the opening range acts as a magnet.

**Why this matters for your framework:** Your 9:30 candle high/low and the 9–10am range high/low are the institutional reference levels. Your stats are telling you that the auction *measurably* returns to these levels with very high probability before extending.

### Wyckoff Method (Richard D. Wyckoff, early 1900s)

Markets cycle through accumulation → markup → distribution → markdown. The opening 15 minutes often contains a "test" or "spring" — a probe of the extreme to check for supply/demand response. Your "first-touch direction" theme and "max excursion" theme are quantitative versions of Wyckoff's qualitative pattern recognition.

**Why this matters:** When the 9:30 candle wicks beyond an obvious level and reclaims, that's a Wyckoff spring — and your data validates it as a high-probability setup, not just a chart pattern.

### Systematic Quantitative Trading (Renaissance, AHL, Two Sigma, etc.)

Hedge fund quants split intraday equity-index strategies into two camps:

1. **Mean reversion** — short-horizon prices revert to a recent reference (VWAP, prior close, opening range). Renaissance's Medallion has used statistical-arbitrage and mean-reversion logic for decades. Your "magnet" stat is pure mean reversion: the 9:30 extremes are the reference, retest is the reversion.
2. **Momentum / trend following** — once price breaks balance, it continues to seek new value. Your 1.2× follow-through stat past the retested high is the momentum tail of the same coin.

The combined edge — fade *to* the magnet, then ride momentum *through* it — is exactly the structure used by NQ-focused systematic books and by the published Steidlmayer "initiative move out of balance" playbook.

### The unifying frame

Your data says NQ on a typical session does this:
1. Establishes a value range in the first 15–60 minutes (auction logic)
2. Returns to test one of those extremes ≥88% of the time within 75 minutes (mean reversion)
3. If that extreme then breaks with a wide-body 9:30 in agreement, the day extends ~1.2× the opening range (momentum continuation)
4. The whole pattern works *much* better above the 200MA (regime conditioning)

That's the framework. Everything else is implementation.

---

## 3. The framework: NQ Magnet System

### Layer 0 — Pre-market regime classification (do once before 9:30)

Check NQ daily close vs 200-day SMA.

- **Above 200MA** → "Drift-on" regime. All long-bias setups are live. Wide-body green 9:30 → high-retest → close-green stat (77%) is in play.
- **Below 200MA** → "Drift-off" regime. Long setups disabled or sized down by ~50%. Per `daily-patterns-v2`, the bullish drift signals lose their edge here. Mirror short setups become the priority.

This single filter is the most important rule in the entire framework. It's the difference between a 27-year-validated edge and noise.

### Layer 1 — Capture the opening range (9:30–9:45 ET)

Do not trade. Mark the following on the 1m chart:
- 9:30 candle high (`OR_H`)
- 9:30 candle low (`OR_L`)
- 9:30 candle midpoint (`OR_M`)
- 9:30 candle body color
- 9:30 candle body size (wide if body > 0.6 × range; narrow otherwise)

If you also want the 1h-candle confluence: at 10:00, mark the 9–10am hourly high and low. When `OR_H` aligns within ~5 points of the hourly high (or `OR_L` with hourly low), the 91%-by-11:00 stat is most reliable — that's the strongest possible magnet.

### Layer 2 — Setup classification

Four mutually-exclusive setups based on what you see at 9:45:

**Setup A — Magnet Fade (mean-reversion to the untouched extreme).**
At 9:45, identify which extreme was *not* tested during 9:30–9:45 (the untouched one). Bias is for price to move toward and tag that level. Use this when the 9:30 candle has a clear directional body and one wick clearly dominates — the small-wick side is the magnet.

**Setup B — Range-Break Continuation (momentum past the magnet).**
Triggered after the magnet has been tagged (typically 9:45–10:30). On a wide-body green 9:30 in a Drift-on regime, after `OR_H` is retested and *broken* with body close, target 1.2× the 9:30 range above `OR_H`. The 77% close-green stat is the structural justification — this is the "Wyckoff markup after spring" or "AMT initiative move out of balance" trade.

**Setup C — Two-Sided Rotation (balance day).**
Both extremes get tagged before 11:00 (about 9% of days based on `extended-stats` partitions, but can be inferred from `both/either` counters). Rotational play between `OR_H` and `OR_L` with `OR_M` as the magnet. Lowest conviction setup, smallest size, skip if regime is unclear.

**Setup D — No Trade.**
- NR7 daily setup (84% next-day expansion → opening range will likely fail to hold; don't fade it cleanly)
- Large overnight gap (per repo: "large gaps don't fill" → magnet stat may not apply within session)
- Major scheduled news 9:30–11:00 (CPI, FOMC, NFP if applicable)
- Below 200MA AND red wide-body 9:30 (this is the *short* version of Setup B; if you don't trade shorts mechanically, just sit out)
- After two losses in the session (data isn't infinite — you've been wrong twice, the regime read is probably off)

### Layer 3 — Entry triggers (15s/30s/1m execution per your existing system)

For Setup A (Magnet Fade):
- Wait for price to push *away* from the magnet on the 15s/30s
- Look for a momentum stall (two failed consecutive 30s closes against the magnet) at a lower-timeframe S/R or VWAP
- Enter on the reversal candle confirmation

For Setup B (Range-Break Continuation):
- Wait for a 1m close beyond `OR_H` (or `OR_L`) by ≥ 2 NQ ticks with a body ≥ 60% of the candle range
- Optimal entry is the *retest* of the broken level on the 30s — not the breakout candle itself (avoids the 1-tick wick fakeouts cited in the ORB literature)
- Confirmation: bullish/bearish rejection candle on the retest

For Setup C (Two-Sided Rotation):
- Fade `OR_H` short with target `OR_M`
- Fade `OR_L` long with target `OR_M`
- Two attempts max, then stand down

### Layer 4 — Stops, targets, scaling

**Stops:**
- Setup A: opposite side of the 9:30 candle, plus a 4-tick buffer. Typical risk = 8-25 NQ points.
- Setup B: midpoint of the 9:30 candle (`OR_M`), plus 4 ticks below for longs. Typical risk = 5-15 points.
- Setup C: outside the broken extreme by `range × 0.25` — this comes from theme #3 (mean max excursion ≈ 37.5%, so your stop sits inside the typical excursion).

**Targets — the key structural choice:**
- **T1 = the magnet itself** (untouched extreme for A, the broken extreme for B's retest entry). Take 50% off here; this is where the 88-91% stat resolves.
- **T2 = 1.2× range extension** past the magnet (from the 930-followthrough analysis). Take another 30% here.
- **T3 = trail** past 11:00 ET on the remaining 20%. By 11:00, the 91% probability has already played out — anything after is bonus.

**Why this scaling structure:** It maps your highest-probability stat (88-91% retest) to the largest piece of the position, while letting the lower-probability but higher-payoff momentum tail (1.2× extension) capture upside on trend days. This is how systematic books typically structure asymmetric-payoff setups — most of the position pays for the edge, a smaller piece chases the right tail.

### Layer 5 — Position sizing (Kelly-anchored, fractional)

Using the Tier 1 magnet stat (let's use the conservative 88% by 10:45):
- Win rate W ≈ 0.88
- Win/loss ratio R: depends on your specific stop placement. If T1 ≈ stop-distance (1:1), R = 1. If T1 ≈ 2× stop (1:2), R = 2.

Kelly formula: `f* = W − (1−W)/R`

- At W=0.88, R=1: `f* = 0.88 − 0.12/1 = 0.76` → 76% of capital. **Don't do this.**
- At W=0.88, R=2: `f* = 0.88 − 0.12/2 = 0.82` → 82%. **Definitely don't do this.**

Full Kelly is mathematically destructive in practice because:
1. Your true W is uncertain (95% CI is ±3.9pp on the 232-day aggregate)
2. Magnet stat ≠ profit stat — getting tagged isn't the same as making money on the trade (slippage, partials, real fills)
3. Fat-tailed loss days can ruin a year of edge

Standard quant practice (cited in the Kelly research): **fractional Kelly at 0.10× to 0.15× of f\*** for professional money managers, with the goal of capping drawdown < 20%.

**Practical sizing rule:** risk **0.5–1% of account per trade** on Setup A and B, **0.25–0.5%** on Setup C. With proper R-multiple targets (T1 ≈ 1R, T2 ≈ 2R), this gives expected daily R between +0.6 and +1.4 on signal days, which is what you want.

### Layer 6 — Failure conditions / kill rules

The framework stops trading for the day under these conditions:

1. **Two consecutive losses** — your read on the regime/setup is probably off. Sit.
2. **One full R loss before 10:00** — the magnet hasn't even had time to play out and you're already wrong; this means today is not behaving normally.
3. **Daily P&L = −2R** — hard stop, walk away. (Standard professional rule, cited in every risk-management write-up.)
4. **Wide-range 9:30 AND below-200MA** — the most asymmetric setup against you. Don't trade.
5. **Macro event hits 9:30–11:00** — your stats were collected on regular sessions; news days are a different distribution.

### Layer 7 — Backtest before deploying

Your repo already has the Pine Script for the underlying analyses, which is the hard part. To validate the *framework* (not just the stats), you need to run a forward simulation:

1. Code the four setups (A, B, C, D) in Pine as one combined strategy script
2. Encode the 200MA filter as a regime gate
3. Use realistic slippage assumption (1–2 NQ ticks per trade for 1m execution)
4. Run on the 232-day in-sample window, then on out-of-sample data (forward-test 60+ days minimum, ideally 6+ months)
5. Track expectancy in R, Sharpe, max drawdown, and *especially* the spread between in-sample and out-of-sample expectancy — if it widens by > 30%, the framework is overfit

Specific metrics to target:
- Expectancy ≥ +0.5R per trade
- Win rate 55–70% (your magnet stat should *not* translate 1:1 to win rate because real fills + slippage + missed entries reduce it)
- Max drawdown ≤ 20% of starting capital
- Sharpe ≥ 1.0 (1.5+ is excellent for intraday)
- IS / OOS expectancy ratio > 0.7

---

## 4. What this framework is and isn't

**It is:**
- A structured, testable hypothesis built directly on your audited 232-day and 27-year datasets
- An explicit synthesis of AMT (Steidlmayer), Wyckoff, and quant mean-reversion + momentum logic
- Designed to map the highest-confidence stats to the largest position pieces and use the lower-confidence/higher-payoff stats for tails
- A starting point that needs forward-testing before any live capital

**It isn't:**
- A guarantee of profitability — every stat in the repo is a historical frequency, not a forecast
- Robust to regime change — if NQ enters a structurally different regime (sustained low-vol, mid-day macro shock days, structural microstructure shifts), the magnet stat could degrade. The 200MA filter helps but doesn't fix this.
- Automated — every layer requires discretion at the execution level. The data tells you *where* the edge is, not *exactly when* to click.
- A complete system without journaling — track every trade against the framework. If you start deviating, the data behind it stops being yours.

## 5. Suggested next analyses to commission

Things your repo doesn't yet measure that would meaningfully tighten the framework:

1. **Conditional retest given wide-body 9:30** — does the 88-91% retest stat *go up* when the 9:30 has a wide directional body? Almost certainly yes, but quantify it.
2. **Retest probability conditional on 200MA regime** — split the 232 days by above/below 200MA and rerun. If above-MA retest is 95% and below-MA is 80%, that's a sizing input.
3. **Retest probability in the first 30 minutes of the regime change** (when daily close crosses the 200MA) — these may behave differently.
4. **VWAP confluence** — when `OR_H` aligns within X points of session VWAP, does the retest stat improve?
5. **R-multiple distribution of Setup B specifically** — the 1.2× follow-through is an average; you need the distribution to size B correctly.

These five additions would convert the framework from "well-grounded hypothesis" to "fully-instrumented system."
