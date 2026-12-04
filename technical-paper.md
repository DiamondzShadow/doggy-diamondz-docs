---
description: Contracts, invariants, keepers, auctions, the zapper, the API and every address.
---

# Technical paper

This paper describes the system as deployed in December 2026: the basket contract (ShadowBasket, V16), the price oracle, the zapper, the basket factory, the keepers, and the API the Vault and Dex use.

## 1. Architecture

```
            Vault / Dex (browser)
                  │  deposit, cash-out, reads
                  ▼
   launchpad API ── /api/zap/in, /api/zap/out, /api/rpc ──► LCX routing, Alchemy / Uniblock RPC
                  │
                  ▼
   ShadowZapper ──── swaps outside the basket ────► LCX router, ERC-4626 vaults
        │ mint / redeem (in kind)
        ▼
   ShadowBasket  ◄── startRebalance / openAuction ── keepers (Chainlink CRE, Temporal)
        │  bid (Dutch auction)                         ▲
        ▼                                              │ bounds set by the chain's Safe
   solvers, market makers, auction filler          CRE receiver
        │
   ShadowOracle (Chainlink feeds, staleness + sequencer checks)
```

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

1. **`startRebalance(tokens, weightsBps, ttl, maxDiscountBps, maxAuctionBps)`** (role `REBALANCE_MANAGER`). Sets USD target weights that must sum to 10,000; tokens not listed target 0. Every token must have an oracle price. `ttl` ≤ 30 days; `maxDiscountBps` ≤ 1,000. Starting a new rebalance closes any live auction.
2. **`openAuction(sell, buy, sellAmount, startPrice, endPrice, duration)`** (role `AUCTION_LAUNCHER`). `sell` must be overweight and `buy` underweight. The size is capped by the sell excess, the buy deficit and `maxAuctionBps` of NAV. A component targeted at 0 may be sold in full. `endPrice` must be at least the oracle fair price × (1 − `maxDiscountBps`). Duration is 5 minutes to 7 days and never past the rebalance deadline.
3. **`bid(sellAmount, maxBuyAmount)`** (anyone). The price falls linearly from `startPrice` to `endPrice` over the auction. The bidder pays `sellAmount × price` of the buy token, rounded up, and receives `sellAmount` of the sell token. The live oracle floor is re-checked on every bid, so a price move during the auction can't be exploited. A sold-out component with target 0 is removed; a new buy token is added as a component.

Prices use `PRICE_SCALE` = 1e27 (raw buy units per raw sell unit).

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

**Managed baskets.** A maker may hand the basket to the agent: the maker's mix at 60% plus a 40% USDC sleeve, kept by the re-armed ratchet, with a 3% yearly fee.

## 6. Keepers

| Keeper | Runs on | Baskets | Logic |
|---|---|---|---|
| Lineup workflow | Chainlink Runtime Environment, hourly | Global Shield, Global Growth, Base Growth | Rules only: compare live weights with the target lineup; act when drift exceeds the band |
| Lineup agent | Temporal, hourly | Shield, Balanced, AI Growth, Hard Money | Same rules |
| Ratchet keeper | Temporal, hourly | Majors, Cycle | Re-armed ratchet (section 7) |
| Managed-basket keeper | Temporal, hourly | Agent-managed user baskets | Ratchet on the maker's mix |
| Auction filler | Temporal, every 5 minutes | All | Fills open auctions whose price is at or better than fair value plus a small edge |

**CRE receiver.** On Arbitrum, Chainlink workflows write to `ShadowRebalanceReceiver`, which holds the basket roles and accepts only reports from the expected workflow and owner. It enforces per-basket bounds set by the Safe: allowed tokens, minimum and maximum weight, maximum change per rebalance, maximum discount and maximum auction size.

**Keeper policy (example, Majors).** The Temporal keepers apply the same kind of bounds before they act. Allowed tokens: cbBTC, cbXRP, WETH, SOL, USDC and the Gauntlet USDC Prime vault; drift band 500 bps; maximum discount 200 bps; maximum auction 2,000 bps of NAV.

## 7. The re-armed ratchet

For a basket with high-water mark *H* (best share price), floor fraction *f* = 0.8 and multiplier *m* = 3:

- Floor *F* = *f* · *H*
- Cushion *C* = (*P* − *F*) / *P*, where *P* is the current share price
- Risky exposure *E* = clamp(*m* · *C*, 0, 1)
- Target weights = *E* × the fully invested mix, and (1 − *E*) in the stable sleeve (an ERC-4626 USDC vault)

*H* rises with every new high in the share price.

**Re-arm.** The trend is a constant-mix index of the basket's risky tokens. When it moves from below to above its 200-day simple moving average, *H* resets to the current price, restoring full exposure from the new level. Trend data comes from exchange daily candles (Coinbase Exchange, Hyperliquid). If trend data is unavailable, the keeper never re-arms; it only holds or de-risks.

State (*H*, last exposure) is kept per basket by the keeper and written only on executed runs.

## 8. API

The Vault and Dex use the launchpad API (`https://launchpad-api.diamondz.one`).

| Endpoint | Purpose |
|---|---|
| `GET /api/baskets` | Every basket's holdings, NAV, share price and keeper status |
| `GET /api/baskets/holdings?address=` | A wallet's basket positions |
| `POST /api/zap/in` | Builds a one-transaction deposit: shares and swaps for `zapIn` |
| `POST /api/zap/out` | Builds a one-transaction cash-out: swaps, `minOut`, expected amount, tokens returned in kind |
| `POST /api/rpc/:chainId` | Chain JSON-RPC for the sites: Alchemy first, then Uniblock, then the public RPC, with an allowlist of dapp methods and a per-IP limit |
| `GET /api/basket-maker/universe` | Tokens available for user baskets |
| `POST /api/basket-maker/build` | Steps to buy and create a user basket |
| `GET /api/basket-maker/mine` | Baskets a wallet made or holds |
| `GET /api/scam-flags`, `GET /api/token-check` | Scam Mercenary results |

**Cash-out construction.** `zap/out` reads `previewRedeem(shares)`. A component that is already the quote token counts in full, less 0.1% for fees accruing before the transaction runs. A USDC-vault leg is redeemed straight into USDC. Every other component is quoted on LCX for 99.9% of its previewed amount, with the zapper as taker. `minOut` is 99% of the summed expected amounts. A component with no route at that moment is listed in `inKind` and returned to the user; any other pricing failure fails the request, so the user retries instead of receiving a different payout.

**Transaction confirmation in the sites.** After the wallet returns a hash, the site polls for the receipt every 2 seconds through `/api/rpc` and the public RPC, racing the wallet SDK's own wait, and stops after 3 minutes with a "sent, still confirming" state. Success is shown only after a confirmed receipt (and, for deposits, after the new shares are visible).

## 9. Dex

- **Swaps** route through LCX across 22 chains; the partner fee is set per quote.
- **Cross-chain** transfers quote and build through LCX, settling over Across.
- **Scam Mercenary** scans tokens on Robinhood Chain, Arbitrum and Base every 15 minutes. It flags copycats (a token using a known token's name or symbol at a different address), fake volume, and tokens that can't be sold back. The Dex shows the flag on the token and warns before a swap.

## 10. Security

- The V16 contracts use no `CREATE2`, `SELFDESTRUCT`, `delegatecall` or inline assembly.
- Every chain's baskets, oracle and zapper are administered by a Safe. Keepers hold only rebalance and auction roles.
- The contracts are covered by unit tests and fork tests against every chain they run on, including tier baskets seeded at target weights from real tokens and in-kind mint and redeem. They have not had an external audit.
- Cash-out was tested with real funds on Robinhood Chain and Arbitrum and on Base forks before release.

## 11. Contract addresses

### Baskets

| Basket | Symbol | Chain | Address |
|---|---|---|---|
| Global Shield | — | Arbitrum | `0xC98600A61a1231ed9CD17e0A76cA906c41ABf103` |
| Global Growth | — | Arbitrum | `0x321FDfacFBc8a3391BEb5b90C3F7c6b8585f9192` |
| Base Growth | sBASE | Base | `0x4520937340ac80562c00fcecc4e1233d8189e8e0` |
| Majors | sMAJR | Base | `0x4a2bc8da70d88aa82ca74a3ba60c03d6d1539158` |
| Cycle | sCYCL | Base | `0x9df7e9a65ef83d471feacb34928501434003ef67` |
| Shield | — | Robinhood Chain | `0xC62e018f9ed26Dc287123DDd94357aB230922eD8` |
| Balanced | — | Robinhood Chain | `0x7bb91Cdf976CBC835eff8Fa57a2bc18987382135` |
| AI Growth | — | Robinhood Chain | `0x3142DEb64789c3329d86FAD0a20E8360ac51A898` |
| Hard Money | — | Robinhood Chain | `0x91Bc342a8dc00aCd9D3BfD305c38BE99f0d58a23` |

### Infrastructure

| Contract | Chain | Address |
|---|---|---|
| ShadowZapper | Base | `0x39d3A53b43E4F24fFD7Bd225Dc38641Dc63b5928` |
| ShadowZapper | Arbitrum | `0xD002e22c2875A814eEC4A966Ad2794A3CfB558b9` |
| ShadowZapper | Robinhood Chain | `0x1a6dC60CD7e71C80717cFa8644aE0f05A2F938bE` |
| ShadowOracle | Base | `0x92C562ca63298d56ebd7e62652C53c6487D6b9b8` |
| ShadowOracle | Arbitrum | `0x35267De02649F20d3455878919Ab36417eA5EF57` |
| ShadowOracle | Robinhood Chain | `0x35fDcbea25f0fBed3d331697D361C59a7401Ba28` |
| ShadowBasketFactory | Base | `0xE88cbbbF752d5b7c44994A353AA8BaA77a020D54` |
| ShadowRebalanceReceiver (CRE) | Arbitrum | `0x0a190a2A874A72011844BcFce4F6492204343209` |
| Fee contract | Base | `0xa915cB676a5E46757b5B2c90b532828636efda2D` |
| Fee contract | Arbitrum | `0x99333EF0cD07671990f7e56032A41E4494a077B2` |
| Fee contract | Robinhood Chain | `0x8ee18C53a0607842aC40A2B9627D5A35ca578749` |
| Safe (admin) | Base | `0xA7A09aF8a58E248a33a7f43deC7f1983ba82921E` |
| Safe (admin) | Arbitrum | `0x18b2b2ce7d05Bfe0883Ff874ba0C536A89D07363` |
| Keeper and auction filler wallet | all | `0x9572e9aD3f84eABcCb2346B070FCDC11a12E0489` |

### Stable sleeves

| Vault | Chain | Address |
|---|---|---|
| Gauntlet USDC Prime (gtUSDCp) | Base | `0xeE8F4eC5672F09119b96Ab6fB59C27E1b7e44b61` |
| Steakhouse High Yield USDC (bbqUSDC) | Base | `0xBEEFA7B88064FeEF0cEe02AAeBBd95D30df3878F` |
| Steakhouse USDG Pro (bbqUSDG) | Arbitrum | `0xbeeFf72B77e7584a450E887125F25E8D8819016a` |

*This paper describes software as deployed; it is not investment advice or an offer of securities.*
