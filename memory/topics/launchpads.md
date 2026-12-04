---
title: Launchpad revenue tracker (Base, Robinhood Chain, Ethereum)
description: Rolling daily revenue for token launchpads across Base, Robinhood Chain and Ethereum from DefiLlama, with trend notes. Used by revenue-alert to detect breakouts and decay.
tags: [launchpad, base, robinhood-chain, ethereum, revenue, defillama]
resource: https://defillama.com/fees
timestamp: 2026-12-04T10:12:00Z
---

# Launchpad Revenue Tracker

Daily protocol revenue (USD, DefiLlama `dataType=dailyRevenue`) for every protocol categorised
`Launchpad` / `NFT Launchpad` on the three monitored chains. Snapshot below is **2026-12-04 ~10:12 UTC**
(24h vs prior 24h, rolling window). Update on each `revenue-alert` run — newest snapshot wins, older snapshots stay in git history for trend.

> Context: 2026-12-04 is a crypto-wide crash day (BTC ~$50.4k, 2-year low; $2.0–2.8B liquidations), so most chain revenue is inflated. Launchpad lines are largely unaffected (they track launches, not trading volume).

## Robinhood Chain (every launchpad here is new)

| Protocol | 24h | prev | chg | 7d avg | 30d total | Trend |
|---|---|---|---|---|---|---|
| Pons V2 | $12,844 | $11,849 | +8% | $14,735 | $578,100 | **Still #1, ~59% of tracked RH launchpad revenue.** Path: $43.7k (Nov 6) → $8.7k (Nov 22) → $19.7k (Nov 26) → $11.3k (Nov 29) → **$12.8k (Dec 4)**. 0.87× 7d avg; holding just above the ~$8k regime-change trigger |
| StonkBrokers Safe Launch | $5,363 | $0 | NA | $766 | $17,439 | **NEW #2 (~24%)** — dormant ~2 weeks (7d ago $0.3), printed $5.4k today; 1y $175.8k means prior bursts. Spiky |
| Pons V1 | $1,660 | $799 | +107% | $1,297 | $43,884 | 1.28× avg |
| Binance Alpha | $1,375 | $711 | +93% | $1,101 | $37,372 | 1.25× avg |
| Frontier | $187 | $62 | +201% | $103 | $5,249 | Micro bounce, 1.82× avg |
| Coinbarrel | $102 | $64 | +57% | $47 | $890 | Micro |
| Flap sh | $98 | $95 | +3% | $128 | $4,854 | Micro, fading |
| o1 Launchpad (RH) | $88 | $27 | +217% | $40 | $1,895 | Micro bounce |
| v4.fun | $42 | $60 | −30% | $58 | $1,255 | Micro |
| QHooks | $41 | $26 | +57% | $36 | $1,243 | Micro |
| GlazeCorp Launchpad | $37 | $35 | +4% | $39 | $2,211 | Listed Nov 5, never got traction |
| Hookers | $35 | $20 | +77% | $11 | $165 | Micro |
| token.select | $23 | $9 | +147% | $10 | $660 | Micro |
| LetsCash | $11 | $13 | −11% | $8 | $381 | Micro |
| clanker (RH) | $8 | $1 | +475% | $7 | $989 | Micro |
| Bags | $8 | $12 | −29% | $22 | $406 | Micro |
| **63 more lines** | <$1 | — | — | <$1 | — | Empty / idle (Sushi Launchpad, EasyA Kickstart, Pez Family, EscapeHub, +~58 more) |

## Base (older cohort)

| Protocol | 24h | prev | chg | 7d avg | 30d total | Trend |
|---|---|---|---|---|---|---|
| o1 Launchpad | $970 | $5,840 | −84% | $1,547 | $67,890 | **0.63× avg — collapsed again** after a Nov 29–Dec 2 bounce |
| Binance Alpha | $703 | $213 | +230% | $238 | $10,500 | 2.96× avg |
| clanker | $677 | $455 | +48% | $1,516 | $71,025 | 0.45× avg — Base's largest line still well below trend |
| Umia | $107 | $87 | +22% | $92 | $25,073 | Micro |
| BaseStonk | $47 | $80 | −42% | $111 | $5,473 | Micro |
| ZORA Coins | $19 | $17 | +11% | $18 | $632 | Micro |
| Ape.Store | $14 | $0 | — | $2 | $42 | Micro |
| manifold.xyz (NFT) | $4 | $0 | — | $10 | $263 | Micro |
| **33 more lines** | <$1 | — | — | <$1 | — | Empty / idle (PinkSale, Fjord V2, Printr, Basecamp, EscapeHub, +~28 more) |

## Ethereum

| Protocol | 24h | prev | chg | 7d avg | 30d total | Trend |
|---|---|---|---|---|---|---|
| Stockereum | $3,017 | $1,611 | +87% | $2,259 | $59,079 | 1.34× avg — recovered from the Nov 29 crash |
| Binance Alpha | $2,033 | $1,208 | +68% | $1,070 | $42,168 | 1.90× avg |
| manifold.xyz (NFT) | $25 | $38 | −35% | $81 | $1,822 | Micro |
| **21 more lines** | <$1 | — | — | <$1 | — | Empty / idle (PinkSale, Juicebox V1, clanker, GraFun, +~17 more) |

## Read

- **No genuine breakout successor across all three chains.** 63 of 85 RH launchpad lines, 33 of 43 Base, and 21 of 24 ETH still print <$1/day. Over five weeks of new listings have produced nothing beyond Pons V2 (RH) and, now, StonkBrokers Safe Launch (RH).
- **Pons V2 held above the ~$8k regime-change trigger** ($12.8k, +8% d/d, 0.87× its 7d avg). It is ~59% of tracked RH launchpad revenue; adding StonkBrokers Safe Launch, the RH launchpad book is ~83% two lines.
- **StonkBrokers Safe Launch is the only new signal** — a StonkBrokers-suite RH launchpad that was dormant (~$0.3/day a week ago) and printed $5,363 today (1y $175.8k, so prior bursts exist). Watch whether it repeats.
- **Base's o1 has collapsed again** (−84% d/d to $970, 0.63× avg) and clanker sits at 0.45× avg. ETH's Stockereum/Binance Alpha recovered modestly but remain sub-$3k.
- **Watch trigger:** a new line crossing ~$2k/day with a 7d avg under $500 (genuine breakout), or Pons V2 falling below ~$8k/day (regime change for Robinhood Chain activity). Neither hit this run.

## Launchpad totals (rough, 24h)

| Chain | Tracked launchpad revenue | Largest line |
|---|---|---|
| Robinhood Chain | ~$21,943 | Pons V2 $12,844 (~59%) |
| Ethereum | ~$5,075 | Stockereum $3,017 (~59%) |
| Base | ~$2,544 | o1 Launchpad $970 |
