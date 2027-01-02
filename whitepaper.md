---
description: How Doggy Diamondz baskets, launches, Diamond Hands bags, Lockz and Team Desk work, and why.
icon: book-open
cover: .gitbook/assets/cover-whitepaper.png
coverY: 0
---

# Whitepaper

## 1. The problem with a crypto portfolio

A typical crypto portfolio holds a dozen tokens that rise and fall together. Diversification across tokens that share one driver is decoration. When the market turns, the portfolio turns with it, and the investor sells at the bottom or watches most of the gains disappear.

Two other problems make it worse on-chain:

- **Rebalancing is manual and expensive.** Keeping a mix means many swaps, each with its own slippage, approvals and gas.
- **Exits fail at the worst time.** A product that must swap to let you leave can trap you when liquidity dries up or a price feed stalls.

Doggy Diamondz Vault answers all three with a basket token that is built by risk, kept by rules, and redeemable in kind at any time.

## 2. Baskets by risk, not popularity

Each basket is designed around a **risk budget**. It pairs a growth engine with hedges that earn their place by what they do in bad months, and it is weighted so that no single asset dominates the basket's risk.

The design came from three years of daily data (750 trading days, November 2023 to November 2026), sorted into regimes:

| When this happened | What went up |
|---|---|
| Tech sell-off (Nasdaq-100 −6.4% in a month) | Oil, gold, the euro and Treasury bills |
| Tech and the dollar fell together | Gold +5.3%, silver, the euro |
| The dollar spiked | Oil +5.3% |
| Crypto crashed (Bitcoin −19.8%) | Micron, Apple, gold |

Gold and oil together hedge the dollar in both directions, and oil's correlation to Bitcoin, the Nasdaq and gold was close to zero. That is why the Robinhood Chain baskets, which can hold tokenized stocks and commodities, carry gold and oil-linked exposure beside tech.

On Base and Arbitrum, where stock tokens aren't available, the hedge is a **stable sleeve**: dollars held as shares of an established lending vault, so the safe part of the basket earns interest instead of sitting idle.

### The lineup

| Basket | Chain | Role | Mix (live, December 2026) |
|---|---|---|---|
| Global Shield | Arbitrum | Preserve | Steakhouse USDC vault 80%, Ether 10%, Bitcoin 10% |
| Global Growth | Arbitrum | Grow with a floor | Steakhouse USDC vault 40%, Bitcoin 27%, Ether 24%, Chainlink 4.5%, Arbitrum 4.5% |
| Base Growth | Base | Grow with a floor | Steakhouse USDC vault 40%, Ether 30%, Bitcoin 30% |
| Majors | Base | Grow with a floor | USDC vaults 40% (Steakhouse for new dollars), Bitcoin 18%, XRP 15%, Ether 14%, Solana 13% |
| Cycle | Base | Grow with a floor | Steakhouse USDC vault 39%, Bitcoin 18%, Hyperliquid 15%, Chainlink 14%, Dogecoin 13% |
| Blue-Chip Shield | Base | Preserve | Gauntlet USDC Prime vault 65%, gold 11%, Microsoft 7%, Apple 7%, Amazon 5%, Alphabet 5% (target) |
| Big Tech Balanced | Base | Balance | Gauntlet USDC Prime vault 27%, gold 16%, Apple 12%, Microsoft 10%, Alphabet 8%, Amazon 8%, Meta 7%, Bitcoin 7%, Nvidia 5% (target) |
| AI Build-out | Base | Grow | Gold 19%, Microsoft 16%, Alphabet 14%, Amazon 12%, Meta 11%, Nvidia 8%, AMD 7%, Palantir 7%, Steakhouse USDC vault 6% (target) |
| Stock Frontier | Base | Grow, most volatile | Gold 20%, Apple 20%, Bitcoin 15%, Nvidia 13%, Tesla 11%, Palantir 11%, AMD 10% (target) |
| Shield | Robinhood Chain | Preserve | USDG yield vault 40%, USDe 30%, gold 20%, S&P 500 10% |
| Balanced | Robinhood Chain | Balance with a floor | S&P 500 30%, Nasdaq-100 21%, gold 20%, USDG yield vault 15%, Bitcoin 13% |
| AI Growth | Robinhood Chain | Grow with a floor | Bitcoin 22%, Nasdaq-100 16%, Ether 15%, Micron 13%, Nvidia 12%, Alphabet 12%, Meta 11% |
| Hard Money | Robinhood Chain | Hard assets with a floor | Gold 43%, Bitcoin 37%, USDG yield vault 20% |

Mixes move between rebalances. The Vault shows each basket's live mix next to its target. The four Base stock baskets hold Coinbase stock tokens; they are listed at their target mix, the lineup their keeper holds them to.

{% hint style="warning" %}
Robinhood Chain baskets hold Robinhood stock tokens, and the Base stock baskets (Blue-Chip Shield, Big Tech Balanced, AI Build-out and Stock Frontier) hold Coinbase stock tokens. Both give price exposure, not shareholder rights, and are offered only to people outside the United States.
{% endhint %}

## 3. Kept by rules, run by agents

A basket's mix drifts as prices move. Each basket has a **band**, a drift it tolerates before acting: 5% for most baskets, 3% for the four Base stock baskets. Inside the band, nothing happens and nothing is spent. Outside it, the keeper moves the basket back toward target.

The keepers are rule-based. They read the basket, compare the live mix with the target, and act only inside limits the Safe sets on-chain: which tokens are allowed, how far a weight may move, and how deep a discount an auction may offer.

- **Global Shield, Global Growth and Base Growth** are kept by workflows on the Chainlink Runtime Environment. Their instructions reach the basket through an on-chain receiver that rejects anything outside the Safe's bounds. Global Growth and Base Growth follow the ratchet in section 4; their high-water mark is kept on-chain, where the workflow reads it each hour.
- **The Robinhood Chain baskets, Majors, Cycle and agent-managed user baskets** are kept by our own keepers on Temporal. Baskets with a floor are checked every 10 minutes; Shield, which holds a fixed mix, hourly.
- **Blue-Chip Shield, Big Tech Balanced, AI Build-out and Stock Frontier** are kept by a rules-only keeper on Temporal that checks every 10 minutes and moves a basket back to its approved lineup when it drifts past its band.
- **Baskets that hold stock tokens**, on Base and on Robinhood Chain, rebalance only during the US stock-market session, when their Chainlink stock prices are moving.
- **An auction filler** checks every minute and fills our baskets' open auctions only when it expects a fill to make at least a cent after gas, with every swap priced at its worst allowed return. An auction it can't fill that way waits for its price to fall toward the floor, or ends unfilled.

Every action is recorded on-chain and shown on the Agents pages of the Vault and the Dex.

### How a rebalance trades

A basket never hands its tokens to a router. It rebalances by **Dutch auction**:

{% stepper %}
{% step %}
### The keeper sets new targets
Within the bounds the Safe allows, the keeper tells the basket its target mix.
{% endstep %}

{% step %}
### The basket opens an auction
"Sell this much of A for B, starting at this price, falling to this price over this time." The lowest price can't be below the Chainlink fair price minus the basket's allowed discount. A basket can run up to eight auctions at once, one for each token it is selling, so a cut across several tokens happens together.
{% endstep %}

{% step %}
### Anyone fills it
Professional solvers, market makers or our filler, which takes our baskets' auctions as soon as it expects a fill to make at least a cent after gas. The floor is checked again at every fill against the live price.
{% endstep %}

{% step %}
### Or it expires
A rebalance is never forced at a bad price. If nobody fills it fairly, it simply expires.
{% endstep %}
{% endstepper %}

## 4. The ratchet: a floor that rises

Global Growth, Base Growth, Majors, Cycle, Balanced, AI Growth and Hard Money follow a **re-armed ratchet**, a rule designed to stop a big reversal from taking most of the basket.

1. The basket remembers its best share price, its *high-water mark*.
2. The floor is 80% of that mark. The keeper invests three times the gap between the current price and the floor in the growth tokens and keeps the rest in the stable sleeve. As the price falls toward the floor, the basket moves into dollars earning interest.
3. When the market closes back above its 200-day average, the high-water mark resets to today and the basket steps back in. That is the *re-arm*: it keeps the rule from sitting in dollars through a whole recovery.

<figure><img src=".gitbook/assets/diagram-ratchet.png" alt="The re-armed ratchet"><figcaption><p>Illustration of the rule: share price, best price, the 80% floor, and how much of the basket is in growth tokens.</p></figcaption></figure>

Why this rule: we back-tested several approaches on Bitcoin, Ether, XRP and Solana since 2013, with weekly decisions, 0.3% trading costs, 3.5% interest on parked dollars and textbook settings rather than tuned ones.

| Approach | Growth a year | Worst drop |
|---|---|---|
| Hold an equal BTC/ETH/XRP/SOL basket (Oct 2020 – Dec 2026) | 57% | 83% |
| Same basket with the re-armed ratchet | 50% | 26% |
| A plain ratchet floor on single assets | 18–46% | 21–32% |

The re-armed ratchet kept most of the growth while cutting the worst drop by more than two thirds.

{% hint style="warning" %}
Two honest caveats: the basket test covers one six-year window, and the re-arm step was designed after seeing the data. The rule works at the basket level; on a single volatile asset it is weaker.
{% endhint %}

## 5. In and out

### Buying

A deposit is one transaction in the chain's dollar (USDC on Base and Arbitrum, USDG on Robinhood Chain). The **zapper** buys every component in the right amount at the best route found, mints basket shares to you, and returns any leftovers in the same transaction. Baskets with a yield-vault leg can also be bought step by step, or in one confirmation with wallets that bundle transactions.

The minimum deposit is $5.

### Selling

You choose how to receive your money:

{% tabs %}
{% tab title="Basket tokens" %}
Your share of every token goes to your wallet. This path is the basket's hard floor: it can't be paused and doesn't depend on any price, keeper or auction.
{% endtab %}

{% tab title="A stablecoin" %}
One transaction redeems your shares and sells each token for USDC (USDG on Robinhood Chain). The zapper checks the total against a minimum shown to you before you sign; if prices move below it, the whole transaction is canceled and nothing changes. A token without a sale route at that moment comes back to you as itself, and the panel says so before you confirm.
{% endtab %}
{% endtabs %}

## 6. Make your own basket

Anyone can create a basket on Base from a vetted list of tokens. The list is built from the top 20 assets by market value that have a Chainlink price and real on-chain depth. You pick tokens and weights; the Vault buys them, creates the basket at $1.00 a share and gives you every share. The minimum is $5.

- **Your mix, held.** The basket keeps the mix you chose. You can change it later for $1; the agent then moves it through the same auction process.
- **Managed.** Or you hand the basket to the agent. It keeps your mix at 60% with a 40% dollar share under the ratchet rule, for a 3% yearly fee instead of 2%. The dollar share starts in a USDC yield vault, so it earns from day one.
- **Add or withdraw any time.** Add USDC to a basket you made, and withdraw as its tokens or as USDC.

## 7. The Dex

Doggy Diamondz Dex is where tokens and baskets meet.

- **Swap** any token on 22 chains through LCX routing, with the best route chosen per trade.
- **Cross-chain:** send a token from one chain and receive another on a different chain in one flow.
- **Buy with card** for people without crypto yet.
- **Baskets** sit beside tokens in the markets list, with their keeper status.
- **Scam Mercenary.** Every 15 minutes it scans Robinhood Chain, Arbitrum and Base for copycat tokens that borrow a real token's name, fake trading volume, and tokens that can be bought but not sold. Flags appear on the token before you trade.
- **SDM's own page** at [dex.diamondz.one/sdm](https://dex.diamondz.one/sdm) reads SDM's price straight from its pools on Arbitrum, Base, Ethereum, Avalanche and Robinhood Chain, so the number matches the pool you would trade in, and links to the place to buy it on each chain.

## 8. Launch

Doggy Diamondz Launch starts new tokens on a bonding curve, and every launch is **backed**. The creator picks what buyers pay in, and that money sits in the curve until the token graduates.

| Chain | What a launch can be backed by |
|---|---|
| Robinhood Chain | USDG, ETH, gold (GLD), silver (SLV), stock tokens, and the Shield, Balanced, AI Growth and Hard Money baskets |
| Base | USDC (or USDC with 20% of the raise in a 365-day Shadow bond), ETH, gold (PAXG), Coinbase stock tokens, and the Blue-Chip Shield and Big Tech Balanced baskets |
| Arbitrum | USDC (or USDC with 20% of the raise in a 365-day Shadow bond), ETH, and the Global Shield and Global Growth baskets |

Every pair asset is priced by Chainlink. Stock tokens give price exposure, not shareholder rights, and launches paired with them are for buyers outside the US.

### The rules every curve keeps

- **A fair first minute.** Each wallet can buy at most $250 in the first minute, and an early fee that starts at 25% and falls to zero by second 60 goes to the buyers' pool, not to the creator.
- **No stale prices.** If the pair asset's price is stale, buys pause. Sells never pause.
- **Graduate or refund.** A launch that doesn't reach its target in 7 days stops trading, and every holder can turn in their tokens for a fair share of everything the curve holds.
- **The creator can't dump.** A creator's own buys stay in the curve until graduation.
- **Buyers own the pool.** At graduation the curve opens a Uniswap v4 pool at its last price (launches made before December 12, 2026 open a Uniswap V2 pool, with the same split). The pool's liquidity becomes NFTs: 5% to the protocol (the creator can buy it down to 2.3% at launch), 1% to the creator on launches made from the site, and the rest to the curve's buyers by what each put in. Each buyer's share follows their tokens until graduation. Every NFT collects its share of the 0.3% pool fee. The creator chooses whether the liquidity can be withdrawn at any time, is locked for a period, or is burned for good.

### Creator pay

Before graduation, 0.4% of every trade is held for the creator. After graduation on Uniswap v4 (launches made from December 12, 2026), a hook on the pool takes 1% of every trade: 0.5% to the creator, 0.3% to Doggy Diamondz and 0.2% to the SDM buyback. A creator can split their pay across up to 10 wallets.

### Launch with a post

Anyone on X can launch with a single post: tag **@DiamondzShadoM**, write "launch" with a ticker and a name, and the Dog launches it on Base, backed by dollars unless the post names another pair, and replies with the token's page. The launcher needs no wallet and pays nothing up front: we pay the gas, and the $5 launch fee comes out of the token's first fees.

The creator pay of a launch from a post is held in the **Creator Pay Vault** for the poster's X account, keyed to its permanent account ID, so a renamed handle keeps its pay and a lookalike handle gets none. The 0.5% from the pool hook is credited each time the hook's fees are paid out, and the 0.4% from the curve 30 days after the token graduates; the creator claims it by logging in with that X account, which links it to a wallet; the link takes effect after one day, and from then on only that wallet controls the account's pay. Pay that no one links within 90 days of its last payment goes to the SDM buyback. Account linking opens with the claim page on the Dex; until it does, no account can be linked.

To keep launches from posts real, the account must be at least 30 days old with at least 50 followers, and it can launch once a day. Launches paired with stock tokens, or with baskets that hold them, are made on the site, where the buyer's region is checked.

### Get listed

A graduated token still has to be found. DexScreener and GeckoTerminal list a pool only after it trades, and they can price a token from the wrong pool. The creator's desk on the Dex ([dex.diamondz.one/launch/me](https://dex.diamondz.one/launch/me)) walks a graduated launch through eight steps and checks each one again every 10 minutes:

1. **Pool open:** the token's pool exists.
2. **First trade:** the pool has traded, which is what the listing sites wait for.
3. **DexScreener** has found the pair.
4. **GeckoTerminal** has found the pool, and prices the token from it. If GeckoTerminal's price is more than 10% away from the biggest pool, the step says so and names the pool to point it at.
5. **Logo and links on GeckoTerminal:** a ready-written X post, the form's details to copy, and the reply that carries the request ID.
6. **Explorer logo.** On Arbiscan and Basescan the token's creator is the launch factory, which can't sign the explorer's request, so the team tags @DiamondzShadoM on X and we file it with them.
7. **CoinGecko,** once the token has the volume it asks for. One request only: repeat requests get refused.
8. **DexScreener token info,** DexScreener's own paid listing ($299), optional.

## 9. Diamond Hands

Diamond Hands turns a basket into a card you can hold, sell and fight with. Each **bag** is an NFT that owns its own vault of real tokens: up to eight, each with a Chainlink price. The card is drawn on-chain every time it is read, from live prices: its value, its change since it was made, every holding, its wins and its level, with the Doggy Diamondz character art for that level stored on-chain too, so the card looks the same in a wallet, on a marketplace or on the Dex.

### Packs

A pack is paid in USDC and opens into a bag. Chainlink VRF picks the mix, so nobody, including us, chooses which tokens a pack gets, and a pull can't be rolled again. The keeper then buys each token through an allowlisted route, and every purchase is checked against its Chainlink price; if randomness never arrives, the buyer takes the money back.

| Pack | Price | Arbitrum | Base |
|---|---|---|---|
| Mini | $5 | 1–2 tokens | 1–2 tokens |
| Starter | $25 | 1–3 tokens | 1–3 tokens |
| Crypto and Gold (Arbitrum) / Tech Titans (Base) | $100 | 2–4 tokens | 3–5 tokens |
| Wildcard | $500 | 3–5 tokens | 5–8 tokens |

On Arbitrum, packs draw from Ether, Bitcoin, Arbitrum, Chainlink and gold (XAUt0). On Base they draw from Coinbase stock tokens: Microsoft, Apple, Amazon, Alphabet, Meta and Nvidia, with AMD, Palantir and Tesla in Tech Titans and Wildcard, and gold (PAXG) and Bitcoin (cbBTC) in Wildcard. 2% of the pack price is the fee; the rest goes inside the bag.

### What a bag is worth

- **Its contents, always.** Burning a bag hands its holder every token inside it. What's inside is the floor; on a marketplace, a buyer can compare the asking price with the value printed on the card.
- **It can't be emptied before a sale.** A bag's vault has no function that sends tokens anywhere except to the holder who burns the bag.
- **Levels only go up.** A bag starts at level 1 and gains a level for every 8% it grows, for every 30 days it is held, and for battle wins (up to three levels from wins), to a top of 9. The art changes with the level tier: levels 1–3, 4–6, 7–8 and 9.

### Bag Battles

One bag challenges another for 1 to 14 days. When the second holder accepts, the contract records both bags' contents and their Chainlink prices, and both bags are locked against burning until the battle ends. Anyone can back a side with USDC until shortly before the end. After the end, anyone can settle the battle by pointing at the Chainlink price round that was live at the end time, which the contract checks on-chain.

- **The bag that gained more wins.** Its backers split the pot after a 5% fee: 2% to the two bag holders (1% each) and 3% to Doggy Diamondz. The winning bag gains a level.
- **Fair by construction.** Tokens sent to a bag mid-battle change nothing, because balances were recorded at the start. Results within 0.01% of each other are a tie.
- **Full refunds** when it's a tie, when only one side was backed, or when nobody settles within 7 days.
- **Free play.** A battle nobody backs still settles, and the winner still levels up.

Packs and battles run on Arbitrum and Base, where randomness answers in seconds to minutes. Bags made on Robinhood Chain stay on their cards and can be burned for their tokens at any time.

### Collections

On Base, a **collection** sells bags made to recipes its creator sets: up to four recipes, each one to eight Chainlink-priced tokens or bond shares. The buyer picks a recipe and how much goes inside, and pays that amount plus the collection's premium (10–25% for basket recipes, 5–10% for bond-only collections), shown before they buy. Burning the bag hands over what's inside, so only the premium is at risk. Each collection is its own contract, so marketplaces such as OpenSea show it as its own collection. The first is our own: [Diamond Dog: Battle Loadout](https://opensea.io/collection/diamond-dog-battle-loadout).

## 10. The dogs and The Pack

### The dogs

The Doggy Diamondz dogs are one-of-one profile pictures, live on Arbitrum, Base and Robinhood Chain. You pick the spots, outfit, hair, mouth, neck, ears, eyes, hat and background at [dex.diamondz.one/pfp](https://dex.diamondz.one/pfp), and mint for $5 in USDC (USDG on Robinhood Chain), or $2.50 worth of SDM.

![Fourteen dogs from the maker](.gitbook/assets/dogs.jpg)

- **One of each look.** Once a look is minted, nobody else can mint it, on any of the three chains.
- **Drop 1 is 1,000 dogs:** up to 500 on Arbitrum, 300 on Base and 200 on Robinhood Chain. Each chain's Safe can raise its cap to open a later drop.
- **Some pieces are earned.** The diamond grill, crown, lanyard and laser eyes go only to wallets that did the thing they stand for, such as holding a basket or locking SDM.
- **A dog keeps the look he was minted with.**
- **Selling.** Owners sell on [NFT Doggy Place](https://nftdoggy.diamondz.one), described next. The dog stays in the seller's wallet until somebody buys him.

### NFT Doggy Place

[NFT Doggy Place](https://nftdoggy.diamondz.one) is our open marketplace for any NFT on Arbitrum, Base, Robinhood Chain, Avalanche and Ethereum. It runs on Seaport 1.6, so trades settle on-chain between buyer and seller. The fee is 1%, and sellers paid in SDM pay no fee to us. On Arbitrum, Base and Robinhood Chain the 1% goes to a splitter contract that divides it three ways: treasury, a Doggy Diamondz Vault basket, and SDM liquidity. On Avalanche and Ethereum it goes to the treasury.

### The Pack

{% hint style="info" %}
The Pack is open on Base with real money. A practice copy runs on zChain testnet, where addresses can be replaced.
{% endhint %}

The Pack is a kennel where a dog can change clothes. Its 94 traits cover outfits, hair, mouths, chains, ears, eyes, hats, moods, masks, gloves and things to hold.

![Dogs holding a katana, bats, an axe, a trident, a frying pan, a staff, a fish and a bone](.gitbook/assets/pack-weapons.jpg)

- **Every trait is its own NFT.** Owners can put it on their dog, take it off, sell it, or trade it for someone else's. Twelve of the 94 are earned rather than sold by us.
- **Prices:** $50 in USDC for a pack (a new dog and five traits), or 20% less when paid in SDM. A single trait is $5 in USDC.
- **Reselling a trait or trading in the kennel's own market:** a 0.5% market fee, and a 5% royalty on trait sales.
- **Dogs that can dress:** Doggy Diamondz dogs on Base.
- **What he wears travels with him.** Sell a dressed dog and the clothes go too.
- **The buyer gets the outfit they saw.** Each deal on The Pack's market records what the dog is wearing, and stops if it changed.
- **His original look is kept for good,** whatever else he has on.

Open the kennel at [pack.diamondz.one/kennel](https://pack.diamondz.one/kennel). The contracts and pictures are on [GitHub](https://github.com/Shadow-Doggy-Diamondz/doggy-diamondz-nfts).

## 11. Lockz

Doggy Diamondz Lockz ([lockz.diamondz.one](https://lockz.diamondz.one)) locks tokens and liquidity so anyone can check that they can't move before a date.

- **Token locks:** a time lock, or vesting with a cliff and a linear release after it.
- **Liquidity locks:** Uniswap v4 positions on Arbitrum, Base and Robinhood Chain, Uniswap v3 positions on Arbitrum and Base, and Aerodrome positions on Base. The pool fees a locked position earns can still be collected by its owner.
- **One contract per lock.** No lock shares a contract with another, so one lock can't drain another, and nobody, including us, has any admin power over locked funds. The contracts can't be upgraded.
- **Verify any lock.** The site shows every lock on Arbitrum, Base and Robinhood Chain with its unlock date and time (UTC and local) and a countdown to the second, and checks with the factory that the lock is one it made.

Lockz runs on Arbitrum, Base and Robinhood Chain, and our own pool locks use it on Ethereum and Avalanche too. Our SDM is locked in it: 1.722 billion SDM in four locks, released between June 2027 and December 2029, and our SDM pool on each of its five chains until December 11, 2027. The Ethereum and Avalanche pool locks are on those chains' explorers, with addresses in [Contract addresses](contract-addresses.md#sdm-locks). The contracts are open source on [GitHub](https://github.com/DiamondzShadow/doggy-diamondz-lockz-contracts).

## 12. Team Desk

Team Desk pays people for the launches they bring in. Anyone can join at [dex.diamondz.one/team](https://dex.diamondz.one/team) by signing in with X, using an account at least 30 days old with at least 50 followers. Their code is made from their handle, like DZ-ANA.

- **Tagging a launch.** A launch carries a code from the moment it's made: in a launch post on X ("ref DZ-ANA") or through a site link ending in `?ref=DZ-ANA`. The first tag stands and never changes, and a member can't tag their own launch. A site launch from a wallet with no linked X account is reviewed before it's paid.
- **What it pays.** 20% of Doggy Diamondz's share of trading fees on every tagged launch: the 0.4% share on the curve, and the 0.3% share from the pool hook after graduation. It comes out of our share; the creator's pay and the buyers are untouched.
- **How long.** Six months from each launch. A member who holds 250,000 SDM, or a Diamond Hands bag from a $50 or bigger pack, for 7 days straight earns for 9 months; holding both, for 12. Each trade counts under the window the member had when it happened.
- **Payouts** are monthly, from the Safe on each chain: USDG on Arbitrum and Robinhood Chain, USDC on Base. Each payout is a Safe transaction that the Safe's owners sign.

## 13. Open to builders

Doggy Diamondz is built to be built on. The same live data that runs the Vault and the Dex is open through one API, read straight from the chain when it's asked for.

### What anyone can read, with no key

- **Baskets:** value, share price, change since launch, and every holding with its live and target weight, read from the baskets' own Chainlink-priced oracles.
- **Wallets:** any address's shares in every basket, valued at the live share price, with what it paid and what it has earned where that is known.
- **Token safety:** the Scam Mercenary's verdict on a token plus a live sell-back check, so an app can warn its users before they trade.
- **The Dex:** its 22 chains, its token lists with logos, and live swap prices with the Dex fee included.

Reads are open to everyone at 60 requests a minute; a key raises the limit.

### SDKs

The API comes with SDKs for TypeScript (`npm install @doggydiamondzvaultz/sdk`) and Python (`pip install doggy-diamondz`). Both are typed, depend on nothing else, and are published with their source on [GitHub](https://github.com/DiamondzShadow/doggy-diamondz-sdk). The full reference, with a live Try it for every call, is in [the API docs](developers/vault-api.md), and the machine-readable spec is at [`https://launchpad-api.diamondz.one/v1/openapi.json`](https://launchpad-api.diamondz.one/v1/openapi.json).

### Partners

A partner key turns the API into a deposit button. It returns a single transaction for the user to sign that takes the partner's fee, buys every token in the basket at live prices, mints the shares and refunds anything left over; withdrawals work the same way in reverse. Partners set their own fee, capped at 1% on-chain and paid to their wallet in the same transaction, and they also earn a share of the 2% mint fee on the deposits they bring in, paid monthly. Every partner transaction carries an on-chain tag, so the flow each partner brings is a matter of record. Robinhood Chain baskets open to a partner once it confirms it serves no US persons.

## 14. Fees

| What | Fee | Where set |
|---|---|---|
| Minting basket shares | 2% | On the basket contract (capped at 5% in code) |
| Holding a basket | 2% a year; 3% for agent-managed user baskets | On the basket contract (capped at 10% a year in code) |
| Redeeming in kind | Free | |
| Swaps inside a deposit or cash-out | About 1% partner fee on swaps between different tokens, none between two dollars, plus market slippage | Swap route |
| Changing a user basket's mix | $1 | Vault |
| Bonds | 2% a year; 1% to exit before maturity | Bond contract |
| Launching a token | $5; from a post on X, taken from the token's first fees | Launch factory |
| Trading a launch before graduation | 1%: 0.4% creator, 0.4% Doggy Diamondz, 0.2% SDM; plus an early fee in the first minute, 25% falling to zero, paid to the buyers' pool | Launch factory (applies to launches made after a change) |
| Trading a graduated launch | 0.3% pool fee to the liquidity NFTs, plus 1%: 0.5% creator, 0.3% Doggy Diamondz, 0.2% SDM buyback (launches made before December 12, 2026 trade on Uniswap V2 at its 0.3% pool fee, with no hook fee) | Uniswap v4 pool and fee hook |
| Opening a Diamond Hands pack | 2% of the pack price; the rest goes inside the bag | Pack sale contract (capped at 5% in code) |
| Backing a side in a Bag Battle | 5% of the pot when both sides are backed: 2% to the two bag holders, 3% to Doggy Diamondz; no fee on free play or refunds | Bag Battles contract (fixed in code) |
| Buying a bag from a collection | The collection's premium: 10–25% for basket recipes, 5–10% for bond-only collections | Collection factory |
| Burning a bag | Free | |
| Minting a dog | $5, or $2.50 worth of SDM | Mint voucher; minimum price on the dog contract |
| Selling on NFT Doggy Place | 1%; none when the seller is paid in SDM | Sale order |
| Opening a Pack | $50 for a dog and five traits, $40 when paid in SDM; $5 for a single trait | Mint voucher; minimum price on the traits contract |
| Reselling a Pack trait | 5% royalty | Traits contract |
| Selling in The Pack's own market | 0.5% | PackMarket contract |
| Locking tokens on Lockz | 0.017 ETH plus 0.5% of the tokens locked | Lockz factory (token share capped at 2% in code) |
| Locking a liquidity position on Lockz | 0.017 ETH | Lockz factory |

Basket fees are paid as newly minted shares to a fee contract on each chain, and fees from every chain are collected on Arbitrum.

## 15. Bonds

Beside the baskets, the Vault offers **bonds**: fixed-term positions (30, 90, 180 or 365 days) issued as NFTs over a yield source, such as Sky's sUSDS savings on Arbitrum, Hyperliquid's HLP vault on HyperEVM and Gauntlet's USDC Prime lending vault on Base. The minimum is $100.

## 16. Safety and governance

- **Two exits, nothing else.** A basket can send tokens out only through an in-kind redeem or a fair-price auction fill. There is no sweep, rescue or arbitrary-call function.
- **Redeem can't be stopped.** Pausing a basket stops deposits and auctions, never withdrawals.
- **Admin is a Safe.** Each chain's baskets, oracle and zapper are administered by a Safe multisig. The Base Safe includes a hardware-wallet signer.
- **Agents can't withdraw.** Keepers hold only the roles to set targets and open auctions, within bounds the Safe sets.
- **Prices from Chainlink**, with staleness limits per chain and a sequencer-uptime check on Base.
- **Inflation guard.** Every basket burns 1,000 shares at creation, so the first depositor can't be manipulated by a donation attack.
- **Bags and locks hold their own funds.** Each Diamond Hands bag and each Lockz lock is its own contract. A bag's tokens leave only to the holder who burns it; a lock's tokens leave only to its owner, on its schedule. The Safe sets fees and swap routes for new packs, battles and locks, and has no power over what's inside a bag or a lock.
- **Randomness from Chainlink VRF.** Pack mixes are fixed by a VRF answer that can't be predicted or rolled again.

## 17. Risks

- **Market risk.** Baskets hold volatile assets. They can lose value, including the stable sleeve if a stablecoin or lending vault fails.
- **Smart-contract risk.** The contracts are tested, including on forks of every chain they run on, and the Diamond Hands and Lockz contracts were reviewed in-house before launch, but none has had an external audit.
- **Game risk.** A bag is worth what's inside it, and that moves with the market. Backing the losing side of a Bag Battle loses what was put in. A collection's premium is paid on top of what goes inside, and burning the bag returns only what's inside.
- **Oracle and liquidity risk.** Auctions and cash-outs depend on Chainlink prices and on-chain liquidity. Thin markets can mean wider slippage on a stablecoin cash-out; the in-kind exit doesn't depend on either.
- **Eligibility.** Robinhood Chain and Coinbase stock tokens, and the Base packs that hold them, are offered only outside the United States. In the United States, Bag Battles run as free play, with no USDC backing.
- **Back-tests aren't forecasts.** The research above describes the past.

This paper is published from a public repository; its full history is on [GitHub](https://github.com/DiamondzShadow/doggy-diamondz-docs).

{% hint style="info" %}
Nothing in this paper is investment advice or an offer of securities.
{% endhint %}


