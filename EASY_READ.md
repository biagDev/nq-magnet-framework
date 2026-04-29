# EASY_READ — NQ Magnet Framework, plain-English

A walkthrough of what this strategy does and what the backtest numbers mean. No finance jargon assumed.

---

## What the strategy is trying to capture

Every weekday at **9:30 AM ET**, the US stock market opens and the NQ Nasdaq-100 futures contract starts a new "regular session" of trading. The first 15 minutes (9:30 to 9:45) are usually the most volatile of the entire day — a lot of orders backed up overnight pour in at once.

The framework's research found something remarkable: **on 91% of days, before 11:00 AM ET, price comes back to touch either the high or low of that first 15-minute window.** Not just close — actually touch.

This 91% "magnet effect" is the foundation of the strategy. We're betting on price returning to one of those reference levels within the first 90 minutes of the day.

When the framework's authors looked closer, they found an even stronger pattern: on days when **VWAP** (the volume-weighted average price — basically "where most trading actually happened so far today") settles right near the high or low of that opening 15 min by 10:00 AM, the magnet probability jumps to **97%**. That's the headline trade.

---

## What "the strategy" actually does, step by step

1. **Wait for the open**. Don't trade. Just measure the high (`OR_H`) and low (`OR_L`) of the 9:30–9:45 ET window.
2. **At 10:00 AM**, look at where price is *now*:
   - If price has drifted away from one of those extremes (high or low), bet that it'll come back.
   - If VWAP also happens to sit right at that extreme — that's the high-confidence trade.
3. **Enter** in the direction of the magnet. Stop on the *opposite* side of the opening range. Target *the magnet itself*.
4. **Take partial profits** as price moves: 50% off at the magnet, 30% off if it extends, 20% trails until 11:00.
5. **Close everything at 11:00 AM ET, no exceptions**. The 91% / 97% stat resolves by then. Holding longer is gambling.

If you have **two losing trades** in a session, you stop trading for the day.

---

## What the columns in the backtest mean

| Friendly term | What it means |
|---|---|
| **Total P&L** | How much money the strategy made (or lost) over the test period, in dollars. |
| **+4.09%** | The dollar amount as a percentage of the starting account. So if you started with $1,000,000 you'd have ~$1,040,875 at the end. |
| **Max drawdown** | The worst dip from peak equity along the way. Smaller is better — it tells you the worst stretch you'd have lived through. |
| **Total trades** | How many entries the strategy made. Each "partial exit" counts as a separate trade in TradingView's view, so 1 entry with 3 partials = 3 trades. |
| **Win rate** | What % of trades made money. Counter-intuitively, high win rate isn't always good — see below. |
| **Profit factor** | `gross profit / gross loss`. > 1 = profitable. > 2 = strong. > 3 = very strong. |
| **Sharpe / Sortino** | "Risk-adjusted return." Both measure return per unit of volatility. > 1 is good. |
| **Avg win / avg loss** | The size of an average winning trade vs. average losing trade. Big ratios mean each winner pays for many losers. |

### Why 24% win rate isn't bad here

This strategy has lots of **small losses** and **a few large wins**. The math:

> Avg winning trade = $4,300 — Avg losing trade = $400 — Win rate 24%
>
> Per 100 trades: 24 winners × $4,300 = $103,200 in wins. 76 losers × $400 = $30,400 in losses. Net = +$72,800.

Even with 76 losers, you make money because the 24 winners are 10× bigger than the 76 losers. **That's the magnet asymmetry.** The framework's data is what told us this would be the case.

---

## What the headline result means

> NQ1! 1-minute chart, Apr 5–28, 2026 (17 trading days)
> **+$40,875** profit, **1.36% max drawdown**, **profit factor 3.22**

In plain English, over the last 17 trading days, with proper risk sizing on a $1,000,000 backtest account:
- The strategy made **about $40,875** of profit
- The worst dip from peak was **about $13,558** (1.36% of the account)
- For every dollar lost, three dollars and twenty-two cents were earned

That's strong on paper. But there are honest caveats:

- **17 days is too few** to be confident. The framework's research used 232 days; we have 1/13 that much data.
- **Confluence (the 97% trade) only fired once** in those 17 days. We need many more days of confluence trades to verify the headline statistic holds in live execution.
- **TradingView's 1-minute futures history is limited** to about 3-4 weeks. To get more confidence, we'd need to pull tick data from a vendor like Databento or Polygon.

---

## What this is *not*

- **Not financial advice.** Don't trade real money on backtest results alone.
- **Not high-frequency**. We make at most one entry per day, sometimes zero.
- **Not a trend-following system**. This is mean reversion (fade the move) on the front edge and momentum (extend through the magnet) on the back edge.
- **Not robust to all market conditions.** It's tuned for normal days. If a major macro event (Fed, CPI, earnings) hits between 9:30 and 11:00, skip the day.

---

## What "Setup A-Confluence" vs "Setup A-Standard" means

Both are the same trade structure: fade back to one of the 9:30 extremes. The difference is *confidence*:

- **A-Confluence** = the day has VWAP sitting at the magnet extreme at 10:00 AM. Historical hit rate: 97%. We risk 1.0% of the account.
- **A-Standard** = the day doesn't have that confluence. Historical hit rate: 85–90%. We risk 0.5% of the account (half-size, because lower confidence).

Both run on the same 1-minute chart with the same time stops.

---

## What "Setup B" and "Setup C" mean (and why they're off by default)

- **Setup B (retest)** = the breakout-and-pullback continuation trade. The framework calls this a "hypothesis" until tick-level data validates the order in which price visits its high and low. It's coded but disabled by default.
- **Setup C (rotation)** = the two-sided balance day where both extremes get tagged before 11:00. Lower priority, smaller size. Not implemented in v1 of this Pine strategy — left for a future iteration.
- **Setup D (no trade)** = the rules for when to do nothing: NR7 days, large gaps, macro events, after 2 losses. These are enforced in Iter 4.

---

## How to actually use this strategy

1. Open TradingView Desktop. Go to chart `CME_MINI:NQ1!`. Switch to 1-minute resolution.
2. Open Pine Editor (Alt+E or via the bottom panel).
3. Paste the contents of [`strategy/nq_magnet_v2.pine`](strategy/nq_magnet_v2.pine).
4. Click "Add to chart". The strategy will run on whatever history TradingView has.
5. Open the Strategy Tester panel to see metrics.
6. Adjust inputs in the strategy's Settings dialog if you want to test variants.

For live trading: don't. Backtest more first. Then paper-trade for at least 60 sessions. Then maybe size down 75% for the first 60 live sessions. Then re-evaluate. (Or skip live trading entirely — that's a perfectly reasonable choice for a research framework.)
