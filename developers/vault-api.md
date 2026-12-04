---
description: Live basket data, wallet positions and token safety checks, over plain HTTPS.
icon: code
---

# Vault API

The Doggy Diamondz Vault API gives you the same live data the vault site runs on: what every basket holds and what it is worth, what a wallet owns across the baskets, and whether a token is safe to touch. Every figure is read from chain when you ask for it, priced by the baskets' Chainlink oracles, and cached for at most 30 seconds.

The API is read-only. It never asks for a wallet, a signature or a transaction.

## Base URL

```
https://launchpad-api.diamondz.one/v1
```

Every response is JSON. The machine-readable description of the whole API is at [`/v1/openapi.json`](https://launchpad-api.diamondz.one/v1/openapi.json) (OpenAPI 3.1), ready for code generators and API clients.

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
      "url": "https://bridge.diamondz.one/baskets/G1",
      "tvlUsd": 10.53,
      "sharePriceUsd": 0.9795,
      "sinceLaunchPct": -2.05,
      "totalShares": "10754560297545396117",
      "holdings": [
        {
          "token": "0xbeeFf72B77e7584a450E887125F25E8D8819016a",
          "symbol": "bbqUSDG",
          "decimals": 18,
          "amount": "8600701859402020944",
          "valueUsd": 8.64,
          "weightPct": 82.02,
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
| `sinceLaunchPct` | The share price's change since launch, in percent |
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
      "address": "0x321FDfacFBc8a3391BEb5b90C3F7c6b8585f9192",
      "shares": "8948806797989168976",
      "valueUsd": 8.15,
      "costUsd": 9.32,
      "earnedUsd": -1.17,
      "earnedPct": -12.57,
      "userMade": false
    }
  ],
  "incomplete": []
}
```

`costUsd` and `earnedUsd` at the top are totals, filled in when the cost of every position is known. `userMade` marks a basket someone built with the basket maker on Base. `incomplete` lists any basket whose chain read failed on this request; ask again to fill it in.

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

## Errors

Errors share one shape:

```json
{ "error": { "code": "not_found", "message": "No basket with id NOPE. See /v1/baskets for the list." } }
```

| Status | `code` | When |
|---|---|---|
| 400 | `bad_address`, `bad_chain` | An address or chain id is malformed |
| 401 | `invalid_key` | The `X-API-Key` is not a valid key |
| 404 | `not_found` | No such basket or endpoint |
| 429 | `rate_limited` | Over the limit; wait `Retry-After` seconds |
| 502 | `chain_unavailable`, `check_unavailable` | A chain read failed; try again shortly |

## Try it

Send a live request to any endpoint from this page.

{% openapi-operation spec="doggy-diamondz-vault-api" path="/v1/baskets" method="get" %}
[OpenAPI doggy-diamondz-vault-api](https://launchpad-api.diamondz.one/v1/openapi.json)
{% endopenapi-operation %}

{% openapi-operation spec="doggy-diamondz-vault-api" path="/v1/baskets/{id}" method="get" %}
[OpenAPI doggy-diamondz-vault-api](https://launchpad-api.diamondz.one/v1/openapi.json)
{% endopenapi-operation %}

{% openapi-operation spec="doggy-diamondz-vault-api" path="/v1/wallets/{address}/positions" method="get" %}
[OpenAPI doggy-diamondz-vault-api](https://launchpad-api.diamondz.one/v1/openapi.json)
{% endopenapi-operation %}

{% openapi-operation spec="doggy-diamondz-vault-api" path="/v1/tokens/{chainId}/{address}/check" method="get" %}
[OpenAPI doggy-diamondz-vault-api](https://launchpad-api.diamondz.one/v1/openapi.json)
{% endopenapi-operation %}

## Versions

Everything here lives under `/v1`. Within a version, fields are only ever added. A field is never renamed or removed without a new version.
