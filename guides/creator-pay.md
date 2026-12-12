---
description: Every way a Doggy Diamondz Launch creator gets paid, when each payment unlocks, how to split it, and how to claim it, for launches from the site and from a post on X.
icon: coins
---

# Creator pay

When you launch a token on Doggy Diamondz Launch, you earn from its trading. This page covers all of it: what you earn, when it unlocks, where it goes, and how you claim it.

{% hint style="info" %}
Creator pay is a cut of trading fees. It depends entirely on people trading your token: the numbers below are arithmetic on the fee, not a forecast.
{% endhint %}

## The short version

| | Before graduation | After graduation |
|---|---|---|
| **Your cut** | 0.4% of every trade on the curve | 0.5% of every trade in the token's Uniswap v4 pool (launches made from December 12, 2026) |
| **Paid in** | The pair asset (dollars, ETH, gold, …) | Both sides of the pool: your token and the pair asset |
| **When you can take it** | 30 or 90 days after graduation (you pick at launch) | Site launches: as soon as it's paid out. Launches from posts: once your X account is linked (claims open one day after linking) |
| **If it never graduates** | Goes back to holders with the rest of the curve | — |

You also own **1% of the pool's liquidity** as an NFT if you launched from the site, and your own early buys unlock to you at graduation.

## 1. On the curve: 0.4% of every trade

Every buy and sell on the curve pays a 1% fee: **0.4% to you**, 0.4% to Doggy Diamondz and 0.2% to SDM. Your 0.4% builds up in the curve as your **creator pot**, in the asset your token is paired with.

The pot is held until your token graduates, then released after the wait you chose at launch:

- **30 days after graduation**, or
- **90 days after graduation**, which shows buyers you're in it for the long run.

For a launch from a post on X, the wait is 30 days.

**If your token doesn't graduate** in its 7-day window, there's no creator pot: it goes back to the holders with the backing and the early fees, as part of their fair share.

### Worked example

| Traded on the curve | Your 0.4% |
|---|---|
| $10,000 | $40 |
| $50,000 | $200 |
| $250,000 | $1,000 |

{% hint style="warning" %}
**Launches from a post:** the $5 launch fee comes out of your first curve pay. The first $5 of your 0.4% covers it (that's $1,250 of trading), and everything after that is yours.
{% endhint %}

## 2. After graduation: 0.5% of every trade, forever

Launches made from December 12, 2026 graduate into their own **Uniswap v4 pool**. A fee hook on that pool takes 1% of every trade: **0.5% to you**, 0.3% to Doggy Diamondz and 0.2% to the SDM buyback. This runs for as long as the pool trades.

{% hint style="info" %}
Launches made before December 12, 2026 graduate to a Uniswap V2 pool, which has no fee hook: their creators earn the 0.4% curve pay and, for site launches, their 1% liquidity NFT, but not this 0.5%.
{% endhint %}

- The hook takes its 1% from one side of each swap, so your pay builds up in **both your token and the pair asset**.
- It's held in the hook until someone **pays it out**. Anyone can do that from the token's page ("Pay it out"), and it costs a little gas. A payout makes your share claimable on the token page (site launches: press **Claim my trading pay**) or credits your account in the Creator Pay Vault (launches from posts).
- **Site launches:** there's no waiting period. Once it's paid out, you can take it.
- **Launches from posts:** it waits in the Creator Pay Vault until you link your X account to a wallet; claims open one day after linking (see below).

| Traded in the pool | Your 0.5% |
|---|---|
| $10,000 | $50 |
| $100,000 | $500 |
| $1,000,000 | $5,000 |

{% hint style="info" %}
On top of the hook, the pool charges a 0.3% liquidity fee that goes to whoever owns the pool's liquidity NFTs: mostly the buyers from the curve, 5% the protocol and, for site launches, 1% you.
{% endhint %}

## 3. Your liquidity NFT and your own buys (site launches)

- **Liquidity NFT.** At graduation the pool's liquidity is split into NFTs: about 94% to the curve's buyers by what each put in, 5% to the protocol, and **1% to you**. Your NFT earns its share of the 0.3% pool fee (claim it on the token page), and you can redeem it depending on the liquidity mode you picked: any time (keep), after the lock (lock), or never (burn).
- **Your own early buys.** Tokens you bought on your own curve stay locked in it until graduation (you can't sell on the curve), then unlock to you with one click: **Release my tokens** on the token page.

Launches from a post have no launcher wallet, so they have no creator NFT or locked buys.

## Launched from the site: split it and claim it

Your pay goes to the wallet you launched with: 100% to start.

**Split it with up to 10 wallets.** On your token's page you can set a split, such as 70% to you and 30% to a collaborator, and press **Save the split (one change)**. You can **change the split once**, and it locks for good as soon as anyone claims, so nobody can redirect the pay later.

**Claim it** on the token page:

| What | Button | When |
|---|---|---|
| Curve pay (0.4%) | Claim my pay | 30 or 90 days after graduation. Each wallet in the split claims its share once. |
| Pool pay (0.5%) | Claim my trading pay | Whenever some has been paid out (anyone can press **Pay it out**) |
| Liquidity NFT fees (0.3% pool fee) | Collect LP fees | Any time after graduation |
| Your locked buys | Release my tokens | At graduation |

Each claim is a transaction from your wallet, so it costs a little gas on that chain.

## Launched from a post on X: pay follows your X account

A launch from a post has no wallet behind it, so its creator pay is held for **your X account** in the **Creator Pay Vault**, on the chain the token launched on.

- It's held by your X account's **permanent ID**, not your handle: change your @name and the pay still finds you. A lookalike handle gets nothing.
- Both kinds of pay land there: the 0.4% curve pay (30 days after graduation, minus the $5 launch fee) and the 0.5% pool pay as it's paid out.

### Link your X account and claim

You do this once, on your **Creator desk** (Launch → Creator desk → *Launched from your posts*):

{% stepper %}
{% step %}
### Connect your wallet

Connect the wallet you want your pay sent to. It's your wallet, and only you control it.
{% endstep %}

{% step %}
### Link X

Sign in with your wallet (one signature), then sign in to X in the window that opens. This tells us which X account is yours. Nothing moves.
{% endstep %}

{% step %}
### Get your links

Sign a short message. Our server checks that your X account is linked to your wallet and prepares a link for each chain.
{% endstep %}

{% step %}
### Link each chain

Press **Link on this chain** for the chains where your tokens live. Each is a small transaction from your wallet. The link takes effect **one day later**, a safety window in which a wrong link can be undone.
{% endstep %}

{% step %}
### Claim

Once the day has passed, your Creator desk shows the pay waiting on each chain. Press **Claim** to send it all to your wallet.
{% endstep %}
{% endstepper %}

### Rules that protect your pay

- **No relinking.** Once a chain's link is in effect, only that wallet controls the pay there. It can move the account to a new wallet itself, but nobody else can, including us. Keep the wallet safe.
- **Link within 90 days.** Pay that no one links within **90 days of its last payment** goes to the SDM buyback. Every new payment restarts the clock, so an active token's pay stays safe, but link early.
- **Where it goes.** By default you take it. The vault also lets a linked wallet send future pay from a source to the SDM buyback or to an approved cause; that choice is made on the vault contract itself.

## Questions

**Do I need a wallet to launch from a post?** No. You need one only to claim, and you can set that up any time within the 90-day window.

**Why does curve pay wait 30 or 90 days?** So buyers know the creator can't take the money and leave at graduation. The wait is shown on the token page.

**Can I lose my pay?** If your token doesn't graduate, the curve pay goes back to holders. If you launched from a post and never link, pay goes to the SDM buyback 90 days after its last payment. Otherwise it waits for you.

**Who pays gas?** You, for your own claims and links, a few cents on Base or Arbitrum. Launching from a post is free: we pay that gas.

**Where's the code?** Every contract is listed on [Contract addresses](../contract-addresses.md). The Creator Pay Vault and the fee hook are described in the [technical paper](../technical-paper.md).

{% hint style="info" %}
Launch tokens are new and can lose all their value. Prices move; nothing here is financial advice.
{% endhint %}
