# X query recipes

Always attach a time bound. Default `within_time:12h`. Widen to `24h` or `48h` only if the 12h slice is empty or the user asked for a daily recap.

`OR` must be uppercase. Parentheses group. `-filter:replies` unless you are hunting an official acknowledgement thread.

## Official accounts

No engagement floor.

```
from:awscloud OR from:AWSSupport (status OR incident OR outage OR "service disruption" OR investigating OR resolved OR 障害 OR 復旧) within_time:24h
```

```
from:awscloud_jp OR from:AWSJapan (障害 OR 復旧 OR メンテナンス OR ステータス OR Health) within_time:24h
```

```
from:googlecloud (incident OR outage OR disruption OR "status.cloud.google.com" OR resolved) within_time:24h
```

```
from:AzureSupport OR from:Azure (incident OR outage OR advisory OR "azure.status" OR investigating) within_time:24h
```

```
from:Cloudflare (incident OR outage OR disruption OR investigating OR resolved OR "cloudflarestatus") within_time:24h
```

```
from:GitHubStatus within_time:24h
```

```
from:AppleSupport (iCloud OR "system status" OR outage OR issue OR 障害) within_time:24h
```

Also run a no-keyword latest fetch when you need the raw last posts

```
from:GitHubStatus within_time:12h
```

```
from:Cloudflare within_time:12h
```

## User reports — Japanese

```
(AWS OR "東京リージョン" OR ap-northeast-1 OR "AWS落ち") (落ち OR 落ちた OR 障害 OR 繋がら OR エラー OR 使えない) lang:ja -filter:replies within_time:12h
```

```
(GCP OR "Google Cloud" OR "asia-northeast1" OR "GCP落ち") (落ち OR 障害 OR エラー OR 使えない) lang:ja -filter:replies within_time:12h
```

```
(Azure OR "Japan East" OR "Japan West" OR Entra) (落ち OR 障害 OR エラー OR 使えない) lang:ja -filter:replies within_time:12h
```

```
(Cloudflare OR CloudFlare OR WARP) (落ち OR 障害 OR エラー OR 遅い OR 使えない) lang:ja -filter:replies within_time:12h
```

```
(GitHub OR Actions OR "ghcr") (落ち OR 障害 OR エラー OR 使えない OR 失敗) lang:ja -filter:replies within_time:12h
```

```
(iCloud OR "プライベートリレー" OR "Private Relay" OR iCloud) (落ち OR 障害 OR 繋がら OR 使えない) lang:ja -filter:replies within_time:12h
```

Broader sweep when the user asked for all infra

```
(AWS OR GCP OR Azure OR Cloudflare OR GitHub) (障害 OR ダウン OR 落ちてる OR リージョン) lang:ja min_faves:3 within_time:12h
```

CDN / DNS / IdP extras when the symptom is vague "internet is broken"

```
(Route53 OR CloudFront OR "名前解決" OR DNS OR Okta OR "ログインできない") (障害 OR エラー OR 落ち) lang:ja -filter:replies within_time:12h
```

## User reports — English

```
(AWS OR "ap-northeast-1" OR "us-east-1") (outage OR "is down" OR "service disruption" OR "health dashboard") min_faves:15 -filter:replies within_time:12h
```

```
("Google Cloud" OR GCP OR "asia-northeast1") (outage OR "is down" OR incident) min_faves:10 -filter:replies within_time:12h
```

```
(Azure OR "Japan East" OR "Entra ID") (outage OR "is down" OR advisory) min_faves:10 -filter:replies within_time:12h
```

```
(Cloudflare OR "1.1.1.1" OR WARP) (outage OR "is down" OR disruption) min_faves:15 -filter:replies within_time:12h
```

```
(GitHub OR "GitHub Actions") (down OR outage OR "not working" OR failed) min_faves:10 -filter:replies within_time:12h
```

```
(iCloud OR "Private Relay") (down OR outage OR "not working") min_faves:8 -filter:replies within_time:12h
```

## Semantic seeds

Use `x_semantic_search` with `from_date` / `to_date` covering the same window.

Japanese

- AWSやGCPの東京リージョンで今障害が起きているという報告
- CloudflareやGitHubが使えない、遅いというインフラエンジニアの投稿
- iCloudやPrivate Relayが繋がらないという日本からの報告

English

- people reporting AWS or Google Cloud regional outage right now
- Cloudflare or GitHub Actions down reports from the last few hours
- engineers saying iCloud Private Relay is failing today

## Noise to drop after search

- Cost / billing / Reserved Instance / Savings Plans complaints
- Certification exam, voucher, re:Invent marketing
- "my startup website is 500" with no cloud-provider symptom
- Single-home ISP outages (`フレッツ`, `NURO`, `auひかり`) unless many networks agree
- Model-quality or AI-product threads that belong in `ai-outage-watch`
- Posts dated outside the window that got quote-tweeted today
- Reports that name a downstream SaaS as if it were the hyperscaler
