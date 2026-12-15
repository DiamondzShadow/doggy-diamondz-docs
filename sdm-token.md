---
description: SDM supply, contracts, locks, trading pools and project wallets, with a link to check each one.
icon: coins
---

# SDM token sheet

Everything on this page was read from the blockchain on December 15, 2026. Pool balances move with every trade, and per-chain supply moves when SDM is bridged.

## Token

| | |
|---|---|
| Name | Diamondz Shadow Game + Movies |
| Ticker | SDM |
| Decimals | 18 |
| Type | ERC-20 with ERC-677 transfers, fixed code |
| Created | July 29, 2025, on Arbitrum |
| Cross-chain | Chainlink CCIP, burn and mint |
| Logo | [256 x 256 PNG](https://dex.diamondz.one/sdm-logo.png) |

## Contracts

The source code is verified on all three chains.

| Chain | Supply | Contract |
|---|---|---|
| Arbitrum | 4,924,999,798 | [`0x602b869eEf1C9F0487F31776bad8Af3C4A173394`](https://arbiscan.io/address/0x602b869eEf1C9F0487F31776bad8Af3C4A173394#code) |
| Base | 50,000,101 | [`0x64F5a84b57C8BEa114e4a9afB6BD23001A3702f0`](https://basescan.org/address/0x64F5a84b57C8BEa114e4a9afB6BD23001A3702f0#code) |
| Robinhood Chain | 25,000,100 | [`0x764A7cfe40984180c55554D9A1Cfb341D1BD0CF3`](https://robin.etherscan.io/address/0x764A7cfe40984180c55554D9A1Cfb341D1BD0CF3#code) |

Base and Robinhood Chain run Chainlink's standard `BurnMintERC677` contract.

## Supply

| | SDM |
|---|---|
| Max supply (set in the Arbitrum contract) | 5,000,000,000 |
| Out of supply after a bridge test | 1 |
| **Total supply** | **4,999,999,999** |

**The 1 SDM:** on July 14, 2026, a Chainlink CCIP bridge test burned 1 SDM on Arbitrum. It arrived on Robinhood Chain on November 5, 2026, at an early test contract outside the live supply, and the project's deployer wallet holds it there.

* Sent: [`0xaba56e64ae97041172bc15e9231801f92d64c136e7e6e74da862791a536be5c4`](https://arbiscan.io/tx/0xaba56e64ae97041172bc15e9231801f92d64c136e7e6e74da862791a536be5c4)
* Arrived: [`0xfa16a1cc2ff70d4ff8fac91d40eae0dbcf454283af0b163af03c445987bd7f3e`](https://robin.etherscan.io/tx/0xfa16a1cc2ff70d4ff8fac91d40eae0dbcf454283af0b163af03c445987bd7f3e)
* Test contract: `0x39D10E5823E4472070413070E8a51bc75F0bd0D0`
* Holder: `0xC5D133296E17BA25DF0409a6C31607bf3B78e3e3`
* Both ends on Chainlink: [ccip.chain.link](https://ccip.chain.link/tx/0xaba56e64ae97041172bc15e9231801f92d64c136e7e6e74da862791a536be5c4)

Arbiscan shows other SDM burns on Arbitrum. Those are CCIP transfers too, and the same amount was minted as live SDM on the receiving chain, so it is still in the total.

## Distribution

| Where | SDM | Share of total |
|---|---|---|
| Locked | 4,722,000,000.00 | 94.44% |
| Treasury Safe | 150,392,683.72 | 3.01% |
| Project wallets, staking contracts and chain bridge | 2,606,867.55 | 0.05% |
| Trading pools and public holders | 125,000,447.73 | 2.50% |
| **Total** | **4,999,999,999.00** | **100%** |

Almost all of the SDM in trading pools is the project's own launch liquidity, locked until December 11, 2027.

## Token locks

All on Arbitrum. The PinkLock lock releases to the project wallet `0x1f46676B60EB105207C05aec04eC3Fe9bDC7a431`. The Lockz locks release to the Arbitrum treasury Safe. You can check them at [lockz.diamondz.one/verify](https://lockz.diamondz.one/verify).

| SDM | Unlocks | Lock |
|---|---|---|
| 3,000,000,000 | January 2, 2028 | PinkLock #1010380, [`0xeBb415084Ce323338CFD3174162964CC23753dFD`](https://arbiscan.io/address/0xeBb415084Ce323338CFD3174162964CC23753dFD) |
| 400,000,000 | June 11, 2027 | [`0x9c79F105A60991F2C19149DEc1E74736eb01A58C`](https://arbiscan.io/address/0x9c79F105A60991F2C19149DEc1E74736eb01A58C) |
| 400,000,000 | December 11, 2027 | [`0xCc578e8313164DCfe1d78858368A2e50cD5aF741`](https://arbiscan.io/address/0xCc578e8313164DCfe1d78858368A2e50cD5aF741) |
| 100,000,000 | December 11, 2027 | [`0x561CC31d3866DAc9598ae189d767eeC2c4bCD03b`](https://arbiscan.io/address/0x561CC31d3866DAc9598ae189d767eeC2c4bCD03b) |
| 822,000,000 | Continuously, December 11, 2027 to December 11, 2029 | [`0xD76A224b079C7f8FAb15A1B05dD34d019FDA1564`](https://arbiscan.io/address/0xD76A224b079C7f8FAb15A1B05dD34d019FDA1564) |

## Trading pools

The launch pools opened on December 10, 2026. Each charges a 2% fee, and each launch position is locked until December 11, 2027.

| Pool | Pool address or ID | Liquidity lock |
|---|---|---|
| Arbitrum, Uniswap v4, SDM/USDC | `0x429f8269783743394bc17f8ec52eaf693b0a7ea52d36d1213b32503c3053f46b` | `0x8413FD3a00aE6855CD1E8eCB4CC5b84598f709b5` |
| Base, Aerodrome, SDM/USDC | `0x1BA553E9Bc113eE2c3e4C607f4000f6E4Eb05b1f` | `0x9EBa698C74678d597f2A14efcf10813df42303b6` |
| Robinhood Chain, Uniswap v4, SDM/USDG | `0x7baa5cb60c09dc39100d8e729ff0c30e818817981bc16a9f07cbd2902bd441fe` | `0xA4fA36a5a4BB037a2065Da539426039105827EDe` |

## Project-held SDM

| What | SDM | Address |
|---|---|---|
| Treasury Safe, 2 of 3 signatures | 150,392,683.72 | `0x18b2b2ce7d05Bfe0883Ff874ba0C536A89D07363` |
| Deployer, across three chains | 1,635,339.89 | `0xC5D133296E17BA25DF0409a6C31607bf3B78e3e3` |
| Project Safe | 100,000.00 | `0x6052C6559eD5e5CbE74Ac0D42205Ad4A1CFBEd43` |
| Project wallet, across three chains | 2,111.51 | `0x535Bf1Ba9f8d42f349589db9625D89873A32F60b` |
| Project wallet | 10,000.00 | `0xD9c9f4Aa5f7829F7D5E8e190348E405d34e7da1c` |
| Project wallet | 9,999.87 | `0x611C342C4F9Fcc482017A1e9dde2E2692AAc27F4` |
| Staking contract | 540,000.00 | `0x73883116415827A37A62DE16aD39895ce35c52d8` |
| Staking contract | 150,000.00 | `0x56C59acD10e6A34f9C82a9F6d94fd0BcE9f254E7` |
| Staking contract | 100,000.00 | `0x0a90BE085712a195261739d0fE0394Cd4956c5A0` |
| NFT staking contract | 29,400.00 | `0x43F1bd244a8000f4D6638991CC92905B2e27E1AB` |
| SDM staking contract | 20,016.15 | `0xe469F7FD7207D48aCC4372DDc5c950a325266cc9` |
| DiamondzChain bridge contract | 10,000.13 | `0x8B0A713F8F739473bdbb77fdcb41a63C56e58fB9` |

## Links

* SDM page: [dex.diamondz.one/sdm](https://dex.diamondz.one/sdm)
* All contracts: [Contract addresses](contract-addresses.md)
* [Whitepaper](whitepaper.md)
* X: [@DiamondzShadoM](https://x.com/DiamondzShadoM)
* Telegram: [t.me/DiamondzShadow](https://t.me/DiamondzShadow)
