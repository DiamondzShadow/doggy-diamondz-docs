---
description: Why the Vault is built the way it is, product by product.
icon: book-open
cover: ../.gitbook/assets/cover-whitepaper.png
coverY: 0
---

# Vault whitepaper

## 1. The promise: the exit always works

Most on-chain products make two promises: your money will grow, and you can take it out. The second one breaks first. A product that has to swap, ask a keeper, or wait for an oracle before letting you leave can trap you at exactly the moment you want out.

The Doggy Diamondz Vault is designed from the exit backward. Every product has a way out that depends on nothing but the contract holding your assets:

| Product | The hard floor |
|---|---|
| Basket | Redeem in kind: your share of every token, straight to your wallet. No price, swap, keeper or auction involved, and no pause switch. |
| Bond | Redeem at any time. At maturity it's free; before maturity it costs 1% of principal. No pause switch. |
| Your own basket | The same in-kind redeem as every basket. |

Everything else (the one-transaction stablecoin cash-out, rebalancing, auctions, the bridge) sits on top of that floor and can fail without taking the floor with it.

## 2. Baskets

A basket is one token that owns a whole mix of assets, built around a risk budget: a growth engine paired with assets that earn their place in the bad months. The [Doggy Diamondz whitepaper](../whitepaper.md) covers the research, the lineup, the bands and the ratchet in depth. Here is what matters for the Vault as a whole:

- **In and out in one step.** Deposit dollars and the zapper buys every component at the best route it finds; cash out and it sells your share back into one stablecoin, with a minimum you see before you sign.
- **Kept by rules.** Keepers compare the live mix with the target on a schedule and act only past a drift band, through Dutch auctions floored at the Chainlink price, several at once when a basket needs several trades.
- **A floor that rises.** Global Growth, Base Growth, Majors, Cycle, Balanced, AI Growth and Hard Money, and every basket handed to the agent, follow a re-armed ratchet: as the share price falls toward 80% of its best, the basket moves into a USDC vault earning interest, and steps back in when the trend returns.

## 3. Bonds

### Why bonds

Baskets are for growth with a cushion. Some money just needs a home: a reserve, next quarter's payroll, cash waiting for a better entry. That money wants a known yield source, a known date, and nothing else.

A Vault bond is that home. You pick one yield source and one term; your USDC goes into that source the moment you sign; on the maturity date you redeem principal plus what it earned.

### How a bond is shaped

{% stepper %}
{% step %}
### Pick a source and a term
Seven sources are live, from lending pools to market-making vaults. Terms are 30, 90, 180 or 365 days. The minimum is $100.
{% endstep %}

{% step %}
### Your bond is minted as an NFT
The NFT records your principal, your share of the yield source, the start and the maturity. It is a standard ERC-721: you can hold it, move it to another wallet, or sell it.
{% endstep %}

{% step %}
### The yield source works
Your dollars earn whatever the source earns. Rates are variable; nothing is promised.
{% endstep %}

{% step %}
### Redeem
At maturity, redeem for principal plus earnings, minus the yearly fee. Before maturity, redeem at any time for an extra 1% of principal.
{% endstep %}
{% endstepper %}

### The fee never eats principal

A bond's yearly fee (2%, or 0.5% for the Savings Bond) is charged on principal for the time held, and it is **capped at what the bond earned**. If a lending pool earns less than the fee, the fee shrinks to match. A bond held to maturity in a source that lost nothing returns at least its principal.

### The sources

| Bond | Source | Pays from | Exit cash |
|---|---|---|---|
| Aave Bond | Aave v3 USDC, Arbitrum | Borrowers | Aave's free USDC |
| Fluid Bond | Fluid fUSDC, Arbitrum | Over-collateralized borrowers | Fluid's free USDC |
| Savings Bond | sUSDS through Spark, Arbitrum | The Sky Savings Rate | Spark's USDC reserve |
| GMX USDG Bond | GMX GLV [USDG], Arbitrum | GMX traders | The bond's USDC float, then GLV sold back through GMX |
| GMX ETH Bond | GMX GLV [ETH-USDC], Arbitrum | GMX traders | Same; half the position moves with ETH |
| HLP Bond | Hyperliquid HLP, HyperEVM | Trading fees and liquidations | The bond's USDC float, then HLP withdrawals (held 4 days after each deposit) |
| Gauntlet Bond | Gauntlet USDC Prime (Morpho), Base | Borrowers | The vault's free USDC |

The Vault shows each bond's exit cash live, next to the bond. A very large exit can wait for that cash to refill: borrowers repaying, Spark's reserve topping up, or a keeper selling GLV back to USDC, which usually takes under half an hour.

## 4. Make your own basket

Anyone can create a basket on Base. The token list is built from the largest assets by market value that have a Chainlink price and real on-chain depth. You pick tokens and weights, the Vault buys them, creates the basket at $1.00 a share and gives you every share. The minimum is $5.

- **Your mix, held.** The basket keeps the mix you chose. Changing it later costs $1; the agent then moves it through the same fair-price auctions as every basket.
- **Managed.** Or hand the basket to the agent. It keeps your mix at 60% with a 40% dollar share under the ratchet rule, for a 3% yearly fee instead of 2%. The dollar share starts in a USDC yield vault, so it earns from day one.
- **Add or withdraw any time.** Add USDC to a basket you made, and withdraw as its tokens or as USDC.

## 5. The bridge

The Vault runs on several chains, so moving between them is part of the product.

- **Any token, any chain, one transaction.** The Bridge page swaps a token on one chain into a token on another (Arbitrum, Base, Ethereum, OP Mainnet, Polygon and Robinhood Chain), routed by LCX and settled through Across, usually in seconds.
- **Chainlink CCIP for USDC and SDM.** Arbitrum is the hub, with routes to Base, Ethereum, HyperEVM, Polygon and Robinhood Chain. USDC moves through Circle's native burn-and-mint and SDM through its own CCIP burn-and-mint pool. The wallet calls Chainlink's official router directly; there is no custom bridge contract in between. Before every send the page re-checks the route and the fee with the router. Mainnet routes and fees are live on the page, and sending runs on testnet while the mainnet flow is signed off.

## 6. The agents

Every basket has a keeper, and every keeper's work is on-chain and listed on the Agents page.

- **Chainlink Runtime Environment** workflows keep Global Shield, Global Growth and Base Growth. Their instructions reach each basket through a receiver contract that rejects anything outside the bounds the Safe set.
- **Our own keepers** on Temporal keep the Robinhood Chain baskets, Majors, Cycle, the four Base stock baskets and agent-managed user baskets, and run the ratchet: every 10 minutes for baskets with a floor and the Base stock baskets, hourly for Shield. Baskets holding stock tokens rebalance only during the US stock-market session.
- **An auction filler** checks every minute and takes our baskets' auctions as soon as a fill pays for its own gas and makes at least a cent at worst-case swap prices. It never fills at a loss. Between fills it keeps its dollars in a yield vault.

Keepers can set targets and open auctions. They can't withdraw, and they can't sell below the Chainlink floor.

## 7. Open to other apps

The Vault is built to live inside other people's products as well as its own.

- **Live data, no key.** The Doggy Diamondz API reports every basket's value, share price and holdings and any wallet's positions, read from the chain when asked, along with a safety check on any token. Reading needs no account.
- **SDKs.** TypeScript (`npm install @doggydiamondzvaultz/sdk`) and Python (`pip install doggy-diamondz`), typed and free of dependencies, with the source on [GitHub](https://github.com/DiamondzShadow/doggy-diamondz-sdk).
- **One-signature deposits for partners.** A partner key builds a deposit or withdrawal as one transaction for the user to sign. The partner's own fee, capped at 1% on-chain, is paid to its wallet in that transaction, and the partner earns a share of the mint fee on what it brings in.

The reference, with a live Try it for every call, is in [the API docs](../developers/vault-api.md).

## 8. Where fees go

Basket fees are paid as new basket shares; bond fees are paid in USDC when a bond is redeemed. Both end up in the same place:

1. On each chain, fee shares are harvested and sold for dollars through Dutch auctions floored at the Chainlink price.
2. The dollars travel to Arbitrum: through Circle CCTP from chains that have it, and through Across from Robinhood Chain.
3. On Arbitrum, the fee contract adds them to a Uniswap v4 SDM pool as liquidity that it can never withdraw: dollars as a buy wall below the price, SDM as a sell wall above it, inside a price band a person reviews.

Every fee the Vault earns becomes depth for SDM, the network token of DiamondzChain.

## 9. Safety

- **Two exits per basket, nothing else.** Tokens leave a basket only through in-kind redeem or a fair-price auction fill. There is no sweep, rescue or arbitrary call.
- **Exits have no pause switch.** Pausing stops deposits, new bonds and auctions; it never stops redeem.
- **Safes hold admin rights** on every chain. Fee settings are capped in code: 5% to mint, 10% a year to hold a basket, 5% a year to hold a bond, 5% to leave a bond early.
- **Prices from Chainlink**, with staleness limits per chain and a sequencer-uptime check on Base.
- **First-depositor protection.** Every basket burns 1,000 shares at creation.

## 10. Risks

- **Market risk.** Baskets hold volatile assets; GMX and HLP bonds can have losing months; the GMX ETH Bond moves with ETH.
- **Yield-source risk.** A bond is only as sound as its source: a lending pool, Spark's reserve, GMX or Hyperliquid can fail or freeze exits.
- **Exit timing.** Large bond exits can wait for the source's cash to refill.
- **Smart-contract risk.** The contracts are tested, including on forks of every chain they run on, and have not had an external audit.
- **Bridge risk.** Cross-chain transfers depend on Chainlink CCIP, Circle CCTP, Across and LCX working as designed.
- **Eligibility.** Robinhood Chain stock tokens are offered only outside the United States.

{% hint style="info" %}
Nothing in this paper is investment advice or an offer of securities. Rates are variable and past results don't promise future ones.
{% endhint %}
