---
description: How much money is in Doggy Diamondz, chain by chain, as DefiLlama tracks it.
icon: chart-line
---

# TVL on DefiLlama

DefiLlama, the independent DeFi data site, tracks the money deposited in Doggy Diamondz (its total value locked, or TVL). It reads the balances straight from our contracts on chain, so we can't change the numbers.

{% embed url="https://defillama.com/pro/embed/doggy-diamondz-tvl-by-chain-a3wjj6" %}
Doggy Diamondz TVL by chain, live from DefiLlama
{% endembed %}

## What it counts

| Listing | What it counts | Chains |
| --- | --- | --- |
| [Doggy Diamondz Vault](https://defillama.com/protocol/doggy-diamondz-vault) | Everything inside the index baskets and vaults | Arbitrum, Base, Robinhood Chain, Hyperliquid L1 |
| [Doggy Diamondz Lockz](https://defillama.com/protocol/doggy-diamondz-lockz) | Tokens held in Lockz | Arbitrum, Base, Robinhood Chain |

The parent listing, [Doggy Diamondz](https://defillama.com/protocol/doggy-diamondz), adds the two together.

## Reading it

* DefiLlama has tracked Doggy Diamondz since December 14, 2026.
* The figures come from the contracts listed in [Contract addresses](contract-addresses.md). The same contracts, with their live Chainlink prices, are on the vault's [Proof page](https://vault.diamondz.one/proof).
* As on every DefiLlama listing, a public adapter tells DefiLlama which contracts to read. Ours are in DefiLlama's own repository: [Vault](https://github.com/DefiLlama/DefiLlama-Adapters/tree/main/projects/doggy-diamondz-vault) and [Lockz](https://github.com/DefiLlama/DefiLlama-Adapters/tree/main/projects/doggy-diamondz-lockz).
