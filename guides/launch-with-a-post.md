---
description: Launch a token from a post on X. What to write, what the Dog checks, what it replies, and how creator pay reaches you.
icon: rocket
---

# Launch with a post

Anyone on X can launch a Doggy Diamondz Launch token with one post. You don't need a wallet, and you pay nothing up front.

{% stepper %}
{% step %}
### Post on X

Tag **@DiamondzShadoM**, write `launch`, then your ticker and a name:

```
@DiamondzShadoM launch $PUP Pup
```

That launches **$PUP** ("Pup") on **Base**, backed by **dollars**. You can also reply to any of our posts with the same words.
{% endstep %}

{% step %}
### The Dog checks it

Within about two minutes the launch bot reads your post and checks your account and the command (see [the rules](#the-rules) below).
{% endstep %}

{% step %}
### The Dog launches it and replies

The bot launches the token and replies to your post with its page:

> Community launch: $PUP is live on Base, paired with dollars. Its creator pay goes to your X account: log in with X on dex.diamondz.one to claim it.
> dex.diamondz.one/launch/8453/0x…

If it can't launch, it replies once with the reason instead (see [If the Dog says no](#if-the-dog-says-no)).
{% endstep %}

{% step %}
### Share it

Your token now trades on its curve at the link in the reply. When buyers bring it to its $10,000 target, it graduates to its own Uniswap v4 pool.
{% endstep %}
{% endstepper %}

## Choosing the pair and the chain

Add the pair with `pair` or `paired with`, and the chain by name. Commas keep the parts apart:

```
@DiamondzShadoM launch $PUP Pup Gold, pair gold, base
@DiamondzShadoM launch $PUP Pup Gold paired with gold on base
@DiamondzShadoM launch $WOOF Woof, pair eth, arbitrum
@DiamondzShadoM launch $GSH Guard Dog, pair global shield, arbitrum
```

No pair named means dollars. No chain named means Base.

| Chain | Pairs you can launch with from a post | Words the bot reads |
|---|---|---|
| Base | Dollars (USDC), ETH, gold (PAXG) | `base` |
| Arbitrum | Dollars (USDC), ETH, Global Shield, Global Growth | `arbitrum`, `arb` |
| Robinhood Chain | Dollars (USDG), ETH | `robinhood`, `robinhood chain`, `rh` |

Pair words: `dollars`, `usd`, `usdc`, `usdg`, `eth`, `weth`, `gold`, `paxg`, `global shield`, `global growth`.

{% hint style="info" %}
Stock tokens, Robinhood Chain gold and silver (tokenized ETFs) and baskets that hold stocks launch **on the site only**, at [dex.diamondz.one/launch](https://dex.diamondz.one/launch), where the buyer's region is checked. A post can't check anyone's region.
{% endhint %}

## The rules

| Rule | Why |
|---|---|
| Your X account is at least 30 days old | Stops throwaway accounts |
| It has at least 50 followers | Stops bot farms |
| One launch per account per day (UTC) | Keeps launches real |
| Ticker: 2 to 10 letters or numbers, starting with a letter | So it reads as a ticker everywhere |
| Name: up to 32 characters. Letters, numbers, spaces, `'`, `&` and `-` are kept; anything else is dropped. No name means the ticker is used | No links or lookalike characters in a name |
| No reserved tickers or names | Nobody can launch a token that passes for ours or a major one: tickers such as SDM, ETH, USDC, BTC or NVDA, and names containing words such as Diamond, Doggy, Shadow, Official or Airdrop |
| Reposts never launch | A launch belongs to whoever wrote the post |

## If the Dog says no

The bot replies at most once a day to an account it turns down, with one of these reasons:

| Reply | What to do |
|---|---|
| launches need an account at least 30 days old. | Launch from an older account |
| launches need at least 50 followers. | Launch from an account with 50 or more followers |
| one launch per account per day. Try again tomorrow (UTC). | Wait for the next UTC day |
| stock pairs launch on the site only, where we can check the buyer's region. | Launch on [the site](https://dex.diamondz.one/launch) |
| that pair holds stock tokens, so it launches on the site only, where we can check the buyer's region. | Pick another pair, or launch on the site |
| that isn't a pair a post can launch with. Try dollars, ETH, gold, silver or a basket name. | Use a pair word from the table above |
| (pair) isn't a pair on (chain) yet. | Pick a pair that chain lists |
| the (asset) price feed is stale right now, so buys would be paused. Try again later. | Post again later |
| that ticker is reserved. Pick another one. | Choose another ticker |
| that name is reserved. Pick another one. | Choose another name |
| keep the name to 32 characters. | Shorten the name |

If the bot replies "Couldn't launch $PUP right now. We're looking into it.", the launch failed on our side. Nothing was launched, and we check every failure.

## What a launch from a post is

| | |
|---|---|
| Cost to you | Nothing up front. We pay the gas; the $5 launch fee comes out of the token's first fees |
| Graduation target | $10,000, within 7 days. If it misses, trading stops and every holder can take a fair share of the curve back |
| Trading fee on the curve | 1%: 0.4% creator pay, 0.4% Doggy Diamondz, 0.2% SDM; plus an early fee in the first minute that starts at 25% and falls to zero, paid to the buyers' pool |
| After graduation | A Uniswap v4 pool: a 0.3% pool fee to the liquidity NFTs, plus 1%: 0.5% creator pay, 0.3% Doggy Diamondz, 0.2% SDM buyback |
| Liquidity | Held by the curve's buyers as NFTs (5% to the protocol) that can be redeemed any time |
| Your pay | Held for your X account in the Creator Pay Vault |

## Getting paid

Creator pay from a launch made by post is held for **your X account**, not for a wallet, keyed to your account's permanent ID. If you change your handle, the pay still finds you. A lookalike handle gets nothing.

- **0.5% of every trade after graduation** is credited to your account each time the pool's fees are paid out.
- **0.4% of every trade on the curve**, less the $5 launch fee (which comes out of these first fees), is paid to your account 30 days after the token graduates. If the token doesn't graduate, this pay goes back to its holders with the rest of the curve.

You claim by logging in with your X account on the Dex, which links it to a wallet. The link takes effect after one day; from then on only that wallet controls your pay, so keep it safe.

{% hint style="warning" %}
Account linking opens with the claim page on the Dex. Pay that no one links within 90 days of its last payment goes to the SDM buyback.
{% endhint %}

Everything about creator pay, with examples, is in [Creator pay](creator-pay.md).

## How the bot works

1. Every two minutes it reads new posts that mention @DiamondzShadoM.
2. It skips reposts and our own posts, then reads the command. A post that isn't a launch command is left alone.
3. It checks the rules and the pair's live Chainlink price.
4. It records your post, takes your account's launch for the day, and calls `launchFor` on the chain's launch factory with your X account as the creator.
5. When the transaction confirms, it saves the token's page details and replies with the link.

Each post can launch once. If a run stops partway, the next run finishes that launch from its transaction and never sends a second one. The bot's key can only launch: it holds no money and has no admin role. Its address and every launch contract are on the [contract addresses](../contract-addresses.md) page.

## Stay safe

- Launches only come from posts that tag **@DiamondzShadoM**, and the only reply is from that account.
- The Dog never DMs you, never asks for a seed phrase or private key, and never links anywhere but **dex.diamondz.one**.
- Before you buy, check the token's address on its page against the launch factory on the [contract addresses](../contract-addresses.md) page.

{% hint style="info" %}
Launch tokens are new and can lose all their value. Prices move; nothing here is financial advice.
{% endhint %}
