---
description: How a project raises dollars with a Doggy Diamondz bond — buyers get its token a little under market and released daily, and the project's dollars go into its own locked liquidity and its Safe.
icon: handshake
---

# Bonds for projects

A Doggy Diamondz bond lets a project sell some of its own token to buyers who wait for it. Buyers pay USDC and get the token a little under market, released to them every day. The project's dollars go into its own Uniswap pool as locked liquidity and into its Safe. The sale happens through the bond, off the chart.

The first bond is live: the **SDM bond** on Arbitrum, at [dex.diamondz.one/bonds/42161/0xf5E6B438128fde95749664e63598B30235298687](https://dex.diamondz.one/bonds/42161/0xf5E6B438128fde95749664e63598B30235298687).

## What a project gets

| | |
|---|---|
| **Dollars** | USDC from every buy, split the way the project chose when it opened the bond |
| **Locked liquidity** | Its share of the dollars, paired with its token in its own Uniswap v4 pool and locked in [Lockz](https://lockz.diamondz.one), owned by the project's Safe |
| **Steady holders** | Buyers receive the token daily over 14 to 90 days |
| **A fair price** | The bond follows the market up, so a rally never turns into a cheap sale |

## How the price works

The bond's price is the higher of two lines.

* **The curve.** It starts a little under market (the SDM bond starts 5% under). Between buys it drifts down about 0.2% a day. Each buy pushes it up, and it never goes under the floor the project set.
* **The market line.** A set percentage under the token's market price (8% for the SDM bond), so if the token runs up, the bond's price follows. It also climbs as the bond sells.

The market price is the higher of the token's live Uniswap pool price and a reference price the Doggy Diamondz keeper posts every 10 minutes from a median of the pool.

{% hint style="info" %}
Buys pause on their own whenever the price can't be trusted: when the keeper's price is more than 45 minutes old, or when the pool sits far under it. Claims always work.
{% endhint %}

## Limits that protect the project

| Limit | SDM bond | Allowed range |
|---|---|---|
| Share of supply sold | 750,000 SDM | at most 5% of supply per bond |
| Most under market | 8% | 1% to 20% |
| Sold per hour | 10% of the bond | 1% to 100% |
| Per wallet | 75,000 SDM | at most 10% of the bond |
| Release | 30 days | 14 to 365 days |
| Open for | 11 days | 3 to 30 days |

Unsold tokens go back to the project when the bond closes.

## Where the dollars go

The project picks the split when it opens the bond. For the SDM bond, after our fee:

* **60%** is paired with SDM in its SDM/USDC pool and locked for 365 days, owned by the project's Safe.
* **40%** goes to the project's Safe on every buy.

A project can also send a share into a Doggy Diamondz yield bond.

**Our fee** is 2.5% of what's raised, taken from the project's side of each buy: 2.0% to the Doggy Diamondz Safe and 0.5% to SDM liquidity. Buyers pay the price shown, nothing added. Opening a bond costs nothing up front.

## What we check before a bond opens

1. A plain token: no transfer tax, no blacklist or freeze. Scam Mercenary scans it.
2. A Uniswap v4 USDC pool on the same chain, deep enough for the bond.
3. A project Safe with at least two signers. The Safe opens the bond, owns the liquidity lock, and can pause new buys or close early.
4. Terms within the limits above, signed by our listing signer.

## Open a bond

Bonds run on Arbitrum. To open one for your token, message [@DiamondzShadoM](https://x.com/DiamondzShadoM) on X with your token, its pool and your Safe.

## Contracts

All verified on Arbiscan and Sourcify. Source: [doggy-diamondz-contracts/bonds](https://github.com/DiamondzShadow/doggy-diamondz-contracts/tree/main/bonds).

| Contract | Address |
|---|---|
| Bond factory | [`0x27b55bf37A428cc44e31Ff9D14D86dED015C1c09`](https://arbiscan.io/address/0x27b55bf37A428cc44e31Ff9D14D86dED015C1c09) |
| Bond code (every bond is a copy) | [`0x9e1cCCe0eaa60Ae3589D77D08E4A9b4318d86a64`](https://arbiscan.io/address/0x9e1cCCe0eaa60Ae3589D77D08E4A9b4318d86a64) |
| SDM bond | [`0xf5E6B438128fde95749664e63598B30235298687`](https://arbiscan.io/address/0xf5E6B438128fde95749664e63598B30235298687) |
