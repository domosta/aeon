---
title: Launchpad revenue tracker (Base, Robinhood Chain, Ethereum)
description: Rolling daily revenue for token launchpads across Base, Robinhood Chain and Ethereum from DefiLlama, with trend notes. Used by revenue-alert to detect breakouts and decay.
tags: [launchpad, base, robinhood-chain, ethereum, revenue, defillama]
resource: https://defillama.com/fees
timestamp: 2026-12-13T00:00:00Z
---

# Launchpad Revenue Tracker

Daily protocol revenue (USD, DefiLlama `dataType=dailyRevenue`) for every protocol categorised
`Launchpad` / `NFT Launchpad` on the three monitored chains. Snapshot below is **2026-12-13**
(24h vs prior 24h, rolling window). Update on each `revenue-alert` run — newest snapshot wins, older snapshots stay in git history for trend.

> Context: after the 2026-12-03/04 crypto-wide crash, the RH launchpad book has **bounced back** — ~$10.0k (Dec 6) → **~$17.8k (Dec 13), +78% w/w** — almost entirely Pons-driven. The big change since Dec 6 is **Pons V3**, a brand-new curve-less launchpad that launched this week and is already the RH #2 line.

## Robinhood Chain (every launchpad here is new)

| Protocol | 24h | prev | chg | 7d avg | 30d total | Trend |
|---|---|---|---|---|---|---|
| Pons V2 | $10,714 | $12,181 | −12% | $10,507 | $419,495 | **Recovered above the ~$8k regime trigger** (1.02× 7d avg). The Dec 6 $6.6k dip was a one-day drop, not decay. Path: $43.7k (Nov 6) → $8.7k (Nov 22) → $19.7k (Nov 26) → $11.3k (Nov 29) → $12.8k (Dec 4) → $6.6k (Dec 6) → **$10.7k (Dec 13)** |
| **Pons V3** | **$3,238** | $2,536 | **+28%** | $1,278 | $8,945 | **NEW — the story.** 30d = all-time = $8,945 ⇒ launched *this week*. 2.53× its 7d avg; ~36% of lifetime revenue in one day. Gen: no bonding curve, 1B supply straight into a Uniswap v4 pool, liquidity locked, opening snipe tax up to 99% (~4s). Running alongside V2 |
| Pons V1 | $1,747 | $902 | +94% | $1,009 | $30,795 | 1.73× avg |
| Binance Alpha | $1,402 | $584 | +140% | $826 | $31,863 | 1.70× avg |
| Statics Protocol | $256 | $151 | +70% | $419 | $40,545 | **Cooling — 0.61× its 7d avg.** Was the "only ramping newcomer" on Dec 6 ($955, 2.0×); has since flattened. Pons V3 took its role |
| Flap sh | $158 | $197 | −20% | $167 | $3,883 | Micro |
| FOBO | $106 | $127 | −17% | $70 | $886 | Micro |
| o1 Launchpad (RH) | $96 | $87 | +10% | $49 | $1,377 | Micro |
| QHooks | $40 | $31 | +29% | $33 | $1,082 | Micro |
| GlazeCorp Launchpad | $35 | $47 | −25% | $33 | $1,274 | Listed Nov 5, never got traction |
| Frontier | $20 | $13 | +54% | $25 | $2,214 | Micro |
| **~25 more lines** | <$10 | — | — | — | — | Empty / idle (StonkBrokers Safe Launch, Solauncher, Sushi Launchpad, Pez Family, Hookers, +~20 more) |

## Base (older cohort)

| Protocol | 24h | prev | chg | 7d avg | 30d total | Trend |
|---|---|---|---|---|---|---|
| o1 Launchpad | $2,499 | $7,062 | −65% | $6,648 | $106,180 | **Fading — 0.38× avg**, still Base's largest launchpad line |
| clanker | $2,056 | $1,118 | +84% | $1,811 | $43,124 | 1.14× avg |
| BaseStonk | $496 | $88 | +464% | $98 | $3,792 | Micro bounce, 5.07× avg |
| Binance Alpha | $299 | $357 | −16% | $509 | $10,466 | 0.59× avg |
| ZORA Coins | $28 | $9 | +207% | $18 | $625 | Micro |
| **~10 more lines** | <$15 | — | — | — | — | Empty / idle (Umia, Flap sh, flaunch, PinkSale, Printr, EscapeHub, +~5 more) |

## Ethereum

| Protocol | 24h | prev | chg | 7d avg | 30d total | Trend |
|---|---|---|---|---|---|---|
| Stockereum | $906 | $1,462 | −38% | $2,598 | $53,209 | **Still sliding — 0.35× avg** |
| Binance Alpha | $763 | $713 | +7% | $935 | $40,284 | 0.82× avg — ETH's most stable line |
| manifold.xyz (NFT) | $39 | $21 | +86% | $28 | $1,777 | Micro |
| **~5 more lines** | <$1 | — | — | — | — | Empty / idle (PinkSale, Fjord V1, Printr, fusi.ng) |

## Read

- **Pons V3 is the genuine new signal.** A brand-new curve-less Pons launchpad, launched this week, already RH #2 at $3.2k/day and 2.5× its own average. If it keeps growing it may take share from Pons V2 (or just split the Pons book). Watch whether it sustains >$3k/day or fades.
- **Pons V2 recovered above the ~$8k regime trigger** ($10.7k, 1.02× avg) — the Dec 6 dip was noise.
- **Statics Protocol has cooled** (0.61× avg) — no longer the ramping newcomer.
- **StonkBrokers Safe Launch remains $0** — the Dec 4 $5.4k print was confirmed a one-off.
- **Base launchpads fade** (o1 −65%, 0.38× avg; clanker +84% but only 1.14× avg). **ETH launchpads fade harder** (Stockereum 0.35× avg). Nothing above ~$2.5k/day on either.
- **Breakout watch:** a line crossing ~$2k/day with a 7d avg under $500; Pons V3 holding >$3k/day; Pons V2 holding >$8k/day.

## Launchpad totals (rough, 24h)

| Chain | Tracked launchpad revenue | Largest line |
|---|---|---|
| Robinhood Chain | ~$17,840 (was ~$10.0k Dec 6) | Pons V2 $10,714; Pons family = 89% of the book |
| Base | ~$5,413 (was ~$2.6k Dec 6) | o1 Launchpad $2,499 |
| Ethereum | ~$1,708 (was ~$2.3k Dec 6) | Stockereum $906 |
