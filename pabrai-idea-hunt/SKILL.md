---
name: "pabrai-idea-hunt"
description: "Find Mohnish Pabrai-style stock ideas (cloning superinvestors, below-replacement-cost cyclicals, cannibals, spin-offs, unloved markets) and return a ranked shortlist."
---

# Pabrai Idea Hunt

Goal: surface 3-10 candidates that a Dhandho investor would bother to study, then hand the best 2-3 to the `pabrai-stock-analysis` skill. Pabrai's own words of guidance: few bets, big bets, infrequent bets. Most weeks this skill should end with "nothing worth doing" - that is a valid answer.

## Inputs (all optional)
- Region / exchange, sector, market-cap floor, a theme the user is curious about.
- If none given, hunt globally.

## Step 1 - Clone first (Pabrai openly calls this his main idea source)
Pull the latest disclosures and note NEW buys and ADDS, the price paid, and whether the stock still trades near or below that price:
- Pabrai, in this order:
  1. Pabrai Wagons ETF (WAGN, NYSE Arca) holdings and its SEC reports. It replaced the WAGNX mutual fund in February 2026 and is the best public view of his non-US names (Turkey, India, Kazakhstan, Canada). Do not use WAGNX pages; they are stale.
  2. Dalal Street LLC 13F (SEC CIK 1549575). It covers US-listed stocks only, so it is a small slice: in June 2026 he said about 70% of his portfolio was in Turkey. Never present the 13F as his whole portfolio.
  3. Indian exchange shareholding filings (>1% holders) and Turkish disclosures (KAP).
  4. His recent talks and transcripts at chaiwithpabrai.com, for the reasoning behind a position.
- Check direction, not just presence: a name he still holds may be one he is cutting. Compare with the prior quarter before calling it a clone signal.
- His peers / clone sources: Berkshire Hathaway (Greg Abel has been CEO since January 2026, so credit new buys to him, not Buffett), Li Lu (Himalaya Capital), Guy Spier (Aquamarine; closed to outside investors and became a family office in 2026, still files a 13F but rarely trades), Packer & Co, Prem Watsa (Fairfax), Seth Klarman (Baupost), plus Dataroma superinvestor lists.
- Written theses: Value Investors Club (free access is delayed, about 60 days by Pabrai's account) and SumZero (paid). Pabrai names VIC and Dataroma as his main sources. Skim the newest VIC pages, and older write-ups where the price is still near or below the write-up price.
- Record: ticker, who bought, when, approx cost, current price, % gap. A clone is only a lead - never a reason to buy.

## Step 2 - Run the five hunting grounds
Use WebSearch/WebFetch (SEC EDGAR, company IR, stockanalysis.com, screeners). Always date-stamp every price.

A. Capital-starved cyclicals (Pabrai's coal and offshore-driller thesis)
- Industry capex below depreciation for 3+ years; little or no new supply ordered.
- Enterprise value below ~50-60% of replacement cost of the assets.
- Net debt / normalized EBITDA under ~1.5x (leverage is what kills cyclicals).

B. Uber-cannibals (Munger's "cannibals", Pabrai's Uber Cannibals framework)
- Share count down >=4% per year over 3+ years.
- Buybacks done at sensible prices (roughly <12x FCF or below book for cyclicals).
- Returns on equity / capital above 15% through a cycle.

C. Cheap with a fortress balance sheet
- EV / FCF under ~8, or net cash >25% of market cap.
- Business not in structural decline faster than the cash it throws off.

D. Spin-offs, "spawners" and holding-company discounts
- Spin-offs under 2 years old, parents that keep spawning new businesses, sum-of-parts gap >40% (Fiat/Ferrari, Edelweiss, Constellation/Topicus/Lumine patterns).

E. Fear-driven distress in an industry or country
- Stock at multi-year lows because of a narrative (AI disruption, sanctions, currency crisis, commodity trough, regulation) while the company itself is solvent and still earning.
- Unloved geographies Pabrai has used: India, Turkey, Kazakhstan, Korea, Japan.

## Step 3 - Kill fast (the too-hard pile)
Drop anything that fails any of these:
- Cannot explain how it makes money in three sentences.
- High rate of change in the industry (Pabrai: invest where change is slow).
- Heavy leverage, repeated dilution, or a history of equity wipe-outs without a clean restructuring.
- Management integrity doubts, related-party dealings, aggressive accounting, excessive management pay, or buybacks that mostly enrich managers through stock pay.
- A financial company whose management ethos you cannot judge (his Delta Financial lesson).
- Thesis that only works if a commodity price or rate goes your way.

Then apply the payback test: at today's price, how many years of conservative cash flow return the whole purchase price? Pabrai looks for roughly 2-4 years. Show the number for each candidate. A longer payback is not an automatic kill for a rare long-term compounder, but say that is the case being made.

## Step 4 - Output
A short ranked table, newest data first:

| Ticker | Hunting ground | Why it is cheap (the fear) | Why the fear may be temporary | Key number | Clone signal |

Then 1-2 lines per name on what would have to be true for it to double in 2-3 years. Recommend the top 2-3 for `pabrai-stock-analysis`. End with: data sources with dates, and a note that this is research, not investment advice.