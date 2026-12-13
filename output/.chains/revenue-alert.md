⚠️ Revenue Alert - 2026-12-13

# Revenue Alert - 2026-12-13

DefiLlama `overview/fees/{base,ethereum,robinhood}?dataType=dailyRevenue` (protocol revenue) + fees. Rolling 24h vs `total48hto24h`. All `http=200`.

## Chain totals - broad drawdown, no chain-level alert

| Chain | 24h revenue | Δ d/d | 7d avg | ×avg | 24h fees | Δ d/d |
|---|---|---|---|---|---|---|
| Ethereum | $1.20M | −12.4% | $2.42M | **0.49×** | $5.96M | −14.6% |
| Base | $396.3k | −20.6% | $595k | 0.67× | $1.05M | −17.8% |
| Robinhood Chain | $144.3k | −19.0% | $177.6k | 0.81× | $624k | −8.6% |

No chain moved ≥50% d/d, but **Ethereum revenue is running at half its recent average** and Base at two-thirds - the post-crash elevation keeps bleeding off. The signal is in single protocols and the launchpad book, not the chains.

## Alerts - revenue ≥50% d/d (≥$800 floor)

**Base**
- **Bankr $10,066 (+3,742%, 4.87× 7d avg)** - the % is a low-base artifact (prior day $262), but the *level* is real: its prior two prints were $7.3k (Dec 10) and $3.8k (Dec 11). Base token-launch fees + interface; combined all-chain $11.5k. **Cleanest Base spike.**
- **Coinbase Commerce $12,459 (+415%, 2.70×)** - payments rail, 30d $116k. Lumpy but recurring.
- **MetaMask Wallet $5,818 (+273%, 2.20×)** - swap fees; twinned with the ETH line below.
- **Aeon $1,313 (+500%, 2.87×)** - AI-agents category (unrelated to this framework). Small but steep.
- clanker $2,056 (+84%, 1.14×), GeckoTerminal $1,723 (+335%), PRED $927 (+255%), BaseStonk $496 (+464%).

**Ethereum** - all risers are *below* their 7d avg, so treat as low-base noise unless they repeat:
- MetaMask Wallet $40,501 (+53%, 0.96×), Tornado Cash $21,091 (+106%, 0.60×, privacy), Defi Saver $11,076 (+197%, 0.26×), tBTC $10,478 (+298%, 2.19×), Quasar Builder $7,837 (+127%), Tokenlon $5,717 (+199%), Convex $5,074 (+396%, 0.27×), Resupply $2,228 (+393%), Aave V2 $2,498 (+196%). Rocket Pool $2,833 "from $3" is a gap artifact.

**Robinhood Chain** - modest absolute, broad base:
- Ramses CL V2 $3,354 (+54%), MetaMask Wallet $2,111 (+75%), Collector Crypt $1,902 (+113%), Pons V1 $1,747 (+94%), Binance Alpha $1,402 (+140%), Opensea Seaport $1,230 (+112%).

## Absolute spikes (≥$5k and ≥3× 7d avg)

| Protocol | Chain | 24h | ×7d avg | Note |
|---|---|---|---|---|
| Bankr | Base | $10,066 | 4.87× | See above - real level, misleading %. |
| **OKX Swap** | Robinhood | $7,041 | **21.7×** | **Brand-new aggregator's first real print** (30d = all-time = $2,272). Watch. |

## ⚠️ Data anomaly - ignore

**Goldstein G-Funds (RH, Indexes):** fees print **$3.07M** vs 7d fees $8,494 and revenue of just **$248**. Practically impossible - a bad price/adapter print, not real flow. It does not roll into the $624k RH fee total. Excluded.

## Interesting newcomers

- **Pons V3 (Robinhood launchpad) - the standout.** 30d = all-time = **$8,945**, so it launched *this week*. 24h **$3,238 (+28%, 2.53× avg)** = ~36% of its lifetime revenue in one day. New generation: **no bonding curve** - the full 1B supply goes straight into a Uniswap v4 pool with liquidity locked forever, plus an opening snipe tax (up to 99%, decays ~4s). Running *alongside* Pons V2. ([Fury docs](https://docs.fury.bot/docs/robinhood/pons-v3), [Pons docs](https://docs.ponsfamily.com/developers/overview))
- **OKX Swap (RH, DEX aggregator)** - first real print ($7,041, 21.7× avg).
- **Collector Crypt (Base, Physical TCG)** - 24h $127,937; 30d $1.65M vs all-time $1.74M (**95% of lifetime revenue in 30d**). Now **Base's #1 revenue line**, ahead of Aero.
- wstO Vault (RH, Yield, $53.8k/30d), Gacha TCG (Base, $209k/30d), Metric V1 (Dexs on all three chains).

## Launchpads - old cohort + new (24h)

**Robinhood - total ~$17,840, up ~78% vs ~$10.0k on Dec 6.** The book bounced and the Pons family is 89% of it.

| Protocol | 24h | prev | Δ | 7d avg | ×avg | 30d |
|---|---|---|---|---|---|---|
| Pons V2 | $10,714 | $12,181 | −12% | $10,507 | 1.02× | $419k |
| **Pons V3 (new)** | **$3,238** | $2,536 | **+28%** | $1,278 | **2.53×** | $8.9k |
| Pons V1 | $1,747 | $902 | +94% | $1,009 | 1.73× | $30.8k |
| Binance Alpha | $1,402 | $584 | +140% | $826 | 1.70× | $31.9k |
| Statics Protocol | $256 | $151 | +70% | $419 | 0.61× | $40.5k |
| StonkBrokers Safe Launch | $0 | $0 | - | $0 | - | $5.4k |

**Base - total ~$5,413 (vs ~$2.6k Dec 6).** o1 Launchpad $2,499 (0.38× avg, fading), clanker $2,056 (+84%, 1.14×), BaseStonk $496 (+464%, 5.07× micro-bounce), Binance Alpha $299.

**Ethereum - total ~$1,708 (vs ~$2.3k).** Stockereum $906 (0.35× avg, still sliding), Binance Alpha $763, manifold.xyz $39.

- **Pons V2 recovered above the ~$8k regime trigger** ($10.7k, 1.02× its own avg) - the Dec 6 dip was a one-day drop, not decay.
- **Statics Protocol is now cooling** (0.61× its 7d avg) - the "only ramping newcomer" from Dec 6 has flattened; **Pons V3 has taken that role.**
- StonkBrokers Safe Launch confirmed $0 again - Dec 4's $5.4k was a one-off.

## Read

1. **Pons V3 is the story** - a brand-new, curve-less Pons launchpad doing ~$3.2k/day in its first week and 2.5× its average. Watch whether it keeps taking share from V2 or just splits the Pons book.
2. **RH launchpad book is back to ~$17.8k**, +78% w/w, entirely Pons-driven.
3. **Base has a genuine fee uptick** (Bankr + Coinbase Commerce + MetaMask) but on small absolute numbers.
4. **Chain-level revenue is broadly below trend** (ETH 0.49×, Base 0.67×) - risk-off, not a spike regime.
5. Ignore the Goldstein G-Funds $3.07M fee print - bad data.

*Sources: [DefiLlama Revenue (Base)](https://defillama.com/revenue/chain/base), [RH fees](https://defillama.com/fees/chain/robinhood-chain), [Pons protocol](https://defillama.com/protocol/pons), [Fury docs](https://docs.fury.bot/docs/robinhood/pons-v3).*