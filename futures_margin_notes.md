# Futures Margin & Position Sizing — ES / ZN / VX

*Notes from 2026-11-01. All margin figures are indicative — see [Caveats](#caveats).*

A reference for sizing Treasury, equity-index, and VIX futures by **risk** rather
than by notional. The short version: notional leverage is a near-useless metric,
and the only number that matters is **margin ÷ 1σ daily P&L**.

---

## 1. Market inputs used

Everything below is derived from these. Re-derive if the regime has moved.

| Input | Value | Basis |
|---|---|---|
| S&P 500 | ~7,550 | index 7,530–7,680 late Oct 2026 |
| VIX | 15.67 | low-vol bull regime |
| **ES daily σ** | **1.00%** (≈75 index pts) | VIX ÷ √252 |
| 10y UST yield | ~5.2% | 5.18–5.29% late Sept |
| MOVE | ~105–110 | closed above 100 first time in 3 months |
| **ZN daily σ** | **~6.5 bp** | MOVE ÷ √252 |
| ZN DV01 | ~$65 | CTD duration ~7 at 5.2% |
| VIX front future | ~16.5 | contango |
| **VX daily σ** | **~0.7 vol pts** | front month at VIX ~16 |

**Regime note:** bond vol has overtaken equity vol (MOVE ~105 vs VIX ~16). That
single fact drives most of the conclusions below — ZN is currently the cheapest
way to buy a given amount of daily P&L.

---

## 2. Per-contract reference

| | Notional | Initial | Maint. | 1σ day | P&L / 1σ | P&L / 1% move |
|---|---:|---:|---:|---:|---:|---:|
| **ES** | $377,500 | $26,730 | $24,300 | 1.0% / 75 pts | $3,775 | $3,775 |
| **MES** | $37,750 | $2,673 | $2,430 | same | $378 | $378 |
| **ZN** | $105,000 | $2,063 | $1,875 | 6.5 bp | $423 | $1,050 |
| **VX** | ~$16,500 | — | ~$7,000 | 0.7 pts | $700 | — |

For ES, **1% and 1σ are the same number** — coincidence of VIX 15.7 putting daily
σ at almost exactly 1.00%. For ZN they are not: a 1% *price* move is 16.2 bp of
yield, i.e. a **2.5σ** day. Never quote ZN risk in percent; quote it in bp.

---

## 3. Treasury curve — margin is a constant yield shock

| | Notional | Maint. | Notional leverage | DV01 | **Margin ÷ DV01** |
|---|---:|---:|---:|---:|---:|
| ZT (2y) | ~$206k | $1,200 | ~170x | ~$38 | ~32 bp |
| ZF (5y) | ~$108k | $1,250 | ~86x | ~$46 | ~27 bp |
| ZN (10y) | ~$112k | $1,875 | ~60x | ~$67 | ~28 bp |
| ZB (bond) | ~$118k | $3,700 | ~32x | ~$125 | ~30 bp |
| UB (ultra) | ~$127k | ~$5,700* | ~22x | ~$195 | ~29 bp |

\*estimated at the usual ~1.5x ZB ratio; not found in the tables consulted.

**Only the last column means anything.** It is ~28–32 bp across the entire curve:
CME margins a roughly constant yield shock (~5–6 sigma-days), not notional. ZT's
"170x" and UB's "22x" are the *same trade* in risk terms — the leverage spread is
pure duration artifact.

---

## 4. Equity-index routes, for comparison

| Route | Requirement | Leverage |
|---|---|---:|
| SPY, Reg T initial | 50% | 2x |
| SPY, Reg T maintenance | 25% | 4x (can't *initiate* there) |
| SPY, PDT intraday | 25% maint. excess ×4 | 4x |
| SPY, portfolio margin ($100k+) | ~8–15% TIMS stress | ~7–12x |
| **ES futures** | ~6.5% of notional | **~14x** |
| MES | same ratio | ~14x |

---

## 5. The core sizing formula

```
Capital (margin) needed  =  target P&L  ×  ( margin ÷ 1σ P&L per contract )
```

The bracketed term is "how many sigma-days of margin the exchange demands."

### $10k per 1σ daily move

| | Contracts | 1σ P&L | Margin | Notional | σ-days of margin |
|---|---:|---:|---:|---:|---:|
| **ZN** | 24 | $10,128 | **~$45,000** | $2.52M | 4.4 |
| **ES** | 3 | $11,325 | **~$72,900** | $1.13M | 6.4 |
| **VX** (front) | 14 | $9,800 | **~$98,000** | $231k | 10.0 |

ZN cheapest, VX ~2x the cost of ZN — VX margin is set against **gap risk**, not
daily σ, so you pay for a tail you aren't using.

### Horizon scaling (capital scales 1/√t)

| Horizon | ZN | ES | VX |
|---|---:|---:|---:|
| 1 day | $45k | $73k | $98k |
| 1 week (√5) | $20k | $33k | $44k |
| 1 month (√21) | $10k | $16k | $21k |

---

## 6. Full spec: position sized for ~$10k per 1σ

| | **ES** (3 ct) | **ZN** (24 ct) |
|---|---:|---:|
| Notional | $1,132,500 | $2,520,000 |
| Initial margin | $80,190 | $49,512 |
| Maintenance margin | $72,900 | $45,000 |
| Leverage (notional ÷ initial) | 14.1x | 50.9x |
| P&L per 1σ | $11,325 | $10,140 |
| P&L per 1% move | $11,325 | $25,200 |
| 1% expressed in σ | 1.00σ | 2.48σ |
| **% move to hit maintenance** | **0.64%** | **0.179%** |
| **σ move to hit maintenance** | **0.64σ** | **0.44σ** |

ES sized closer to target with **26 MES**: $9,815/σ, $69,498 initial, $63,180
maintenance, identical 14.1x and 0.64σ.

### ⚠ The number that should stop you

Those last two rows assume funding to **exactly initial margin**. At that level
you sit **0.64σ (ES) / 0.44σ (ZN)** from a margin call. A half-sigma day is a coin
flip, not a tail — you'd be called inside the first week, likely the first day.

It's structural: CME sets maintenance at **~91% of initial** on both products, so
the cushion is only **9.1% of initial margin** — a fraction of one day's vol.
**Initial margin is a clearing threshold, not a funding plan.**

Equity needed for the same positions to survive a 3σ day:

| | Maintenance | + 3σ loss | **Equity required** |
|---|---:|---:|---:|
| ES, 3 ct | $72,900 | $33,975 | **~$107,000** |
| ZN, 24 ct | $45,000 | $30,420 | **~$75,400** |

---

## 7. Worked case: $40k account

| | Max ct | Notional | Leverage | 1σ P&L | 1σ as % acct | Move to call |
|---|---:|---:|---:|---:|---:|---:|
| ES | 1 | $377,500 | 9.4x | $3,775 | 9.4% | 314 pts / **4.2σ** |
| MES | 14 | $528,500 | 13.2x | $5,285 | 13.2% | 85 pts / **1.1σ** |
| ZN | 19 | $1,995,000 | 49.9x | $8,028 | 20.1% | 3.5 bp / **0.5σ** |

Read the last column first. At the exchange maximum ZN liquidates on a **half-sigma
day**. Only 1 ES leaves a real cushion, and only because the contract is too
lumpy for $40k to hold two.

**Size to a $10k loss ($10k = 25% of the account):**

| Loss trigger | ZN | ES/MES | Affordable on $40k? |
|---|---|---|---|
| $10k on a **1σ** day | 23 ct ($47.4k margin) | 26 MES ($69.5k) | **No** |
| $10k on a **2σ** day | 11 ct ($22.7k) | 13 MES ($34.7k) | Yes |
| $10k on a **3σ** day | 7 ct ($14.4k) | 9 MES ($24.1k) | Yes |

With $40k you **cannot** build a position that loses $10k on a normal day — margin
structurally prevents it. Reaching $10k requires a 2σ+ day (~1-in-20 one-tailed,
~12x/year).

### Worked case: $10k account

| | ES | MES (3) | ZN (4) |
|---|---:|---:|---:|
| Max contracts | **0** (initial $26,730) | 3 | 4 |
| Initial / Maint. | — | $8,019 / $7,290 | $8,252 / $7,500 |
| Notional | — | $113,250 | $420,000 |
| Leverage | — | 11.3x | 42x |
| P&L per 1σ | — | $1,133 (11.3%) | $1,690 (16.9%) |
| σ move to maintenance | — | **2.39σ** | **1.48σ** |

Note the inversion: cushions here (2.4σ / 1.5σ) are **far healthier** than §6's
0.64σ / 0.44σ, because this holds ~$10k against ~$8k of margin instead of being
funded to the bone. **Cushion comes from equity above margin, not from the
product.**

---

## 8. Practical sizing rule

Risking **1–2% of equity per 1σ day** is the normal discretionary range:

| Account | 1–2% per σ | ZN | MES |
|---|---:|---:|---:|
| $40k | $400–800 | 1–2 ct | 1–2 ct |
| $100k | $1,000–2,000 | 2–5 ct | 3–5 ct |

One full ES on $40k is 9.4% per σ — already aggressive. Use MES for granularity
at that account size.

---

## 9. Things that matter more than the margin number

- **Financing.** Futures embed repo/SOFR in the price — no cash posted against
  notional, no loan interest. SPY on Reg T costs the broker call rate (~5–6% IBKR,
  8–12% retail) on the borrowed half. Over a year this gap dwarfs any margin
  difference.
- **Tax.** Futures are **Section 1256**: 60/40 long/short regardless of holding
  period, marked to market annually. SPY isn't. For active trading this is usually
  the single biggest edge.
- **SPAN offsets.** Curve trades earn large inter-commodity credits — a
  duration-weighted 2s10s steepener margins far below the sum of its outright legs.
  This is where futures capital efficiency actually shows up.
- **Broker intraday margin.** Many futures brokers grant 25–50% of exchange
  maintenance for day trades (ES ~$6–12k → 30–60x), auto-liquidated into the close.
- **VX is not spot VIX.** Front-month VIX futures run ~0.5 beta to spot, less
  further out. Sizing off a *spot* VIX view needs roughly double the contracts
  (doubling the $98k). Long VX also bleeds ~5–10%/month on roll in this contango,
  so a 1σ pop must clear carry before you're flat.
- **It's symmetric.** None of this generates P&L; it generates ±P&L per σ. The only
  asymmetry available is carry, and for long VX carry runs against you.

---

## Caveats

1. **Margin figures are third-party, not from CME directly.** CME's own margin page
   did not surface in research; numbers come from Barchart, uSMART, and Chief Group
   tables. They disagree with each other. **Confirm on your platform — the broker's
   number is the one that binds you.**
2. **ZN margin ($1,875 / $2,063) is dated Mar–Apr 2026**, when MOVE was well below
   today's ~105. CME has very likely raised it, so real max contract counts are
   probably lower than shown.
3. **VX margin (~$7,000 front monthly) is a read of a fragmented Cboe notice.** The
   2026-04-15 PDF has the authoritative table; the snippets consulted didn't show
   which column was which.
4. **σ here is *implied* (VIX, MOVE), not realized.** Realized is usually lower in a
   low-vol bull, which would push capital requirements up 10–20% and widen the
   move-to-call thresholds.
5. Brokers mark up exchange margin; CME resets it with volatility.

## Sources

- [Saxo — bond vol overtakes equity vol, 25 Sep 2026](https://www.home.saxo/content/articles/options/bond-vol-overtakes-equity-vol---options-brief---25-september-2026-25092026)
- [REIT.com market commentary, 22 Oct 2026](https://www.reit.com/news/blog/market-commentary/reit-discipline-readiness-amid-higher-interest-rates-normal-market-fear)
- [Cboe CFE margins, 15 Apr 2026](https://cdn.cboe.com/resources/margin_updates/2026/CFEMargins20260415.pdf)
- [Chief Group global futures margin table](https://official.chiefgroup.com.hk/table/futrue-margin?lang=1)
- [uSMART futures product margin](https://www.usmartsecurities.com/en/help-centre/343/detail/12215)
- [Barchart ES quotes](https://www.barchart.com/futures/quotes/ES*0/overview) · [Barchart financials specs](https://barchart.com/futures/contract-specifications/financials) · [Barchart ZN profile](https://www.barchart.com/futures/quotes/ZN!/profile)
- [YCharts S&P 500 level](https://ycharts.com/indices/^SPX/level)
