---
description: Every Doggy Diamondz contract, on every chain, written out in full.
icon: address-book
cover: .gitbook/assets/cover-addresses.png
coverY: 0
---

# Contract addresses

{% hint style="success" %}
Always check an address against this page before you approve or send anything. Scam tokens copy names and symbols; they can't copy an address.
{% endhint %}

DefiLlama tracks the money held in these contracts, chain by chain: see [TVL on DefiLlama](tvl.md).

## SDM token

SDM is Diamondz Shadow Game + Movies. It has 18 decimals.

| | SDM |
|---|---|
| Max supply (each chain's contract has the same cap) | 5,000,000,000 |
| Total supply, all chains | 4,999,999,999 |

| Chain | Supply on January 2, 2027 | Address |
|---|---|---|
| Arbitrum | 4,824,999,598 | `0x602b869eEf1C9F0487F31776bad8Af3C4A173394` |
| Base | 50,000,101 | `0x64F5a84b57C8BEa114e4a9afB6BD23001A3702f0` |
| Ethereum | 50,000,100 | `0x620d4cb5238383E48578839F55f77107075093f0` |
| Avalanche | 50,000,100 | `0xf2c311b13C671F16c2d8C0c94a546c2e58798b81` |
| Robinhood Chain | 25,000,100 | `0x764A7cfe40984180c55554D9A1Cfb341D1BD0CF3` |

SDM is connected across chains by Chainlink CCIP, which burns it on one chain and mints the same amount on the other, so the supply on each chain changes with every transfer. Sending from our Bridge page opens on mainnet after testing.

3,000,000,000 SDM is locked in PinkLock on Arbitrum until January 2, 2028, as lock #1010380 in `0xeBb415084Ce323338CFD3174162964CC23753dFD`. Another 1,722,000,000 SDM is locked in [Lockz](#sdm-locks).

## Baskets

| Basket | Symbol | Chain | Address |
|---|---|---|---|
| Global Shield | — | Arbitrum | `0xC98600A61a1231ed9CD17e0A76cA906c41ABf103` |
| Global Growth | — | Arbitrum | `0xe5A8B910B0fEC5EC65569eca442d20e062233e03` |
| Base Growth | sBASE | Base | `0xFD5250DEBe7F35ad74d921565eE2bB818c1e45F4` |
| Majors | sMAJR | Base | `0x262354001dF2e8b659a0D951fF6315c24E7BFbDD` |
| Cycle | sCYCL | Base | `0x6ab0146A6266189037854c36EcafA1f8A7f54ebd` |
| Blue-Chip Shield | sBCS | Base | `0xab6C7DaC175Aa2c7E0E6465fdAA25069a3dAEa05` |
| Big Tech Balanced | sBTB | Base | `0x00B5CF11d18E9Bd1cC78683a83E722b11265ED15` |
| AI Build-out | sAIB | Base | `0xE25b2F45e31e67712F9fb8C3b42ae3a1138D86bd` |
| Stock Frontier | sSFR | Base | `0xA5e7696E02f4366B79722e9F4D21c1E8eb3F1b95` |
| Shield | — | Robinhood Chain | `0x7fCaB7F732E45eff5A0E85f9cBF035881F19cD8C` |
| Balanced | — | Robinhood Chain | `0x7DA8C5b887D616ba526f092906398ba8971e75c5` |
| AI Growth | — | Robinhood Chain | `0xB234cF17241881766703669d0525Ec934E09C672` |
| Hard Money | — | Robinhood Chain | `0x35feD17A45990883b507f28822a5735a349577A2` |

## Launch

Every launch's own token, curve and liquidity vault are deployed by the factory; the token page on the Dex links them.

| Contract | Chain | Address |
|---|---|---|
| Launch factory | Robinhood Chain | `0xf120dAF10cC61522765b847b484D18D0038271b9` |
| Launch factory | Base | `0xe27C16D5Db4cB2C4E78e6255C1e4e1Ffa7D0Cd11` |
| Launch factory | Arbitrum | `0xC909437a3825f1D64FF900ba36049625F5B6D4E6` |
| Creator Pay Vault | Robinhood Chain | `0xdFf011fce8aab7BDb4c22dF5D13271380fb81173` |
| Creator Pay Vault | Base | `0xEA954A946aC3993a659110308C58Bf19e3d72b90` |
| Creator Pay Vault | Arbitrum | `0x37c4dC77812BfFc6494a61B19562254082707F3e` |
| Launch fee hook (Uniswap v4) | Robinhood Chain | `0xfd7B3Aa951e5Bc073A391B819E92EE033e86E044` |
| Launch fee hook (Uniswap v4) | Base | `0x6c9458d1455F66A38db5F1368344e9a1bd04E044` |
| Launch fee hook (Uniswap v4) | Arbitrum | `0xd2B98AfbEee1c547933BD0Df9B9f416CD77D6044` |
| V4 graduator | Robinhood Chain | `0x832cb6125E81c41770f389434Ae4a7a53CC1D5EE` |
| V4 graduator | Base | `0x8d4b90745b6dA4ff0896A01e56779bA96c572B09` |
| V4 graduator | Arbitrum | `0x35c40858E6a9F4bce7DEa16bdFB022F0Db13DfEb` |
| Curve deployer | Robinhood Chain | `0xFd50dd4a217a594db7c21bd0167A5fc205cD5cAB` |
| Curve deployer | Base | `0x3FB761FAcD731063D229D6774C51810d2D6f7a06` |
| Curve deployer | Arbitrum | `0xef9273364fAd27859C98B1858f8F73379f2D8c19` |
| Vault deployer | Robinhood Chain | `0x255E7ccCB87cb552ffED0395BeB6368Db7a096c7` |
| Vault deployer | Base | `0x44fC66478d3b2D8778E2FDd0CA55297EadCFBB25` |
| Vault deployer | Arbitrum | `0xcAEC7B5F516782e91A3bE9696360b12D08426546` |
| Token deployer | Robinhood Chain | `0x4371B354AD1A69b59959ef8Ea0F5b07BCd9a7Ac8` |
| Token deployer | Base | `0xdc076c1DA670468a07f5BDA662d211c47B839732` |
| Token deployer | Arbitrum | `0x3F6255Ee0a1d3a3f8e8eD0930B2498F8d5697d75` |
| Launch admin Safe | Robinhood Chain | `0x6A9edB61177cD3fEc4D7Ff4FA096527C6f168f35` |
| Launch admin Safe | Base | `0xf0e09Bc074e36086f40787F8A02F1895F429342A` |
| Launch admin Safe | Arbitrum | `0x18b2b2ce7d05Bfe0883Ff874ba0C536A89D07363` |
| X launch bot (launcher key) | Robinhood Chain, Base, Arbitrum | `0x34FcB9Bb573a96d566FBd62237d42F2340c5a7a7` |

Launches made before December 12, 2026 stay on these factories: Robinhood Chain `0xeFA8bb2ecd8edec5953c6165ef93A1F9E881898e`, Base `0x83Da9d86581b3dbc659a784253a2eF7346E26E61`, Arbitrum `0x85C7894f77A9733613Bb982905D28fbD2f5a7a63`.

## Diamond Hands

Packs and battles run on Arbitrum and Base. Bags made on Robinhood Chain stay on their cards and can be burned for their tokens.

| Contract | Chain | Address |
|---|---|---|
| Diamond Hands bags (ERC-721) | Arbitrum | `0x47AD61d4Ecf8d89d5bfCDb05d1eAD0D7c2d27883` |
| Pack sale | Arbitrum | `0x34506F7b38e78c6dDac85b527C7edEbAd15c9166` |
| Bag Battles | Arbitrum | `0x9DA5242557Ba1b020DE2f94C710ad15642e12085` |
| Card renderer | Arbitrum | `0x11475754ed65A50f0a6c46404e9A3C24b4c4Be9F` |
| VRF randomness | Arbitrum | `0x16bC203FF616Bb89a918C6B7ddf8a98Ba7748323` |
| VRF relay to Robinhood Chain (CCIP) | Arbitrum | `0xCF0734fb23669F6681A35EbC08B7CD28eA53c6B8` |
| Diamond Hands bags (ERC-721) | Base | `0x287faC3b9f404fF44ac12EA8Cb95f7d4683f1305` |
| Pack sale | Base | `0xcA4612f86C2b66DcBfA08FB833deC972B7B04d60` |
| Bag Battles | Base | `0xD7d1C43176D3B9Fc7C3336E27dEc1E44E41a1804` |
| Card renderer | Base | `0x6E40A5CA075320BE7b0D879F62F8863e9270951c` |
| VRF randomness | Base | `0x944A3DFC74bFd8a47ac05B6A91837AD7112eF58F` |
| Collection factory | Base | `0xC0296081Ed623A9293c25Cb42213C69d84eB6138` |
| Diamond Dog: Battle Loadout (collection) | Base | `0x333f0FaDE9CF1bc9Ca460C88F316FF84064E5772` |
| Diamond Hands bags (ERC-721) | Robinhood Chain | `0xa8ea94e4943F65Cc109006D321236B0b96714874` |
| Pack sale | Robinhood Chain | `0x9bCE96b0AfEd6B2AebAC6320948e8A41063ba269` |
| Card renderer | Robinhood Chain | `0xd2B005bA4795B7099B186d821F2Da15D6C920b99` |
| CCIP randomness receiver | Robinhood Chain | `0x773DF5684779d70f8E12ECF3588d91797f00c94b` |
| Diamond Hands admin Safe | Base | `0xf0e09Bc074e36086f40787F8A02F1895F429342A` |
| Diamond Hands admin Safe | Arbitrum | `0x18b2b2ce7d05Bfe0883Ff874ba0C536A89D07363` |
| Diamond Hands admin Safe | Robinhood Chain | `0x6A9edB61177cD3fEc4D7Ff4FA096527C6f168f35` |

Bags from the first release (December 11, 2026) stay valid; their pack sales are paused: Arbitrum `0x23CA5bf2CB068C7606B301067da03a0Cf8457E37`, Base `0xa012Db2F2C701bfd7499317cDAf2bE32a653304D`, Robinhood Chain `0xFca520C6484E6fF4Eaee1e96a31bc4e6828A99e9`.

## Dogs and The Pack

| Contract | Chain | Address |
|---|---|---|
| Doggy Diamondz PFP (ERC-721) | Arbitrum | `0x87Aa9488DfD23F477534f813f70CDfb70E638b5b` |
| Doggy Diamondz PFP (ERC-721) | Base | `0xE49b14FAa5d0899AD30f74e7524f001346352f22` |
| Doggy Diamondz PFP (ERC-721) | Robinhood Chain | `0x3FB761FAcD731063D229D6774C51810d2D6f7a06` |
| DogMarket | Base | `0x351b8486ED834f95fc09aF18F1ba2E322D20a9d2` |
| DogMarket | Robinhood Chain | `0x26d88Bdf8A2F0C8eDE3F4406302a17D286A27aad` |
| Dog sales (Marketplace V3.1) | Arbitrum | `0x749735623C5f9304E6a6715b066C9FBa7b9F30DB` |
| NFT Doggy Place fee splitter | Arbitrum | `0x3E7dD71b5C0b1b2856e8dE698530bd6A0E76D063` |
| NFT Doggy Place fee splitter | Base | `0x9C24aAB2CfaD1a24775010d30c16c1615eFe7968` |
| NFT Doggy Place fee splitter | Robinhood Chain | `0x3eD850a5335E44bEffc1f859770e2ab2601339e1` |
| NFT Doggy Place fees (treasury Safe) | Avalanche | `0x6052C6559eD5e5CbE74Ac0D42205Ad4A1CFBEd43` |
| NFT Doggy Place fees (treasury Safe) | Ethereum | `0xa97c0caF681fe35B73BD7414f0e9bAAE0f43591E` |

The Pack on Base:

| Contract | Address |
|---|---|
| PackTraits | `0x94BF53EfCc933372887088B484F8141C25B1eF8C` |
| Closet | `0x563b3B5F64887F8870059D00e516Fa966f71aaD8` |
| PackMarket | `0xbed62D898aE7f542F53933a0c7195D779F5CC5e2` |
| Guard | `0x27b42D2b7E2213cC3BF24578Fd976F9094dAE129` |

The Pack on zChain testnet (chain ID 878317), where addresses can be replaced:

| Contract | Address |
|---|---|
| PackTraits | `0xBB14515B5dF5563F8d0bbDAB236D841269F8D84f` |
| Closet | `0x4E684D7E19382901c23745F36dda995ACD1E4e75` |
| PackMarket | `0x49bB20669eFd2e83Cc9bdDaD8A65461D1E111e7B` |
| OutfitZone | `0xe4ddfdb59867daa7ac64b56ebc6dac7dff655c58` |

zChain's own contracts are listed in the [zChain whitepaper](zchain/whitepaper.md#id-10.-check-it-yourself).

## Lockz

| Contract | Chain | Address |
|---|---|---|
| Lockz factory | Arbitrum | `0x492ECCaD3FA51d0B0725A25F0DD8d26535d61455` |
| Token lock template | Arbitrum | `0x91A50ef7C88e0deC5B7e6e998F76d1eea5fAd1bC` |
| Position lock template | Arbitrum | `0xA675C7c45dfE293b2611C6E408f1B10b21b6FBfC` |
| Lockz factory | Base | `0xFbb438B8a4a71974F1177c9c07EAB1e9dFB2cC48` |
| Token lock template | Base | `0xC60293093264E328881413994b1f8209163dD8A9` |
| Position lock template | Base | `0xeB98d08f54754cB73e9381E78Bd829687fD4B5Fc` |
| Lockz factory | Robinhood Chain | `0x93422F7443213F5551EB09475F50a1138c565891` |
| Token lock template | Robinhood Chain | `0x7Be4016a97344197314963Ce94885B91eB3A27Fb` |
| Position lock template | Robinhood Chain | `0x6aE9346F2Cb848d23532F860D3cDabe1E77B1964` |
| Lockz factory | Ethereum | `0x0FB14BA4D504d87422BdF0DAd1e00743d995a7fe` |
| Token lock template | Ethereum | `0x317E4196cD7db5924ce13B2E15c10899935D8c6c` |
| Position lock template | Ethereum | `0x108c065aC39C956683Ea59a75aabAF184d20506D` |
| Lockz factory | Avalanche | `0xB435440Cc5830ecF3B1180c0662db2aCe6e5407F` |
| Token lock template | Avalanche | `0x2daf70e26dF6515e0e446753e82eFd4B988F4f85` |
| Position lock template | Avalanche | `0x6B5271f212618E0ed954055AbD40eFAf24682515` |

### SDM locks

Every SDM lock releases to the chain's Safe.

| Lock | Chain | Unlocks | Address |
|---|---|---|---|
| 100,000,000 SDM | Arbitrum | December 11, 2027 | `0x561CC31d3866DAc9598ae189d767eeC2c4bCD03b` |
| 400,000,000 SDM | Arbitrum | June 11, 2027 | `0x9c79F105A60991F2C19149DEc1E74736eb01A58C` |
| 400,000,000 SDM | Arbitrum | December 11, 2027 | `0xCc578e8313164DCfe1d78858368A2e50cD5aF741` |
| 822,000,000 SDM | Arbitrum | Released continuously from December 11, 2027 to December 11, 2029 | `0xD76A224b079C7f8FAb15A1B05dD34d019FDA1564` |
| SDM launch pool (Uniswap v4) | Arbitrum | December 11, 2027 | `0x8413FD3a00aE6855CD1E8eCB4CC5b84598f709b5` |
| SDM launch pool (Aerodrome) | Base | December 11, 2027 | `0x9EBa698C74678d597f2A14efcf10813df42303b6` |
| SDM pool (Uniswap v4) | Ethereum | December 11, 2027 | `0x4d2bcdE21A0745126a47a5a3105f60202d4Eb99a` |
| SDM pool (Uniswap v4) | Avalanche | December 11, 2027 | `0x63186704AFE298B01F8FC03a68eA5Ff480b3c6E3` |
| SDM launch pool (Uniswap v4) | Robinhood Chain | December 11, 2027 | `0xA4fA36a5a4BB037a2065Da539426039105827EDe` |

## Team Desk

| Contract | Chain | Address |
|---|---|---|
| Treasury swapper (USDC to USDG for payouts) | Arbitrum | `0x42569Bf0B1D09FCd0AD5B8C103Bdf7F56BDed6DF` |
| Payout dollar: Global Dollar (USDG) | Arbitrum | `0x004B506865409877C9fA29bfb1ebA929984B9bbC` |
| Payout dollar: USDG | Robinhood Chain | `0x5fc5360D0400a0Fd4f2af552ADD042D716F1d168` |
| Payout dollar: USDC | Base | `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` |

## Bonds

Each bond is a ShadowBond contract that issues bond NFTs over one yield source.

| Bond | Chain | Address |
|---|---|---|
| Aave Bond | Arbitrum | `0xf5684dcCed1192aaD97E20eFc4952c40909429BD` |
| Fluid Bond | Arbitrum | `0x8C46BF48D2B073318Cd331d84A1991b46451ECBf` |
| Savings Bond | Arbitrum | `0xd2F63C8ce8c368E771FEC8aCDf5F9C3a82F6525C` |
| GMX USDG Bond | Arbitrum | `0xF58c21729397268cFc4308652521ab139885fb34` |
| GMX ETH Bond | Arbitrum | `0xaa0Fb7De8a0f199fb7c4B3d420C531d7918CF0b2` |
| HLP Bond | HyperEVM | `0xB6f3aAe8aEeE63E516a20C818b1795E2518BfBf4` |
| Gauntlet Bond (sGAUNT) | Base | `0xDB5d2b81d1fEa036b1c443053690381B634aA23C` |

### Bonds for projects

A project sells some of its own token through a bond; see [Bonds for projects](guides/bonds-for-projects.md). Each bond is a copy of the bond code, opened by the factory.

| Contract | Chain | Address |
|---|---|---|
| Bond factory | Arbitrum | `0xcB8FB9B550B5D68f3273A0B854Dc5D9A01564331` |
| Bond code | Arbitrum | `0x751813fc8C110328a68fb6e89BD3E2cd5DB13C3A` |
| First bond factory (the SDM bond's) | Arbitrum | `0x27b55bf37A428cc44e31Ff9D14D86dED015C1c09` |
| First bond code | Arbitrum | `0x9e1cCCe0eaa60Ae3589D77D08E4A9b4318d86a64` |
| SDM bond | Arbitrum | `0xf5E6B438128fde95749664e63598B30235298687` |

## Infrastructure

| Contract | Chain | Address |
|---|---|---|
| ShadowZapper | Base | `0x39d3A53b43E4F24fFD7Bd225Dc38641Dc63b5928` |
| ShadowZapper | Arbitrum | `0xD002e22c2875A814eEC4A966Ad2794A3CfB558b9` |
| ShadowZapper | Robinhood Chain | `0x1a6dC60CD7e71C80717cFa8644aE0f05A2F938bE` |
| ShadowZapperV2 (deposits) | Base | `0xe7488c137D2c9E565Dba77f11Ba5A570793AA52e` |
| ShadowZapperV2 (deposits) | Arbitrum | `0xC73E6d8ca1c15eeD0736768f237C5f4bf200DA39` |
| ShadowZapperV2 (deposits) | Robinhood Chain | `0xf139266288c99468DB45601B45e025992ff1f3b2` |
| ShadowOracle | Base | `0x92C562ca63298d56ebd7e62652C53c6487D6b9b8` |
| ShadowOracle | Arbitrum | `0x35267De02649F20d3455878919Ab36417eA5EF57` |
| ShadowOracle | Robinhood Chain | `0x35fDcbea25f0fBed3d331697D361C59a7401Ba28` |
| ShadowBasketFactory | Base | `0x2e537E5Ba83ac92B941A5b827f15436009c369eD` |
| ShadowBasketFactory | Arbitrum | `0xb3f442B8ca0De5e7FEDA29b8B69297372711069E` |
| ShadowBasketFactory | Robinhood Chain | `0xBf6eD4F05dB9B535f5460bd49d8E762610de7664` |
| ShadowRatchetMarks | Arbitrum | `0x7EFe68b08d0D32AA58604F2365d16f38Fd6F76b5` |
| ShadowRatchetMarks | Base | `0xa20391ba380141181681db9999D67199Cd2eF313` |
| ShadowRebalanceReceiver (CRE) | Arbitrum | `0x0a190a2A874A72011844BcFce4F6492204343209` |
| ShadowRebalanceReceiver (CRE) | Base | `0x09d21F24Ba61328696E6071BcFEc4CE6847F38B6` |
| Rebalance guard | Robinhood Chain | `0x80C1ADb9dfA64a941DedE4E686Cb8799eE16fC5e` |
| Rebalance guard | Base | `0x1eC75629316b08f19F2c48569Af160753370c251` |
| Fee contract | Base | `0xa915cB676a5E46757b5B2c90b532828636efda2D` |
| Fee contract | Arbitrum | `0x99333EF0cD07671990f7e56032A41E4494a077B2` |
| Fee contract | Robinhood Chain | `0x8ee18C53a0607842aC40A2B9627D5A35ca578749` |
| Safe (admin) | Base | `0xA7A09aF8a58E248a33a7f43deC7f1983ba82921E` |
| Safe (admin) | Arbitrum | `0x18b2b2ce7d05Bfe0883Ff874ba0C536A89D07363` |
| Safe (admin) | Robinhood Chain | `0x6A9edB61177cD3fEc4D7Ff4FA096527C6f168f35` |
| Safe (admin) | HyperEVM | `0x6052C6559eD5e5CbE74Ac0D42205Ad4A1CFBEd43` |
| Keeper and auction filler wallet | all | `0x9572e9aD3f84eABcCb2346B070FCDC11a12E0489` |
| Vault keeper wallet (GLV, HLP) | Arbitrum, HyperEVM | `0x40D1A10509819dB0581200f3DD98bEA894EB7662` |

## Stable sleeves

| Vault | Chain | Address |
|---|---|---|
| Gauntlet USDC Prime (gtUSDCp) | Base | `0xeE8F4eC5672F09119b96Ab6fB59C27E1b7e44b61` |
| Steakhouse High Yield USDC (bbqUSDC) | Base | `0xBEEFA7B88064FeEF0cEe02AAeBBd95D30df3878F` |
| Steakhouse High Yield USDC (bbqUSDC) | Arbitrum | `0x5c0C306Aaa9F877de636f4d5822cA9F2E81563BA` |
