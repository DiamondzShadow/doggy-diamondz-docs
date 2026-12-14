---
description: Bonds, the bridge, fee forwarding and the Vault's contracts, as deployed in December 2026.
icon: microchip
cover: ../.gitbook/assets/cover-technical.png
coverY: 0
---

# Vault technical paper

This paper covers the parts of the Doggy Diamondz Vault that sit beside the basket: ShadowBond, the yield-source wrappers, the bridge, and the fee path from every chain to Arbitrum. The basket contract, oracle, zapper, factory and keepers are specified in the [Doggy Diamondz technical paper](../technical-paper.md).

Values marked *live* were read from chain on December 4, 2026.

## 1. ShadowBond

ShadowBond is an ERC-721 in which each token is one fixed-term position in a single ERC-4626 yield vault. It holds no basket and makes no swaps.

### 1.1 State

```solidity
struct Bond { uint128 principal; uint128 shares; uint64 start; uint64 maturity; }
IERC4626 public immutable VAULT;   // the yield source
IERC20   public immutable ASSET;   // VAULT.asset(), USDC
mapping(uint64 => bool) public isTerm;
uint256 public mgmtFeeBps;          // per year, on principal
uint256 public earlyExitBps;        // of principal, before maturity
uint256 public minDeposit;          // asset units
address public feeRecipient;        // the fee path in section 4
```

| Parameter | Live value | Code cap |
|---|---|---|
| Terms | 30, 90, 180, 365 days | Set by admin |
| `minDeposit` | 100 USDC | Set by admin |
| `mgmtFeeBps` | 200 (2% a year); 50 on the Savings Bond | `MAX_MGMT_FEE_BPS` = 500 |
| `earlyExitBps` | 100 (1%) | `MAX_EARLY_EXIT_BPS` = 500 |

### 1.2 Issue

`issue(amount, term, to)` requires a whitelisted term and `amount ≥ minDeposit`. It pulls `amount` of USDC, deposits it in `VAULT`, records the shares received, and mints the NFT with `maturity = now + term`. `issue` is pausable.

### 1.3 Payout

`preview(id)` is the exact amount `redeem` will pay now:

```
gross   = VAULT.previewRedeem(shares)
yield   = max(gross − principal, 0)
elapsed = min(now, maturity) − start
mgmt    = principal × mgmtFeeBps × elapsed / (365 days × 10,000)
fee     = min(mgmt, yield)                         // the fee never eats principal
if now < maturity: fee += principal × earlyExitBps / 10,000
fee     = min(fee, gross)
payout  = gross − fee
```

The yearly fee stops accruing at maturity, and it is capped at the yield earned.

### 1.4 Redeem

`redeem(id, to, minPayout)` checks ownership, deletes the record, burns the NFT, redeems the shares from `VAULT`, sends `fee` to `feeRecipient` and `payout` to `to`, and reverts if `payout < minPayout`. **`redeem` has no `whenNotPaused`**: like basket redeem, it is the hard floor.

### 1.5 Admin

The admin role (each chain's Safe) can enable terms, set fees within the caps, set the minimum and the fee recipient, and pause issuing. It can't move bond assets: the contract has no sweep and no transfer of `VAULT` shares other than through `redeem`.

### 1.6 Deployed bonds

| Bond | Chain | ShadowBond | Yield source |
|---|---|---|---|
| Aave Bond | Arbitrum | `0xf5684dcCed1192aaD97E20eFc4952c40909429BD` | Static Aave Arbitrum USDCn (stataArbUSDCn) `0x7CFaDFD5645B50bE87d546f42699d863648251ad` |
| Fluid Bond | Arbitrum | `0x8C46BF48D2B073318Cd331d84A1991b46451ECBf` | Fluid fUSDC `0x1A996cb54bb95462040408C06122D45D6Cdb6096` |
| Savings Bond | Arbitrum | `0xd2F63C8ce8c368E771FEC8aCDf5F9C3a82F6525C` | Shadow sUSDS (ssUSDS) `0xfc434eA3C303dC36549B1d05Ed4b9D6efF534e9B`, holding sUSDS `0xEE2816c1E1eed14d444552654Ed3027abC033A36` |
| GMX USDG Bond | Arbitrum | `0xF58c21729397268cFc4308652521ab139885fb34` | ShadowVault GLV USDG (svGLVg) `0x35974B5ee953e3D5be1217f4869e9F09e441eE20`, holding GLV [USDG] `0x4Cd5A94a30876320ac65F2e192493EE476f13866` |
| GMX ETH Bond | Arbitrum | `0xaa0Fb7De8a0f199fb7c4B3d420C531d7918CF0b2` | ShadowVault GLV ETH (svGLVe) `0xeCe61eD30a55ACd281b1D26A7e3444d6c4b72a6c`, holding GLV [ETH-USDC] `0x528A5bac7E746C9A509A1f4F6dF58A03d44279F9` |
| HLP Bond | HyperEVM | `0xA01e6fB4E402A738275cdc01388C0faf3eC5c59A` | ShadowVault HLP (svHLP) `0x0A3a46f6420724f7c45d5eba754018Fc92d59004`, holding Hyperliquid HLP `0xdfc24b077bc1425ad1dea75bcb6f8158e10df303` |
| Gauntlet Bond | Base | `0xDB5d2b81d1fEa036b1c443053690381B634aA23C` | Gauntlet USDC Prime (gtUSDCp, Morpho) `0xeE8F4eC5672F09119b96Ab6fB59C27E1b7e44b61`, held directly |

Every bond's source code is verified on its chain's explorer.

## 2. Yield-source wrappers

ShadowBond needs a USDC-denominated ERC-4626. Two sources already are one and plug in directly: Fluid's fUSDC and Aave's static aToken (stataArbUSDCn). The others go through a Vault wrapper:

- **Shadow sUSDS (SparkPsmSusdsVault).** USDC in and out go through Spark PSM3 at the oracle rate set by the sUSDS rate provider: no AMM and no slippage. Exit cash is PSM3's USDC.
- **ShadowVault GLV and HLP (float vaults).** The wrapper keeps a USDC float for instant exits and holds the rest in the position. A larger exit waits until the keeper turns position back into USDC: GLV is sold through GMX, usually within half an hour; HLP comes back from Hyperliquid, which holds each deposit for 4 days.

For the lending sources, exit cash is the market's free USDC: Aave's `0x724dc807b04555b71ed48a6896b6F41593b8C637` and Fluid's `0x52Aa899454998Be5b000Ad077a46Bbe360F4e497`.

The Vault reads each wrapper's exit cash live and shows it next to the bond, so a holder can see before redeeming whether a large exit will be paid at once or wait for the float to refill.

## 3. The bridge

### 3.1 Any token, any chain

The Bridge page quotes and sends cross-chain swaps through LCX, which routes the swap and settles the transfer through Across. Supported networks: Arbitrum, Base, Ethereum, OP Mainnet, Polygon and Robinhood Chain.

- Quotes come from the launchpad API, which holds the LCX key server-side; the browser never sees it.
- The user signs one transaction to the LCX router `0x0000000000b1ae06c96ab73ff4360d7aeaab56f0` (plus an approval for ERC-20 inputs).

### 3.2 Chainlink CCIP

The CCIP tab uses Chainlink's own routers, called directly from the user's wallet. There is no custom bridge contract.

| Chain | Chain selector | CCIP router |
|---|---|---|
| Arbitrum (hub) | 4949039107694359620 | `0x141fa059441E0ca23ce184B6A78bafD2A517DdE8` |
| Base | 15971525489660198786 | `0x881e3A65B4d4a04dD529061dd0071cf975F58bCD` |
| Ethereum | 5009297550715157269 | `0x80226fc0Ee2b096224EeAc085Bb9a8cba1146f7D` |
| HyperEVM | 2442541497099098535 | `0x13b3332b66389B1467CA6eBd6fa79775CCeF65ec` |
| Polygon | 4051577828743386545 | `0x849c5ED5a80F5B408Dd4969b78c2C8fdf0565Bfe` |
| Robinhood Chain | 6180753054346818345 | `0x06fC836cf9839B1cd891C440A0a45242DA6Ae1c9` |

Tokens: USDC (Circle native, burn and mint through CCTP) and SDM (CCIP burn-and-mint token pool; canonical SDM on Arbitrum `0x602b869eEf1C9F0487F31776bad8Af3C4A173394`). Every route is Arbitrum to another chain or back.

Before sending, the page calls `router.isChainSupported(selector)` and `router.getFee(selector, message)`. A route the router no longer accepts shows as unavailable instead of sending. Mainnet routes and fees are live; sending is enabled on testnet while the mainnet flow is signed off.

## 4. Fee path

Every product's `feeRecipient` is either the fee contract on Arbitrum or a forwarder whose only destination is that contract.

| Chain | Fee recipient | Role |
|---|---|---|
| Arbitrum | `0x99333EF0cD07671990f7e56032A41E4494a077B2` | SdmSeederV4 |
| Base | `0xa915cB676a5E46757b5B2c90b532828636efda2D` | CctpFeeForwarder → SdmSeederV4 |
| HyperEVM | `0x6dc556518FF6b48dB7B2FE330918a602E200C911` | CctpFeeForwarder → SdmSeederV4 |
| Robinhood Chain | `0x8ee18C53a0607842aC40A2B9627D5A35ca578749` | AcrossFeeForwarder → SdmSeederV4 |

Each forwarder's `SEEDER()` returns the Arbitrum fee contract; the destination is immutable.

### 4.1 DutchSales

Shared by the seeder and the forwarders:

- **Harvest** is permissionless: anyone can pull fee shares out of a basket or ERC-4626 vault into the contract.
- **Sales** are Dutch auctions that sell any fee token for the quote token. The price starts at the Chainlink fair value and falls to a floor of `fair × (1 − maxSaleDiscountBps)`, re-checked at every fill. No trusted swap calldata is ever executed.

### 4.2 Forwarders

- **CctpFeeForwarder** (Base and HyperEVM): burns USDC with CCTP V2 Standard transfer (no fee, about 15–20 minutes) and mints it to the seeder on Arbitrum. `forward` is permissionless, since the destination can't change.
- **AcrossFeeForwarder** (Robinhood Chain, where fees are in USDG): sends an Across intent from USDG on Robinhood Chain to USDC on Arbitrum, with the recipient fixed to the seeder and the output floored on-chain at `input × (1 − maxBridgeFeeBps)`. If no relayer fills by the deadline, Across refunds the forwarder, so the funds can only reach the seeder or return.

### 4.3 SdmSeederV4

On Arbitrum, the seeder turns fees into SDM liquidity on a Uniswap v4 SDM pool with a 2% LP fee:

- **One-sided ranges.** The quote token goes in below the current price (a buy wall) and SDM above it (a sell wall). Liquidity is computed exactly from the amount with `MINT_POSITION`, so it doesn't depend on the live price and can't be sandwiched.
- **Price band.** v4 pools have no built-in oracle and the SDM pool is thin, so the admin sets a band `[minTick, maxTick]`. Seeding refuses if the live tick is outside it: the band is the explicit, human-reviewed decision about what price to defend.
- **Locked.** Positions are minted to the seeder, which has no function that removes liquidity or moves a position NFT. The only decrease it can make is a zero-liquidity one that collects fees.

## 5. Agents

The keeper architecture (CRE workflows through `ShadowRebalanceReceiver` on Arbitrum `0x0a190a2A874A72011844BcFce4F6492204343209`, keepers on Temporal (every 10 minutes for baskets with a floor), the auction filler and the ratchet) is specified in the [Doggy Diamondz technical paper](../technical-paper.md). The Vault adds one keeper role: moving cash between the float and the position in the GLV and HLP wrappers.

## 6. Admin

| Chain | Safe |
|---|---|
| Arbitrum | `0x18b2b2ce7d05Bfe0883Ff874ba0C536A89D07363` |
| Base | `0xA7A09aF8a58E248a33a7f43deC7f1983ba82921E` |

The full address list, including baskets, oracles, zappers and the factory, is on [Contract addresses](../contract-addresses.md).

{% hint style="warning" %}
The contracts are tested, including on forks of every chain they run on, and have not had an external audit. Rates are variable. Nothing here is investment advice.
{% endhint %}
