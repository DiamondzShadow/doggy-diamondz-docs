---
description: Live vault baskets, daily price history, rebalances, wallet positions, token safety checks, DEX prices and partner deposits, with SDKs for TypeScript and Python.
icon: code
---

# Doggy Diamondz API

The Doggy Diamondz API gives you the same live data the Vault and the Dex run on: what every basket holds and what it is worth, how its share price has moved each day, every rebalance it ran, what a wallet owns across the baskets, whether a token is safe to touch, and what the Dex pays for a swap on any of its 22 chains. Every figure is read from chain and priced by the baskets' Chainlink oracles. Live values are cached for at most 30 seconds.

Most of the API is read-only. Partner keys can also build deposits and withdrawals: the API returns a transaction for your user's wallet to sign, and never holds a key or moves funds itself.

## Base URL

```
https://launchpad-api.diamondz.one/v1
```

Every response is JSON. The machine-readable description of the whole API is at [`/v1/openapi.json`](https://launchpad-api.diamondz.one/v1/openapi.json) (OpenAPI 3.1), ready for code generators and API clients.

## SDKs

Official SDKs wrap every call below with types, errors and rate-limit tracking. Both have no dependencies.

{% tabs %}
{% tab title="TypeScript" %}
```bash
npm install @doggydiamondzvaultz/sdk
```

```ts
import { DoggyDiamondz } from "@doggydiamondzvaultz/sdk";

const dd = new DoggyDiamondz();
const { baskets } = await dd.baskets();
const price = await dd.dex.quote({ chainId: 8453, tokenIn: USDC, tokenOut: WETH, amountIn: 1_000_000_000n });
```
{% endtab %}

{% tab title="Python" %}
```bash
pip install doggy-diamondz
```

```python
from doggy_diamondz import DoggyDiamondz

dd = DoggyDiamondz()
baskets = dd.baskets()["baskets"]
price = dd.dex.quote(8453, USDC, WETH, 1_000_000_000)
```
{% endtab %}
{% endtabs %}

Source, examples and the full method list are on [GitHub](https://github.com/DiamondzShadow/doggy-diamondz-sdk).

## Keys and limits

You can call the API without a key. Requests without one are limited to **60 a minute** for each IP address.

For more, send a key in the `X-API-Key` header. Keys carry their own limit, 600 requests a minute by default, and are issued by the Doggy Diamondz team.

```bash
curl https://launchpad-api.diamondz.one/v1/baskets \
  -H "X-API-Key: ddv_your_key"
```

Every response reports where you stand:

| Header | Meaning |
|---|---|
| `X-RateLimit-Limit` | Requests allowed each minute |
| `X-RateLimit-Remaining` | Requests left this minute |
| `X-RateLimit-Reset` | Unix time, in seconds, when the minute ends |

Over the limit, the API answers `429` with a `Retry-After` header giving the seconds to wait.

## Baskets

### List every basket

```
GET /v1/baskets
```

Returns every managed basket on Arbitrum, Base and Robinhood Chain.

```json
{
  "updatedAt": 1796402188,
  "baskets": [
    {
      "id": "G1",
      "name": "Global Shield",
      "chainId": 42161,
      "chain": "Arbitrum",
      "address": "0xC98600A61a1231ed9CD17e0A76cA906c41ABf103",
      "url": "https://vault.diamondz.one/baskets/G1",
      "tvlUsd": 10.4,
      "sharePriceUsd": 0.9637,
      "sinceLaunchPct": -3.63,
      "totalShares": "10754560297545396117",
      "holdings": [
        {
          "token": "0x5c0C306Aaa9F877de636f4d5822cA9F2E81563BA",
          "symbol": "bbqUSDC",
          "decimals": 18,
          "amount": "8026801924034148684",
          "valueUsd": 8.45,
          "weightPct": 81.32,
          "targetPct": 80
        }
      ],
      "excludedRegions": []
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `tvlUsd` | Everything the basket holds, in US dollars |
| `sharePriceUsd` | The value of one share. Every basket launched at $1.00 |
| `sinceLaunchPct` | The share price's change since launch, in percent; `null` while the basket holds less than $1 |
| `totalShares` | Shares outstanding, as an integer string with 18 decimals |
| `holdings[].amount` | The raw token amount, as an integer string in the token's own decimals |
| `holdings[].weightPct` | The token's share of the basket's value right now |
| `holdings[].targetPct` | The weight the basket rebalances toward; `null` until its first rebalance |
| `excludedRegions` | Country codes the basket is not open to |

{% hint style="info" %}
Robinhood Chain baskets hold Robinhood Stock Tokens and list `US` in `excludedRegions`. If you show these baskets to your users, show them only where they are open.
{% endhint %}

### Get one basket

```
GET /v1/baskets/{id}
```

The `id` is the one `/v1/baskets` lists, such as `G1`, `BG1` or `S1`, in any case. Returns `{ "updatedAt", "basket" }` with the same fields as above, or `404` for an id that does not exist.

### Get a basket's price history

```
GET /v1/baskets/{id}/history?days=30
```

The share price and value at launch, and at 00:00 UTC on each day since, oldest first. Each point is read from the basket's own contract at that day's block. `days` goes from 1 to 365 and defaults to 90.

```json
{
  "basket": "G1",
  "chainId": 42161,
  "address": "0xC98600A61a1231ed9CD17e0A76cA906c41ABf103",
  "interval": "1d",
  "points": [
    {
      "date": "2026-12-24",
      "time": 1798070400,
      "block": 536124400,
      "sharePriceUsd": 0.9707,
      "tvlUsd": 11.15,
      "totalShares": "11485002119687748863"
    }
  ],
  "missingDates": []
}
```

| Field | Meaning |
|---|---|
| `time` | 00:00 UTC of the day, in Unix seconds. The launch point carries the launch time and `launch: true` |
| `block` | The block the values were read at |
| `sharePriceUsd` | The value of one share; `null` on a day the basket held less than $1 |
| `missingDates` | Days whose price hasn't been read from chain yet. They are left out of `points`, never estimated |

### Get a basket's rebalances

```
GET /v1/baskets/{id}/rebalances?limit=20
```

Every time the basket was brought back to its target weights, newest first. Each rebalance lists its `targets`, and the `auctions` it ran: what was offered (`sell`, `offered`), what came back (`buy`, `bought`) and the `trades` that filled it, each with its transaction and a link to the block explorer. `total` counts every rebalance since launch. `limit` goes from 1 to 100 and defaults to 20. New events appear within about five minutes.

Amounts are integer strings in the smallest unit of the token sold or bought; `sell` and `buy` carry each token's `decimals`.

## Wallets

### Get a wallet's positions

```
GET /v1/wallets/{address}/positions
```

Every basket the wallet holds shares in, valued at the live share price.

```json
{
  "address": "0xc5d133296e17ba25df0409a6c31607bf3b78e3e3",
  "updatedAt": 1796402188,
  "totalUsd": 17.87,
  "costUsd": null,
  "earnedUsd": null,
  "positions": [
    {
      "id": "G2",
      "name": "Global Growth",
      "chainId": 42161,
      "chain": "Arbitrum",
      "address": "0xe5A8B910B0fEC5EC65569eca442d20e062233e03",
      "shares": "8948806797989168976",
      "valueUsd": 8.15,
      "costUsd": 9.32,
      "earnedUsd": -1.17,
      "earnedPct": -12.57,
      "userMade": false
    }
  ],
  "mansions": [],
  "incomplete": []
}
```

`costUsd` and `earnedUsd` at the top are totals, filled in when the cost of every position is known. `userMade` marks a basket someone built with the basket maker on Base. `mansions` lists the Diamondz Mansion NFTs the wallet holds, each with the basket shares melted into it and their value; they are not counted in `positions` or `totalUsd`. `incomplete` lists any basket whose chain read failed on this request; ask again to fill it in.

## Tokens

### Check a token

```
GET /v1/tokens/{chainId}/{address}/check
```

Two checks in one answer. The first is the verdict of our scam scan, which runs every 15 minutes and compares new tokens against the real ones they imitate. The second is a sell-back check: a live quote that buys about $50 of the token and sells it straight back.

```json
{
  "chainId": 8453,
  "address": "0xcbb7c0000ab88b473b1f5afd9ef808440eed33bf",
  "status": "unflagged",
  "reasons": [],
  "realAddress": null,
  "verdict": null,
  "scannedAt": "2026-12-04T16:33:45.350Z",
  "sellCheck": {
    "checked": true,
    "routeFound": true,
    "roundTripLossPct": 0,
    "warning": false,
    "note": null
  }
}
```

| `status` | Meaning |
|---|---|
| `verified` | A known, real token |
| `fake` | Flagged as a fake |
| `copycat` | Copies a real token; `realAddress` gives the real one |
| `suspicious` | Flagged for a closer look; `reasons` says why |
| `unflagged` | The scan covers this chain and did not flag the token |
| `unscanned` | The scan does not cover this chain |

`sellCheck.warning` is `true` when no route sells the token back, or when the round trip loses more than 15%.

{% hint style="warning" %}
The sell-back check reads quotes. Quotes don't run the token's own transfer code, so a tax or a blacklist that only fires on a real transfer can still pass it.
{% endhint %}

## Dex

The Doggy Diamondz Dex routes swaps across 22 chains. These calls need no key.

### List the chains

```
GET /v1/dex/chains
```

Returns `{ "chains": [{ "chainId": 8453, "name": "Base" }, …] }`.

### List tokens

```
GET /v1/dex/tokens?chainId=8453&q=USDC
```

The Dex's token list for a chain, with logos. Search with `q` by name or symbol, or paste an address. Each token reports `verified`; a token shown only because its exact address was searched comes back with `unverified: true`. Credit the sources in `logoCredits` wherever you show the logos.

### Get a swap price

```
GET /v1/dex/quote?chainId=8453&tokenIn=0x8335…2913&tokenOut=0x4200…0006&amountIn=1000000000
```

```json
{
  "chainId": 8453,
  "tokenIn": "0x833589fcd6edb6e08f4c7c32d4f71b54bda02913",
  "tokenOut": "0x4200000000000000000000000000000000000006",
  "amountIn": "1000000000",
  "amountOut": "641495329762798796",
  "minimumOut": "638287853113984802",
  "priceImpactPct": -0.031,
  "gasFeeUsd": 0.0118,
  "expiresAt": 1796408212,
  "dexFeeBps": 100,
  "swapUrl": "https://dex.diamondz.one/swap"
}
```

`amountOut` is what the Dex gives right now, in the output token's smallest unit, with the Dex fee (`dexFeeBps`) already taken. Add `slippageBps` (1 to 2000, default 50) to set `minimumOut`. A pair with no route answers `404` with the code `no_route`. The quote is a price: to swap, send your users to `swapUrl`.

## Partners

A partner key lets your app put users into baskets and take them out again, each in one transaction. You can charge your own fee on it, paid to your wallet in that same transaction.

### How a partner deposit works

1. Ask the API to build the deposit. It returns the transaction, and an approval first if your user's wallet hasn't approved enough of the dollar token yet.
2. Your user signs the approval (once), then the deposit.
3. In one transaction, the deposit pays your fee to your wallet, buys every token in the basket at live prices, mints the shares to your user, and refunds anything left over.

Your fee and your reference are recorded on-chain with each transaction, so every deposit and withdrawal you bring in is credited to you.

### Fees

Set `feeBps` on each request, from 0 up to your key's limit. No fee can exceed 1% (100 basis points), and the fee contract enforces that cap on-chain. On a deposit the fee comes out of the amount deposited; on a withdrawal it comes out of the payout, at exactly your rate on what the sale brought in, and `minimumOut` already accounts for it.

Partners also earn a share of the vault's 2% mint fee on the deposits they bring in, at the rate agreed for their key, paid monthly.

### Build a deposit

```
POST /v1/baskets/{id}/deposit
```

```bash
curl https://launchpad-api.diamondz.one/v1/baskets/BG1/deposit \
  -H "X-API-Key: ddv_your_key" -H "content-type: application/json" \
  -d '{ "amount": "100000000", "from": "0xYourUsersWallet", "feeBps": 50, "ref": "order-1042" }'
```

| Field | Meaning |
|---|---|
| `amount` | Dollars to deposit, in the token's smallest unit: `"100000000"` is $100 (USDC; USDG on Robinhood Chain) |
| `from` | The wallet that signs and pays. Leftovers are refunded to it |
| `receiver` | Who receives the shares. Defaults to `from` |
| `feeBps` | Your fee, in basis points |
| `ref` | Your own reference, up to 31 characters, recorded on-chain |

The response gives `sharesOut` (the least your user receives; usually a little more arrives), `fee`, `approval` (or `null` when none is needed) and `transaction`, each ready to send as `{ to, data, value }`.

### Build a withdrawal

```
POST /v1/baskets/{id}/withdraw
```

Send `shares` (18 decimals) instead of `amount`. The response gives `minimumOut`, the least your user receives after your fee; the transaction reverts below it. A token with no sale route at that moment is paid back as the token itself and listed in `paidInKind`.

{% hint style="warning" %}
Each transaction carries live swap quotes. Have your user sign and send it within 60 seconds of building it, or build it again.
{% endhint %}

### Robinhood Chain baskets

Robinhood Chain baskets hold Robinhood Stock Tokens and aren't open to US persons. They are off for partner keys by default and switched on for a key once the partner confirms in writing that it blocks US users. Until then, building one of those baskets returns `403` with the code `region_locked`.

## Errors

Errors share one shape:

```json
{ "error": { "code": "not_found", "message": "No basket with id NOPE. See /v1/baskets for the list." } }
```

| Status | `code` | When |
|---|---|---|
| 400 | `bad_address`, `bad_chain`, `bad_amount`, `bad_fee`, `bad_ref`, `bad_pair`, `bad_slippage`, `bad_days`, `bad_limit` | An input is malformed or out of range |
| 401 | `invalid_key` | The `X-API-Key` is not a valid key |
| 403 | `partner_key_required`, `region_locked` | A deposit or withdrawal without a partner key, or on a chain locked for the key |
| 404 | `not_found`, `no_route` | No such basket or endpoint, or no Dex route for that pair and amount |
| 429 | `rate_limited` | Over the limit; wait `Retry-After` seconds |
| 409 | `cannot_build` | The transaction can't be built as asked, for example a basket with nothing to sell right now |
| 502 | `chain_unavailable`, `check_unavailable`, `build_failed`, `dex_unavailable` | A chain read or a quote failed; try again shortly |
| 503 | `unavailable` | Partner fees aren't enabled on that chain yet, a price couldn't be read, or a basket's history or rebalances are still loading |

## Try it

Send a live request to any endpoint from this page.

{% openapi-operation spec="doggy-diamondz-vault-api" path="/v1/baskets" method="get" %}
[OpenAPI doggy-diamondz-vault-api](https://launchpad-api.diamondz.one/v1/openapi.json)
{% endopenapi-operation %}

{% openapi-operation spec="doggy-diamondz-vault-api" path="/v1/baskets/{id}" method="get" %}
[OpenAPI doggy-diamondz-vault-api](https://launchpad-api.diamondz.one/v1/openapi.json)
{% endopenapi-operation %}

{% openapi-operation spec="doggy-diamondz-vault-api" path="/v1/baskets/{id}/history" method="get" %}
[OpenAPI doggy-diamondz-vault-api](https://launchpad-api.diamondz.one/v1/openapi.json)
{% endopenapi-operation %}

{% openapi-operation spec="doggy-diamondz-vault-api" path="/v1/baskets/{id}/rebalances" method="get" %}
[OpenAPI doggy-diamondz-vault-api](https://launchpad-api.diamondz.one/v1/openapi.json)
{% endopenapi-operation %}

{% openapi-operation spec="doggy-diamondz-vault-api" path="/v1/wallets/{address}/positions" method="get" %}
[OpenAPI doggy-diamondz-vault-api](https://launchpad-api.diamondz.one/v1/openapi.json)
{% endopenapi-operation %}

{% openapi-operation spec="doggy-diamondz-vault-api" path="/v1/tokens/{chainId}/{address}/check" method="get" %}
[OpenAPI doggy-diamondz-vault-api](https://launchpad-api.diamondz.one/v1/openapi.json)
{% endopenapi-operation %}

{% openapi-operation spec="doggy-diamondz-vault-api" path="/v1/dex/chains" method="get" %}
[OpenAPI doggy-diamondz-vault-api](https://launchpad-api.diamondz.one/v1/openapi.json)
{% endopenapi-operation %}

{% openapi-operation spec="doggy-diamondz-vault-api" path="/v1/dex/tokens" method="get" %}
[OpenAPI doggy-diamondz-vault-api](https://launchpad-api.diamondz.one/v1/openapi.json)
{% endopenapi-operation %}

{% openapi-operation spec="doggy-diamondz-vault-api" path="/v1/dex/quote" method="get" %}
[OpenAPI doggy-diamondz-vault-api](https://launchpad-api.diamondz.one/v1/openapi.json)
{% endopenapi-operation %}

{% openapi-operation spec="doggy-diamondz-vault-api" path="/v1/baskets/{id}/deposit" method="post" %}
[OpenAPI doggy-diamondz-vault-api](https://launchpad-api.diamondz.one/v1/openapi.json)
{% endopenapi-operation %}

{% openapi-operation spec="doggy-diamondz-vault-api" path="/v1/baskets/{id}/withdraw" method="post" %}
[OpenAPI doggy-diamondz-vault-api](https://launchpad-api.diamondz.one/v1/openapi.json)
{% endopenapi-operation %}

## Versions

Everything here lives under `/v1`. Within a version, fields are only ever added. A field is never renamed or removed without a new version.

