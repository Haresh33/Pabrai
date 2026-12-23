---
name: "pabrai-checklist-analysis"
description: "Use instead of pabrai-stock-analysis whenever the user asks to assess or analyze a stock: full Pabrai memo plus every checklist question marked Blue, Red or N/A."
---

# Pabrai Checklist Analysis

Input: one ticker (any market). Output: a full Dhandho memo with ALL facts gathered, then EVERY checklist question in section 7 answered Blue, Red or N/A, then a red-flag review and a verdict. Never skip, merge or summarize away checklist questions - the user wants all of them every time.

Work from primary sources (annual report / 10-K / 20-F, last 4 quarterly releases, proxy, insider filings, 13F holders) and date-stamp every number. Save data to a file and compute ratios in code; never estimate figures in prose.

## 1. Gather the facts
- Price and date, diluted shares, market cap, cash, debt, net debt, enterprise value.
- 10 years (or since listing): revenue, operating margin, net income, operating cash flow, capex, FCF, FCF/share, book value/share, share count, ROIC/ROE, dividends, buybacks (amount and average price).
- Debt detail: maturities by year, interest rates (fixed/floating), covenants, off-balance-sheet obligations, pension deficit, leases.
- Latest proxy (insider ownership, pay plan), 12 months of insider transactions, major 13F / superinvestor holders.
- Workforce: headcount, % unionized, major labor contracts and expiry dates, recent strikes.
- Sentiment context: price vs 52-week high, valuation vs its own 5-10 year history and peers, analyst stance, recent media / narrative around the industry.

## 2. Dhandho test (Blue / Red, with evidence)
1. Existing business with a long record (not a start-up or story).
2. Simple business - explain it in three sentences.
3. Distressed business or distressed industry right now.
4. Durable advantage (cost, irreplaceable assets, switching costs, scale, licences).
5. Good enough to be one of ~10 positions (few bets, big bets, infrequent bets)?
6. Arbitrage / mispricing angle (spin-off, holding discount, replacement-cost gap).
7. Price at or below ~50% of conservative intrinsic value.
8. Low risk, high uncertainty - is the market confusing the two?
9. Clone check - who smart owns it, and has my own work confirmed it?

## 3. Business quality and fundamentals
- How it makes money, customers, concentration, cyclicality, rate of industry change.
- Normalized earnings: average margins across a full cycle, not peak or trough.
- Stress test: survive two bad years with no access to capital markets?
- Unit economics where relevant (cost per unit vs price, breakevens, recurring revenue %, churn).

## 4. Management review
Ownership and insider buying/selling; 5-10 year capital allocation scorecard; promises 3-5 years ago vs results; pay design; whether buybacks benefit owners or mostly enrich managers through stock pay (Pabrai's objection to NVR); whether the 5-20 year record shows outlier energy, creativity and capital allocation (judge by record, not by meetings or stated plans); red flags (related parties, CFO/auditor churn, restatements, promotional tone, key-person risk).

## 5. Track record
10-year table with CAGRs for revenue, FCF/share, book value/share, share count. How it behaved in its last downturn. Any past wipe-out of equity holders is a permanent note.

## 6. Valuation - scenarios, not points
- Floor: liquidation value, haircut replacement cost, net cash, or trough earnings x trough multiple.
- Base: normalized FCF x conservative multiple (8-12x average businesses, more only for real compounders) + excess cash.
- Upside: value in 2-3 years if the thesis plays out.
- Probabilities and expected value. Asymmetry ratio = (upside - price) / (price - downside); want ~3:1 or better.
- Doubling test: plausibly worth 2x in 2-3 years with low risk of permanent loss?
- Payback test: years of conservative cash flow needed to return the whole purchase price. Pabrai looks for roughly 2-4 years. Report the number; if it is longer, say whether the case rests on this being a rare long-term compounder.

## 7. The checklist - answer EVERY question

### Marking rules
- **Blue** = no issue; one line of evidence with source/date.
- **Red** = potential issue, or a gray area. Gray areas are Red so they get reviewed.
- **Red (unverified)** = could not answer from available sources. Following Pabrai's process, an unanswered question is a diligence gap, not a pass; list what would answer it.
- **N/A** = genuinely does not apply to this business (say why in a few words, e.g. "no debt", "not a financial company").
- Write questions so that Blue = safe. Do not drop or combine questions.
- Work in two passes. After the first pass, research every Red (unverified) item again and re-mark it before writing the memo; only what still cannot be answered stays unverified. Pabrai's own first run typically leaves 20-30 questions open, and he reruns the list after researching them.
- Context for the Red count: Pabrai says about 15 reds out of roughly 200 questions is typical for him. His Reds exclude gray areas and this list counts them as Red, so expect a higher count here. Judge the Reds one by one, not by the total.
- Present as a table per category: # | Question | Mark | Evidence. One row per question.
- The "Lesson" tags are illustrative cases of how investors lost money on that risk; keep them in the table as a short note when the mark is Red.
- Section O (sentiment and tailwinds) is informational: mark and evidence every question like the others, but count it separately and do not let it drive the verdict on its own.

### A. Circle of competence and the business
1. Can I explain how the business makes money in three sentences?
2. Do I understand what drives revenue and costs for the next 5-10 years?
3. Has the business existed through at least one full downturn?
4. Is the thesis based on facts in filings, not a story about the future?
5. Is the industry slow-changing rather than fast-changing?
6. Would I still understand the business if the CEO stopped explaining it?
7. Is this outside the "too hard" pile?
8. Have I read the latest annual report and last 4 quarterly releases myself?

### B. Leverage and balance sheet (biggest cause of failure - most weight)
9. Is net debt / normalized EBITDA comfortable (roughly under 2x for average businesses)?
10. Can it survive two bad years with no access to capital markets?
11. Are debt maturities spread out, with no wall due in the next 2-3 years?
12. Is interest coverage strong at trough earnings, not just current earnings?
13. Is the debt mostly fixed-rate, or is floating-rate exposure manageable?
14. Are covenants loose enough that a bad year will not trigger a default? (Lesson: Horsehead Holdings)
15. Is the business free of reliance on short-term funding that can vanish overnight? (Lesson: Lehman, Bear Stearns; Pabrai's Delta Financial)
16. Are off-balance-sheet obligations (leases, guarantees, purchase commitments) small?
17. Is any pension deficit small relative to market cap and cash flow?
18. Is the company free of large contingent liabilities (litigation, environmental cleanup)?
19. Does the parent / holding company avoid stacking debt on top of subsidiary debt?
20. Is the company free of near-term need to raise equity?
21. Is the company not dependent on asset sales or refinancing to stay solvent?
22. Were past downturns survived without dilution, rescue financing or bankruptcy?
23. Is the capital structure simple (no exotic preferreds, toxic converts, payment-in-kind notes)?
24. Is working capital healthy (no stretching payables or factoring receivables to fund operations)?

### C. Moat and competition
25. Is there a clear, nameable advantage (cost, scale, switching costs, network, licence, irreplaceable asset)?
26. Has return on capital stayed high for 10 years, showing the moat is real?
27. Is the moat widening rather than shrinking?
28. Can the business resist low-cost foreign or offshore competition? (Lesson: Dexter Shoe, Berkshire textiles)
29. Is it safe from technological obsolescence in the next 10 years? (Lesson: Kodak, BlackBerry)
30. Is the moat more than brand alone with fickle, switching customers? (Lesson: Kraft Heinz)
31. Would a well-funded new entrant struggle to win share?
32. Is pricing power real - has it raised prices without losing volume?
33. Is the industry rational (oligopoly or disciplined) rather than prone to price wars?
34. Is the moat independent of a commodity price, rate or currency I cannot predict? (Lesson: ConocoPhillips 2008, Energy Future Holdings)
35. Is the moat free of dependence on a single patent, licence or contract that can expire?
36. Is it safe from disintermediation by a platform, customer or supplier moving into its space?
37. Is the industry free of overcapacity or a wave of new supply coming?
38. Is the business free of dependence on a government subsidy, tariff or quota?
39. Is it a win-win business for customers, suppliers, employees and society? (Lesson: Valeant)
40. Would customers be upset if the company disappeared tomorrow?
41. Is market share stable or rising over 5 years?
42. Is the business more than one product or one hit?

### D. Management integrity and continuity
43. Would the death or departure of the CEO leave the business largely unharmed?
44. Is there a credible, named successor or deep bench?
45. Does management have a record of honesty - promises 3-5 years ago kept?
46. Do letters and calls admit mistakes plainly?
47. Is the tone non-promotional (no hype, no constant "transformations")?
48. Is the company free of related-party transactions that benefit insiders?
49. Has there been no recent CFO, auditor or board turnover without a clear reason?
50. No history of restatements, regulatory sanctions or fraud allegations? (Lesson: Tesco 2014, Wirecard)
51. Is the board independent and able to challenge the CEO?
52. Do incentives avoid pushing staff toward misconduct to hit targets? (Lesson: Wells Fargo accounts scandal)
53. Does management live modestly relative to the company (no excess perks, jets, empire-building)?
54. Is management focused on per-share value rather than size?
55. Are guidance and disclosures conservative rather than consistently missed?
56. Does management treat minority shareholders fairly (no dual-class abuse, no squeeze-outs)?
57. Is there a controlling shareholder whose interests align with minorities (or none)?
58. Is the company free of political connections it depends on?

### E. Ownership and capital allocation
59. Do insiders own a meaningful stake bought with their own money?
60. Have insiders been net buyers (or at least not heavy sellers) in the last 12 months?
61. Is pay tied to per-share value and returns on capital, not adjusted EBITDA or revenue?
62. Were buybacks done below intrinsic value rather than at peaks?
63. Have acquisitions earned good returns rather than destroying value?
64. Has the share count been flat or falling over 10 years (no persistent dilution)?
65. Are option and stock grants modest (under ~2% of shares a year)?
66. Is the dividend covered by FCF, not debt?
67. Is excess cash returned or reinvested well, not hoarded or wasted?
68. Has reinvestment earned returns above the cost of capital?
69. Are smart, long-term investors among the holders (clone check)?
70. Is the company free of a pending large, transformational acquisition?

### F. Accounting quality
71. Does operating cash flow track net income over 5 years?
72. Is FCF close to reported earnings (low capex disguised as growth)?
73. Are "adjusted" figures close to GAAP / IFRS figures?
74. Are receivables and inventory growing no faster than revenue?
75. Are capitalized costs (software, development, customer acquisition) modest?
76. Is goodwill a small share of equity, with no history of big write-downs?
77. Is revenue recognition straightforward (no large bill-and-hold, channel stuffing, or long-term contract estimates)?
78. Is the auditor reputable, with clean opinions?
79. Are segment disclosures detailed enough to verify the thesis?
80. Are tax rates normal and sustainable (no reliance on one-off benefits)?

### G. Earnings, cyclicality and commodities
81. Are current earnings not near a cyclical peak?
82. Are current margins at or below the 10-year average?
83. Does the thesis work without predicting commodity prices, rates or FX?
84. Has the company stayed profitable through its last downturn?
85. Is the business free of large exposure to one end market that is booming?
86. Is inventory free of big price-swing risk?
87. Are input costs hedged or passable to customers?
88. Is growth organic rather than bought with acquisitions?

### H. Customers, suppliers and ecosystem
89. Is no single customer above ~10% of revenue?
90. Is the company free of dependence on one supplier or one geography for key inputs?
91. Are customers financially healthy?
92. Is revenue recurring or repeat rather than one-off?
93. Are contracts long-term or sticky?
94. Is the company not reliant on a single distribution channel or platform it does not control?
95. Are customer complaints, churn and reviews benign?
96. Is the company free of dependence on aggressive pricing to vulnerable customers?

### I. Labor, unions and pensions
97. Can unions NOT hold the business hostage (strike able to shut it down)? (Lesson: Hostess 2012)
98. Are labor contracts free of costs locked above industry levels? (Lesson: GM legacy costs, US Air)
99. Are major labor contracts not expiring into a likely confrontation?
100. Is the company free of recent strikes or serious labor disputes?
101. Are pension and retiree health obligations manageable?
102. Is key talent retained (low turnover in critical roles)?

### J. Regulatory, legal, environmental, country
103. Is the business free of regulatory risk that could cap prices or returns?
104. Is there no major pending litigation that could threaten the company?
105. Is environmental liability small and provisioned?
106. Is the business free of exposure to a single government contract or policy?
107. Is the home country free of capital controls or expropriation risk?
108. Is the currency stable, or is FX risk manageable?
109. Are corporate-governance and minority-holder protections strong in that jurisdiction?
110. Is the company free of sanctions, export-control or tariff exposure that could cut a major market?
111. Is the tax regime stable for this business?
112. Is there no product-liability or safety risk that could become existential?

### K. Financial companies (mark N/A if not a financial)
113. Can I verify the management ethos and underwriting culture? (Lesson: Salomon)
114. Is leverage (assets/equity) conservative for its type?
115. Is funding stable (deposits, long-term) rather than wholesale/short-term?
116. Are credit losses through the last cycle known and survivable?
117. Is the loan or insurance book free of concentration in one risky asset class? (Lesson: Irish banks 2008)
118. Are reserves conservative, with favorable development history?
119. Is the business free of opaque derivatives exposure?
120. Is regulatory capital comfortably above minimums?

### L. Valuation and price
121. Is price at or below ~50% of conservative intrinsic value?
122. Is downside protected by assets, net cash or trough earnings?
123. Is the asymmetry ratio at least ~3:1?
124. Does it pass the doubling test (2x in 2-3 years with low risk)?
125. Is valuation based on normalized, not peak, earnings?
126. Is the price low because of temporary distress, not permanent decline?
127. Does it still look cheap using a conservative multiple?
128. Is there a catalyst or a simple reason the gap closes (not required, but helpful)?

### M. Psychology and process
129. Am I free of anchoring on someone else's thesis or a past price?
130. Have I done my own work beyond cloning?
131. Have I written a pre-mortem, and is the most likely cause of loss acceptable?
132. Would I be comfortable if the market closed for five years?
133. Would I buy more if the price fell 50%?
134. Am I free of FOMO from recent price momentum?
135. Have I sought out the best bear case and answered it?
136. Is this better than my existing holdings (opportunity cost)?
137. Am I avoiding over-confidence from a past win in a similar stock?
138. Are all "Red (unverified)" items either resolved or explicitly accepted?

### N. Liquidity and position
139. Is the stock liquid enough to exit if I am wrong?
140. Is the position sized so a total loss is survivable?
141. Is no leverage or margin used to buy it?
142. Does it avoid concentrating the portfolio in one sector, country or risk factor?
143. Do I know in advance what would make me sell (thesis break, integrity issue, price far above value)?

### O. Sentiment and tailwinds (informational - does not drive the verdict alone)
Pabrai buys what the market dislikes; a popular theme is usually already in the price. This section separates a real tailwind from hype.
144. Is there a real, durable industry tailwind backed by spending or demand data, not just headlines? (e.g. AI-driven demand for cybersecurity)
145. Is the tailwind NOT already priced in - valuation at or below its own history and peers?
146. Is the stock out of favor (well off highs, negative sentiment, cautious analysts)?
147. Does the thesis work on today's numbers without relying on the popular story?
148. Will the moat hold even as capital floods into the sector and attracts new competitors?

## 8. Red-flag review (Pabrai's final step)
List every Red and Red (unverified) item from sections A-N. For each: why it is red, whether it is manageable, what would change the mark, and whether it alone is reason to walk away. Leverage and integrity Reds weigh most. Note section O Reds separately as context (e.g. "hype may be priced in"), not as dealbreakers. Then decide.

## 9. Position sizing
Fractional Kelly (1/4 to 1/2). Pabrai's practice: ~10 positions, initial 5-10%, larger only with overwhelming odds and asset/cash-protected downside. Never use leverage or margin. Build in tranches.

## 10. Holding and selling
First state which kind of holding this is, because the sell rule differs:
- Great business (durable moat, long runway): don't sell because it doubled, reached fair value or looks somewhat overpriced (his Ferrari and Micron regrets; he calls selling too soon his biggest mistake). Sell only if it is egregiously overpriced, the moat is in clear long-term decline, or management integrity is in question. As a yardstick, he does not call Costco at about 50x earnings egregious. Let winners grow past their starting size, and don't add to weak positions to replace them.
- Cyclical or asset-value bet: sell when price far exceeds intrinsic value with no growth to close the gap, the thesis breaks, or integrity is in question. (Keeping this separate rule for cyclicals is this skill's judgment, not a Pabrai quote.)
- If the price falls, ask whether the cause is temporary or permanent, and act only on clear evidence that it is permanent.
 Give theses 2-3 years; volatility is not risk.

## 11. Output format (always all of it)
1. Verdict line: BUY ZONE (now) / WATCHLIST (buy below X) / TOO HARD / PASS, plus counts for A-N: Blue x, Red y (of which unverified z), N/A w; and section O separately.
2. Snapshot table (price/date, market cap, EV, net debt, P/FCF, EV/EBITDA, FCF yield, share-count change).
3. Business summary and fundamentals.
4. Dhandho scorecard (9 items, Blue/Red).
5. Management and 10-year track-record table.
6. Valuation: floor / base / upside per share, probabilities, asymmetry ratio, buy-zone price.
7. Full checklist, all 148 questions, tables A-O, each Blue / Red / N/A with evidence, one row per question.
8. Red-flag review and pre-mortem.
9. Open diligence list (what would resolve each unverified item).
10. Position size and add/sell triggers.
11. Sources with dates. State clearly this is research, not personalized financial advice.

Because the output is long, deliver the full memo as a document the user can keep (Docs artifact type when available, otherwise a self-contained HTML artifact), and put the verdict line plus the Red list in the chat reply.