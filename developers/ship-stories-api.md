---
description: Turn what shipped in a GitHub repo into an article, release notes, posts for any channel and ads in any size, each with a signed review receipt.
icon: newspaper
---

# Ship Stories API

Ship Stories reads what a team actually shipped (the release, the pull requests merged for it, the commit messages, the top of the README and changelog) and writes it up for the people who use the product: a long-form article, plain-English release notes, and posts for LinkedIn, X, Instagram and any other channel you describe. It then sets the story in print-quality ad templates at whatever size each platform wants.

Every story comes with a **review receipt**: a signed record of the sources it was written from, the model that wrote it, a fingerprint of every field, and the people who approved it. Every image carries machine-readable "made with AI" metadata.

## Base URL

```
https://studio-api.diamondz.one/social-portal/v1
```

Every response is JSON, except the receipt public key (PEM).

## Keys and plans

Send your key on every request:

```
Authorization: Bearer ssk_live_...
```

| Plan | Price | Stories a month | Ad packs a month | Requests a minute |
|---|---|---|---|---|
| Starter | [$99/month](https://buy.stripe.com/aFaeVc5O2aCrcdZ6OH5Rm0o) | 300 | 300 | 30 |
| Agency | [$299/month](https://buy.stripe.com/3cI9AS1xMfWL1zl1un5Rm0p) | 1,200 | 1,200 | 60 |

Checkout emails your key right away. It appears only in that email; we keep a fingerprint of it, never the key itself. Canceling the plan switches the key off. Months reset on the first of the month (UTC). A story or ad pack that fails is not counted.

`GET /v1/usage` shows where you stand this month.

## Quick start

```bash
# 1. Ask for a story
curl -X POST https://studio-api.diamondz.one/social-portal/v1/stories \
  -H "Authorization: Bearer $SHIP_KEY" -H "Content-Type: application/json" \
  -d '{
    "repo": "your-org/your-repo",
    "brand": { "name": "Acme", "facts": "Acme makes billing software for clinics.", "website": "acme.com", "tone": ["Engaging"] },
    "channels": [{ "name": "Bluesky", "maxChars": 300, "links": true, "hashtags": false }]
  }'
# -> 202 { "id": "sty_...", "status": "writing", "poll": ".../v1/stories/sty_..." }

# 2. Poll until it's done (usually 30 to 60 seconds)
curl https://studio-api.diamondz.one/social-portal/v1/stories/sty_... -H "Authorization: Bearer $SHIP_KEY"

# 3. Make ads from it
curl -X POST https://studio-api.diamondz.one/social-portal/v1/ads \
  -H "Authorization: Bearer $SHIP_KEY" -H "Content-Type: application/json" \
  -d '{ "template": "movie", "story": "sty_...", "sizes": ["portrait", "pinterest", "youtube-thumbnail"] }'

# 4. Record who approved it
curl -X POST https://studio-api.diamondz.one/social-portal/v1/stories/sty_.../approve \
  -H "Authorization: Bearer $SHIP_KEY" -H "Content-Type: application/json" \
  -d '{ "name": "Jane Rivera", "email": "jane@acme.com", "note": "Checked against the release" }'
```

## Stories

### `POST /v1/stories`

Starts a story and answers `202` with its id. Writing runs in the background; poll `GET /v1/stories/{id}`.

| Field | Required | What it is |
|---|---|---|
| `repo` | yes | A public GitHub repo: `owner/name` or its github.com URL. |
| `mode` | | `release` (default): the latest release and what went into it. `recent`: the last 30 days of merged work. A repo with no releases is written from recent work. |
| `tag` | | A release tag to write about instead of the latest one. |
| `brand.name` | yes | Who the story is written for. |
| `brand.facts` | | What's true about the brand (up to 3,000 characters). The writer makes no other claims about it. |
| `brand.voice` | | How the brand talks: rhythm, word choice, humor (up to 1,800 characters). |
| `brand.tone` | | Up to two of `Formal`, `Informal`, `Chatty`, `Fun`, `Engaging`, `Teaching`. |
| `brand.rules` | | House rules for the writer (up to 2,000 characters). |
| `brand.website` | | Where posts send readers when there's no release page to link. |
| `platforms` | | Which of `LinkedIn`, `X`, `Instagram` to write. All three by default. |
| `channels` | | Up to 8 more channels, each `{ "name", "maxChars", "links", "hashtags", "notes" }`. Describe any platform by its rules and the writer follows them. |

### `GET /v1/stories/{id}`

While writing: `{ "status": "writing" }`. When finished:

```json
{
  "id": "sty_rPq2FIn7taQ2GEpY",
  "status": "done",
  "story": {
    "title": "...", "hook": "...", "question": "...",
    "article": "# Headline\n\nMarkdown, 700 to 1,200 words ...",
    "releaseNotes": "### New\n- ...\n### Improved\n- ...",
    "linkedin": "...", "x": "...", "instagram": "...",
    "cardHeadline": "...", "cardSubtext": "...",
    "channels": { "Bluesky": "..." },
    "link": "https://github.com/your-org/your-repo/releases/tag/v2.0.0"
  },
  "source": { "repo": "your-org/your-repo", "release": "v2.0.0", "pullRequests": 7, "commits": 23, "briefSha256": "5e7f0c98..." },
  "receipt": { "...": "see Review receipts" }
}
```

If it fails, `status` is `failed` and `error.message` says why in plain words. A failed story isn't counted.

### What the writer reads

Release notes, the titles and descriptions of merged pull requests, commit messages, and the opening of the README and changelog. It never reads source code. Keys, tokens, private keys, passwords and recovery phrases are removed from all of it before the writer sees it. Bot commits (Dependabot, Renovate) are left out.

The writer states only what those sources say and the facts you send. It writes for the people who use the product, translating developer language into what changed for them.

The API writes from public repos. For private repos, use Ship Stories in the [client portal](https://diamondzshadow.info/portal), where the repo owner connects GitHub and gives consent per repo.

## Campaigns

One release has more than one story in it. A campaign tells several of them: each post takes a different **angle** and is set in three acts (setup, conflict, resolution), with a **dial** for how hard the story is told.

| Dial | What you get |
|---|---|
| `1` Subtle | One image. The whole arc in one sentence, quiet type, no labels. |
| `2` Balanced | One image in two beats: what it used to be, and what it is now. |
| `3` Full | A carousel: Act I setup, Act II conflict, Act III resolution, and a closing title card, with a light or thread that runs across every frame edge so the swipe reads as one piece. |

Angles: `user_problem` (what hurt before, what's different now), `safety` (what can no longer go wrong), `how_built` (a choice the team made, and why), `numbers` (counts that appear in the release), `who_for` (one kind of user, one moment in their day), `behind_scenes` (the hard part of building it). Every post in a campaign takes a different one. Facts come only from the release and your brand facts, whatever the dial.

Styles: `movie` (title-sequence type and moving light) and `noir` (case files, an evidence string and stamps).

### `POST /v1/campaigns`

Takes the same `repo`, `mode`, `tag`, `brand` and `platforms` as a story, plus:

| Field | What it is |
|---|---|
| `posts` | 1 to 6 (default 3). |
| `dial` | `"auto"` (default: Full, Balanced, Subtle in turn, so neighboring posts differ), or `1`, `2`, `3` for every post. |
| `style` | `"mix"` (default: alternates), `"movie"` or `"noir"`. |
| `size` | A square, portrait or tall size: `portrait` (default), `square`, `story`, or `{ "w", "h" }`. |
| `format` | `jpg` (default) or `png`. |
| `avoidAngles` | Angles you used recently; the writer picks others when the release allows. |

A campaign of n posts uses n stories and n ad packs. If it fails, none are counted.

### `GET /v1/campaigns/{id}`

When finished, each post has its `angle`, `dial`, `style`, the `story` (titles and lines for every act and dial setting), platform `copy` (LinkedIn, X, Instagram) and `images` (one, or four for a Full carousel), plus a receipt that signs every field, every caption and every image. Approve a campaign the same way as a story, at `POST /v1/campaigns/{id}/approve`.

## Ads

### `POST /v1/ads`

Sets copy in one of our templates at up to 6 sizes per request. One request is one ad pack.

| Field | What it is |
|---|---|
| `template` | A template id (below). |
| `story` | A finished story id: its card headline, subtext, hook, brand and link fill the ad. |
| `copy` | Or your own words: `kicker`, `headline` (required), `deck`, `body`, `signoff`, `url`, `issue`. With `story`, these override single fields. |
| `sizes` | Preset names or `{ "w": 1600, "h": 900 }`. Default `["square"]`. |
| `format` | `jpg` (default) or `png`. |
| `palette` | A palette name, or your own colors: `{ "bg", "ink", "accent", "pop", "soft" }` as hex values. Each template has its own default. |
| `art` | Optional image for templates with an art slot, as a `data:image/...;base64,` URL (under 3 MB). |

The answer lists each file with its size, the layout used, its URL, and `fits`: whether all the text fit inside the layout once the type was sized. `false` means some was cut off; shorten that copy.

### Templates

`GET /v1/ads/templates` lists them.

- **Editorial:** `long-copy`, `manifesto`, `spread`, `pull-quote`
- **Classic print:** `fact-sheet`, `think-small`, `red-box`
- **Genre:** `movie`, `wanted`, `graffiti`, `noir`, `horror`, `neon`, `blackletter`, `diner`, `arcade`, `scifi`, `deco`, `comic`, `metal`, `stencil`, `carnival`
- **Showcase:** `showcase-device`, `showcase-gallery`

### Sizes

`GET /v1/ads/sizes` lists the presets.

| Name | Pixels | For |
|---|---|---|
| `square` | 1080 × 1080 | 1:1 feed |
| `portrait` | 1080 × 1350 | 4:5 Instagram, Threads |
| `story` | 1080 × 1920 | 9:16 Stories, Reels, TikTok, Shorts |
| `wide` | 1200 × 628 | 1.91:1 LinkedIn, X, Facebook links |
| `pinterest` | 1000 × 1500 | 2:3 Pinterest pin |
| `youtube-thumbnail` | 1280 × 720 | 16:9 YouTube thumbnail |
| `bluesky` | 1200 × 675 | 16:9 Bluesky, X image |
| `og-image` | 1200 × 630 | Link previews (Open Graph) |
| `reddit` | 1200 × 900 | 4:3 Reddit image |
| `tiktok-cover` | 1080 × 1920 | 9:16 TikTok cover |
| `display-336x280` | 672 × 560 | 336 × 280 display ad at 2x |
| `display-300x600` | 600 × 1200 | 300 × 600 display ad at 2x |
| `print-letter` | 2550 × 3300 | US Letter at 300 dpi |
| `print-a4` | 2480 × 3508 | A4 at 300 dpi |

Any other size works as `{ "w", "h" }`: 400 to 4,000 pixels a side, with a width-to-height ratio from 1:2.2 to 2.2:1. Each size is set in the layout that suits its shape, and the type is fitted to it.

### AI marking

Every image carries XMP metadata with the IPTC Digital Source Type `compositeWithTrainedAlgorithmicMedia` (a designed layout with AI-written text), plus the story id when the ad was made from a story. Tools and platforms that read IPTC or XMP see that it was made with AI. This is the machine-readable marking the EU AI Act asks of AI providers (Article 50(2)).

## Review receipts

Each finished story has a receipt. It records:

- `source`: the repo, release, number of pull requests and commits, and a SHA-256 of the exact brief the writer read
- `model`: which model wrote it
- `outputs`: a SHA-256 of every field in `story`
- `approvals`: who approved it, when, and their note
- `signature`: Ed25519 over the canonical JSON of everything else (keys sorted at every level)

Changing any field of the story, or any approval, breaks the signature.

### `POST /v1/stories/{id}/approve`

Records the person or company taking editorial responsibility: `{ "name" (required), "email", "note" }`. The receipt is signed again with the approval in it. A story can carry up to 20 approvals.

Under the EU AI Act, AI-written text published to inform the public needs an AI label unless a person reviewed it and someone takes editorial responsibility (Article 50(4)). The approval record is that evidence, signed.

### Checking a receipt

`POST /v1/receipts/verify` with `{ "receipt": { ... } }` answers `{ "valid": true }` or `false`. No key needed.

To check one yourself, get the public key from `GET /v1/receipts/key` and verify the signature over the canonical JSON:

```js
import crypto from "node:crypto";

const canonical = (v) => Array.isArray(v) ? `[${v.map(canonical).join(",")}]`
  : v && typeof v === "object" ? `{${Object.keys(v).sort().map((k) => `${JSON.stringify(k)}:${canonical(v[k])}`).join(",")}}`
  : JSON.stringify(v);

const pem = await (await fetch("https://studio-api.diamondz.one/social-portal/v1/receipts/key")).text();
const { signature, ...body } = receipt;
const ok = crypto.verify(null, Buffer.from(canonical(body)), crypto.createPublicKey(pem), Buffer.from(signature, "base64url"));
```

To confirm a field you're about to publish matches the receipt, compare its SHA-256 with `receipt.outputs[field]`.

## Errors

Errors are JSON: `{ "error": { "code", "message" } }`.

| Status | Code | Meaning |
|---|---|---|
| 400 | `bad_repo`, `bad_brand`, `bad_template`, `bad_size`, `bad_copy`, `too_many_sizes`, `bad_approver`, `bad_posts`, `bad_style`, `bad_dial`, `bad_request` | The request needs fixing; the message says how. |
| 401 | `unauthorized` | Missing or unknown key. |
| 402 | `limit_reached` | This month's stories or ad packs are used up. |
| 404 | `not_found` | No such story or campaign on this key, or no such endpoint. |
| 413 | `bad_request` | The request body is over 4 MB. |
| 409 | `not_ready`, `too_many` | The story isn't finished yet, or already has 20 approvals. |
| 429 | `rate_limited` | Too many requests this minute; see `Retry-After`. |
| 500 | `server_error` | Something broke on our side. Try again. |

## Support

Questions or a key that needs replacing: reply to your key email or write to development@diamondzshadow.com.
