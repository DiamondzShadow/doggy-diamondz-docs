---
description: How zChain records creative work, who owns it and who gets paid, and how the chain runs.
icon: diamond
cover: ../.gitbook/assets/cover-zchain.png
coverY: 0
---

# zChain whitepaper

{% hint style="info" %}
zChain runs on Avalanche's Fuji test network. Coins on it have no value, and contract addresses can be replaced. Figures and addresses here were read from the chain on December 28, 2026.
{% endhint %}

## 1. What zChain is

zChain is our own blockchain, built as an Avalanche L1, for film, music and games. Its first block was made on December 23, 2026.

A song, a film or a game passes through many hands before it earns. The beat is leased, the writers agree on shares, the recording gets finished, somebody registers it, and somebody else sells it. Each step has its own paperwork, usually in an inbox. zChain puts those steps on one record that belongs to the people who made the work.

Three rules shape everything on it:

1. **The artist owns the master.** Platform fees come from services: a beat sale, a studio, a market. No contract takes a share of a master.
2. **A missing signature never blocks a release.** If somebody hasn't accepted their share, their money waits for them and the song comes out anyway.
3. **Private things stay private.** Audio, contracts, legal names and member numbers stay off the chain. The chain holds fingerprints of them: short codes that match one exact file and reveal nothing about it. Titles, links, label names, prices, split percentages and the registration codes an artist types in are public.

## 2. Why a chain of our own

- **One home.** Music, collectibles and games can use the same identity check, the same dollars and the same market.
- **Low fees we control.** The minimum gas price is 0.01 gwei. On testnet, gas is free from our faucet.
- **Our own rules for validators.** Who may help run the chain, and how fast that group grows, is set in a contract anyone can read.
- **A direct line to Avalanche.** Messages and tokens move between zChain and Avalanche's Fuji C-Chain through Avalanche's own interchain contracts.

## 3. A song from beat to payday

### The beat

A producer posts a beat and writes their own deals: which files are included, how far the license goes, how long it lasts and what it costs. Buying a deal gives the artist a numbered **disk**, an NFT that is the license.

- Using a leased disk on a song locks it to that song for good. A whole-beat disk can be used on many songs.
- A deal can't be edited once it is published. The producer retires it and publishes another.
- Buying a whole beat needs the producer's signature on the same contract, because a copyright only changes hands in a signed writing.
- An unused lease can be resold, and the producer gets 10% of the resale.
- The platform fee is 10% of a sale or lease, which is also the most the contract allows.

### The song

An artist starts a label in one step and opens a **song file** under it. The file keeps the beat's disk, the demo, the final recording, the shares, the release and the registrations together.

### The splits

Recording money and songwriting money are two separate splits, and the artist keeps what is left of each.

- Up to 20 people can be added to a song, besides the artist and the producer. An artist can add someone with an invite link before that person has a wallet.
- Once a person accepts, their share can't be cut unless they take their yes back.
- Money for a person who hasn't accepted is held for them. Two years after release, the artist can announce a replacement; the missing person then has 90 days to answer, and one accept stops the change.
- If a beat turns out to be stolen, an arbiter can move the producer's share to its real owner. Nobody else's share changes.

### The papers

**Song papers** record that a song's registration form was filled in, that everyone listed agreed to the shares on it, and at which offices a checker found it: BMI, ASCAP, The MLC, SoundExchange and Luminate. When the people, the shares or the recording change, the old papers stop counting until new ones are filed.

A checker's mark says an office's public record matched on a given day. It is not a ruling on who owns a song, and it does not replace registering a copyright.

### The shares

An owner can also sell shares of a finished record. In our demo, a record is split into 1,000 shares and each royalty payment divides by share. The artist, the papers and the money in the demo are made up: [solidara.live/demo/midnight-tapes](https://solidara.live/demo/midnight-tapes).

## 4. What runs on it today

| Product | What it does | Status |
|---|---|---|
| [Vocal Studio](https://vocals.diamondz.one) | Record over a beat, tune, mix, agree splits, save the finished song or the whole session to zChain | Open; records go to testnet |
| Beat store | Post a beat, write deals, lease or buy as a disk | Test site, sample beats, play money |
| Get it registered | Song papers and office checks | Test site |
| [Music shares](https://solidara.live/demo/midnight-tapes) | Buy shares of a record and collect royalties | Demo with a made-up record |
| [The Pack](https://pack.diamondz.one/kennel) | NFT dogs that own their clothes | Rehearsed on zChain; open on Base with real money |
| [Dressed-dog market](https://market-test.diamondz.one) | Sell a dog with everything he is wearing | Test site on zChain |
| [Tester rewards](https://diamondz.one/cut/rewards/) | Test SDM for people who try the network | First list on December 30, 2026 |

The Vocal Studio is built on openDAW, an open-source studio, and its source is offered under the same license.

## 5. Connected to Avalanche

- **Dollars.** Test USDC moves between Fuji and zChain through Avalanche's Interchain Token Transfer. The original stays locked on Fuji while its copy is used on zChain. A test version of SDM uses the same route.
- **Prices.** A job of ours publishes Chainlink prices from Fuji to zChain through Avalanche's Interchain Messaging, checking hourly. AVAX comes from Chainlink's Fuji feed. Gold and silver are copied by us from Chainlink's feeds on Avalanche mainnet, so those two also depend on our copy being right.
- **Identity.** A check is recorded once on Fuji and its owner chooses to share it to zChain, where any contract can ask whether a wallet has it. A token can be limited to verified holders. The checks are done by Didit; the chain holds the result, never the documents.

We run the relayer that carries these messages.

## 6. Who runs the chain

zChain has one validator today, and it is ours. If that machine stops, the chain stops; if we were dishonest, nobody could outvote us. That is fine for a test network and not for real value.

Opening it up works like this:

- A **staking gate** sits between applicants and Avalanche's validator manager. We approve each operator and machine, one can join per day, and outside validators together are capped at 20% of the voting power, the most the contract allows.
- Applicants stake test SDM. In our full rehearsal on Fuji, a validator joined, we removed it, and it got its whole stake back. A validator leaving on its own with a reward is still to be tested.
- A new validator starts at about 2% of the voting power. The [setup guide](https://diamondz.one/build/validator/) takes about an hour, most of it waiting.

The cap protects the network while it is small. It also means our own node keeps control for as long as this gate is in place, so zChain is not decentralized yet.

## 7. Coins and fees

- **ZCHN** pays for gas on zChain. It is a test coin with no value.
- **SDM** is the Diamondz ecosystem's token on public chains. On the test network, a test copy with no value is used for staking and rewards. SDM is described on the [SDM token sheet](../sdm-token.md).

| What | Fee | Where |
|---|---|---|
| Selling or leasing a beat | 10%, paid by the producer from the price | Beat contract, testnet |
| Reselling an unused lease | 10% to the producer | Beat contract, testnet |
| Bridging test tokens | None from us; gas only | Bridge contracts, testnet |

## 8. Before mainnet

These come first, in this order:

1. Validators run by people outside our team.
2. An outside review of the staking contracts, published in full.
3. Contract control moved from a single key to a Safe multisig.
4. A recovery plan for the chain, tested from a cold start.
5. A first project on zChain that isn't ours.

We will set a mainnet date after those are done.

## 9. Risks

- **One operator.** Section 6 describes what depends on us today.
- **Test network.** Fuji and zChain can be reset, and records on them can be lost. Keep your own copies of songs and contracts.
- **Contracts.** The zChain contracts were reviewed in-house. None has had an external audit. One key of ours administers them on testnet.
- **Claims are claims.** A song file proves that a wallet saved a certain file at a certain time and that certain wallets agreed. It does not prove who wrote the song.
- **Wallets and people.** One person can make several wallets. Matching names to people is a checker's job, done off the chain.

## 10. Check it yourself

| | |
|---|---|
| Chain ID | 878317 |
| RPC | `https://rpc.diamondz.one` |
| Explorer | [explorer.diamondz.one](https://explorer.diamondz.one) |
| Building guide | [diamondz.one/build](https://diamondz.one/build/) |

On zChain:

| Contract | Address |
|---|---|
| Beats and disks (`BeatDisks`) | `0xc30afd49ccdfc9d6b43a77c60ec88b6def5a044c` |
| Song files, Vocal Studio (`SongFiles`) | `0x9e21c60a9c37e0a8e0479747becdc07318fb6389` |
| Song papers (`SongPapers`) | `0xc62e018f9ed26dc287123ddd94357ab230922ed8` |
| Saved songs and sessions (`MasterTapes`) | `0x8f967a426009368ab6759f162d1fe4728c90e313` |
| Music shares demo, record 1: shares | `0x51789fcd2b0730476211f9be0c64e243d1f2ff8f` |
| Music shares demo, record 1: royalties (`RoyaltySplit`) | `0x842a27037f4263e862290a540b2dff8fccc99f8e` |
| Music shares demo, record 2: shares | `0xf26d24dd2443c5914bad5461c65ebe0c133ac2b6` |
| Music shares demo, record 2: royalties (`RoyaltySplit`) | `0x14fd236a716f1cdba57e295e7c8dede9e6a6cbfc` |
| Prices (`PriceFeedConsumer`) | `0x4bAd7c7257016f0b94144775f53C5BdF97219ED0` |
| Identity check (`IdentityGate`) | `0xf2c311b13C671F16c2d8C0c94a546c2e58798b81` |
| Test USDC (`ERC20TokenRemote`) | `0x0271468f8c1a09c88f517c13eeee38d6be7aedc5` |
| Test SDM (`ERC20TokenRemote`) | `0x0f70821f135fbf1FC0157F0ab9edb4Af041324ac` |

On Avalanche Fuji C-Chain:

| Contract | Address |
|---|---|
| Staking gate | `0x60B15d2470D463C6409ea350C9d7CFaC9DDE7828` |
| Validator manager | `0x2bec67eead9cb9f7e048d411644e727e6db082be` |
| Test USDC bridge home | `0x92A94f251C332A6A6278e55167cb92a4aCF6bAc1` |
| Test SDM bridge home | `0x1D81210520198cD2d7bd602661aa127Edb33D2c6` |
| Identity hub | `0x56C59acD10e6A34f9C82a9F6d94fd0BcE9f254E7` |
| Price publisher | `0x55c18e16995D2590d514aE9C4982C975c7F3173b` |

You can read the checked source of the contracts named in the first table on the explorer.

{% hint style="info" %}
Nothing in this paper is investment advice or an offer of securities.
{% endhint %}
