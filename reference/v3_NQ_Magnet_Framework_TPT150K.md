# NQ Magnet Framework — TPT 150K Edition (v3)

The v2 framework, adapted to the actual constraints of Take Profit Trader's 150K eval (Test) and PRO funded account, trading full-size NQ. The setups are the same. The sizing, partial logic, and kill rules are completely rebuilt around TPT's intraday trailing drawdown.

> Reminder: This is a research framework, not financial advice. Historical statistics do not guarantee future results. Prop firm rules change — verify everything against TPT's current help center before deploying.

---

## 1. The TPT 150K rules that actually drive the framework

| Rule | Test (Eval) | PRO (Funded) |
|---|---|---|
| Profit target | $9,000 | n/a (build buffer) |
| Max drawdown | $4,500 | $4,500 |
| Drawdown type | **EOD trailing** | **Intraday trailing** |
| Drawdown stops at | $150,000 (starting balance) | $150,000 |
| Daily loss limit | None (removed Jan 2025) | None |
| Min trading days | 5 | 1/week to keep active |
| Consistency rule | **50% of total profit max in one day** | None |
| Max NQ contracts | 15 | 15 |
| Hard close | 5:00 PM ET | 5:00 PM ET |
| News buffer | 1 min before/after Tier 1 | 1 min before/after Tier 1 |
| Profit split | n/a | 80/20 (90/10 on PRO+) |
| Buffer for clean withdrawals | n/a | $154,500 (start + drawdown) |

### What these rules actually mean for execution

**$4,500 drawdown on full NQ is tight.** At $20/point, that's 225 total NQ points of room. With 1 contract and 50-point stops, you survive 4-5 max losers in a row before liquidation. With 3 contracts, that becomes 1-2. Sizing discipline isn't optional — it's the entire game.

**EOD vs intraday trailing is the biggest single difference between Test and PRO.** During the eval, your drawdown floor only updates at 5pm ET, so peak-to-trough giveback during the session does not move your floor. During PRO, every new equity high during the session immediately raises the floor. This penalizes letting winners run and rewards aggressive partial profit-taking.

**The 50% consistency rule constrains daily targets during eval.** No single day can be more than $4,500 of profit. If you have a $4,500 day on day 1, you must produce another $4,500+ across the remaining days to clear $9,000 *and* stay consistent. Target lower daily P&L, more days.

**No daily loss limit means no auto-reset.** If you lose $2,000 today, that's a $2,000 cut from your buffer. There's no "tomorrow starts fresh" — the trailing drawdown is one continuous count from your peak EOD balance during eval, and from peak intraday balance during PRO.

---

## 2. The math problem you have to respect

Two scenarios, same trade, vastly different outcomes:

**Scenario A (Eval, EOD trailing):**
- Day starts at $150,000. Take Setup A-Confluence with 1 NQ contract, 30-point stop ($600 risk, 0.4%).
- Trade goes to T1 at +30 points ($600), then to T2 at +60 points ($1,200), pulls back, you exit at +$1,000 net.
- EOD balance: $151,000. Drawdown floor moves to $146,500 (at the start of next day's session).
- You have $4,500 of room going into tomorrow. Clean.

**Scenario B (PRO, intraday trailing):**
- Same trade. Account at $150,000. Same entry, same fills.
- Trade goes to +$1,200 peak. **Drawdown floor instantly moves to $146,700.**
- Trade pulls back to +$1,000. Realized at +$1,000 = balance $151,000. Floor stays at $146,700.
- You now have $4,300 of room — *less* than you started with, even though the trade was profitable.
- If your next trade loses $1,500, you're at $149,500 — already below the original starting balance, with only $2,800 of room left. One bad day from breach.

This is why TPT's PRO accounts are notoriously brutal. Every winner you don't lock in raises the floor permanently. The framework has to account for this with aggressive realized profit-taking.

---

## 3. Setup priority for TPT 150K

| Setup | Eval (Test) | PRO | Why |
|---|---|---|---|
| **A-Confluence** | ✅ Workhorse | ✅ Workhorse | 97% retest stat, tightest stops, best R |
| **A-Standard** | ✅ Reduced size | ⚠️ 1 contract only | 85-90% stat, lower conviction |
| **B (retest entry)** | ❌ Skip | ❌ Skip | Path-dependency unverified, drawdown risk too high for 3% account |
| **C (rotation)** | ⚠️ 1 contract scalp only | ❌ Skip | Lowest edge, eats the consistency rule for small gain |
| **D (no trade)** | ✅ | ✅ | Best trade is no trade |

**Setup B is explicitly disabled** on TPT 150K until you have tick data validating the retest entry version. The MFE/MAE asymmetry from v2's analysis (avg MFE 1.07R, avg MAE 1.33R, 0% of winners had no drawdown) means the path is structurally hostile to the trade. On a 3% drawdown account, you cannot afford an unverified hypothesis. After the eval is passed and the buffer is cleared ($154,500+), reconsider as a tick-data-validated experiment with 1 contract.

---

## 4. Eval phase plan (Test, EOD trailing)

### Daily targets and pacing

- **Daily profit target: $1,000–1,500.** This is 11-17% of the $9,000 total. Keeps you under the 50% consistency cap easily, and gives you 6-9 trading days to pass.
- **Daily soft cap: $1,800.** Stop trading when hit. Don't chase a $2,500 day — it makes the consistency rule harder later.
- **Daily kill rule: −$750.** That's 0.5% of account, ~17% of total drawdown. Three losing days at this max = $2,250 hole, still recoverable. Six = breach. So three loss days max before you need to reset the approach.

### Contract sizing (eval)

| Day | Setup A-Confluence | Setup A-Standard | Setup C |
|---|---|---|---|
| Days 1-3 | **1 NQ** | 1 NQ | 1 NQ |
| Days 4-6 (if up >$2,000) | **2 NQ** | 1 NQ | 1 NQ |
| Days 7+ (if up >$5,000) | **3 NQ** | 2 NQ | 1 NQ |

This is a self-imposed scaling rule. TPT doesn't require it. The reason to use it anyway: a $4,500 drawdown on NQ doesn't survive a 50-point stop on 3 contracts ($3,000 = 67% of total drawdown on a single trade). Building the cushion first earns the right to size.

### Stop and target sizing per trade

Setup A-Confluence (the workhorse):
- Stop: opposite extreme of 9:30 candle + 4 ticks. Typical = 20-40 NQ points = $400-800 risk on 1 contract.
- T1 (50% off): the magnet (untouched extreme). At 97% retest probability, this is the structural reason for the trade.
- T2 (50% remaining off): 0.5× range past the magnet, OR by 11:00 ET, whichever comes first.
- T3 (eval only): tolerated up to 5pm if T2 didn't fill, but realized peak-to-trough giveback shouldn't exceed $300.

Setup A-Standard (no VWAP confluence):
- Same structure, 1 contract max during eval.
- Take 100% off at T1 — don't hold for T2 without confluence.

### Daily routine (eval)

| Time (ET) | Action |
|---|---|
| Pre-market | 200MA daily check, NR7 check, gap check, 10:00 ET news check |
| 9:30–9:45 | Mark `OR_H`, `OR_L`, `OR_M`, body color, body width. Do not trade. |
| 9:45–10:00 | Calculate session VWAP. Check for confluence with `OR_H` or `OR_L`. |
| 10:00 | If 10:00 ET economic release: no-trade day. |
| 10:00–10:45 | Setup A entries. T1 typically fills here. |
| 10:45–11:00 | Setup A T2 fills. Last entry window. |
| 11:00 | Time stop. Close any remaining Setup A position. Day is largely done. |
| 11:00 onwards | Walk away unless a high-conviction reset signal appears. |

### Pass timeline

Realistic expectation: **9-12 trading days to pass** with disciplined sizing.

- 9 days × $1,000/day = $9,000 (50% rule cap = $4,500/day, easily under)
- 12 days × $750/day = $9,000

Don't optimize for speed. Optimize for not breaching. The eval costs $216/month. A second month of subscription is $216. A breach costs $216 + the eval reset fee + restart of consistency rule clock + dignity. Take the time.

---

## 5. PRO phase plan (funded, intraday trailing)

### The single biggest behavior change

**Take T1 at 70% off, not 50%.** Lock more realized profit faster. The intraday trailing punishes peak-to-trough giveback, so the goal is to maximize realized P&L *at the peak*, not to leave size on for tail upside.

Revised partial structure (PRO):
- T1 (70% off at the magnet)
- T2 (30% off at 0.3× range past the magnet) — closer than the eval's 0.5× target. Get out faster.
- **No T3.** No trails. Time stop at 11:00 ET, hard.

### Sizing on PRO

The drawdown floor walks up with every new intraday equity high. This means *every prior winner shrinks your runway on the next trade*. The framework has to scale down accordingly.

| Account state | Setup A-Confluence | Setup A-Standard |
|---|---|---|
| Pre-buffer ($150,000–$154,499) | **1 NQ** | 1 NQ |
| Buffer cleared ($154,500+) | **2 NQ** | 1 NQ |
| Buffer + $5K ($159,500+) | 3 NQ | 2 NQ |
| Drawdown floor at $150,000 | 2 NQ (cushion is gone) | 1 NQ |

Critical PRO rule: **once the drawdown floor reaches $150,000 and stops trailing, you have permanent $150K floor — every new high doesn't matter for the floor anymore.** Until then, every winner walks the floor up. Build to $154,500 ASAP, then operate from there.

### Daily kill rules (PRO, stricter than eval)

1. **−$500 day → stop trading.** That's 11% of total drawdown; protect the account.
2. **One full R loss before 10:00 ET → stop.** Same logic as v2 — magnet hasn't resolved and you're already wrong.
3. **Two consecutive losses → stop.**
4. **Net peak-to-trough giveback in a single day > $750 → stop, even if green.** This is the trailing-drawdown-specific rule. If you hit +$1,500 then give back to +$750, the floor moved $1,500 on you. Not worth continuing.
5. **NR7 days, large gaps, regime-change days → no trade.**
6. **10:00 ET news release → no trade for the magnet window.**

### Buffer clearance plan

You need to reach $154,500 for clean payouts. Targets:

- Week 1: build to $152,000 (+$2,000). 1 contract only. Take T1 fast.
- Week 2: build to $153,500 (+$3,500 cumulative).
- Week 3-4: cross $154,500. Begin clean payouts.

Withdraw aggressively above $154,500. Every dollar withdrawn reduces equity, which protects the trailing drawdown floor (because the floor only walks up, never down — and withdrawals don't trigger floor moves).

### Path to PRO+ (the real prize)

PRO+ is invitation-only. Two paths cited in TPT documentation: $5,000 in profits on PRO, or a single $10,000 day. PRO+ switches you back to **EOD trailing drawdown** and **90/10 split**. This is the real goal — it's a fundamentally easier account to trade.

PRO+ targeting plan:
- Once buffer is cleared ($154,500), stop withdrawing for a week and accumulate $5K above buffer.
- That's $159,500 total.
- Submit for PRO+ invite per TPT process.
- Once on PRO+, framework reverts closer to v2 — EOD drawdown means partials can be less aggressive, T2 and even a small T3 trail become viable again.

---

## 6. The PRO survival checklist (read every morning)

1. ☐ What's my drawdown floor right now? (Check Rithmic/dashboard)
2. ☐ How much room do I have? (Balance − floor = real risk capacity)
3. ☐ Has the floor stopped trailing yet? (Floor at $150,000 = yes)
4. ☐ Am I within the buffer ($150K–$154,500) or above ($154,500+)?
5. ☐ Daily kill threshold: what dollar amount today?
6. ☐ Any 10:00 ET news? Any Tier 1 news in 9:30–11:00 window?
7. ☐ What's the 200MA position? (Setup B disabled either way for now)
8. ☐ Did yesterday have an NR7 close? (If so, today is no-fade)

If you cannot answer all 8 in under a minute before the open, don't trade today.

---

## 7. What changes from v2

The setups are unchanged. The probability statistics are unchanged. What changes:

1. **Sizing is anchored to dollar drawdown room, not fractional Kelly.** Fractional Kelly assumes you can size proportionally; with 1 NQ contract as your minimum unit on full-size, you have step-function sizing. The contract scaling table replaces the % rules.
2. **Setup B is disabled, not just downgraded.** A 3% drawdown account cannot eat the path-dependency uncertainty.
3. **T1 partial moves from 50% to 70% on PRO.** This is purely the intraday-trailing adaptation.
4. **No T3 trails on PRO.** Time stop at 11:00 is mandatory. The 91% magnet probability has fully resolved by then; everything after is unanchored to the documented edge.
5. **Daily kill rules are stricter and dollar-denominated.** $750 stop on eval, $500 stop on PRO.
6. **The 50% consistency rule shapes the daily target.** Aim low ($1,000-1,500/day), pass slow, stay legal on consistency.
7. **PRO+ is now an explicit goal.** Reverting to EOD drawdown is worth more than chasing a few extra trades on PRO.

---

## 8. Realistic outcome expectations

If the v2 framework produces ~+0.7R expectancy on Setup A-Confluence (target from v2 backtest plan), and you take ~1.5 setups per day at 1 contract with $600 average risk:

- Expected daily P&L: 1.5 × 0.7 × $600 = **+$630/day**
- Expected eval pass time: $9,000 / $630 = **14 trading days** (3 weeks)
- Expected drawdown during eval: ~$1,500-2,000 max if you hit a 3-loss streak
- Expected PRO buffer clearance: ~7 trading days at +$630/day = $4,500 above start
- Expected PRO+ qualification: ~15-18 PRO trading days at +$630/day to hit $5K above buffer

These numbers are illustrative, not promised. The +0.7R assumes the v2 backtest delivers — which it must be validated to do before deploying capital on TPT. **Run the backtest first. Verify expectancy on the 232-day window with realistic slippage. Forward-test on 60+ days of out-of-sample data. Only then take the eval.**

If +0.7R doesn't hold up in OOS testing, the framework needs to be rebuilt before risking the $216 eval fee, never mind the PRO account.

---

## 9. The honest assessment

TPT 150K with full-size NQ is a real challenge for this framework. The 3% drawdown is tight relative to NQ's volatility, the intraday trailing penalizes everything we'd want to do on PRO (let winners run, scale into setups, hold trails), and the consistency rule constrains the eval pacing.

What makes it viable anyway:
- The 97% retest stat on Setup A-Confluence is the rare edge that survives even pessimistic execution assumptions.
- The 30-50 point typical stops on Setup A fit cleanly inside the $4,500 budget.
- The hard 11:00 ET time stop matches both the documented edge window and the intraday-trailing risk profile.

What would make it not viable:
- Trying to trade Setup B on PRO before tick-data validation
- Letting any single trade risk more than $1,000 (22% of total drawdown)
- Skipping the OOS forward test and going live on the eval immediately
- Ignoring the 50% consistency rule and having a $4,500 day in week 1

The framework is built to keep you on the safe side of all four. Followed honestly, it should pass the eval and clear the PRO buffer. The variable that matters most is whether your live execution actually achieves the +0.7R expectancy — and that's something only forward-testing can answer.
