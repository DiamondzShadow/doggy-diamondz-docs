---
description: The Doggy Diamondz Vault in five minutes.
icon: vault
cover: ../.gitbook/assets/cover-litepaper.png
coverY: 0
---

# Vault litepaper

## One place to hold, earn and move

The Doggy Diamondz Vault is where your money does its work. It does four things:

- **Baskets** hold a whole mix of assets in one token.
- **Bonds** park dollars in a chosen yield source for a set term.
- **Make your own** builds a basket from tokens you pick.
- **The bridge** moves your tokens between the chains the Vault runs on.

Every product follows the same rule. **You can always leave.** Basket tokens redeem in kind, bonds redeem at any time, and neither exit can be paused.

## What you can do

{% tabs %}
{% tab title="Baskets" %}
Buy a basket with dollars in one transaction and hold one token that owns a whole mix: Bitcoin, Ether, gold, tokenized stocks or dollars earning interest, depending on the basket. Rule-based keepers hold each mix on target. When you leave, you take your share of every token, or one stablecoin, your choice.

Thirteen baskets are live on Base, Arbitrum and Robinhood Chain, from cautious to growth. The [Doggy Diamondz litepaper](../litepaper.md) lists them all.
{% endtab %}

{% tab title="Bonds" %}
A bond is a fixed-term position in one yield source, issued to you as an NFT. Pick a source and a term of 30, 90, 180 or 365 days, and deposit at least $100 in USDC. Your dollars go into that source the moment you sign. At maturity you redeem principal plus what it earned.

You can redeem early for a 1% fee. Because a bond is an NFT, you can also sell it to someone else before it matures.
{% endtab %}

{% tab title="Make your own" %}
Pick tokens from a vetted list on Base, set the weights, and create a basket for a $5 minimum. You hold every share from the first block. Keep the mix as you set it, or hand it to the agent to manage with a rising floor; a managed basket's dollar share starts in a USDC yield vault. Add money or withdraw, as tokens or as USDC, any time from My baskets.
{% endtab %}

{% tab title="Bridge" %}
Swap any token on one chain into any token on another in a single transaction, across Arbitrum, Base, Ethereum, OP Mainnet, Polygon and Robinhood Chain.

The Chainlink CCIP tab shows live routes and fees for USDC and SDM between Arbitrum and five other chains. CCIP sending runs on testnet while the mainnet flow is signed off.
{% endtab %}
{% endtabs %}

## The bonds today

| Bond | Chain | Earns from | Risk |
|---|---|---|---|
| Aave Bond | Arbitrum | Borrowers on Aave v3, the longest-running lending market in DeFi | Lower |
| Fluid Bond | Arbitrum | Over-collateralized borrowers on Fluid | Lower |
| Savings Bond | Arbitrum | The Sky Savings Rate, partly backed by U.S. Treasury bills | Lower |
| GMX USDG Bond | Arbitrum | GMX traders, held in dollars only | Higher |
| GMX ETH Bond | Arbitrum | GMX traders, held half in ETH | Higher |
| HLP Bond | HyperEVM | Trading fees and liquidations on Hyperliquid | Higher |
| Gauntlet Bond | Base | Borrowers on Morpho, through Gauntlet's USDC Prime lending vault | Lower |

Rates are variable: a bond pays what its source earns while you hold it.

{% hint style="warning" %}
Higher-risk bonds can lose money. HLP's worst month since 2023 was about −5.7%, and the GMX ETH Bond moves with the price of ETH.
{% endhint %}

## Fees

| What | Fee |
|---|---|
| Buying basket shares | 2% |
| Holding a basket | 2% a year (3% for a basket you hand to the agent) |
| Holding a bond | 2% a year (0.5% for the Savings Bond), taken only from what the bond earned |
| Redeeming a bond early | 1% of principal |
| Redeeming at maturity, or a basket in kind | Free |

A bond's yearly fee comes out of its earnings, never its principal. If a bond held to maturity earns less than the fee, the fee shrinks to match.

Basket and bond fees from every chain are collected on Arbitrum, where the fee contract turns them into SDM liquidity that is locked in place: the contract has no way to withdraw it.

## Built to be hard to break

- **Exits can't be stopped.** Basket redeem and bond redeem have no pause switch.
- **Agents can rebalance, never withdraw.** Keepers can set targets and open fair-price auctions, inside limits the Safe sets.
- **Safes hold the keys.** Every chain's contracts are administered by a Safe multisig.
- **Prices come from Chainlink.** Auctions and cash-outs are checked against live Chainlink feeds.

## Built to plug into

The Vault is open to other apps. Its API reports every basket and every wallet's positions live from the chain, with no key needed to read, and ships with SDKs for TypeScript and Python. Wallets, dashboards and trading tools can show the baskets beside everything else their users hold, and partners can offer one-signature deposits that pay them a fee on-chain.

{% content-ref url="../developers/vault-api.md" %}
[vault-api.md](../developers/vault-api.md)
{% endcontent-ref %}

## Read on

{% content-ref url="whitepaper.md" %}
[whitepaper.md](whitepaper.md)
{% endcontent-ref %}

{% content-ref url="technical-paper.md" %}
[technical-paper.md](technical-paper.md)
{% endcontent-ref %}

{% hint style="info" %}
Crypto assets, tokenized stocks and yield sources can lose value. Nothing here is investment advice or an offer of securities. Robinhood Chain stock tokens are offered only to people outside the United States.
{% endhint %}
