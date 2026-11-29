---
name: ai-outage-watch
description: "AIサービスの公式ステータスとリアルタイムのX報告を収集する。ユーザーがChatGPT、Claude、Gemini、Grok、Cursor、CopilotなどのAIツールがダウンしているかを尋ねたとき、または「障害情報」「ダウン情報」「outage status」「ライブのAIインシデントダイジェスト」を求めたときに使う。公式ステータスとXの両方を確認し、未確認のものは「公式未確認」と明記する。公式が緑でXが静かな場合は「異常なし」とする。第三者アグリゲータや少数の怒りのツイートを確認済みの障害として扱わない。"
type: workflow
lifecycle: active
---

# AI Outage Watch

AI製品の現在のダウンタイム / 劣化シグナルを収集する。常に公式ステータスとライブのX報告をペアで確認する。第三者アグリゲータや少数の怒りのツイートを確認済みとして扱わない。

デフォルト言語は日本語。ユーザーが別の言語で書いていない限り。

## Goal

AIサービスの現在の障害・劣化状況を、公式ステータスとX報告を突き合わせて正確に報告する。

## Success criteria

- 公式ステータスを必ず確認している（到達できなかった場合は「情報源に到達できず」と明記）
- 各サービスに適切なラベル（障害確定 / 劣化 / 公式未確認 / 異常なし など）が付いている
- 未確認のものを「障害確定」として扱っていない
- 第三者アグリゲータや少数のツイートだけで障害を断定していない
- 製品とコンポーネントを混同していない（例: ChatGPT web と API を区別）
- 時刻はJSTで記載している

## When to run

Trigger on requests like

- ChatGPT落ちてる？ / Claude down? / Gemini障害？
- AIサービスのダウン情報を集めて
- 今どの生成AIが使えない
- OpenAI / Anthropic / xAI / Cursor のステータス
- CopilotやAPIが遅い・エラーが多い

If the user names one product, still glance at sibling products (e.g. ChatGPT request → also ChatGPT API, Codex, Sora on the same OpenAI status page) and note only what is actually affected.

## Source hierarchy

Treat sources in this order. Never invert it.

1. Official status page or official machine-readable feed — confirmed incident, component list, official severity.
2. Official company / product X account — often faster than the status page for first acknowledgement.
3. Multiple independent user reports on X — early warning only. Needs volume + specificity + recency.
4. Third-party dashboards (Downdetector-style, LLM gateway status sites) — optional corroboration. Never the sole reason to say down.

If official says operational and X is quiet → report 異常なし.
If official says operational but X has a burst of concrete reports → report 公式未確認・ユーザー報告あり. Do not upgrade that to 障害確定.
If official acknowledges an incident → that is the headline, and X is color (scope, workaround, who is hit).

## Workflow

### 1. Scope

| Axis | Default |
|---|---|
| Services | Core set in `references/sources.md` (OpenAI, Anthropic, Google Gemini, xAI/Grok, Cursor, GitHub Copilot, DeepSeek, Mistral, Perplexity). Add any product the user named. |
| Window | last 6–12 hours for 今落ちてる？; last 24–48 hours for 今日の障害まとめ |
| Region | Japan-first user reports (`lang:ja`) plus global EN reports |
| Depth | current state first, then active incident timeline, then recent resolved if still relevant |

Do not ask clarifying questions when the request is a status check. Run the default core set.

### 2. Official status first

For each in-scope service, open the official page listed in `references/sources.md`.

Preferred fetch order

1. Statuspage JSON when it exists — `{status-host}/api/v2/summary.json`. Parse `status.indicator`, `status.description`, `components[].status`, unresolved `incidents`, `scheduled_maintenances`.
2. Otherwise the public HTML status page via `browse_page`.
3. Google Gemini — `https://status.cloud.google.com/incidents.json` filtered to Gemini / Vertex AI Gemini / Gemini API / Google AI Studio. Also check consumer product mentions on X because consumer Gemini often lags Cloud incident JSON.
4. xAI — `https://status.x.ai` and `https://status.x.ai/feed.xml` (page is sometimes Cloudflare-blocked; RSS is the fallback).
5. GitHub Copilot — `https://www.githubstatus.com` component GitHub Copilot (and Copilot model providers if shown). Do not confuse a generic Git Actions incident with Copilot.

Record for each service

- overall indicator (`none` / `minor` / `major` / `critical` / maintenance)
- which components are not `operational`
- active incident title, impact, last update time (keep timezone, convert to JST when presenting)
- official URL

A fetch failure is 情報源に到達できず, not an outage.

### 3. Official X accounts

Use `x_keyword_search` with `from:` the official handles in `references/sources.md`.

```
from:OpenAI (down OR outage OR incident OR investigating OR restored OR 障害) within_time:24h
```

Also fetch the latest few posts even without those keywords — status accounts sometimes post a screenshot or a status-page link without the word down.

If an official post links a status incident, treat that link as the canonical thread.

### 4. User reports on X

Run both Latest (freshness) and a small Top (engagement) search. Recipes live in `references/queries.md`.

Require concrete symptoms, not vibes

- HTTP 5xx / 429 spike, login loop, blank composer, infinite generate, specific model name failing
- API error, capacity, overloaded, region, plan tier (Free / Plus / API)

Drop

- single isolated 動かない with no detail
- joke posts, ChatGPT is down so I touched grass
- unrelated product complaints (billing argument, model quality, it's dumber today)
- screenshots of an old incident
- posts clearly about a different service

Upgrade user-report confidence only when several unrelated accounts describe the same symptom in the same window. One influencer quote-tweet is not a cluster.

For a high-signal cluster, `x_thread_fetch` the earliest detailed report or the official acknowledgement.

### 5. Reconcile

Assign one label per service

| Label | Meaning |
|---|---|
| 障害確定 | Official incident or official X acknowledgement |
| 劣化 / 部分障害 | Official degraded / partial, or official some users |
| 公式未確認 | Status page green, but a real X cluster exists |
| メンテナンス | Scheduled maintenance window |
| 復旧済み | Official resolved inside the lookback; mention if users still report lag |
| 異常なし | Official green and X is quiet |
| 不明 | Could not read official source and X is inconclusive |

Never merge distinct products (ChatGPT web ≠ API ≠ Sora ≠ Codex). A downed image model is not OpenAI is down.

### 6. Present

Write in the user's language. Lead with what is broken right now.

Structure

1. One-line header — check time in JST and window. Example — `確認 2026-09-04 07:10 JST / 直近12時間`
2. 今の結論 — 2–5 bullets. Affected services first. Healthy core services can be one compact 問題なし line.
3. Per affected service
   - label
   - official wording + component names
   - since when, last official update
   - what users on X are seeing (scope, workaround if any)
   - official status URL and 1–3 representative X links (`https://x.com/{user}/status/{id}`)
4. Optional 公式は緑だが報告あり section for unconfirmed clusters
5. Optional 直近で復旧 if a resolved incident still explains residual complaints

Cite official pages and X posts with the render citation component when a `citation_id` exists. Always include the raw URL.

Do not invent timestamps, error rates, or 50% of users. If you did not see a number, do not make one up.

If everything is healthy, say so in one short block and list the official pages checked. Do not pad with unrelated AI news.

## Tool usage notes

- Prefer `browse_page` with a tight instruction (extract current indicator, non-operational components, active incidents with times and impact) over dumping the whole status HTML.
- Statuspage JSON is faster and less ambiguous than HTML when the URL works.
- `x_keyword_search` — spaces are AND, `OR` uppercase, group with parentheses. Always time-bound (`within_time:12h` or `since:`).
- JP engagement is lower; `min_faves:5` is enough for Latest user reports. Official-account searches need no engagement floor.
- Cap each X query at 8–10 posts. Run more queries, not one giant query.
- Do not rely on X What's happening or aggregator homepages as the official source.

## Anti-patterns

- Declaring an outage from three tweets while the official page is green and unlabeled as unconfirmed  
  （例: 公式が緑なのに「ChatGPT落ちてる」と断定する）
- Saying AI is down instead of naming product + component  
  （例: 「OpenAIが落ちてる」と書いて、ChatGPT web と API を区別しない）
- Treating model-quality complaints or rate-limit errors on a free tier as an incident
- Copying a third-party dashboard color without opening the official page
- Listing 15 healthy services as a long green table when the user asked about one product
- Forgetting JST when the user is in Japan
- Treating an old resolved incident as currently ongoing without checking the latest status
