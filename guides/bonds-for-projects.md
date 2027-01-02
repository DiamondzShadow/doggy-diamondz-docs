---
description: How a project raises dollars with a Doggy Diamondz bond — buyers get its token a little under market and released daily, and the project's dollars go into its own locked liquidity and its Safe. Doggy Diamondz Launch graduates list automatically.
icon: handshake
---

# Bonds for projects

A Doggy Diamondz bond lets a project sell some of its own token to buyers who wait for it. Buyers pay USDC and get the token a little under market, released to them every day. The project's dollars go into its own Uniswap pool as locked liquidity and into its Safe. The sale happens through the bond, off the chart.

Tokens that graduated from [Doggy Diamondz Launch](https://dex.diamondz.one/launch) open a bond themselves, with no one to wait on: the creator picks the terms at [dex.diamondz.one/bonds/open](https://dex.diamondz.one/bonds/open), signs them, and the project's Safe opens the bond.

The first bond was the **SDM bond** on Arbitrum, which ended on December 30, 2026: [dex.diamondz.one/bonds/42161/0xf5E6B438128fde95749664e63598B30235298687](https://dex.diamondz.one/bonds/42161/0xf5E6B438128fde95749664e63598B30235298687).

## What a project gets

| | |
|---|---|
| **Dollars** | USDC from every buy, split the way the project chose when it opened the bond |
| **Locked liquidity** | Its share of the dollars, paired with its token in its own Uniswap v4 pool and locked for 90, 180 or 365 days |
| **Steady holders** | Buyers receive the token daily over 14 to 90 days |
| **A fair price** | The bond follows the market up, so a rally never turns into a cheap sale |

## How the price works

The bond's price is the higher of two lines.

* **The curve.** It starts a little under market: 3%, 5% or 8%, the project's pick. Between buys it drifts down about 0.2% a day. Each buy pushes it up, 5% over the whole bond, and it never goes under the floor the project set (10% or 15% under the starting market).
* **The market line.** 8% under the token's market price, so if the token runs up, the bond's price follows. It also climbs as the bond sells.

The market price is the higher of the token's live Uniswap pool price and a reference price the Doggy Diamondz keeper posts every 10 minutes from a median of the pool. The starting price comes from the pool's 30-minute median when the terms are signed.

**Never above market.** A buy goes through only while the bond's price is at or under the pool's. If the pool falls under the bond's price, buying pauses until the curve drifts back down.

{% hint style="info" %}
Buys also pause on their own whenever the price can't be trusted: when the keeper's price is more than 45 minutes old, or when the pool sits more than 8% under it. Claims always work.
{% endhint %}

## The terms a project picks

| Term | Choices |
|---|---|
| How much to sell | up to 5% of supply |
| Starts at | 3%, 5% or 8% under market |
| Floor | 10% or 15% under market |
| Release | 14, 30, 60 or 90 days |
| Into the pool | 50%, 60%, 75% or 100% of the dollars |
| Lock | 90, 180 or 365 days |
| Open for | 7, 11, 14 or 30 days |

Every bond also has these limits, set by the bond contract itself:

* Each wallet can buy at most 10% of the bond.
* At most 10% of the bond sells in any one hour.
* One bond per token at a time.
* Unsold tokens go back to the project when the bond closes.

## Where the dollars go

After our fee, the project's pool share of each dollar is held in the bond until it closes. At close it's paired with the project's token in its Uniswap v4 pool and locked:

* **Pools without a hook** lock in [Lockz](https://lockz.diamondz.one), owned by the project's Safe.
* **Doggy Diamondz Launch pools** (they carry the Launch fee hook) stay in the bond's own contract until the lock ends, then go to the project's Safe.

The rest of each dollar goes to the project's Safe on every buy.

If the liquidity can't be locked within 30 days of close, anyone can turn the pool share into refunds: buyers take those dollars back, split by the tokens each bought, from their release on the bond page. The project gets back only the tokens it set aside for the pool.

{% hint style="info" %}
The SDM bond was opened on the first bond factory (December 19). For it, that 30-day fallback sends the pool share to the Doggy Diamondz Safe that opened it instead. Every bond opened since uses the buyer refund.
{% endhint %}

**Our fee** is 2.5% of what's raised, taken from the project's side of each buy: 2.0% to the Doggy Diamondz Safe and 0.5% to SDM liquidity. Buyers pay the price shown, nothing added. Opening a bond costs nothing up front.

## Who lists automatically

A token lists with no one to wait on when every one of these holds, checked live by the listing service:

1. **It graduated from Doggy Diamondz Launch on Arbitrum**, into a USDC pool, as a single-chain site launch.
2. **Nobody can mint it.** Its launch curve gave up minting at graduation. Only the Doggy Diamondz 2-of-3 Safe, as Launch admin, could grant minting.
3. **Its pool liquidity stays put.** The graduation position holds at least half of the pool's liquidity, burned for good or locked past the bond's last release.
4. **Its creator signs the terms** with the wallet that launched it. Holding the token isn't enough to list it.
5. **The pool takes real sells.** Selling $50, and selling 10% of what the bond can raise, each lose under 15%.
6. **A steady price.** The live pool price sits within 2% of its 30-minute median.
7. **A real Safe opens it.** It's built from the official Safe contracts and needs 2 signatures or more. It has no modules, no guard and no custom fallback handler, and it holds the tokens for the bond and the pool side.
8. **One bond at a time.** No other bond is open for the token, and Scam Mercenary doesn't flag it.

Any other token goes to our review queue.

## Open a bond

1. Go to [dex.diamondz.one/bonds/open](https://dex.diamondz.one/bonds/open), or press **Open a bond** next to a graduated token on [Your launches](https://dex.diamondz.one/launch/me).
2. Enter your token and your project Safe, and pick the terms.
3. Connect the wallet that launched the token and press **Check and sign**. Every check comes back with its result.
4. Download the Safe batch (approve + open) and drop it into your Safe's Transaction Builder. Your signers sign it, and the bond opens. Signed terms expire 6 hours after signing.

Tokens from anywhere else: message [@DiamondzShadoM](https://x.com/DiamondzShadoM) on X with your token, its pool and your Safe.

### For developers

The listing service is public at `https://launchpad-api.diamondz.one`:

* `GET /v1/bonds?chainId=42161` lists every bond with its live state.
* `POST /v1/bonds/apply` runs the checks. It takes `chainId`, `token`, `project` (the Safe), `sellTokens`, `openDays`, `releaseDays`, `lpPct`, `lockDays`, `startDiscountBps`, `floorDiscountBps`, `creatorSig` and `creatorSigExpires`. It answers in one of these ways:
  * **200:** the signed terms and the Safe batch.
  * **202:** the token is in the review queue.
  * **403:** the creator's signature is missing or wrong. The answer includes the message to sign.
  * **422:** a check failed. Every check is listed with its result.

The creator signs this message (`personal_sign`), with an expiry at most a day ahead:

```
Doggy Diamondz bond listing
Chain: 42161
Token: <token, checksummed>
Project Safe: <Safe, checksummed>
Sell: <sellTokens> tokens
Open: <openDays> days · release: <releaseDays> days
Liquidity: <lpPct>% locked <lockDays> days
Start: <start %> under market · floor: <floor %> under
Expires: <unix seconds>
```

## Contracts

All verified on Arbiscan and Sourcify. Source: [doggy-diamondz-contracts/bonds](https://github.com/DiamondzShadow/doggy-diamondz-contracts/tree/main/bonds).

| Contract | Address |
|---|---|
| Bond factory | [`0xcB8FB9B550B5D68f3273A0B854Dc5D9A01564331`](https://arbiscan.io/address/0xcB8FB9B550B5D68f3273A0B854Dc5D9A01564331) |
| Bond code (every bond is a copy) | [`0x751813fc8C110328a68fb6e89BD3E2cd5DB13C3A`](https://arbiscan.io/address/0x751813fc8C110328a68fb6e89BD3E2cd5DB13C3A) |
| First bond factory (the SDM bond's) | [`0x27b55bf37A428cc44e31Ff9D14D86dED015C1c09`](https://arbiscan.io/address/0x27b55bf37A428cc44e31Ff9D14D86dED015C1c09) |
| SDM bond | [`0xf5E6B438128fde95749664e63598B30235298687`](https://arbiscan.io/address/0xf5E6B438128fde95749664e63598B30235298687) |
