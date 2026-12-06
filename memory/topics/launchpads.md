---
title: Launchpad revenue tracker (Base, Robinhood Chain, Ethereum)
description: Rolling daily revenue for token launchpads across Base, Robinhood Chain and Ethereum from DefiLlama, with trend notes. Used by revenue-alert to detect breakouts and decay.
tags: [launchpad, base, robinhood-chain, ethereum, revenue, defillama]
resource: https://defillama.com/fees
timestamp: 2026-12-06T00:00:00Z
---

# Launchpad Revenue Tracker

Daily protocol revenue (USD, DefiLlama `dataType=dailyRevenue`) for every protocol categorised
`Launchpad` / `NFT Launchpad` on the three monitored chains. Snapshot below is **2026-12-06**
(24h vs prior 24h, rolling window). Update on each `revenue-alert` run — newest snapshot wins, older snapshots stay in git history for trend.

> Context: 2026-12-03/04 was a crypto-wide crash day (BTC ~$50.4k, 2-year low; $2.0–2.8B liquidations). Two days on, the RH launchpad book has fully given back its Dec 4 bump and Base/ETH are flat-to-down — launchpad revenue tracks launches, not trading volume.

## Robinhood Chain (every launchpad here is new)

| Protocol | 24h | prev | chg | 7d avg | 30d total | Trend |
|---|---|---|---|---|---|---|
| Pons V2 | $6,554 | $9,265 | −29% | $12,503 | $508,947 | **Still #1 (~65% of tracked RH launchpad revenue) but now BELOW the ~$8k regime trigger.** Path: $43.7k (Nov 6) → $8.7k (Nov 22) → $19.7k (Nov 26) → $11.3k (Nov 29) → $12.8k (Dec 4) → **$6.6k (Dec 6)**. 0.52× 7d avg |
| Pons V1 | $1,445 | $706 | +105% | $1,346 | $42,572 | 1.07× avg |
| Statics Protocol | $955 | $594 | +61% | $477 | $3,338 | **NEW #3 — newest launchpad, all-time ≈ 30d ($3.3k).** Listed <2 weeks, 2.0× its 7d avg. Watch |
| Binance Alpha | $730 | $800 | −9% | $1,054 | $39,023 | 0.69× avg |
| Flap sh | $91 | $74 | +22% | $125 | $4,197 | Micro, fading |
| Frontier | $49 | $69 | −29% | $110 | $4,314 | Micro |
| Solauncher | $32 | $0 | NA | $0 | $0 | **Brand-new first print (30d $0).** Dust — watch only |
| GlazeCorp Launchpad | $31 | $35 | −11% | $38 | $1,598 | Listed Nov 5, never got traction |
| o1 Launchpad (RH) | $26 | $29 | −12% | $41 | $1,777 | Micro |
| QHooks | $20 | $25 | −20% | $28 | $1,288 | Micro |
| token.select | $15 | $9 | +75% | $10 | $540 | Micro |
| v4.fun | $14 | $42 | −67% | $41 | $1,276 | Micro |
| Coinbarrel | $13 | $386 | −97% | $103 | $1,240 | One-off rolled off |
| clanker (RH) | $11 | $6 | +73% | $7 | $922 | Micro |
| LetsCash | $8 | $4 | +132% | $9 | $276 | Micro |
| StonkBrokers Safe Launch | $0 | $0 | NA | $766 | $17,439 | **Dormant again** — the Dec 4 $5.4k print was a one-day event (1y $175.8k of prior bursts) |
| **~70 more lines** | <$1 | — | — | <$1 | — | Empty / idle (Sushi Launchpad, EasyA Kickstart, Pez Family, EscapeHub, +~66 more) |

## Base (older cohort)

| Protocol | 24h | prev | chg | 7d avg | 30d total | Trend |
|---|---|---|---|---|---|---|
| o1 Launchpad | $1,062 | $2,216 | −52% | $2,482 | $70,875 | 0.43× avg — still Base's largest line but fading |
| clanker | $1,057 | $903 | +17% | $1,489 | $50,530 | 0.71× avg |
| Binance Alpha | $226 | $602 | −62% | $348 | $9,841 | 0.65× avg |
| Flap sh | $94 | $0 | — | $22 | $1,353 | Micro bounce |
| BaseStonk | $72 | $152 | −53% | $116 | $5,345 | Micro |
| ZORA Coins | $51 | $28 | +82% | $25 | $596 | Micro |
| Umia | $26 | $651 | −96% | $181 | $20,973 | Faded |
| **~36 more lines** | <$1 | — | — | <$1 | — | Empty / idle (PinkSale, Fjord V2, Printr, Basecamp, EscapeHub, +~31 more) |

## Ethereum

| Protocol | 24h | prev | chg | 7d avg | 30d total | Trend |
|---|---|---|---|---|---|---|
| Binance Alpha | $1,327 | $773 | +72% | $1,466 | $43,627 | 0.91× avg — back on top |
| Stockereum | $915 | $1,066 | −14% | $1,546 | $54,284 | 0.59× avg — continuing to fade |
| manifold.xyz (NFT) | $22 | $45 | −51% | $83 | $1,808 | Micro |
| fusi.ng | $2 | $0 | — | $3 | $114 | Micro |
| **~20 more lines** | <$1 | — | — | <$1 | — | Empty / idle (PinkSale, Juicebox V1, clanker, GraFun, +~16 more) |

## Read

- **The Dec 4 StonkBrokers Safe Launch spike was a one-day print.** It is back to $0 today (7d avg $766), so it was not a new recurring RH launchpad. The temporary #2 slot is gone.
- **Pons V2 has fallen below the ~$8k regime-change trigger** ($6.55k, −29% d/d, 0.52× its 7d avg) — the first time since the Nov 22 dip. RH launchpad book total is down to ~$10.0k (from ~$21.9k on Dec 4). Watch whether this is decay or a one-day drop.
- **Statics Protocol is the only genuine new launchpad signal** — ~$3.3k all-time (all in the last ~2 weeks), $955 today (+61%), now RH #3. Small but ramping.
- **Solauncher** (RH) printed its first revenue ($32) — dust, but newly tracked.
- **Base and ETH launchpads remain flat-to-decaying.** Base o1 −52%, clanker +17% but 0.71× avg, Umia faded to $26. ETH Stockereum keeps sliding (0.59× avg); Binance Alpha bounced (+72%) but is still 0.91× avg. Nothing above ~$1.3k/day.
- **Breakout watch:** a line crossing ~$2k/day with a 7d avg under $500, or Pons V2 recovering above ~$8k/day.

## Launchpad totals (rough, 24h)

| Chain | Tracked launchpad revenue | Largest line |
|---|---|---|
| Robinhood Chain | ~$10,007 | Pons V2 $6,554 (~65%) |
| Base | ~$2,591 | o1 Launchpad $1,062 |
| Ethereum | ~$2,266 | Binance Alpha $1,327 (~59%) |
