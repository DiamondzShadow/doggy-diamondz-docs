---
description: Contracts, invariants, keepers, auctions, the zapper and the API.
icon: microchip
cover: .gitbook/assets/cover-technical.png
coverY: 0
---

# Technical paper

This paper describes the system as deployed in December 2026: the basket contract (ShadowBasket, V16), the price oracle, the zapper, the basket factory, the keepers, and the API the Vault and Dex use.

## 1. Architecture

<figure><img src=".gitbook/assets/diagram-architecture.png" alt="How the pieces fit"><figcaption><p>The Vault and Dex build transactions through the API; the zapper swaps outside the basket; keepers set targets and open auctions within the Safe's bounds.</p></figcaption></figure>

A basket is an ERC-20 share token that holds up to 20 components. It never swaps. Getting dollars in and out is the zapper's job; changing the mix is done by Dutch auctions that anyone may fill.

## 2. ShadowBasket

### 2.1 Invariants

| ID | Invariant | How it is enforced |
|---|---|---|
| INV-1 | Redeem in kind is the hard floor | `redeem` has no `whenNotPaused`, reads no oracle, and touches no keeper or auction state |
| INV-2 | Only two outflow paths exist | Tokens leave only through `redeem` (pro rata to a holder) and `bid` (to an auction filler at or above the oracle floor). There is no sweep, rescue or arbitrary call |
| INV-3 | Auctions can't sell below fair value minus the allowed discount | The floor is checked at `openAuction` and again at every `bid` against the live oracle |
| INV-4 | Shares can't be inflated | Mint is in kind and pro rata with balance-delta checks; `seed` is admin-only and one-time; 1,000 shares are minted to `0x000000000000000000000000000000000000dEaD` at seed |

### 2.2 Shares and value

- `previewMint(shares)` returns the amount of each component needed for `shares`; `mint` pulls exactly those amounts (bounded by the caller's `maxAmounts`) and mints shares.
- `previewRedeem(shares)` returns each component's pro-rata amount; `redeem(shares, receiver, minAmounts, skipMask)` pays them. `skipMask` lets a holder forfeit a component whose transfer reverts so the rest still exits.
- `totalValue()` is the USD value of all components from the oracle. Share price is `totalValue / totalSupplyWithFees`.

### 2.3 Fees

| Parameter | Live value | Code cap |
|---|---|---|
| `mintFeeBps` | 200 (2%) | `MAX_MINT_FEE_BPS` = 500 (5%) |
| `tvlFeeBps` | 200 (2% a year); 300 on agent-managed user baskets | `MAX_TVL_FEE_BPS` = 1,000 (10% a year) |
| Redeem fee | none | none |
| `minMintUsd` | $4.50 (the Vault asks for $5) | set by admin |

The yearly fee accrues continuously as shares minted to `feeRecipient`, so it dilutes holders smoothly instead of moving tokens. Accrual runs before every mint, redeem and rebalance (`_accrueFees`), and anyone may call `accrueFees()`.

### 2.4 Rebalancing by Dutch auction

1. **`startRebalance(tokens, weightsBps, ttl, maxDiscountBps, maxAuctionBps)`** (role `REBALANCE_MANAGER`). Sets USD target weights that must sum to 10,000; tokens not listed target 0. Every token must have an oracle price. `ttl` ≤ 30 days; `maxDiscountBps` ≤ 1,000. Starting a new rebalance closes every live auction.
2. **`openAuction(sell, buy, sellAmount, startPrice, endPrice, duration)`** (role `AUCTION_LAUNCHER`). Up to 8 auctions run at once (`MAX_LIVE_AUCTIONS`), one per token being sold: a token being sold can't also be bought, and a token being bought can't be sold. The buy-side cap counts what live auctions are already buying. Each auction has an id; `liveAuctions()` lists them and `auctionOf(id)` reads one. `sell` must be overweight and `buy` underweight. The size is capped by the sell excess, the buy deficit and `maxAuctionBps` of NAV. A component targeted at 0 may be sold in full. `endPrice` must be at least the oracle fair price × (1 − `maxDiscountBps`). Duration is 5 minutes to 7 days and never past the rebalance deadline.
3. **`bid(id, sellAmount, maxBuyAmount)`** (anyone). The price falls linearly from `startPrice` to `endPrice` over the auction. The bidder pays `sellAmount × price` of the buy token, rounded up, and receives `sellAmount` of the sell token. The live oracle floor is re-checked on every bid, so a price move during the auction can't be exploited. A sold-out component with target 0 is removed; a new buy token is added as a component.

Prices use `PRICE_SCALE` = 1e27 (raw buy units per raw sell unit).

Baskets created before 5 December 2026 (Global Shield, and baskets people made before then) run one auction at a time through the same calls without an id. All other baskets run several.

### 2.5 Roles

| Role | Holder | Can |
|---|---|---|
| `DEFAULT_ADMIN_ROLE` | The chain's Safe | Set oracle, fees, fee recipient, minimum, reward claims; unpause |
| `PAUSER_ROLE` | The chain's Safe | Pause deposits and auctions (never redeem) |
| `REBALANCE_MANAGER_ROLE` | Keeper (CRE receiver or keeper wallet) | Set targets |
| `AUCTION_LAUNCHER_ROLE` | Keeper | Open and close auctions |
| `REWARDS_ROLE` | Keeper | Call Safe-allowlisted reward claims |

### 2.6 Incentive rewards

Vault yield (ERC-4626 share price) and stock-token dividends accrue inside a component's value. Incentive programs that pay the holder directly (Merkl, Morpho distributors) are claimed by `claimRewards`, which calls only Safe-allowlisted (contract, selector) pairs. Token approve and transfer selectors can never be allowlisted, the call carries no ETH, and every component balance must be unchanged or higher afterwards. A claimed token is listed as a target-0 component, so it counts in NAV and redeem at once and the next rebalance auctions it into the mix.

## 3. ShadowOracle

The oracle returns USD values (1e18) for components from Chainlink price feeds.

- **Staleness:** each feed has a maximum age that matches its heartbeat: 25 hours for Base feeds (24-hour heartbeat), one day on Arbitrum.
- **Sequencer uptime:** on layer-2 chains with a Chainlink sequencer uptime feed (Base among them), the oracle refuses prices while the sequencer is down and for a grace period after it returns.
- **Fail closed:** any failed check reverts. The oracle never prices a token at zero.
- **ERC-4626 components** are priced through the vault's share-to-asset rate times the asset's feed.

## 4. ShadowZapper

The zapper turns dollars into basket shares and back in one transaction, outside the basket.

### 4.1 `zapIn(basket, quote, quoteIn, shares, swaps[], receiver)`

Pulls `quoteIn` of the chain's dollar, runs each swap (LCX router calls, or an ERC-4626 `mint` for a dollar-vault leg), approves the basket for `previewMint(shares)`, mints to `receiver`, and refunds every leftover to the caller.

### 4.2 `zapOut(basket, quote, shares, swaps[], minOut, receiver)`

Pulls `shares` from the caller, redeems them in kind to itself, runs each swap from a component into `quote` (or a vault `redeem`), checks that `quote` received ≥ `minOut`, pays it to `receiver`, and refunds any unsold component to the caller in kind.

### 4.3 Safety

- Only baskets registered by the Safe (`isBasket`) and routers registered by the Safe (`isRouter`) may be used.
- Every swap's `tokenIn` must be the quote token or a component of the basket.
- On the Base zapper, calls with token approve or transfer selectors are refused (`ForbiddenCall`), so an entry in the router list can't be used to approve the zapper's tokens to a caller.
- Approvals to a router are set to the exact amount and reset to zero after each call.
- The zapper never keeps funds: everything a transaction leaves behind is returned to the caller.

### 4.4 Gas

A multi-swap cash-out needs more gas available than it finally uses, because each router call reserves gas for its inner calls. The Vault sends `zapOut` with the wallet's gas estimate plus 30%. A five-swap cash-out on Base uses about 2.0M gas.

## 5. Basket factory

`ShadowBasketFactory` on Base deploys user-made baskets. A maker chooses tokens from the vetted universe and weights; the Vault buys the tokens, calls the factory, and seeds the basket at $1.00 a share with every share to the maker. The factory enforces a $5 minimum seed. The keeper wallet is set as the basket's agent, so the maker's mix changes go through the same auction path.

**Universe.** Tokens are drawn from the top 20 assets by market value that have a Chainlink feed on the chain and pass a depth check on the chain's DEXes. A token without a feed can't be added, because the oracle couldn't price it.

**Mix changes.** The maker signs the new mix (an EIP-191 message bound to chain, basket, legs, fee payment and expiry) and pays a $1 USDC fee. The keeper then sets the new targets and opens auctions.

**Managed baskets.** A maker may hand the basket to the agent: the maker's mix at 60% plus a 40% dollar share, kept by the re-armed ratchet, with a 3% yearly fee. The dollar share starts in a USDC yield vault (Steakhouse High Yield on Base): the creation steps mint those vault shares from the maker's USDC, so the share earns from the first block. Only when no vault can take the deposit does it start in plain USDC. A creation that includes a vault share prices it through the vault, so the create step carries its own gas limit (9 million).

**Adding and withdrawing.** From My baskets a maker adds USDC, bought into the basket's current mix from the maker's own wallet, or withdraws, either in kind or as USDC (redeem in kind, then each token swapped or vault share redeemed to USDC). A wallet that bundles calls signs once; others sign each step.

## 6. Keepers

| Keeper | Runs on | Baskets | Logic |
|---|---|---|---|
| Lineup workflow | Chainlink Runtime Environment, hourly | Global Shield | Rules only: compare live weights with the target lineup; act when drift exceeds the band, or when the approved lineup itself is a band away from the targets on chain (how a lineup change reaches the basket) |
| Ratchet workflow | Chainlink Runtime Environment, every 10 minutes | Global Growth, Base Growth | Re-armed ratchet (section 7), 80% invested at a fresh high; the high-water mark is read from `ShadowRatchetMarks` |
| Lineup agent | Temporal, hourly | Shield | Same rules |
| Ratchet keeper | Temporal, every 10 minutes | Majors, Cycle, Balanced, AI Growth, Hard Money | Re-armed ratchet (section 7). The multiplier is set per basket so that a basket at a fresh high holds its normal mix: Majors and Cycle 80% invested, Balanced 85%, AI Growth 100%, Hard Money 80% |
| Lineup keeper (stocks) | Temporal, every 10 minutes | Blue-Chip Shield, Big Tech Balanced, AI Build-out, Stock Frontier | Rules only, band 3%: back to the approved lineup of Coinbase stock tokens, gold and dollars |
| Managed-basket keeper | Temporal, every 10 minutes | Agent-managed user baskets | Ratchet on the maker's mix |
| Auction filler | Temporal, every minute | All | Fills an open auction only when the fill makes at least $0.01 for the filler after gas, with every swap priced at the least it may return (its slippage floor). Gas is counted per step at the chain's gas price and Chainlink ETH/USD, plus Base's L1 data fee per transaction. A sale back to dollars that would return less than the fill was priced at is not sent: the token stays with the filler and is sold later, at no worse than 1% under the oracle. A vault share whose asset is not the dollar is redeemed and its asset sold. Fills every auction it can per run, moves into dollars first, then the largest lot |

Every keeper for a basket that holds stock tokens (the four Base stock baskets and Balanced, AI Growth, Hard Money and Shield on Robinhood Chain) holds outside the US stock-market session, and also while a stock token reports its oracle paused for a corporate action.

**CRE receiver.** On Arbitrum and Base, Chainlink workflows write to `ShadowRebalanceReceiver`, which holds the basket roles and accepts only reports from the expected workflow and owner. It enforces per-basket bounds set by the Safe: allowed tokens, minimum and maximum weight, maximum change per rebalance, maximum discount and maximum auction size. The workflows are built reproducibly from public source ([doggy-diamondz-rebalance-workflow](https://github.com/DiamondzShadow/doggy-diamondz-rebalance-workflow)): `cre workflow hash` on that repository gives the workflow ID each receiver expects (`shadow-rebalance-g2` `008173ac4e324747c2d4c9d3dab4f4604ff0451b69d7f0b6a7d083aece951b3a` on Arbitrum, `shadow-rebalance-base` `00e54c50d20596dd2d95a1e6b51e99bf9153ce4b0500ad40ae312a40cb2811ef` on Base).

**Idle dollars.** The filler keeps $1 of each chain's dollar for bidding and parks the rest in that chain's dollar vault (Steakhouse High Yield USDC on Arbitrum and Base, Diamondz Shadow USDG on Robinhood Chain), taking out only the shortfall when a fill needs more. Robinhood Chain baskets hold their dollars in Diamondz Shadow USDG as well. Keepers and the sites read every chain, Robinhood Chain included, through Alchemy first, then Uniblock, then the public RPC.

**Ratchet marks.** A workflow keeps nothing between runs, so the ratchet's high-water mark and the last trend reading for Global Growth and Base Growth are stored in `ShadowRatchetMarks` (Arbitrum `0x7EFe68b08d0D32AA58604F2365d16f38Fd6F76b5`, Base `0xa20391ba380141181681db9999D67199Cd2eF313`). A report from the workflow carries the trend alone: the contract reads the share price from the basket and the oracle itself. While the trend is unchanged the mark only rises; when the trend returns, the mark resets to the share price of that moment. The trend is the basket's mix against its 200-day average, computed by every node from finished daily candles and settled by median consensus. The contract holds no funds and no role on any basket.

**Keeper policy (example, Majors).** The Temporal keepers apply the same kind of bounds before they act. Allowed tokens: cbBTC, cbXRP, WETH, SOL, USDC, the Gauntlet USDC Prime vault and the Steakhouse High Yield USDC vault (where new dollars go); drift band 500 bps; auctions of 10 minutes starting 20 bps over fair value; maximum discount 350 bps; maximum auction 2,000 bps of NAV; no auction for a lot worth under $1, except a cut into dollars, which goes from $0.10. Majors' guard lets a new rebalance start at most once a day (its minimum interval).

## 7. The re-armed ratchet

For a basket with high-water mark *H* (best share price), floor fraction *f* = 0.8 and a multiplier *m* set per basket (3 for managed baskets; 4 for Majors, Cycle, Global Growth, Base Growth and Hard Money; 4.25 for Balanced; 5 for AI Growth):

- Floor *F* = *f* · *H*
- Cushion *C* = (*P* − *F*) / *P*, where *P* is the current share price
- Risky exposure *E* = clamp(*m* · *C*, 0, 1)
- Target weights = *E* × the fully invested mix, and (1 − *E*) in the stable sleeve (an ERC-4626 USDC vault)

*H* rises with every new high in the share price. At a fresh high *E* = *m* · (1 − *f*): 60% invested at *m* = 3, 80% at 4, 100% at 5 and above.

**Re-arm.** The trend is a constant-mix index of the basket's risky tokens. When it moves from below to above its 200-day simple moving average, *H* resets to the current price, restoring full exposure from the new level. Trend data comes from exchange daily candles (Coinbase Exchange, Hyperliquid). If trend data is unavailable, the keeper never re-arms; it only holds or de-risks.

State (*H*, last exposure) is kept per basket by the keeper and written only on executed runs.

## 8. API

The Vault and Dex use the launchpad API (`https://launchpad-api.diamondz.one`).

| Endpoint | Purpose |
|---|---|
| `GET /api/baskets` | Every basket's holdings, NAV, share price and keeper status |
| `GET /api/baskets/holdings?address=` | A wallet's basket positions |
| `POST /api/zap/in` | Builds a one-transaction deposit: shares and swaps for `zapIn` |
| `POST /api/zap/out` | Builds a one-transaction cash-out: swaps, `minOut`, expected amount, tokens returned in kind. With `preview: true`, the expected and minimum amounts only, from the oracle, with no swap built |
| `POST /api/rpc/:chainId` | Chain JSON-RPC for the sites: Alchemy first, then Uniblock, then the public RPC, with an allowlist of dapp methods and a per-IP limit |
| `GET /api/basket-maker/universe` | Tokens available for user baskets |
| `POST /api/basket-maker/build` | Steps to buy and create a user basket |
| `GET /api/basket-maker/mine` | Baskets a wallet made or holds |
| `GET /api/scam-flags`, `GET /api/token-check` | Scam Mercenary results |

**Cash-out construction.** While the user types, the sites ask `zap/out` for a preview: each sale valued at the oracle price less the 1% partner fee, worst case 3% under that, with no call to LCX. The swaps to sign are built once, when the user presses Cash out; if that plan is worse than the preview, nothing is sent and the new terms are shown for a second press. `zap/out` reads `previewRedeem(shares)`. A component that is already the quote token counts in full, less 0.1% for fees accruing before the transaction runs. A USDC-vault leg is redeemed straight into USDC. Every other component is quoted on LCX for 99.9% of its previewed amount, with the zapper as taker; a swap from one dollar to another (USDe to USDG, say) carries no partner fee. `minOut` is 99% of the summed expected amounts. A component with no route at that moment, or one LCX won't build because the trade would lose 1% or more, is listed in `inKind` and returned to the user; any other pricing failure fails the request, so the user retries instead of receiving a different payout.

**Transaction confirmation in the sites.** After the wallet returns a hash, the site polls for the receipt every 2 seconds through `/api/rpc` and the public RPC, racing the wallet SDK's own wait, and stops after 3 minutes with a "sent, still confirming" state. Success is shown only after a confirmed receipt (and, for deposits, after the new shares are visible).

## 9. Dex

- **Swaps** route through LCX across 22 chains with a 1% partner fee. LCX won't build a trade that loses 1% or more and counts the fee in that loss, so a swap between two listed dollars that the fee would push past it goes through at no fee.
- **Cross-chain** transfers quote and build through LCX, settling over Across.
- **Scam Mercenary** scans tokens on Robinhood Chain, Arbitrum and Base every 15 minutes. It flags copycats (a token using a known token's name or symbol at a different address), fake volume, and tokens that can't be sold back. The Dex shows the flag on the token and warns before a swap.

## 10. Launch

Doggy Diamondz Launch runs on Robinhood Chain, Base and Arbitrum. Each chain has one `LaunchpadFactory`, admined by that chain's Safe, which deploys a `LaunchToken`, a `LaunchCurve` and a liquidity vault for every launch. Addresses are on the [contract addresses](contract-addresses.md) page.

### 10.1 Curves

- **Pair assets.** The factory keeps an allowlist of pair assets per chain, each priced by our Chainlink oracle. Dollar targets (graduation, first-minute cap) are converted to the pair asset at launch; a stale price makes the oracle revert, which pauses buys. Sells never call the oracle.
- **Fees.** 1% of every curve trade: 0.4% creator pay, 0.4% Doggy Diamondz, 0.2% SDM (`FeeConfig`). An early fee of 25% at second 0, falling linearly to 0 at second 60, goes to the graduation pool or the refund pool. Each wallet's buys in the first minute are capped at $250.
- **Refunds.** A curve that doesn't graduate by its deadline (7 days) stops trading; every holder burns tokens for a pro-rata share of reserve, creator pay and early-fee pot.
- **Pool guard.** Before graduation the token refuses transfers into its pool (and into the v4 `PoolManager`), so nobody can open trading early at a bad price.
- **LP credit.** Each buyer's share of the graduation liquidity follows their tokens: a transfer moves the same share of credit, a sell removes it. Credit freezes at graduation.
- **Bond-backed dollars.** On Base and Arbitrum a dollar launch can put 20% of its raise into a 365-day Shadow bond the curve keeps; `rollBond()` re-bonds the principal at maturity and adds the yield to the pool.

### 10.2 Graduation on Uniswap v4

A graduating curve sends its pair asset and the pool's tokens to the chain's `V4Graduator`, which accepts only curves its factory deployed. The graduator registers the pool with the `LaunchFeeHook`, creates it at the curve's last price (LP fee 0.3%, tick spacing 60) and seeds a `V4LiquidityVault`. The hook allows only pools the graduator registered, created by the graduator.

The vault holds the full-range position and splits it into NFTs: 5% protocol (bought down to as low as 2.3% at launch), 1% creator for site launches, the rest to curve buyers by credit. Every NFT collects its share of the LP fee with `claimFees`. Liquidity mode is fixed at launch: KEEP redeems any time, LOCK after the lock, BURN never.

`LaunchFeeHook` (OpenZeppelin `BaseHookFee`) takes 1% of each swap's unspecified side and books it to the pool. Anyone calls `distribute(key)`: 0.5% goes to the creator (the payee accounts in the Creator Pay Vault for social launches, or the creator wallets, which pull with `claim`, for site launches), 0.3% to Doggy Diamondz and 0.2% to the SDM buyback.

Launches made on the 2026-12-11 factories graduate to Uniswap V2 with the same NFT split.

### 10.3 Social launches and the Creator Pay Vault

`launchFor(params, accounts[], bps[])` (role `LAUNCHER_ROLE`, held by the launch bot) launches for social accounts instead of a wallet. There is no launcher wallet, so there is no launcher LP share or locked own buys; the $5 launch fee is owed by the curve and taken from its first creator fees. After graduation plus the pay delay, anyone calls `payCreatorsToVault()` to credit the creator pot to the payee accounts.

The **Creator Pay Vault** holds pay by account: `accountKey(platform, id) = keccak256(abi.encode(platform, id))`, where `id` is the platform's permanent account ID.

| Function | Who | What |
|---|---|---|
| `credit(token, amount, accounts[], bps[])` | Anyone | Pays in, split across up to 10 accounts; books what actually arrived |
| `link(account, wallet, deadline, sig)`, `sig` = EIP-712 `Link(account, wallet, nonce, deadline)` | Signed by `ATTESTOR_ROLE`, submitted by anyone | Ties an account to a wallet once; claims open after 1 day, and the Safe can revoke inside that day |
| `moveTo(account, newWallet)` | The linked wallet | Moves the account to a new wallet |
| `claim(accounts[], tokens[])` | The linked wallet | Takes every balance it holds |
| `setRoute(account, source, route, cause)` | The linked wallet | Per source: accept, refuse (to the buyback) or send to an approved cause |
| `sweepExpired(account, token)` | Anyone | Pay for an unlinked account 90 days after its last payment goes to the buyback |

The X launch bot reads mentions of @DiamondzShadoM every two minutes. It ignores reposts and the account's own posts, requires the poster's account to be at least 30 days old with 50 followers, allows one launch per account per day (an atomic per-day claim), and refuses stock-token pairs and baskets that hold them. A launch whose transaction was sent but not finished is settled from its receipt on the next run; the bot never sends a second launch for one post.

### 10.4 Roles

| Role | Holder |
|---|---|
| `DEFAULT_ADMIN_ROLE` on every launch contract | The chain's Safe |
| `LAUNCHER_ROLE` on the factory | The X launch bot `0x34FcB9Bb573a96d566FBd62237d42F2340c5a7a7` |
| `ATTESTOR_ROLE` on the Creator Pay Vault | The account-link server's key, granted by the Safe when that server goes live; until then no account can be linked |
| `GUARDIAN_ROLE` (pause buys per asset or curve) | Not granted; the Safe, as admin, can pause |

The deploying key holds no role on any launch contract.

### 10.5 Get listed

The creator's desk runs the listing checklist for a graduated launch from the Dex itself, every 10 minutes: the pool and its first trade, DexScreener's token-pairs API, and GeckoTerminal through the launchpad API's cached proxy. GeckoTerminal is flagged **wrong pool** when its token price is more than 10% from the price of the token's biggest pool. Steps the sites don't expose (the explorer logo request) are marked done by the team on their own device.

## 11. Diamond Hands

Diamond Hands runs on Arbitrum and Base, with v1.1 contracts also on Robinhood Chain for bags already made there. Each chain's Safe holds every admin role. Source: `DiamondzShadow/diamond-hands`.

| Contract | What it does |
|---|---|
| `DiamondHands` | ERC-721. Each bag owns a `BagVault` clone holding up to 8 Chainlink-priced tokens. |
| `BagVault` | Holds one bag's tokens. No `execute` or arbitrary call: tokens leave only on `burn`, to the holder, in kind. A token sent to the vault from outside comes out only if the burner lists it in `extraTokens`. |
| `PackSale` | USDC in, randomness requested, `open()` swaps through allowlisted routers. |
| `VrfRandomness` | Chainlink VRF v2.5 subscription consumer for `PackSale` (Base, Arbitrum). Subscriptions are owned by the Safes. |
| `VrfCcipRelay` (Arbitrum) and `CcipRandomness` (Robinhood Chain) | Robinhood Chain has no VRF. The relay asks Arbitrum VRF for one word per batch of Robinhood orders and sends it over CCIP; each order's seed is `keccak256(word, orderId)`. |
| `BagBattles` | Bag-vs-bag battles with USDC backing. |
| `BagRenderer` | The card: SVG and JSON built on every `tokenURI` read from live Chainlink prices. Character art per level tier is stored on-chain as `data:image/webp`. |

### 11.1 Packs

- **Packs are frozen at creation.** Price, pull range and token pool can't change after a pack is made; the Safe can only switch a pack on or off.
- **One answer per order.** Each order gets one VRF word. The word picks the number of pulls and each pull's token without modulo bias, and there is no reroll.
- **Opening.** `open()` is called by the keeper role with a swap per pull. Each swap goes through an allowlisted router (LCX Liberty, Kyber as backup) with one exact approval, and the token received must be worth at least the oracle value of what was spent, less 1% slippage. The fee (2%, capped at 5%) goes to the treasury.
- **Refunds.** An order whose randomness doesn't arrive within 3 days (7 on Robinhood Chain) can be refunded by its buyer. On Robinhood Chain, once a batch covering the order (or a later one) has landed, the order can no longer be refunded.
- **`buyFor`** sends the bag to another wallet, so a pack can be a gift.

### 11.2 Levels

`level(id) = min(9, 1 + min(wins, 3) + floor(heldTime / 30 days) + growthLevels)`, where `growthLevels` is one per 8% gain in value since mint. Growth counts once recorded (by `poke`, a win or a transfer), and `peakLevel` is stored, so a bag's level never goes down. `pendingLevel` previews the next recorded value.

### 11.3 Battles

| Step | Who | What |
|---|---|---|
| `challenge(bagA, bagB, endTime)` | Holder of bag A | Offers a battle of 1 to 14 days (`minDuration`, `maxDuration`). The two bags must have different holders. The challenge lapses if bag A changes hands. |
| `accept(battleId)` | Holder of bag B | Starts it: both bags' balances and Chainlink prices are recorded, and both bags are locked against burning. |
| `back(battleId, side, amount)` | Anyone | USDC on one side, until a cutoff shortly before the end. |
| `settle(battleId, roundsA[], roundsB[])` | Anyone, after the end | One Chainlink round per token in each bag: the round live at the end time; the contract checks it against the feed (including across a phase change) and that it is no older than `maxPriceAge` (4 days, for markets closed at the weekend). |

The bag whose recorded holdings gained more wins; results within 0.01% (`TIE_BPS`) are a tie. With both sides backed, the losing side's pot pays the winning side's backers pro rata after a 5% fee (`FEE_BPS`): 2% (`HOLDERS_BPS`) split between the two holders and 3% to the treasury. Backers collect with `claim(battleId)`. A tie, a one-sided pot, or a battle not settled within `settleWindow` (7 days, after which anyone can call `expire`) refunds every backer in full. Bag A's holder can `cancel` a challenge before it is accepted. With no backing at all, the battle still settles and the winner still gains a level.

### 11.4 Collections

On Base, `CollectionFactory` makes one `Collection` (a minimal clone) per creator, with its own `RoyaltySplitter`, after its art and recipes pass review. A collection has up to four recipes; each is 1–8 distinct Chainlink-priced tokens or ERC-4626 bond shares, with weights adding to 100% and a premium tier (10/15/20/25% for baskets, 5/10% for bond-only). A buyer picks a recipe and a value inside the collection's range and pays that value plus the premium; each swap is checked against Chainlink and unspent change goes back to the buyer. Burning hands over exactly what's inside. Collections publish ERC-7572 `contractURI`, ERC-2981 royalties and ERC-4906 metadata updates, so marketplaces show them as collections with live cards.

### 11.5 Keeper

One keeper runs every 3 minutes on Temporal. It opens orders whose randomness is ready, requests and delivers Robinhood Chain batches, and settles battles after their end time by binary-searching each feed for the round live at the end. The keeper key holds only the opener and relay roles; it can't move a bag or change a pack.

## 12. The dogs and The Pack

Source and tests for both: [`Shadow-Doggy-Diamondz/doggy-diamondz-nfts`](https://github.com/Shadow-Doggy-Diamondz/doggy-diamondz-nfts).

### 12.1 The dogs

`DoggyDiamondzPFP` is an ERC-721 on Arbitrum, Base and Robinhood Chain, owned by each chain's Safe. A look is a *fit*: nine lowercase parts joined by dots (spots, outfit, hair, mouth, neck, ears, eyes, hat, background). The contract refuses a fit it has already minted.

- **Minting** takes an EIP-712 voucher from the API signer, valid for 30 minutes at most, that names the minter, fit, token, price and deadline. The API issues one only when the fit is free on all three chains and the wallet has earned any earned pieces in it. Payment goes straight to the Safe.
- **The Safe can** change the signer, treasury, payment tokens, minimum prices, supply cap and metadata address, pause minting, and block a fit. It can't move or change the ownership of a minted dog.
- **`DogMarket`** (Base and Robinhood Chain) sells dogs for USDC or USDG while they stay in the seller's wallet. New sales are listed on NFT Doggy Place, on Seaport 1.6. The fee is fixed when a dog is listed and capped at 2%.

### 12.2 The Pack (Base, with a practice copy on zChain testnet)

- **`PackTraits`:** each trait is its own ERC-721 token with a fixed type, slot and name, minted with a single-use voucher.
- **`Closet`:** holds what a dog is wearing. Traits stay with the dog when he changes hands. Dressing takes the API's signature, so no dressed dog copies another dog's original look; undressing takes only the owner. Neither works while the dog is listed on a market the closet watches, or while any address holds an approval for that one dog.
- **`PackMarket`:** fixed prices, offers, and trades of dogs and traits. Each deal carries the hash of the dog's outfit and reverts if it no longer matches.
- **`OutfitZone`:** a Seaport zone that checks the same hash before and after a sale, for orders that name it.

## 13. Lockz

Lockz runs on Arbitrum, Base and Robinhood Chain. Each chain has one `LockzFactory` (OpenZeppelin `AccessControl`, admin = the chain's Safe; the deploying key renounced its roles) that deploys each lock as a minimal clone. Source: [`DiamondzShadow/doggy-diamondz-lockz-contracts`](https://github.com/DiamondzShadow/doggy-diamondz-lockz-contracts), bytecode identical to what is deployed.

- **`TokenLock`** is a clone of OpenZeppelin's `VestingWalletCliff` with `Ownable2Step`. `createTokenLock(token, amount, beneficiary, start, cliff, duration, maxFeeBps)` makes a vesting lock; a plain time lock is `start = unlock time` with `cliff = duration = 0`. Start times can't be in the past.
- **`PositionLock`** holds one liquidity NFT. `createPositionLock(positionManager, tokenId, owner, unlockTime)` (after approval) accepts only position managers the factory lists: Uniswap v4 (fees collected with `DECREASE_LIQUIDITY` of 0 and `TAKE_PAIR`), Uniswap v3 and Aerodrome Slipstream (`collect`). It refuses empty positions, positions with uncollected owed tokens and v4 positions with hooks. Before `unlockTime` the owner can `collectFees`, `extendLock` (later only, never earlier) and `sweep` ERC-20s sent to the lock by mistake; the liquidity itself is in the NFT, which only `withdraw` moves, from the unlock time on.
- **No admin over funds.** The Safe can only set fees (`setFees`, with the token share capped at 2% by `MAX_TOKEN_FEE_BPS`), the treasury, fee exemptions and the accepted position managers. A token lock's creator also sets `maxFeeBps`, so a fee raised after they sign can't be charged to them.
- **`isLock(address)`** is true only for locks the factory created; the verify page checks it before showing a lock.
- **Fees today:** 0.017 ETH per lock (`flatFee`) plus 0.5% of the tokens in a token lock (`tokenFeeBps` 50).

The site's lock list is built by an indexer every 5 minutes from the factories' `TokenLockCreated` and `PositionLockCreated` events.

## 14. Team Desk

Team Desk runs off-chain on the launchpad API, paid from the Safes. Nothing in the launch contracts changes for it.

- **Members.** `POST /api/team/join` with an X sign-in creates a member: X account at least 30 days old with at least 50 followers, code `DZ-` plus the handle, rate 2,000 bps of Doggy Diamondz's fee share. The record keeps the X account's permanent ID.
- **Tags.** A launch (`chain:curve`) is tied to one code, once: from a launch post that includes `ref DZ-…` (recorded when the launch confirms), or from the site, where the launcher's wallet signs a message after the launch confirms. Unknown or paused codes are ignored. A member's own launches (same X account, or one of the member's wallets) can't carry their code. A site tag from a wallet with no linked X account waits for an admin to clear it.
- **Earnings.** An indexer every 15 minutes reads `FeesTaken.protocol` from each tagged curve and the Doggy Diamondz share of each `LaunchFeeHook` distribution after graduation. A nightly check recounts curve fees from Blockscout as a second source.
- **Window.** A trade earns commission if it happens within 6 months of the launch, or 9 months while the member's wallets hold 250,000 SDM or a Diamond Hands bag minted from $50 or more, each held 7 days straight, or 12 months with both. Holdings are read across Arbitrum, Base and Robinhood Chain; each trade is judged by the window in force at its block time, and a check that fails keeps the member's previous window rather than raising it.
- **Payouts.** Each month the API totals what each member earned and writes a Safe Transaction Builder batch per chain: USDG on Arbitrum and Robinhood Chain, USDC on Base. Nothing pays until the Safe's owners sign. A daily sweep collects fees from tagged launches into the Safe, and on Arbitrum tops up USDG for an open payout through the `TreasurySwapper`.
- **`TreasurySwapper`** (Arbitrum) swaps the Safe's USDC to USDG for payouts. It uses only an allowlisted router, requires at least 99.7% of the oracle value, sends the output only to the Safe, and can spend only the USDC allowance the Safe gives it. The keeper can call `swap`; it holds no other role.
- **Admin** actions at `/team/admin` (rates, pausing, the review queue, payout plans) are each signed by an admin wallet over the exact parameters and used once.

## 15. Security

- The V16 contracts use no `CREATE2`, `SELFDESTRUCT`, `delegatecall` or inline assembly.
- Every chain's baskets, oracle and zapper are administered by a Safe. Keepers hold only rebalance and auction roles.
- The contracts are covered by unit tests and fork tests against every chain they run on, including tier baskets seeded at target weights from real tokens and in-kind mint and redeem.

{% hint style="warning" %}
The contracts have not had an external audit.
{% endhint %}
- Cash-out was tested with real funds on Robinhood Chain and Arbitrum and on Base forks before release.
- Diamond Hands was reviewed by CodeRabbit before v1.1 and money-tested with a real pack on all three chains. Lockz had an in-house security review before deployment. Neither has had an external audit.
- The dog, DogMarket and The Pack contracts had in-house security reviews. None has had an external audit.

## 16. Contract addresses

{% content-ref url="contract-addresses.md" %}
[contract-addresses.md](contract-addresses.md)
{% endcontent-ref %}

{% hint style="info" %}
This paper describes software as deployed; it is not investment advice or an offer of securities.
{% endhint %}
