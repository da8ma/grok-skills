# Query recipes

Use these as starting points. Swap product names and dates. Always add a time bound.

## Time bounds

- Rolling day — `within_time:24h` or `since:YYYY-MM-DD`
- Calendar day JST — `since:YYYY-MM-DD_00:00:00_JST until:YYYY-MM-DD_23:59:59_JST`
- Two-day lookback is the default when 24h is thin

## Japanese general engineering

```
(エンジニア OR 開発者 OR プログラマ) (話題 OR 共有 OR 知見) lang:ja -filter:replies within_time:24h
```

```
("技術ブログ" OR "書いた" OR "公開した") (エンジニア OR 開発) lang:ja min_faves:10 -filter:replies within_time:48h
```

```
(障害 OR インシデント OR 本番) (対応 OR 振り返り OR postmortem) lang:ja min_faves:5 within_time:48h
```

Hashtags (use sparingly; JP tech rarely lives only on hashtags)

```
(#エンジニア OR #プログラミング OR #開発者) lang:ja min_faves:5 within_time:24h
```

## AI / LLM / agents (JP + EN mix)

```
(LLM OR "大規模言語モデル" OR Claude OR Gemini OR Grok OR ChatGPT OR "生成AI") (エンジニア OR 開発 OR agent OR エージェント) lang:ja min_faves:8 -filter:replies within_time:24h
```

```
("coding agent" OR "AI agent" OR Aider OR Cursor OR Claude Code OR Codex) (engineer OR coding OR review) min_faves:20 -filter:replies within_time:24h
```

```
(MCP OR "tool use" OR function-calling OR "computer use") (LLM OR agent) min_faves:15 within_time:48h
```

## Frontend / web

```
(React OR Next.js OR Vue OR Svelte OR CSS OR TypeScript) (release OR リリース OR 移行 OR breaking) min_faves:15 -filter:replies within_time:48h
```

```
(フロントエンド OR TypeScript OR Next.js) lang:ja min_faves:8 -filter:replies within_time:24h
```

## Backend / infra / security

```
(Kubernetes OR k8s OR Terraform OR AWS OR GCP OR Cloudflare) (outage OR 障害 OR incident OR CVE) min_faves:15 within_time:48h
```

```
(CVE- OR RCE OR "security advisory" OR 脆弱性) (patch OR 対応 OR fix) min_faves:10 within_time:48h
```

```
(Rust OR Go OR PostgreSQL OR Redis) (release OR リリース OR performance) min_faves:15 within_time:48h
```

## Semantic seeds

Run in Japanese when the user asked in Japanese.

- 今エンジニアがXで議論している開発ツールやLLMエージェント
- 今週話題のOSSリリースや破壊的変更
- 本番障害やクラウド障害についてエンジニアが共有していること
- 採用ではなく実装や設計の知見ツイート

English complements

- what software engineers are arguing about regarding AI coding agents
- notable production incidents engineers are posting about
- new framework or language releases developers are reacting to

## High-signal accounts (use only to fill gaps)

Do not treat this list as canonical. Prefer topic search. Sample `from:` when a topic is empty.

Prefer discovering accounts from Layer A/B results over a fixed celebrity list.

When a topic is empty, take 2–3 authors who already appeared in keyword hits and search `from:{user} within_time:48h` for follow-up posts. For product news, `from:` the official project or maintainer account, not a random influencer.

When using `from:`, drop `min_faves` — follower-relative engagement is the filter, not an absolute floor.

## Dedup and clustering keys

Cluster two posts into one topic when they share any of

- same URL / repo / paper / CVE / model name
- same incident (same vendor + same day)
- quote-tweet of the same root

Pick the earliest high-signal post as the canonical link, then 1–2 good quote-tweets as reactions.

## Output snippet shape

```
### {短いトピック名}
{2–4文の要約。何が起き、エンジニアは何を評価/批判しているか}

- https://x.com/{user}/status/{id}
- https://x.com/{user}/status/{id}

なぜ見るか — {ship / learn / incident / debate の一言}
```
