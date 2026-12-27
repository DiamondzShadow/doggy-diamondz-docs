---
description: Doggy Diamondz in five minutes.
icon: feather
cover: .gitbook/assets/cover-litepaper.png
coverY: 0
---

# Litepaper

## Baskets built for the bad months

Most crypto portfolios are one bet in many wrappers. When the market turns, everything in them falls together.

Doggy Diamondz Vault holds **baskets**: single tokens that each own a whole mix of assets, picked by how much risk they carry rather than how popular they are. A cautious basket leans on dollars earning yield. A growth basket leans on Bitcoin and Ether. On Robinhood Chain, baskets can also hold tokenized stocks, gold and oil, so something in the mix has a reason to rise when tech or the dollar breaks.

Doggy Diamondz Dex is the trading floor beside it: swap any token on 22 chains, move it across chains, and buy baskets. Every token is checked for fakes before you buy.

## What you can do

**Buy a basket in one step.** Pay in USDC (USDG on Robinhood Chain). One transaction swaps your dollars into every token in the mix at the best price we can find and gives you basket shares. Leftovers come straight back.

**Take your money out, two ways.**

{% tabs %}
{% tab title="Basket tokens" %}
Your share of every token, straight to your wallet. This works at any time: no prices, no swaps, and no one can pause it.
{% endtab %}

{% tab title="One stablecoin" %}
One transaction sells your share of every token and sends you a single USDC or USDG amount. You see the minimum before you confirm; if prices move below it, nothing happens.
{% endtab %}
{% endtabs %}

**Let the agents keep the mix.** Every basket has a keeper that checks its mix on a schedule. When the mix drifts past its band, the keeper opens an auction that anyone can fill, priced against Chainlink so it can't sell cheap. The keepers run on Chainlink's runtime and on our own scheduler, and every action they take is on-chain and listed on the Agents page.

**Make your own basket.** Pick tokens from a vetted list, set the weights and create it for a $5 minimum. You hold every share from the start. You can change the mix later for $1, or hand it to the agent to manage. Add money any time, and withdraw as its tokens or as USDC.

**Launch a token that's backed.** On Doggy Diamondz Launch, buyers' money sits in an asset the creator picks (dollars, ETH, gold, silver, a stock token or a basket) until the token graduates to its own pool. No graduation in 7 days, and every holder takes a fair share back. Anyone on X can launch one with a post: tag @DiamondzShadoM, write "launch" with a ticker and a name, and the Dog launches it on Base. The account must be at least 30 days old with at least 50 followers, and it can launch once a day; launches paired with stock tokens, or baskets that hold them, are made on the site. The creator's pay is held for their X account, not a wallet address.

**Get your launch listed.** Once a launch graduates, the creator's desk walks it through getting found: DexScreener, GeckoTerminal (with a check that it's priced from the right pool), the explorer logo and CoinGecko, each step checked again every 10 minutes.

**Open a pack, hold a bag.** A Diamond Hands pack ($5 to $500, paid in USDC) opens into a **bag**: an NFT that owns real tokens, picked at random by Chainlink VRF. On Arbitrum that's Ether, Bitcoin, Arbitrum, Chainlink and gold; on Base, Coinbase stock tokens, gold and Bitcoin. The card shows its value live, and the Doggy Diamondz on it levels up as the bag grows, as it's held and as it wins. Burn a bag and its tokens are yours.

**Put your bag in a fight.** In Bag Battles, two bags go head to head for 1 to 14 days. Anyone can back a side with USDC; the bag that gains more wins, its backers split the pot, and the winner levels up. Ties and one-sided fights refund everyone.

**Own a dog nobody else has.** Pick his look and mint him for $5 on Arbitrum, Base or Robinhood Chain. Each look is minted once, and Drop 1 is 1,000 dogs. Next is **The Pack**, a kennel where clothes, faces and gear are NFTs too: wear them, sell them, trade them. It's open on our testnet with test money at [pack.diamondz.one](https://pack.diamondz.one).

**Lock tokens and liquidity.** Doggy Diamondz Lockz locks tokens (on a date, or vesting over time) and liquidity positions on Arbitrum, Base and Robinhood Chain, with a public page showing every lock and its countdown. Each lock is its own contract, and nobody, including us, can touch what's in it. Our own SDM is locked there.

**Earn for bringing launches.** Join the Team Desk with your X account, get a code made from your handle, and earn 20% of our trading-fee share on every launch you bring in for 6 months, or up to 12 months if you hold SDM or a Diamond Hands bag. Paid monthly in dollars.

**Trade without the fakes.** The Dex's Scam Mercenary scans Robinhood Chain, Arbitrum and Base every 15 minutes for copycat tokens, fake volume and tokens you can buy but never sell, and warns you before you trade.

## The baskets today

| Basket | Chain | What it holds | Risk |
|---|---|---|---|
| Global Shield | Arbitrum | Mostly USDC earning yield, with a little Bitcoin and Ether | 1 of 5 |
| Global Growth | Arbitrum | Bitcoin and Ether, with Arbitrum and Chainlink | 4 of 5 |
| Base Growth | Base | Ether and Bitcoin, with a USDC sleeve | 4 of 5 |
| Majors | Base | Bitcoin, XRP, Ether, Solana and a USDC yield sleeve | 3 of 5 |
| Cycle | Base | Bitcoin, Hyperliquid, Chainlink, Dogecoin and a USDC yield sleeve | 5 of 5 |
| Blue-Chip Shield | Base | Mostly dollars earning yield, with gold, Microsoft, Apple, Amazon and Alphabet | 1 of 5 |
| Big Tech Balanced | Base | America's largest tech companies with gold and a little Bitcoin, against a dollar reserve earning yield | 3 of 5 |
| AI Build-out | Base | The companies building AI, from chips to cloud to software, with gold and a little dollar yield | 4 of 5 |
| Stock Frontier | Base | Apple, Nvidia, Tesla, Palantir and AMD, with Bitcoin and gold | 5 of 5 |
| Shield | Robinhood Chain | Dollars, gold and the S&P 500 | 1 of 5 |
| Balanced | Robinhood Chain | S&P 500, Nasdaq-100, gold, dollars and Bitcoin | 2 of 5 |
| AI Growth | Robinhood Chain | Nvidia, Alphabet, Meta, Micron, Nasdaq-100, Bitcoin and Ether | 4 of 5 |
| Hard Money | Robinhood Chain | Gold, Bitcoin and dollars | 3 of 5 |

{% hint style="warning" %}
Robinhood Chain baskets, the four Base stock baskets and Base packs hold tokenized stocks and are available only to people outside the United States.
{% endhint %}

## Majors and Cycle: a floor that rises

Majors and Cycle, like Global Growth, Base Growth, Balanced, AI Growth and Hard Money, follow a rule called a **ratchet**. The basket remembers its best share price. As the price falls toward 80% of that best, the keeper moves more of the basket into a USDC vault that earns interest. When the market recovers above its 200-day average, the floor resets and the basket steps back in. The aim is to keep a crash from taking most of the basket while still riding the long climbs.

<figure><img src=".gitbook/assets/diagram-ratchet.png" alt="The re-armed ratchet"><figcaption><p>As the share price falls toward the floor, the basket moves into a USDC vault; when the trend returns, it steps back in.</p></figcaption></figure>

## Fees

| What | Fee |
|---|---|
| Buying basket shares | 2% |
| Holding a basket | 2% a year (3% for a basket you hand to the agent) |
| Taking tokens out | Free |
| Swaps in a deposit or cash-out | About 1% partner fee on swaps between different tokens, none between two dollars, plus market slippage |
| Changing the mix of a basket you made | $1 |
| Launching a token | $5 (from a post on X: taken from the token's first fees) |
| Trading a launch before it graduates | 1% (0.4% to its creator), plus an early fee in the first minute that starts at 25% and falls to zero |
| Trading a graduated launch | 0.3% pool fee plus 1% (0.5% to its creator) on Uniswap v4; launches made before December 12, 2026 trade on Uniswap V2 at its 0.3% pool fee |
| Opening a Diamond Hands pack | 2% of the pack price; the rest goes inside the bag |
| A backed Bag Battle | 5% of the pot: 2% to the two bag holders, 3% to us |
| Minting a dog | $5, or $2.50 worth of SDM |
| Selling an NFT on NFT Doggy Place | 1% |
| Locking on Lockz | 0.017 ETH, plus 0.5% of the tokens in a token lock |

## Built to be hard to break

- Withdrawing in kind is always open. It doesn't depend on prices, keepers or auctions.
- A basket can send tokens out only two ways: to someone withdrawing their share, or to someone filling an approved auction at a fair price.
- Every basket is administered by a Safe multisig. The keepers can rebalance, but they can't withdraw.
- Prices come from Chainlink, with an uptime check on Base.
- A bag's tokens can only leave to the holder who burns it, and a lock's only to its owner on its schedule.

## Build with Doggy Diamondz

Everything above is open to builders. The Doggy Diamondz API serves the same live data the apps run on: every basket's value, share price and holdings, any wallet's positions, a safety check on any token, and live prices across all 22 chains of the Dex. Reading it takes no account and no key.

- **SDKs** for TypeScript (`npm install @doggydiamondzvaultz/sdk`) and Python (`pip install doggy-diamondz`), with the source on [GitHub](https://github.com/DiamondzShadow/doggy-diamondz-sdk).
- **Partners** can put their users into baskets with one signature and earn on every deposit they bring in: their own fee, paid on-chain, plus a share of the mint fee.

{% content-ref url="developers/vault-api.md" %}
[vault-api.md](developers/vault-api.md)
{% endcontent-ref %}

## Where to go next

{% content-ref url="whitepaper.md" %}
[whitepaper.md](whitepaper.md)
{% endcontent-ref %}

{% content-ref url="technical-paper.md" %}
[technical-paper.md](technical-paper.md)
{% endcontent-ref %}

This paper is published from a public repository; its full history is on [GitHub](https://github.com/DiamondzShadow/doggy-diamondz-docs).

{% hint style="info" %}
Crypto assets and tokenized stocks can lose value. Baskets spread risk; they don't remove it. Past results, including back-tests, don't promise future returns. Nothing here is investment advice.
{% endhint %}


