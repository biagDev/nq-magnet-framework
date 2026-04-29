# NQ Magnet Framework — Pine v6 Strategies

TradingView Pine v6 implementations of the **NQ Opening-Range Magnet Framework** at three progressive specifications:

- **v2** ([`reference/v2_NQ_Magnet_Framework.md`](reference/v2_NQ_Magnet_Framework.md)) — research framework with VWAP confluence as Tier 1 edge
- **v3** ([`reference/v3_NQ_Magnet_Framework_TPT150K.md`](reference/v3_NQ_Magnet_Framework_TPT150K.md)) — v2 reworked around Take Profit Trader's 150K eval and PRO funded-account constraints

Both framework versions are grounded in the 232-day backtest stats from [`biagDev/data-collection`](https://github.com/biagDev/data-collection), Auction Market Theory, and quantitative position-sizing.

> Research framework, not financial advice. Stats are historical; past behavior does not guarantee future results. Prop firm rules change — verify against TPT's current help center before deploying capital.

---

## Two strategies, same edge, different objectives

| Strategy | Audience | Sizing | Daily limits | Output |
|----------|----------|--------|--------------|--------|
| [`strategy/nq_magnet_v2.pine`](strategy/nq_magnet_v2.pine) | Self-funded research backtest | Risk % of equity (1.0% Conf, 0.5% Std) | None | Maximum P&L |
| [`strategy/nq_magnet_v3_tpt.pine`](strategy/nq_magnet_v3_tpt.pine) | TPT 150K Eval / PRO funded | Contract scaling table by phase + balance | $750 eval / $500 PRO loss caps; $1,800 eval soft cap; PRO giveback cap | Pass eval, then clear buffer |

**Pick v3 if you're trading the strategy on a TPT 150K account.** The drawdown floor simulation, contract scaling, and TPT-specific kill rules are designed around TPT's $4,500 trailing drawdown.

**Pick v2 if you're researching the underlying edge** without the prop-firm overlay.

---

## The headline edge

**VWAP confluence at the 9:30 extreme → 96.91% retest by 10:00 ET (n=97).**

When the 9:30 candle high or low sits within 0.1% of session VWAP at 10:00, that level acts as a magnet with the strongest historical pull in the 232-day sample. The framework calls this **Setup A-Confluence** — the largest sizing in the system because it's the most reliable.

## Setup priority (v3 TPT)

| Setup | Eval | PRO | Why |
|-------|------|-----|-----|
| **A-Confluence** | ✅ Workhorse | ✅ Workhorse | 97% retest stat, tightest stops, best R |
| **A-Standard** | ✅ Reduced size | ⚠️ 1 contract only | 85-90% stat, lower conviction |
| **B (retest)** | ❌ Disabled | ❌ Disabled | Path-dependency unverified, drawdown risk too high for 3% account |
| **C (rotation)** | ⚠️ 1 contract scalp only (not coded) | ❌ Disabled | Lowest edge, eats consistency rule |
| **D (no trade)** | ✅ | ✅ | Best trade is no trade |

All setups use **time stop at 11:00 ET** (Setup A) and **5:00 PM ET hard close** (TPT requirement on v3).

---

## Backtest results

### v3 — TPT 150K Eval mode, NQ1! 1m, Apr 5–28 2026 (17 trading days)

| Metric | Value |
|--------|-------|
| **Total P&L** | **+$5,065.00 (+3.38%)** |
| Max equity drawdown | **$902.50 (0.60%)** |
| Total trades | 14 |
| Win rate | 28.57% (4/14) |
| **Profit factor** | **5.87** |
| Drawdown used / TPT budget | $902.50 / $4,500 = **20%** |
| Breach events | **0** |

### v2 — research mode, NQ1! 1m, Apr 5–28 2026

| Metric | Value |
|--------|-------|
| Total P&L | +$40,875 (+4.09%) |
| Max equity drawdown | $13,558 (1.36%) |
| Total trades | 37 (incl. partials) |
| Profit factor | 3.225 |

v2 produces more absolute P&L (it's leveraged on $1M cached capital with risk %); v3 produces a higher PF (5.87 vs 3.22) and tighter drawdown control because the contract-scaling discipline matches TPT's drawdown budget.

### Multi-timeframe test (v2 default params)

| TF | History | Total P&L | DD | Trades | WR | PF |
|----|---------|-----------|----|--------|----|----|
| **1m** | 17 days | **+$40,875 (+4.09%)** | $13,558 (1.36%) | 37 | 24.32% | **3.225** |
| 2m | 33 days | +$11,745 (+1.17%) | $26,515 (2.63%) | 65 | 13.85% | 1.379 |
| 3m | 47 days | −$43,025 (−4.30%) | $63,538 (6.35%) | 93 | 8.60% | 0.328 |
| 5m | 76 days | −$58,310 (−5.83%) | $78,520 (7.85%) | 163 | 7.98% | 0.387 |

**1m is decisively the right timeframe** — entry precision degrades sharply at coarser TFs. The framework's underlying 91/97% stats were measured at 1-minute precision and the edge does not survive coarsening.

---

## What this repo contains

| Path | What's in it |
|------|--------------|
| [`reference/v1_NQ_Magnet_Framework.md`](reference/v1_NQ_Magnet_Framework.md) | Original framework — synthesis of AMT, Wyckoff, quant mean-reversion |
| [`reference/v2_NQ_Magnet_Framework.md`](reference/v2_NQ_Magnet_Framework.md) | Refined framework — VWAP confluence as Tier 1, Setup B rebuilt |
| [`reference/v3_NQ_Magnet_Framework_TPT150K.md`](reference/v3_NQ_Magnet_Framework_TPT150K.md) | TPT 150K Edition — eval/PRO sizing, drawdown-floor-aware partials |
| [`strategy/nq_magnet_v2.pine`](strategy/nq_magnet_v2.pine) | v2 Pine v6 strategy (research mode) |
| [`strategy/nq_magnet_v3_tpt.pine`](strategy/nq_magnet_v3_tpt.pine) | **v3 Pine v6 strategy (TPT 150K — recommended)** |
| [`docs/`](docs/) | Build notes, design rationale, iteration log |
| [`iterations/`](iterations/) | Per-iteration source + backtest results — full audit trail (Iter 1 → Iter 6) |
| [`backtests/`](backtests/) | Final backtest screenshots |
| [`EASY_READ.md`](EASY_READ.md) | Plain-English summary of what the strategy does |

---

## Quickstart

1. Open TradingView Desktop on `CME_MINI:NQ1!` (or `NQ1!`)
2. Open Pine Editor → New Strategy → paste the contents of [`strategy/nq_magnet_v3_tpt.pine`](strategy/nq_magnet_v3_tpt.pine)
3. Compile → Add to chart
4. Open the strategy's Settings dialog and set **Mode** to `Eval` or `PRO` to match your TPT phase
5. Open the Strategy Tester panel to review metrics
6. Adjust other inputs (kill caps, stop buffer, etc.) per your discretion

---

## Targets (per framework)

| Metric | v2 target | v3 (TPT) target |
|--------|-----------|-----------------|
| Expectancy | ≥ +0.5R per trade | ≥ +0.7R on Setup A-Confluence |
| Win rate | 55–70% | Same; partials make TV's number look lower |
| Max drawdown | ≤ 20% of starting capital | ≤ 100% of $4,500 budget (i.e. don't breach) |
| Sharpe | ≥ 1.0 | n/a (TPT cares about pass + buffer) |
| TPT eval pass | n/a | ≤ 14 trading days at +$630/day |

---

## Sample-size caveat

The 1-minute TradingView history for NQ1! is limited to ~3-4 weeks. All headline metrics in this repo are from a 17-day window. The framework's underlying research used 232 days. To meaningfully validate the strategy:

1. Pull 6+ months of 1m NQ data via Databento or Polygon
2. Run on out-of-sample windows
3. Verify IS/OOS expectancy ratio > 0.7 (per framework target)
4. Forward-test on 60+ sessions before any live deployment
