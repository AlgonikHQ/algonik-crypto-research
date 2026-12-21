# Research log

Newest first. Figures are percentages of position size. No trades are being placed.

## 21 December 2026 - "Only trade the Migrated column": tested, and it fails

**The advice.** A popular memecoin tip says to ignore brand-new launches and only buy tokens in the "Migrated" column: pump.fun tokens that finished their bonding curve and moved to a normal trading pool. The usual second half is "and only buy memes you recognise". That part can't be written down as a rule a computer could follow, so we didn't test it. This entry covers the "migrated only" part.

**How we tested it.** As always, the rules were written and committed before we looked at any result: what counts as migrated, three ways of selling, the costs, and the pass bar. The data was split by date, and the newest part was held back for a final check.

- Our logger has been following tokens that pass our safety filter for two hours each, pricing them with real sell quotes every couple of minutes. Those quotes already include pool fees and price impact. We added network fees on top.
- Migrated = the token's pool is on PumpSwap (where pump.fun tokens move after the curve) and the token itself is a pump.fun token. Each token counted once.
- 312 migrated tokens on 31 days (9 November - 9 December).
- Three exits: hold for two hours; sell half at 2x and trail the rest; sell after 30 minutes.

**Results (average per trade, after costs):**

- Hold two hours: -58%. The typical (median) token was down about 91%. Only 11% made money.
- Sell half at 2x, trail the rest: -37%.
- Sell after 30 minutes: -31%.
- None came close. The best one was no better than selling at a random moment, and all three failed our test for luck.
- The migrated tokens did *worse* than the other tokens our logger followed on the same days. About four in ten migrated tokens were worth less than 5% of the stake, or could not be sold, at some point in the two hours, against about one in eleven of the others.
- We checked that the collapse is real and not a quirk of the sell quotes: the plain price data tells the same story (median price after two hours about 12% of the entry price). For about 5% of tokens (17), the sell quotes and the price data disagreed. Valuing those at the price data instead moves the two-hour average from -58% to about -50%. No verdict changes.

**Decision:** closed at the first stage. The held-back data was never opened. One caveat: our logger can only follow ten tokens at once, so this covers the migrated tokens it happened to pick up (first come, first served), not every migrated token.

**What this means.** Finishing the bonding curve isn't a quality signal. In our data, migrated tokens fell harder than the rest. The logger still switches off on 31 December as planned.

## 3 December 2026 - Track A's last question closed; a forward watch starts

**Track A (new launches): a better exit doesn't rescue it. Closed.** The last open question was whether a smarter way of selling could turn the tokens that pass our filter profitable. Rules were written and committed before any result was looked at: seven exit rules, a pass bar, and data split by time, with the newest part held back.

- Tested on 1,662 tokens our logger followed for two hours with real sell quotes (9-23 November, 15 days). Costs: an allowance for the gap between a quote and a real trade, plus network fees.
- Seven exits: take-profit with a stop-loss (two versions), trailing stops (two widths), selling after 30 or 60 minutes, and selling in three steps as the price rises.
- All seven lost money after costs: from -11.7% (take profit at 1.5x, stop at -25%) to -19.4% (sell after 60 minutes) on average per trade. None came close to the pass bar.
- Selling early does cut losses. Holding for the full two hours lost 24.2% on average, and five of the seven rules beat selling at random times. But losing less is not winning.
- One of eight allowed rules was left unused on purpose. The held-back data was never opened.

**Decision:** Track A has no open questions left. The logger will be switched off on 31 December and its data archived. The stablecoin watch (Track B) keeps running.

**Forward watch: Bitcoin when funding is negative (recording only, no money).** In November, one rule came close (Track E): hold Bitcoin only on days when futures traders' average funding rate over the previous seven days was negative, and sit in cash otherwise. It failed our test for luck (0.91 against 0.95) once we counted the 12 rules tried to find it, and the same rule failed on Ethereum, so it was not a pass.

Instead of loosening the bar, we're testing the same rule, unchanged, on data that didn't exist when it was chosen. Rules were committed before the first day was recorded:

- Recording starts 4 December 2026. One reading a day; no money placed.
- Same trading costs as before. To pass, it must beat simply holding Bitcoin on a risk-adjusted basis, have a smaller worst fall, beat random timing with the same time in the market, beat its own opposite, and clear the luck test, still counting the 12 tries.
- It is judged once, when there are both 180 days of records and at least 25 days in the market: June 2027 at the earliest, later if the signal is rarely on. If it hasn't been in the market for 25 days within two years, it closes as "not enough signals".
- We won't post running results before then. Looking early and stopping when it looks good is one of the mistakes this method exists to prevent.

## 28 November 2026 - Correction: our "collapsed within 2 hours" figures were overstated

An audit of the logger found a measuring error in how we judged what happened to a token in the two hours after a bot could have bought it. We compared later readings with one taken when the pool was first spotted, a few minutes *before* a bot could actually buy. New pump.fun launches often spike in their first minutes and fall back before that point. So a token still trading normally could be counted as collapsed, and its value after two hours looked lower than it was. The error grew in late November, as the pools we check were caught higher in their launch spike, which is why our daily figures seemed to get worse.

Corrected figures, recomputed on the same windows:

| Entry | Claim | Was | Corrected |
|---|---|---|---|
| 7 Nov | Passing tokens that collapsed within 2 hours | 27.5% | 2.9% |
| 7 Nov | Rejected tokens that collapsed | 61.7% | 28.3% |
| 7 Nov | Passing tokens that doubled | none | none |
| 21 Nov | Passing tokens that collapsed within 2 hours | 42.5% | 11.8% |
| 21 Nov | Rejected tokens that collapsed | 78.7% | 39.6% |
| 21 Nov | Median passing token after 2 hours | 0.61x | 0.98x |
| 21 Nov | Median rejected token after 2 hours | 1.00x | 1.00x |
| 21 Nov | Touched 2x, rejected vs passing | 20.2% vs 10.0% | 12.0% vs 6.6% |
| 21 Nov (follow-up study) | Collapsed, most volatile flag | 94% | 61% (15% without it) |

What this changes: our filter separates good from bad more clearly than we reported. Far fewer passing tokens collapsed than rejected ones. We withdraw the claim that the median passing token lost about 40% in two hours; it was roughly flat. Rejected tokens still touched 2x about twice as often, and the most volatile pools were still the most likely both to double and to collapse, though less extremely than we said.

What is unchanged: Track A's retirement was judged on live sell quotes for the tokens we followed, not on these readings, so the verdict stands, as do the follower results (10% reached 1.5x; simulated exit −12.8% on average) and the round-trip costs. The six follow-up rules compared prices at the moment of entry with later prices taken the same way, so their results (all lost money after costs, −8.5% to −51.2%) stand. Tracks B to F use different data and are unaffected.

The fix: every token is now judged from the first reading taken after a bot could have bought, and only against readings taken the same way. We also added an alert for a gap in the data we found on 25 November, when our data source returned new pools without liquidity values for about three hours.

## 21 November 2026 (later) - Three more ideas tested, none passed

Same standards throughout: rules committed before any test, real costs, random-timing and buy-and-hold benchmarks, a Deflated Sharpe bar, newest data held back.

**Track D: BTC/ETH trend-following (long or cash).** 10 rules on 2018-2022. One survivor on BTC (price above its 100-day average) plus a volatility-sized version. Both failed validation on 2023-2024: Sharpe 1.41 and 1.43 against 2.01 for holding, half the return, and deeper drawdowns (-38% against -26%). The design-period edge came mostly from sitting out two crashes, not from timing. Closed. Locked data (2025 onwards) never opened.

**Track E: funding rates as a spot signal (BTC/ETH).** 6 rules on 2019-2022. Stepping aside when funding was high did not help. Holding BTC only while 7-day funding was negative came closest (Sharpe 1.11 against 0.67, worst drawdown -21% against -77%, beat random timing) but failed the Deflated Sharpe bar (0.91 against 0.95), and the same rule failed on ETH. Closed. Validation and locked data never opened.

**Track F: momentum on Solana meme coins (BONK, WIF, BOME, PENGU, TRUMP, PUMP).** 10 rules (momentum, breakout, rotation) on each coin oldest 60% of data. Holding them lost 53% a year. Every rule lost money too, and none beat random timing. Chasing last week top meme was worst (-52% to -68% a year). Closed.

**Where this leaves us:** six tracks, every one closed by rules written in advance. Nothing here is worth real money. The one near-miss (BTC, hold only while funding is negative) will be watched forward, recording only, as a new hypothesis with its own rules. It is not a pass.

## 21 November 2026 (update) - Track A follow-up study closed: nothing to take forward

Rules for a follow-up study were written and committed before any test ran: pass bar, a budget of 20 rules, a date split and a locked final check. Design data only (6-14 November, 15,363 checked pools). The locked data was never opened.

- Six rules tested: take-profit at 2x on the most volatile pools; the same after surviving 30 minutes; take-profit on pump.fun pools; holding Raydium LaunchLab pools for 2 hours; buying any pool still alive at 30 minutes; buying our gate-passers at 30 minutes.
- All six lost money after costs, from -8.5% to -51.2% average per trade. Best: gate-passers bought at 30 minutes. Worst: the volatile pools, where 2x was hit 7-17% of the time and most of the rest went to zero.
- Filters cut losses: the calmer rules beat random picks by 20-30 points. But calm pools barely move, so they lose roughly the trading cost.
- The pattern: the pools most likely to double were also the most likely to collapse (94% on the most volatile flag). _(Corrected 28 Nov: 61%; see the correction above.)_ No feature in our data separated them.
- Two mistakes caught and logged on the way: a measure that skipped early-checked tokens, and a valuation bug where price glitches (single readings millions of times entry) made one rule look like a winner. Fixed conservatively before re-scoring.
- 14 of the 20 allowed rules left unused on purpose: more tries mostly raise the chance of a lucky fluke.

**Decision:** Track A is closed. The logger keeps running as a dataset.

## 21 November 2026 - Track A retired by its own stop rule

**Track A (new launches): retired.**
The stop rule fixed on 7 November was reached and judged on 10 November at 19:17 UTC. Verdict: retire.
The logger keeps recording as a dataset, but nothing built on this filter will go to paper or live trading.

What two weeks of clean data show (a typical 24 hours, to 20 November):
- About 18,300 new Solana pools, of which about 4,200 were safety-checked within minutes of launch.
- Tokens that passed our filter: 42.5% collapsed within 2 hours, against 78.7% of rejected tokens. _(Corrected 28 Nov: 11.8% against 39.6%.)_ The filter avoids disasters.
- But the median passing token was worth 0.61x after 2 hours, against 1.00x for rejected tokens. _(Corrected 28 Nov: 0.98x against 1.00x; claim withdrawn.)_ Rejected tokens
  touched 2x about twice as often (20.2% against 10.0%). _(Corrected 28 Nov: 12.0% against 6.6%; still about twice.)_ That is peak price, which may not have been sellable.
- 108 passing tokens followed for 2 hours using real sell quotes: 10% reached 1.5x, 7% reached 2x.
  The simulated exit (half at 2x, 30% trailing stop) averaged -12.8% (median -6.2%, 9% winners), before network fees.
- Round-trip quote costs on passing tokens: £10 3.3%, £20 4.0%, £50 6.2%. Network fees were about 0.03% at £20.
  Costs rise with size, so trading bigger makes it worse.

**The lesson:** a good rug filter is not an entry signal. Ours removed the worst tokens, and the best ones with them.

**Base paused since 7 November** after about 3,600 pools. Solana only since then.

**Next:** an offline study on the data already collected: what separates rejected tokens that ran from those that
collapsed, entering 30-60 minutes after launch only if the pool survived, and simpler exits. Rules will be written
before the study runs, with the newest data held back for a single final check.

**Track B (stablecoins): no edge in the gap trade. The depeg watch stays on.**
- Order-book gaps: 2,028 readings at $1,000 and $10,000 between Kraken, Binance, OKX, Bybit and Coinbase since
  7 November. Not one showed a profit after taker fees, even with money already on both exchanges. Median best gap
  after fees -0.10%, best ever -0.083%. The buy-here, sell-there trade is closed.
- Peg watch, 17 days (about 4,850 readings per coin and source): USDC, USDT and USDe stayed within 0.25% of $1 on
  every source. DAI on Kraken moved more than 1% off 10 times while the wider DAI price never moved more than 0.2%:
  a thin market, not a depeg. This is why an alert needs two sources to agree. No alert fired.
- USDC traded at a steady premium over USDT of up to about 0.23%, the same on every venue, so nothing to arbitrage.
- Three single Jupiter round-trip quotes (USDC to USDT and back) came back above what went in, up to +0.84%. Each was
  one reading, back to normal five minutes later. Treated as quote glitches: a quote is not a fill, and nothing
  checking every five minutes could act on it.
- Jupiter rate-limited us about 60 times a day until 13 November, so it has about 540 fewer readings than other sources.

**Track C (established meme coins):** no change in this entry.

## 7 November 2026 - We caught a flaw in our own process, and the first honest results

**Track A (new launches): a flaw found and fixed before any numbers were published.**
Our safety checker had been falling behind. By 6 November it was checking tokens a median of 31 hours after
launch. Tokens that had already collapsed failed the check, which made our filter look far better than it was.
None of those numbers were published here. That data is set aside and labelled. Reporting restarted on
6 November at 21:30 UTC, with checks made within minutes of launch and an automatic guard that refuses any
result where a check came too late or used information from after the moment a bot could have bought.

First clean results (about 5 hours of data, to 02:55 UTC on 7 November):
- Tokens that passed our safety filter: 27.5% collapsed within 2 hours, against 61.7% of rejected tokens. _(Corrected 28 Nov: 2.9% against 28.3%.)_ None doubled.
- 19 passing tokens followed for 2 hours using real sell quotes: none reached 1.5x. A simulated exit
  lost 30% of the position on average (median -11.6%), before network fees. Small sample.

**Stop rule, fixed today before any more data:** at 300 followed tokens, this idea is retired if the
average simulated result after costs is 0% or worse, or if fewer than 5% of tokens reach 1.5x.

**Track C (established meme coins): closed.**
Buying sharp dips was the only one of 24 ideas to survive the first backtest. After correcting for having
tried 24 ideas (a Deflated Sharpe test), the best version scored 61% against a 95% pass mark set before the
test ran. Its 73 trades fell on only 39 separate days, because crashes hit many coins at once. That is too few
to tell skill from luck. The locked final slice of data was never opened.

**Track B (stablecoins): no edge so far.**
The coins held their pegs. On the first reading of five exchanges' order books, the best buy-here, sell-there
gap was -0.10% after fees. One reading proves nothing. A week of 10-minute readings will.

## 4 Nov 2026

- **Plan signed off.** Three tracks (new-launch meme coins, stablecoins, established meme coins), rules written before testing, go-live bar fixed in advance.
- **Audit of the 2026 bots published:** [audit/2026-11-old-bots.md](audit/2026-11-old-bots.md).
- **Track A shadow logger started.** Records every new pool on Solana and Base, runs safety checks, takes live buy-and-sell quotes, and tracks each token for two hours. It never trades.
- **First cost readings** on brand-new Solana pools (quote-only round trips, before network fees, first 11 tokens): £10 about 3.1%, £20 about 3.7%, £50 about 5.4%. Small sample; costs on new pools are higher than expected.
- **Track B stablecoin watch started.** First reading: all major stablecoins within 0.15% of $1, and the same small USDC/USDT difference on every venue, so no gap worth trading.
- **Track C test harness built and checked.** On random price data it found nothing; on data with a deliberately planted pattern it found the pattern; it refused to credit an idea that only rode a rising market. Real history is downloading.
