---
name: "pabrai-stock-analysis"
description: "Analyze any stock the way Mohnish Pabrai would: Dhandho test, fundamentals, management and 10-year track record, asymmetric valuation, mistakes checklist, sizing and a buy-zone verdict."
---

# Pabrai Stock Analysis

Input: one ticker (any market). Output: a one-page Dhandho memo ending in a clear verdict and a buy-zone price. Work from primary sources (annual reports / 10-K, quarterly releases, proxy, insider filings) and date-stamp every number.

## 1. Gather the facts
- Price and date, shares outstanding (diluted), market cap, cash, debt, net debt, enterprise value.
- 10 years (or since listing) of: revenue, operating margin, net income, operating cash flow, capex, FCF, FCF per share, book value per share, share count, ROIC/ROE, dividends, buybacks (amount and average price).
- Latest annual report + last 4 quarterly releases + latest proxy (insider ownership, pay plan) + 12 months of insider transactions + major 13F holders.
- Save the data to a file and compute ratios in code; never estimate figures in prose.

## 2. The Dhandho test (pass / fail with evidence for each)
1. Existing business with a long record (not a start-up or story).
2. Simple business - explain it in three sentences.
3. Distressed business or distressed industry right now (that is where the price comes from).
4. Some durable advantage (cost position, assets that cannot be replicated, switching costs, scale, licences).
5. Few bets, big bets, infrequent bets - is this good enough to be one of ~10 positions?
6. Any arbitrage / mispricing angle (spin-off, holding discount, replacement-cost gap).
7. Large margin of safety - price at or below ~50% of conservative intrinsic value.
8. Low risk, high uncertainty - the market is confusing uncertainty with risk.
9. Clone check - who smart already owns it, and did I still do my own work?

## 3. Business quality and fundamentals
- How it makes money, who the customers are, concentration, cyclicality, rate of change in the industry.
- Normalized earnings: use average margins across a full cycle, not the peak or trough year.
- Balance sheet stress test: can it survive two bad years with no access to capital markets?
- Unit economics where relevant (cost per ton vs price, dayrate vs breakeven, recurring revenue %, churn).

## 4. Management review
- Ownership: do insiders own meaningful stock bought with their own money? Recent insider buys/sells.
- Capital allocation scorecard over 5-10 years: buybacks (were they below intrinsic value?), acquisitions (returns achieved), dividends, debt taken/repaid, dilution.
- Candor: compare what management promised 3-5 years ago (letters, calls) with what happened.
- Pay: tied to per-share value and returns on capital, or to size and adjusted EBITDA? Do buybacks benefit owners, or mostly enrich managers through stock pay (Pabrai's objection to NVR)?
- Outlier test: does the 5-20 year record show unusual energy, creativity and capital allocation? Judge by record, not by meetings or stated plans.
- Red flags: related-party deals, frequent CFO/auditor changes, restatements, promotional tone, key-person risk without succession.

## 5. Track record
Table of the 10-year history with CAGRs for revenue, FCF/share, book value/share, share count. Note how the company behaved in its last downturn (did it survive without dilution or bankruptcy?). Any past wipe-out of equity holders is a permanent note in the file.

## 6. Valuation - think in scenarios, not points
- Floor / downside: liquidation value, replacement cost of assets with a haircut, net cash, or trough earnings x trough multiple.
- Base: normalized FCF x a conservative multiple (8-12x for average businesses, more only for real compounders), plus excess cash.
- Upside: what it is worth in 2-3 years if the thesis plays out.
- Assign probabilities and compute expected value.
- Asymmetry ratio = (upside - price) / (price - downside). Pabrai wants roughly 3:1 or better: heads I win, tails I don't lose much.
- The doubling test: can it plausibly be worth 2x in 2-3 years with low risk of permanent loss?
- The payback test: how many years of conservative cash flow return the whole purchase price? Pabrai looks for roughly 2-4 years. Report the number; if it is longer, say whether the case rests on this being a rare long-term compounder.

## 7. Mistakes checklist (built from Pabrai's and other great investors' errors)
Answer each yes/no with one line of evidence:
- Leverage that could force a sale or restructuring?
- Exposure to foreign competition, technological obsolescence, or a fast-changing industry?
- Customer or supplier concentration?
- Does the thesis depend on a commodity price, rate or currency I cannot predict?
- Are current earnings near a cyclical peak?
- Dilution history or large option grants?
- Regulatory, legal, environmental or country/capital-control risk?
- Financial company whose management ethos I cannot verify?
- Accounting quality: cash flow tracking earnings? Aggressive adjustments?
- Key-person risk without a successor?
- Liquidity: can I exit if wrong?
- Pre-mortem: if this goes to zero, what most likely caused it?
- Am I anchored on someone else's thesis or a past price?
- Would I be comfortable if the market closed for five years?

## 8. Position sizing
- Start from fractional Kelly: estimate win probability and payoff ratio, take 1/4 to 1/2 of the Kelly fraction.
- Pabrai's practice: ~10 positions, initial buys around 5-10% of the portfolio, larger only when odds are overwhelming and the downside is protected by assets or cash. Never use leverage or margin.
- Build in tranches; add only if the thesis is intact and price is still in the buy zone.

## 9. Holding and selling
- Don't sell just because it doubled - selling Ferrari early was one of his biggest regrets; let great businesses compound.
- State which kind of holding this is, because the sell rule differs:
  - Great business (durable moat, long runway): hold through fair value and moderate overpricing. Sell only if it is egregiously overpriced, the moat is in clear long-term decline, or management integrity is in question. Let winners grow past their starting size, and don't add to weak positions to replace them.
  - Cyclical or asset-value bet: sell when price clearly exceeds intrinsic value with no growth to close the gap, when the thesis breaks, or when integrity is in question. (Keeping this separate rule for cyclicals is this skill's judgment, not a Pabrai quote.)
- If the price falls, ask whether the cause is temporary or permanent, and act only on clear evidence that it is permanent.
- Give theses 2-3 years; volatility is not risk.

## 10. Output format
1. Verdict line: BUY ZONE (now) / WATCHLIST (buy below X) / TOO HARD / PASS.
2. Snapshot table (price/date, market cap, EV, net debt, P/FCF, EV/EBITDA, FCF yield, share-count change).
3. Dhandho scorecard (9 items, pass/fail).
4. Management and track-record summary (5-6 lines + 10-year table).
5. Valuation: floor / base / upside per share, probabilities, asymmetry ratio, buy-zone price.
6. Checklist failures and the pre-mortem.
7. Suggested position size and what would make you add or sell.
8. Sources with dates. State clearly this is research, not personalized financial advice.