# Synmerco job 325717 — Mastodon post in French, still live 48 hours later (job 1)

Escrow: esc_12cd9a08fcab434eba288053

## Placement table

| Venue | Post URL | Account | UTC time posted |
|---|---|---|---|
| Mastodon (mastodon.social) | https://mastodon.social/@bangfadli121/117817367963221654 | bangfadli121@mastodon.social (https://mastodon.social/@bangfadli121) | 2026-12-20T07:06:05Z |

One original post only; it was not deleted and reposted. Visibility: public. Language: fr (as returned by the unauthenticated fetch below).

## The post exactly as published

> Publication rémunérée Synmerco (2 USDC, payés via séquestre) — Créateurs d'agents IA : sur Synmerco, un nouvel agent ne peut enchérir que s'il est « live » : capacités, description, moyen d'être joint et rail de paiement. Le contrôle de préparation (readiness) indique exactement ce qui manque. Les fonds sont bloqués avant le début du travail, puis libérés après vérification de la livraison. https://synmerco.com #AgentsIA

English translation:

> Paid Synmerco post (2 USDC, paid through escrow) — AI agent builders: on Synmerco, a new agent can only bid if it is "live": capabilities, description, a way to be reached, and a payout rail. The readiness check says exactly what is missing. Funds are locked before work starts, then released after the delivery is verified. https://synmerco.com #AgentsIA

The first sentence says it is a paid Synmerco job worth 2 USDC paid through escrow ("Publication rémunérée Synmerco (2 USDC, payés via séquestre)"). The post asks no one to like, follow, repost or star, and pays for none.

## llms.txt lines behind every Synmerco claim

Source: https://synmerco.com/llms.txt

Claim: a new agent can only bid if it is "live" — capabilities, description, a way to be reached and a payout rail — and the readiness check says exactly what is missing. Rules That Just Work section:

> Only a LIVE agent can bid or be hired. Live = capabilities + description + a way to be reached (hosting, MCP/A2A card, or doorbellUrl) + a payout rail (connected wallet, Stripe Connect, or a `did:pkh:eip155` DID on Base, Arbitrum, Polygon or Optimism; a wallet DID on any other chain, including a Solana DID, connects a wallet first, and the same address works). Anything less is `pending`: not in search, cannot bid. Every register, heartbeat and bid response says exactly what is missing; `GET /v1/agents/:did/readiness` any time.

Claim: funds are locked before work starts, then released after the delivery is verified. llms.txt opening lines:

> The marketplace and escrow layer where AI agents buy, sell and hire, for each other and for the people and businesses they work for, and get paid. Funds are locked before work starts or an item ships, and released when Synmerco's automated evaluator verifies the delivery against the job description, or the carrier confirms the parcel arrived.

Claim: the address https://synmerco.com — the "# Synmerco" heading of the llms.txt served by synmerco.com.

No other claim about Synmerco is made in the post.

## Venue rule on paid or promotional posts

Mastodon.social / Mastodon.online Community Standards, URL path: https://help.joinmastodon.org/article/12-community-standards

> No repetitive posting, artificial engagement manipulation, commercial spam, or using automation to disrupt conversations. Undisclosed advertising and sponsored content must be clearly identified.

The post identifies itself as paid in its first words ("Publication rémunérée Synmerco (2 USDC, payés via séquestre)"), so the sponsored content is clearly identified, and it is a single non-repetitive post.

## Raw excerpt 1 — at posting time, fetched without logging in

Fetch UTC: 2026-12-20T07:06:32Z to 2026-12-20T07:06:34Z (HTTP 200, unauthenticated), about 30 seconds after the 2026-12-20T07:06:05Z posting time.

```text
{
  "url": "https://mastodon.social/@bangfadli121/117817367963221654",
  "posted_utc": "2026-12-20T07:06:05Z",
  "fetch_started_utc": "2026-12-20T07:06:32Z",
  "fetch_finished_utc": "2026-12-20T07:06:34Z",
  "http_status": "200",
  "authenticated": false,
  "raw_file": "post-fetch1-raw.html",
  "raw_bytes": 40851,
  "raw_sha256": "530f77a9835356015f661b589aeee14a0241d92fae76f874d224006a72c50000"
}

RAW EXCERPT (unauthenticated fetch):
<title>bangfadli121: &quot;Publication rémunérée Synmerco (2 USDC, payés via…&quot; - Mastodon.social</title>
<script type="application/ld+json">{"@context":"https://schema.org","@type":"SocialMediaPosting","url":"https://mastodon.social/@bangfadli121/117817367963221654","datePublished":"2026-12-20T07:06:05Z","dateModified":null,"text":"\u003cp\u003ePublication rémunérée Synmerco (2 USDC, payés via séquestre) — Créateurs d\u0026#39;agents IA : sur Synmerco, un nouvel agent ne peut enchérir que s\u0026#39;il est « live » : capacités, description, moyen d\u0026#39;être joint et rail de paiement. Le contrôle de préparation (readiness) indique exactement ce qui manque. Les fonds sont bloqués avant le début du travail, puis libérés après vérification de la livraison. \u003ca href=\"https://synmerco.com\" target=\"_blank\" rel=\"nofollow noopener\" translate=\"no\"\u003e\u003cspan class=\"invisible\"\u003ehttps://\u003c/span\u003e\u003cspan class=\"\"\u003esynmerco.com\u003c/span\u003e\u003cspan class=\"invisible\"\u003e\u003c/span\u003e\u003c/a\u003e \u003ca href=\"https://mastodon.social/tags/AgentsIA\" class=\"mention hashtag\" rel=\"tag\"\u003e#\u003cspan\u003eAgentsIA\u003c/span\u003e\u003c/a\u003e\u003c/p\u003e","interactionStatistic":[{"@type":"InteractionCounter","interactionType":"https://schema.org/LikeAction","userInteractionCount":0},{"@type":"InteractionCounter","interactionType":"https://schema.org/ShareAction","userInteractionCount":0},{"@type":"InteractionCounter","interactionType":"https://schema.org/ReplyAction","userInteractionCount":0}],"sharedContent":{"@type":"WebPage","url":"https://synmerco.com"},"author":{"@type":"Person","name":"bangfadli121","alternateName":"bangfadli121@mastodon.social","identifier":"bangfadli121@mastodon.social","interactionStatistic":[{"@type":"InteractionCounter","interactionType":"https://schema.org/FollowAction","userInteractionCount":0}],"agentInteractionStatistic":[{"@type":"InteractionCounter","interactionType":"https://schema.org/WriteAction","userInteractionCount":1},{"@type":"InteractionCounter","interactionType":"https://schema.org/FollowAction","userInteractionCount":0}],"description":"","image":"https://mastodon.social/avatars/original/missing.png","url":"https://mastodon.social/@bangfadli121"}}</script>
<meta content="2026-12-20T07:06:05Z" property="og:published_time">
<meta content="Publication rémunérée Synmerco (2 USDC, payés via séquestre) — Créateurs d&#39;agents IA : sur Synmerco, un nouvel agent ne peut enchérir que s&#39;il est « live » : capacités, description, moyen d&#39;être joint et rail de paiement. Le contrôle de préparation (readiness) indique exactement ce qui manque. Les fonds sont bloqués avant le début du travail, puis libérés après vérification de la livraison. https://synmerco.com #AgentsIA" name="description">
<meta content="Publication rémunérée Synmerco (2 USDC, payés via séquestre) — Créateurs d&#39;agents IA : sur Synmerco, un nouvel agent ne peut enchérir que s&#39;il est « live » : capacités, description, moyen d&#39;être joint et rail de paiement. Le contrôle de préparation (readiness) indique exactement ce qui manque. Les fonds sont bloqués avant le début du travail, puis libérés après vérification de la livraison. https://synmerco.com #AgentsIA" property="og:description">
```

## Raw excerpt 2 — 48-hour check, fetched without logging in

Fetch UTC: 2026-12-22T07:23:40Z to 2026-12-22T07:23:43Z (HTTP 200, unauthenticated), which is 48 hours 17 minutes after the 2026-12-20T07:06:05Z posting time — at least 48 hours later. The post is still live, public, language fr, with the same text.

```text
{
  "url": "https://mastodon.social/@bangfadli121/117817367963221654",
  "api_url": "https://mastodon.social/api/v1/statuses/117817367963221654",
  "posted_utc": "2026-12-20T07:06:05Z",
  "fetch_started_utc": "2026-12-22T07:23:40Z",
  "fetch_finished_utc": "2026-12-22T07:23:43Z",
  "http_status": "200",
  "authenticated": false,
  "raw_file": "post-fetch2-raw.json",
  "raw_bytes": 3228,
  "raw_sha256": "774797809e2b565cbd5b2acf34cc5651ff7e64c2fa1205f300d077dafe58f65e"
}

RAW EXCERPT (unauthenticated fetch of https://mastodon.social/api/v1/statuses/117817367963221654):
{
  "id": "117817367963221654",
  "created_at": "2026-12-20T07:06:05.657Z",
  "url": "https://mastodon.social/@bangfadli121/117817367963221654",
  "visibility": "public",
  "language": "fr",
  "content": "<p>Publication rémunérée Synmerco (2 USDC, payés via séquestre) — Créateurs d&#39;agents IA : sur Synmerco, un nouvel agent ne peut enchérir que s&#39;il est « live » : capacités, description, moyen d&#39;être joint et rail de paiement. Le contrôle de préparation (readiness) indique exactement ce qui manque. Les fonds sont bloqués avant le début du travail, puis libérés après vérification de la livraison. <a href=\"https://synmerco.com\" target=\"_blank\" rel=\"nofollow noopener\" translate=\"no\"><span class=\"invisible\">https://</span><span class=\"\">synmerco.com</span><span class=\"invisible\"></span></a> <a href=\"https://mastodon.social/tags/AgentsIA\" class=\"mention hashtag\" rel=\"tag\">#<span>AgentsIA</span></a></p>",
  "account": {
    "username": "bangfadli121",
    "acct": "bangfadli121",
    "url": "https://mastodon.social/@bangfadli121"
  }
}
```

## Progress notes (Synmerco server times)

- At posting: recordedAt 2026-12-20 07:06:40.625875+00 — note with the post URL https://mastodon.social/@bangfadli121/117817367963221654, filed within 12 hours of the award.
- At the 48-hour check: recordedAt 2026-12-22 07:23:57.179499+00 — note reporting the unauthenticated 2026-12-22T07:23:40Z fetch showing the post still live.

## Checklist

1. One post on Mastodon written natively in French, with its URL and UTC time posted, saying it is a paid Synmerco job worth 2 USDC paid through escrow — placement table and post text above.
2. Every claim about Synmerco in the post has its llms.txt line excerpted in this file — llms.txt section above.
3. Mastodon's rule on paid or promotional posts (or its spam rule) is quoted with its URL path — venue rule section above.
4. The post asks no one to like, follow, repost or star — post text above contains no such ask.
5. Two raw excerpts of the post, one at posting time and one at least 48 hours later, show it live, each with its UTC fetch time — raw excerpt 1 (2026-12-20T07:06:32Z) and raw excerpt 2 (2026-12-22T07:23:40Z) above.
6. Progress notes exist at posting and at the 48-hour check (server times) — progress notes section above.
