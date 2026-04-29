# NQ Magnet Framework — Pine v6 Strategy

A TradingView Pine Script v6 implementation of the **NQ Opening-Range Magnet Framework v2** — a systematic intraday strategy for NQ futures grounded in the 232-day backtest stats from [`biagDev/data-collection`](https://github.com/biagDev/data-collection), Auction Market Theory, and quantitative position-sizing.

> Research framework, not financial advice. Stats are historical; past behavior does not guarantee future results.

---

## What this repo contains

| Path | What's in it |
|------|--------------|
| [`reference/v1_NQ_Magnet_Framework.md`](reference/v1_NQ_Magnet_Framework.md) | Original framework — synthesis of AMT, Wyckoff, quant mean-reversion |
| [`reference/v2_NQ_Magnet_Framework.md`](reference/v2_NQ_Magnet_Framework.md) | Refined framework — VWAP confluence as Tier 1, Setup B rebuilt |
| [`strategy/nq_magnet_v2.pine`](strategy/nq_magnet_v2.pine) | The Pine v6 strategy (final tuned version) |
| [`docs/`](docs/) | Build notes, design rationale, parameter mapping |
| [`iterations/`](iterations/) | Per-iteration source + backtest results — full audit trail |
| [`backtests/`](backtests/) | Final backtest screenshots and metrics |
| [`EASY_READ.md`](EASY_READ.md) | Plain-English summary of what the strategy does |

---

## The headline edge (v2)

**VWAP confluence at the 9:30 extreme → 96.91% retest by 10:00 ET (n=97).**

When the 9:30 candle high or low sits within 0.1% of session VWAP at 10:00, that level acts as a magnet with the strongest historical pull in the 232-day sample. The framework calls this **Setup A-Confluence** — the largest sizing in the system because it's the most reliable.

## The four setups

| Setup | What | Historical edge | Position size |
|-------|------|-----------------|---------------|
| **A-Confluence** | Mean-reversion to 9:30 untouched extreme when VWAP sits at it | **97%** retest by 10:00 | 1.0–1.5% |
| **A-Standard** | Mean-reversion without VWAP confluence | ~85–90% retest | 0.5–0.75% |
| **B (retest)** | Continuation past `OR_H`/`OR_L` after pullback to broken level | Hypothesis (path-order unverified) | 0.25% (paper) |
| **C (rotation)** | Two-sided balance day, fade extremes to `OR_M` | ~55–65% | 0.25–0.5% |
| **D (no trade)** | NR7, large gaps, macro events, post-2-loss kill | n/a | 0% |

All setups use **time stop at 11:00 ET** — the documented edge has fully resolved by then.

---

## Quickstart

1. Open TradingView Desktop on `CME_MINI:NQ1!` (or `NQ1!`)
2. Open Pine Editor → New Strategy → paste contents of [`strategy/nq_magnet_v2.pine`](strategy/nq_magnet_v2.pine)
3. Compile → Add to chart
4. Open Strategy Tester → review metrics
5. Tune via Settings panel (all framework parameters are exposed as inputs)

---

## Targets (from v2 §3 Layer 7)

| Metric | Target |
|--------|--------|
| Expectancy | ≥ +0.5R per trade (≥ +0.7R on Setup A-Confluence) |
| Win rate | 55–70% |
| Max drawdown | ≤ 20% of starting capital |
| Sharpe | ≥ 1.0 |
| IS / OOS expectancy ratio | > 0.7 |

---

## Status

See [`iterations/`](iterations/) for the running log of versions and their backtest metrics. The strategy file in [`strategy/`](strategy/) is always the current best version.
