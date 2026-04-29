# EASY_READ — NQ Magnet Framework, plain-English

A walkthrough of what these strategies do and what the backtest numbers mean. No finance jargon assumed.

The repo has **two strategies** that test the same trading idea on different setups:

- **v2** is the research version — it answers "does this idea make money?"
- **v3 TPT** is the prop-firm version — it answers "can this idea pass a Take Profit Trader 150K eval and survive the funded account?"

If you're trading on a TPT 150K account, **use v3**. If you're just researching, use v2.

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
4. **Take partial profits** as price moves toward and past the magnet.
5. **Close everything at 11:00 AM ET, no exceptions** (and at 5:00 PM ET as a TPT-required hard close on v3). The 91% / 97% stat resolves by 11:00. Holding longer is gambling.

If you have **two losing trades in a row** in a session, you stop trading for the day.

---

## What's different about the v3 (TPT) strategy

Take Profit Trader's 150K accounts have a **$4,500 trailing drawdown.** That's a 3% leash. On a $20-per-point NQ contract, that's only 225 points of room. With one bad day on 3 contracts, you can blow the account — even if your edge works long-term.

So v3 reworks the v2 strategy around TPT's specific constraints:

### v3 sizing rules

**During the eval (called "Test")** — drawdown trails at end of day:
- **Days 1–3**: trade 1 contract, period.
- **Days 4–6 (if you're up >$2,000)**: 2 contracts on confluence trades, 1 on standard.
- **Days 7+ (if you're up >$5,000)**: 3 contracts on confluence, 2 on standard.

**On the PRO funded account** — drawdown trails *intraday* (every new equity high raises the floor permanently for the day):
- **Pre-buffer ($150,000–$154,499)**: 1 contract only.
- **Buffer cleared ($154,500+)**: 2 contracts on confluence, 1 on standard.
- **Buffer + $5K cushion ($159,500+)**: 3 contracts on confluence, 2 on standard.

Both modes cap at 15 contracts (TPT max).

### v3 daily kill rules

The strategy stops trading for the day if:

**During the eval:**
- You lose **−$750** for the day (12% of the drawdown budget — protects against accumulating losing days)
- You hit **+$1,800** for the day (50% consistency rule — keeps your *biggest* day under 50% of total)
- 2 consecutive losses

**On the PRO account:**
- You lose **−$500** for the day
- Your peak-to-trough giveback exceeds **$750** (protects the trailing-drawdown floor)
- 2 consecutive losses

### v3 partial profit-taking

**Eval mode** is 50/50: take half off at the magnet (T1), the other half at 0.5× the OR range past the magnet (T2). No trailing.

**PRO mode** is 70/30: take **70%** off at the magnet (T1) — way more, because intraday trailing punishes giveback. Take the remaining 30% at 0.3× past the magnet (T2). No trailing.

### v3 drawdown floor simulation

The strategy actually *tracks* TPT's trailing drawdown floor inside Pine. You can plot it on the chart — it's the red horizontal line that walks up. If your equity drops below that line, the strategy halts (simulating an account breach).

This means you can **see in the backtest** whether the strategy would have breached on any historical day. Spoiler: on the 17-day test window, max drawdown was **$902.50 of $4,500 = 20% of budget used. Zero breach events.**

---

## What the columns in the backtest mean

| Friendly term | What it means |
|---|---|
| **Total P&L** | How much money the strategy made (or lost) over the test period, in dollars. |
| **+3.38%** | The dollar amount as a percentage of the starting account. So if you started with $150,000 (TPT 150K), you'd have ~$155,065 at the end. |
| **Max drawdown** | The worst dip from peak equity along the way. Smaller is better — it tells you the worst stretch you'd have lived through. |
| **Total trades** | How many entries the strategy made. Each "partial exit" can count as a separate trade in TradingView's view, so 1 entry with 2 partials = 2 trades. |
| **Win rate** | What % of trades made money. Counter-intuitively, high win rate isn't always good — see below. |
| **Profit factor** | `gross profit / gross loss`. > 1 = profitable. > 2 = strong. > 3 = very strong. > 5 = extremely strong. |
| **Sharpe / Sortino** | "Risk-adjusted return." Both measure return per unit of volatility. > 1 is good. |
| **Avg win / avg loss** | The size of an average winning trade vs. average losing trade. Big ratios mean each winner pays for many losers. |

### Why 28% win rate isn't bad here

This strategy has lots of **small losses** and **a few large wins**. The math:

> Avg winning trade ≈ $1,500 — Avg losing trade ≈ $100 — Win rate 28%
>
> Per 100 trades: 28 winners × $1,500 = $42,000 in wins. 72 losers × $100 = $7,200 in losses. Net = +$34,800.

Even with 72 losers, you make money because the 28 winners are 15× bigger than the 72 losers. **That's the magnet asymmetry.** The framework's data is what told us this would be the case.

---

## What the headline result means

> v3 TPT 150K Eval mode, NQ1! 1-minute chart, Apr 5–28, 2026 (17 trading days)
> **+$5,065** profit, **0.60% max drawdown**, **profit factor 5.87**

In plain English, over the last 17 trading days, with TPT 150K eval-mode sizing on a $150,000 starting balance:
- The strategy made **about $5,065** of profit (+3.38%)
- The worst dip from peak was **$902.50** — only 20% of the $4,500 drawdown budget
- For every dollar lost, almost six dollars were earned (PF 5.87)
- **Zero breach events** — the strategy never came close to violating TPT's drawdown rule

That's strong on paper. But there are honest caveats:

- **17 days is too few** to be confident. The framework's research used 232 days; we have 1/13 that much data.
- **At $5,065 / 17 days = $298/day average**, you'd take about **30 trading days** to clear the $9,000 eval target — slower than the framework's $1,000/day goal of 9 days.
- **TradingView's 1-minute futures history is limited** to about 3-4 weeks. To get more confidence, we'd need to pull tick data from a vendor like Databento or Polygon.

---

## What this is *not*

- **Not financial advice.** Don't trade real money on backtest results alone.
- **Not high-frequency**. We make at most one entry per day, sometimes zero.
- **Not a trend-following system**. This is mean reversion (fade the move) on the front edge and momentum (extend through the magnet) on the back edge.
- **Not robust to all market conditions.** It's tuned for normal days. If a major macro event (Fed, CPI, earnings) hits between 9:30 and 11:00, skip the day.
- **Not Setup B / Setup C.** Those are documented in the framework but not implemented (Setup B) or implemented at minimum scope (Setup C).

---

## What "Setup A-Confluence" vs "Setup A-Standard" means

Both are the same trade structure: fade back to one of the 9:30 extremes. The difference is *confidence*:

- **A-Confluence** = the day has VWAP sitting at the magnet extreme at 10:00 AM. Historical hit rate: 97%. We size up (1-3 NQ depending on phase).
- **A-Standard** = the day doesn't have that confluence. Historical hit rate: 85–90%. We size half (1-2 NQ).

Both run on the same 1-minute chart with the same time stops.

---

## How to actually use this strategy

For **TPT 150K traders**:

1. Open TradingView Desktop. Go to chart `CME_MINI:NQ1!`. Switch to 1-minute resolution.
2. Open Pine Editor (Alt+E or via the bottom panel).
3. Paste the contents of [`strategy/nq_magnet_v3_tpt.pine`](strategy/nq_magnet_v3_tpt.pine).
4. Click "Add to chart". The strategy will run on whatever history TradingView has.
5. Open the strategy's Settings dialog. Set **Mode** to `Eval` while testing/in the eval phase, then `PRO` once funded.
6. Open the Strategy Tester panel to see metrics.
7. Watch the red horizontal line at the bottom of the chart — that's the simulated TPT drawdown floor. If your equity ever crosses below it, you'd have breached. (In the 17-day test, equity never came close.)

For **research / non-prop-firm traders**:

1-4 same as above, but use [`strategy/nq_magnet_v2.pine`](strategy/nq_magnet_v2.pine).
5. v2 has no mode toggle; it sizes by % of equity (1.0% / 0.5%).

For live trading anywhere: **don't yet**. Backtest more first. Then paper-trade for at least 60 sessions. Then maybe size down 75% for the first 60 live sessions. Then re-evaluate. (Or skip live trading entirely — that's a perfectly reasonable choice for a research framework.)
