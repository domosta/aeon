---
title: Launchpad revenue tracker (Base, Robinhood Chain, Ethereum)
description: Rolling daily revenue for token launchpads across Base, Robinhood Chain and Ethereum from DefiLlama, with trend notes. Used by revenue-alert to detect breakouts and decay.
tags: [launchpad, base, robinhood-chain, ethereum, revenue, defillama]
resource: https://defillama.com/fees
timestamp: 2026-11-29T07:05:00Z
---

# Launchpad Revenue Tracker

Daily protocol revenue (USD, DefiLlama `dataType=dailyRevenue`) for every protocol categorised
`Launchpad` / `NFT Launchpad` on the three monitored chains. Snapshot below is **2026-11-29 ~07:05 UTC**
(24h vs prior 24h, rolling window). Update on each `revenue-alert` run — newest snapshot wins, older snapshots stay in git history for trend.

## Robinhood Chain (every launchpad here is new)

| Protocol | 24h | prev | chg | 7d avg | 30d total | Trend |
|---|---|---|---|---|---|---|
| Pons V2 | $11,339 | $19,308 | −41% | $15,644 | $654,070 | **Gave back ~half the Nov 26 bounce, still #1.** Path: $43.7k (Nov 6) → $8.7k (Nov 22) → $11.9k (Nov 23) → $19.7k (Nov 26) → **$11.3k (Nov 29)**. 0.72× 7d avg; still above the ~$8k regime-change trigger. ~88% of tracked RH launchpad revenue |
| Binance Alpha | $689 | $1,203 | −43% | $1,083 | $31,644 | 0.64× avg |
| Pons V1 | $611 | $1,200 | −49% | $647 | $43,626 | 0.94× avg |
| QHooks | $78 | $23 | +239% | $42 | $1,089 | Micro bounce, 1.86× avg |
| Agen.space | $60 | $107 | −44% | $79 | $925 | Micro |
| GlazeCorp Launchpad | $37 | $38 | −3% | $41 | $3,004 | Listed Nov 5, never got traction |
| Flap sh | $35 | $88 | −60% | $107 | $6,088 | Micro, fading |
| o1 Launchpad (RH) | $20 | $26 | −23% | $51 | $2,442 | Micro |
| Frontier | $18 | $53 | −66% | $67 | $9,258 | Micro |
| Sentry | $10 | $19 | −53% | $5 | $893 | Micro |
| clanker (RH) | $7 | $11 | −36% | $10 | $1,145 | Micro |
| LetsCash | $6 | $2 | +264% | $4 | $450 | Micro |
| token.select | $5 | $13 | −37% | $9 | $828 | Micro |
| Coinbarrel | $3 | $21 | −13% | $18 | $737 | Faded after Nov 4 listing |
| Bags | $3 | $0 | — | $1 | $397 | Micro |
| bow.fun | $1 | $2 | −72% | $1 | $50 | Micro |
| **68 more lines** | <$1 | — | — | <$1 | — | Empty / idle (Sushi Launchpad, EasyA Kickstart, Pez Family, EscapeHub, StonkBrokers suite, +~60 more) |

## Base (older cohort)

| Protocol | 24h | prev | chg | 7d avg | 30d total | Trend |
|---|---|---|---|---|---|---|
| clanker | $755 | $885 | −15% | $1,531 | $65,793 | 0.49× avg — Base's largest launchpad but halved vs trend |
| o1 Launchpad | $696 | $698 | ~0% | $2,633 | $72,211 | **0.26× avg — collapsed** from $3,321 on Nov 26 |
| Binance Alpha | $106 | $125 | −15% | $220 | $12,094 | 0.48× avg |
| BaseStonk | $74 | $119 | −38% | $146 | $5,819 | Micro |
| Flap sh | $49 | $0 | — | $129 | $1,290 | Micro bounce off zero |
| ZORA Coins | $21 | $10 | +110% | $17 | $754 | Micro |
| manifold.xyz (NFT) | $7 | $21 | −67% | $4 | $239 | Micro |
| Rainbow Token Launchpad | $2 | $2 | ~0% | $8 | $115 | Duplicate wiring with Liquid Protocol |
| Liquid Protocol LaunchPad | $2 | $2 | ~0% | $8 | $115 | Identical prints — wiring duplicate, not activity |
| Umia | $1 | $85 | −99% | $142 | $29,872 | **Collapsed** |
| **33 more lines** | <$1 | — | — | <$1 | — | Empty / idle (PinkSale, Fjord V2, Printr, Ape.Store, Basecamp, EscapeHub, +~27 more) |

## Ethereum

| Protocol | 24h | prev | chg | 7d avg | 30d total | Trend |
|---|---|---|---|---|---|---|
| Binance Alpha | $621 | $1,292 | −52% | $1,145 | $46,137 | 0.54× avg |
| Stockereum | $595 | $6,245 | −90% | $1,668 | $63,363 | **0.36× avg — sharp decay off a one-day spike** |
| manifold.xyz (NFT) | $19 | $32 | −41% | $19 | $2,431 | Micro |
| **21 more lines** | <$1 | — | — | <$1 | — | Empty / idle (PinkSale, Juicebox V1, clanker, GraFun, +~17 more) |

## Read

- **Pons V2 gave back roughly half its Nov 26 bounce** ($19,708 → $11,339, −41% d/d), landing at 0.72× its 7d avg. It remains ~88% of tracked RH launchpad revenue and still above the ~$8k regime-change trigger, so "RH launchpad activity = Pons V2" holds. Direction over the month is still down ($43.7k Nov 6 → $11.3k now).
- **No breakout successor — and the incumbents are now decaying too.** Base's o1 has collapsed to 0.26× its avg ($3,321 Nov 26 → $696) and Umia to $1; clanker sits at 0.49× avg. ETH's Stockereum round-tripped (−90% d/d after a $6.2k one-off). The only RH lines above $1k are incumbents (Pons V2, Binance Alpha, Pons V1).
- **Every new listing still prints ≈$0.** 68 of 84 RH launchpad lines, 33 of 43 Base, and 21 of 24 ETH are at <$1/day. A full month of new launches across the three chains has produced no traction beyond Pons V2. (Note: the newest RH names tracked on Nov 26 — Polydash, Gmoon, Drakewell, Cobble, Hookr, Paboxo — no longer appear in the DefiLlama list.)
- **Watch trigger:** a new line crossing ~$2k/day with a 7d avg under $500 (genuine breakout), or Pons V2 falling below ~$8k/day (regime change for Robinhood Chain activity). Neither hit this run — Pons V2 softened but held above the trigger.

## Launchpad totals (rough, 24h)

| Chain | Tracked launchpad revenue | Largest line |
|---|---|---|
| Robinhood Chain | ~$12,900 | Pons V2 $11,339 (~88%) |
| Base | ~$1,700 | clanker $755 |
| Ethereum | ~$1,235 | Binance Alpha $621 |
