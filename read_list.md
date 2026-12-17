Hub B — Friend B

https://machinery-routines-ministers-impact.trycloudflare.com
qDQArsOmA3rVzzHTE8FlMqsLgVYsoTkc6Hrvh0V0LRQ

roko capital management 2024 quant graduate programme.md github

<<<<<<< HEAD
Index Rebalancing Strategies in Fixed Income

See how fixed income index rebalancing can create opportunities around month-end trading, liquidity and portfolio positioning.

=======

> > > > > > > 

https://mp.weixin.qq.com/s/AlovRJpqznE-qVysdEke8Q?scene=334

https://mp.weixin.qq.com/s/2RVkl6LTznMtnSua-YNpqQ

Christopher Youssef

https://mp.weixin.qq.com/s/vXrWMYfUXKkthfnB2w6FTA



--------------------------------------------



Version:1.0StartHTML:0000000153EndHTML:0000041169StartFragment:0000039589EndFragment:0000041129SourceURL:file:///E:/New%20Go/One%20Liner.docx<style></style>

**Signalaggregate vs portfolio aggregate**

The TEV ofthe strategy based on combined signals appears to be significantly higher thanthat based on combined strategies. This is because the former strategy issignificantly less diversified than the latter strategy.

**Combiningstrategies:** ESP picksits top $k$ names, EMC picks its top $k$ names. Those two lists overlap onlypartially. Union them at half weight each, and you end up holding **moredistinct bonds** — every name either strategy liked, at reduced weight.

**Combiningsignals:** average thescores first, then take the top $k$ of the composite. You select once, so youhold $k$ bonds. A name that ESP loved and EMC disliked averages to mediocre andnever makes the cut.

Combiningsignals also has a practical advantage because strategies based on signalcombination are likely to have higher returns per unit of transaction cost thanstrategies based on portfolio combination.



**
Credit
------



Primarily two front, single name corp bond long short siganls, and macro credit beta singles in CDX and ETF. On cash corp side, have been contributing to the internal fair value spread model which can be thinked of an in house merton model, along with different reversal signals (excess spread to peers). While the value signal family can be think more as a liquidity provision signal, ther’s a more active and recent studied signal built from TRACE data that looks into order imbalance that’s on the higher frequency side and paired well with the value signal used as an execution signal, it also had predictive power in trading macro credit, CDX IG and HY and ETF for timing purposes. 



Credit Signal Usage

Two way of thess credit signals has been using here, one is thru optimization, it would get feeded in optimization with other constrains for credit portfolio rebalance inflow and outflows. The other way is it’s used for relative value analysis, send dislocation and rv opportunities traders. been building a long short model portfolio based on combined signals that includes value, mean reversal, and different cheapness metrics used for a semi-systematic sleeve.



On the internal fair value spread model, i’ve focused on extending it to broader universe like asia, latam dollar corporate bonds. 

Non-parametric in asset calibration to increase prediction, but suffered from lower stability vs parametric

Option implied vol for forward looking

Evaluate in new factors to add in the model to increase explanatory power. (sovereign CDS, fx vol),  

LASSO regression for new factor is significant to enhancing

Correlation of dm version with simple vol adjustment vs new one 

Researched in different portfolio construction techniques

cross-sectional in US, and tried a time series of cheapness metrics

Rank over neighbors

One highlight would be the portfolio construction reducing biases and turnover, value signals at the end of the day are long cheap bonds and sell rich bonds, however, empirically, this would contain some credit beta although forming a DTS neutral portfolio and show biases by long high oas bonds as high oas bonds tend to be cheap and tight oas bonds tend to be rich. as a result, portfolio would have oas exposure biases. One example would be for bonds in boundaries of two oas bucket, it could go from cheapest to richest just because sell off moved to a higher oas bucket. So we’ve studies a new method that’s based on dynamic ranking based on neighbors, without the fixed bucket rule, and as a results, we are able to preserve the original signal and return with much less turnover and reduced beta and bias exposure. 



The one i think has the most potential is an higher frequency signal from TRACE data that’s the order imbalance momentum. The way i approached it is that i was looking across our signal libraries and almost all are medium to longer frequency signals to capture alpha from fundamental and we’ve been hearing traders say sometimes there’s short term loss after these value trades. Looked at TRACE data and naively if we simply use entire IG/HY universe to build out a order imbalance signal, we’ve seen some decay of it since covid. After some analysis, i’ve able to find a subset of the bonds that’s better representing the buying/selling pressure vs rest of the universe. Out of respect we will just call it liquid new bonds. First done event study on performance of different subset of bonds and extended the pattern to systematic signals. Leveraged this new signal for an execution layer to pair with the existing value signal for close to 0.5 sharp increase and evolved into a beta timing signal trading CDX vs Equity and CDX IG and HY relative value trades for the desk. 

There’s extension on these briefly looked at similar metrics if use RFQ, and also dealer axes, that we thought could be a great complement to the order imbalance signal because if the signal tells us to go with the order buy sentiment, but actually from dealer axes we’ve noticing inventory dry up, perhaps we shouldn’t continue to chase the liquidity.





### Bond

-----

Universe

C0A0 (US IG corporates): ~9,000-10,000 bonds from ~1,000+ issuers.

H0A0 (US HY): ~1,800-2,000 bonds from ~900 issuers

single A- single B

exclude fins

3-11 sdur, up to 5y age bonds

liquidity filter

Factor

DD Cheapness Percent

percentage change in DD Cheapness Percent vs mean

spread reversal

cheapness to curve

cheapness to rating

cds basis (negative basis)

low leverage (issuer, US IG/HY, ex EM)

analyst rating implied (issuer, US IG/HY, ex EM)

equity momentum (issuer, US IG/HY, ex EM)

short interests (issuer, US IG/HY, ex EM)

rfq imbalance

dealer imbalance

adjust denominator if one is missing

rank

fixed oas buckets

percentile in OAS5Y bucket percentile

dynamic neighbor

reduce bias and turnover

bonds on oas boundaries

more spread duration neutral, curve controlled

Construct

optimization

ollar neutral

mws/dts neutral

gross < 2

sector spread limit

curve neutral

no tight longs

portfolio change subject to t-cost (lambda, numerical value for rank percentile change

can update to expected return to be more scalable)



analyst overweight

rule based

exist signal <0.5

entry signal 0.9/0.8

target size in OAS bucket

pmv size limit (1. by oas, <200bps -> 2%, <1000bps -> 1%, 2. cap by ADV, pmv*aum < 20-day ADV,

10mm for 2% cap for 500m book)

issuer limit 6% gross

sector/curve neutral

OIM execution filter

fill rate ~ trade/ADV

rank into percentile within OAS5Y, Spread dur in quartile bucket

quintile; inverse z score,

weight proportional to

1.percentile ranking,

2.inverse normal of percentile ranking (normal distribution),

3.normalize by vol, bond risk proportional to conviction, earlier the weights are proportional

normalize by the sum of absolute z-scores

spread duration (rank in bucket), residualize by spread duration/oas/sector dummy, similar in equity case

(rescale backtest strategy vol/ exante vol) to vol target and apply to benchmark

Issuer or relative cap e.g. ≤ 3x index weight, or ≤ index + 2% B at most 6% or 4%

Liquidity B's issue size and ADV   A 2% index name is often a small issue, so it's hard to buy much

lower oas bucket higher entry score

Idio Return (vs neighbors for perf evaluation) (dur/credit hedged tradable assumption)

CP+ mid to mid price change + coupon/25200

CP+ midSpread for spread-reversal

ICE BofA/Internal OAS end of day



Lag execution

t-cost

proportion to liq score (higher = more liquid 1-10)

cpplus bid/ask

cpp bid/ask scaled with log trade volume

borrow cost (sofr - bond repo rate), 30-50 conservative, actual 20-30bps /year

500m size, sharp 1.8 turnover 2 to 3, average holding 3m

Execution-timing signals traded on their own have gross SR 7–12,

but turnover of 32–111x makes them deeply negative net

RFQ imbalance net SR –11).

factor exposure to different market factors

#### Validate



different strat date, periods

universe variant, perf in different sector, rating

against simple benchmark, oas vs leverage

separate long short, both work

t-cost sensitivity

average of hypterparameters (look back periods) than data minning to avoid fals positive

poke holes which part/parameter is sensitive

execution lags

random partial fill

backtest (vs live)

signal decay

correlation, risk breakdown, t cost assumption, transfer ration(fill rate)

IC, Rank IC, bucket return

half life, turnover ratio, capacity (t-cost, ADV), correlation/marginal contribution to the book

#### points

When trading value signal DD on IG, PIMCO pays a lower transaction cost (TC) compared to the market.



FVS Cheap as a Liquidity Provision Signal: We observe that FVS Cheap acts as a liquidity provision signal



When a bond is cheap, it is more likely to have one-sided liquidity on the ask side, while when a bond is rich,



it is more likely to have one-sided liquidity on the bid side



Bonds with borrow cost > 50bp (hard to borrow) tend to stay rich → potential signal; they are filtered out of the short universe

DD related signals are naturally stronger in high vol periods because of stronger credit & equity connection.



Always rebalancing timely to the most high conviction positions result in better gross performance.



After macro / index moves: separate the macro / total-return investor from the credit RV investor;



a large macro move is a good opportunity to rebalance the FVS portfolio.

(mini crisis, 2. Entry Threshold: o 0.80 if the previous CDX move or UXY move is in the top/bottom 5% in the rolling 2 years o 0.98 if the previous day is quiet )

There isn't much dispersion in other times (low vol regime), as I. investors worry less about default,so corporates bonds are more homogeneous -> lower predictive power of signal

### OIM

day 1 customer-to-dealer volume > $4MM

counterparty c (customer) only

key tenor 3, 5, 10

200 bonds at any time, ≈ 2-3% of the bond universe by count, ≈ 15-25% by trading volume

Signal cut-off 15:30, trade at 16:00.

MktAxess TRACE dataset

PAR per trade

QuantityIndicator = 'E' cap for >5mm, >1mm, 'A' actual size

TRACE has flagged portfolio trades since 2023-05-15, via SECONDMODIFIER = 'P'.. Portfolio Trade small coverage

TRACE day 1 can be few days before original issue (settlement) date

FINRA report within 15min, most report within seconds to ~2,5 min uncapped 6 month lag report quarterly

Bond

[0.5 issuer + 0.5 bond]

3,10,20 look back, average (robustness rather than grid serach for optimal weight)

[trades, large trades, Quantity]

average holding period 1 week

points

Flow is less correlated among recent issues, more correlated among aged bonds.

Macro

weighted trade ratio √(notional) × number of trades, drop <50k

co 5/22 fast/slow -> z score

sig  = clip(Z/2, +/-1)

notional = sig * dollar vol / RMS(sig) / vol(asset)



Var(sig*r) = E(sig^2 * r^2) - E.... = E(sig^2)E(r^2) = RMS(sig)*vol(asset)

 Sig = (z/2,±1), the live signal, with RMS(sig) ≈ 0.48

CDX-SPY,  IG vs HY

single digit spy beta

0.6bps IG, 2bp HY

#### validate

no leakage check - doesn't predict spy

5y 10y both works

CDX EM - SPY

tested on ETF, rate exposure, floating borrow cost, funding cost

compare baseline spread reversal 0.6 sharp vs 1

#### points

"dealers' quotes serve as an excellent complement to OIM, as they prevent us from chasing

liquidity when it has already dried up. Chasing liquidity when dealers have already backed

off can lead to significant TC."

when OIM has shown consistent buying pressure for one month, the OIM works better (than when

OIM is very noisy and flips randomly between sell pressure and buy pressure and jumps to buy pressure recently).



They also noticed that the buying pressure consistency is more significant than the sell pressure consistency.

CDX vs equity has a built-in long bias: credit's payoff is like a short put, so credit vs beta-hedged equity is a positive-carry trade that crashes in crises. Over 20 years of rising equities the long side looks great, and tail risk is hard to judge with only a few crises in the sample. (cavet)

IG and HY default profiles are very different and non-linear: if everything defaults you lose on the larger IG notional; if only HY defaults you win. So the pair is "default-neutral but regime-dependent".

3m–1y bonds predict PC1 but not PC2; for PC2 only 0–3m bonds work

 There is a fast momentum (XO_1_3) and a slow reversal (XO_10_60) lag 2 outperforms both lag 1 and lag 0.

This suggests that there is a fast momentum effect

PMs might go along with the (OIM) signal because the alpha collected when going along with the flow signal is

10x larger than the extra TC incurred.

company trade vs oim align

### Market liquid vs illiquid credit beta

After a big equity / macro move down (crash): buy liquid credit beta,

sell illiquid credit beta (reverse after big up-moves).

Day 0: CDX reacts first, bonds lag (stale-price artifact), so enter with a 1-day lag.

During a liquidity crisis such as COVID, buy-side tends to sell liquid bonds to collect cash.

So the selling pressure on liquid bonds gets stronger at the initial stage of the crisis.

This might be slightly counterintuitive as people might believe that illiquid bonds get hurt more during a crisis

CDX is cheap, needs no cash, and is the first instrument people use to cut credit beta, but its depth is limited.



Dealers manage CDX risk separately and don't hedge it with cash bonds.

Once dealers hit their CDX limits, sellers move to cash bonds; cash spreads then widen more than CDX and the basis ETFs are mechanically tied to cash bonds through creation/redemption.

CDX is linked to cash only by buyside basis traders, a much weaker link.



IG de-risking sequence: CDX → LQD → basis → cash bonds.



After equity rises: new issues are sold and aged bonds bought, because the buyside is more willing to hold illiquid bonds when risk appetite is high. So selling in the new-issue universe can be a rotation from liquid to illiquid bonds, not net credit selling (explains the OIM event study).

Seasonality





### New Issue

filled vs unfilled, markout, adverse selection

The New_Issue premmium/concession measures this as the neighbor-relative return of the issuer's other bonds from day -25 to +40. It splits "important" deals

some risky issuers see small tighten by issuance, perhaps boost condifence vs rest more supply demand play large: more than 3 tranches: several maturities on same day

buy in secondary



hundreads new issue

### RFQ

open trade / auto responder

 passive sleeve/ca2a/auto responder

hit rate manual setting

OIM, RFQ, dealer axe, equity move, news factor

toxic fill, markout, large distance to composit

big equity market move

stock collapsing intraday

pre market news

low liquidity score

end of the day/week (high dealer tolerance early the day, smaller bid/ask)

dealer axe pressure

### Dealer Axe

Coverage depends on relationships: different clients can get different runs, levels and sizes.

Dealer inventory and the hit-rate backoff: two-way dealers are explicitly dropped

If a dealer sends several messages a day, only the largest(previous said last) one is kept.

Liquidity direction is therefore the last quote of the day, not a snapshot at trade time.

ASK_QTY / BID_QTY > 3: offered size is more than 3x bid size.

ASK_DEALER / BID_DEALER > 3: more than 3x as many dealers offering as bidding.

ASK_QTY ≥ 2·ADV: offered size is at least twice average daily volume.

BID_QTY < 2·ADV: bid size is below twice ADV.

ASK_DEALER ≥ 2: at least two dealers are offering.

• Trading Universe vs One-side Liquidity

• Consistency of One-Side Liquidity

• PIMCO TC vs One-side Liquidity

• PIMCO Fill Rate vs One-side Liquidity

• CA2A DTC vs One-side Liquidity

• Idio Rtn vs One-side Liquidity

• Flow Imbalance vs One-Side Liquidity

• Signal vs One-side Liquidity

#### Points

AXE has much higher autocorrelation than TRACE. The buyside has short-lived but strong trading bursts,

while dealers need a relatively long period to get rid of positions (from the credit bucket perspective

in this report, not bond level). o The buyside's flow on IG and HY is relatively similar

(first-order credit sentiment), while dealers have different inventory management for IG and HY.

Dealers have separate teams and risk management systems for IG and HY. The similarity between IG and

HY is higher from the buyside perspective than from the sellside perspective (structural inefficiency).

PIMCO's trade shows significant positive autocorrelation, in multiple aggregation levels. • Bond level • Issuer level • Rating level • Sector level • Maturity level • Market level

The autocorrelation of PIMCO's credit flow comes from: o The autocorrelation of client inflow/outflow.

o Multiple PMs/accounts reacting to firm-level views (such as IC credit views).

prepare for stress, explicit loss limit in optimizer (cvar), stress period covar

**
