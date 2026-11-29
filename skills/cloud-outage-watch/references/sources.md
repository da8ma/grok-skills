# Official sources

Machine-readable feeds beat HTML. Statuspage hosts almost always expose `/api/v2/summary.json`.

Handles change. If a `from:` search returns nothing, search the product name plus `status` rather than inventing a new handle.

## Core set (always check on a general "cloud down?" request)

| Service | Official status | Machine-readable | Official X (priority order) | Notes |
|---|---|---|---|---|
| AWS | https://health.aws.amazon.com/health/status | no public JSON equivalent to Statuspage; fallback https://status.aws.amazon.com | awscloud, AWSSupport, awscloud_jp, AWSJapan | Public Service health only. Account Health is signed-in and out of scope. Always record region. Tokyo = ap-northeast-1, Osaka = ap-northeast-3. A us-east-1 Control Tower / IAM / STS event can still hit global consoles. |
| Google Cloud | https://status.cloud.google.com | https://status.cloud.google.com/incidents.json | googlecloud, GoogleCloudTech | Filter to open or recently updated incidents. Tokyo = asia-northeast1, Osaka = asia-northeast2. Workspace is a different product — only include if named or clearly co-incident. |
| Microsoft Azure | https://azure.status.microsoft | RSS from the status page; HTML matrix otherwise | AzureSupport, Azure | Public page is widespread incidents. Japan East / Japan West first. Entra ID / Microsoft 365 are sibling products — mention when console login is the symptom. status.azure.com usually redirects here. |
| Cloudflare | https://www.cloudflarestatus.com | https://www.cloudflarestatus.com/api/v2/summary.json | Cloudflare, CloudFlareDev | Split CDN / DNS / WARP / Workers / Zero Trust / Dashboard. Japan network and Tokyo/Osaka PoP components matter more than a distant colo. |
| GitHub | https://www.githubstatus.com | https://www.githubstatus.com/api/v2/summary.json | GitHubStatus, GitHub | Split Git Operations, API, Actions, Packages, Pages, Copilot, Webhooks. Actions red is not git push red. |
| Apple / iCloud | https://www.apple.com/support/systemstatus/ | look for a `system_status` JSON/JS payload linked from the page | AppleSupport | Also check https://developer.apple.com/system-status for APNs / App Store Connect / CloudKit / Notary. Private Relay and iCloud Drive often lag the yellow-dot UI. |

## Extended set (check when named, or when the user asked for 全部 / 周辺も)

| Service | Official status | Machine-readable | Official X | Notes |
|---|---|---|---|---|
| Fastly | https://www.fastlystatus.com | Statuspage JSON if hosted that way | fastly | CDN layer. A Fastly miss is not origin-down. |
| Akamai | https://www.akamai.com/availability | HTML first | Akamai | Sparse public incident detail. Weight official posts + multi-site user reports. |
| Oracle Cloud | https://ocistatus.oraclecloud.com | Statuspage-style if exposed | OracleCloud | Include only when named or when a JP enterprise thread points at OCI. |
| Vercel | https://www.vercel-status.com | https://www.vercel-status.com/api/v2/summary.json | vercel | Edge + builds + dashboard. |
| Netlify | https://www.netlifystatus.com | Statuspage JSON | Netlify | |
| Slack | https://slack-status.com | https://slack-status.com/api/v2.0.0/current | SlackHQ, SlackStatus | Infra-adjacent because outage reports collide with "work is down". |
| Okta | https://status.okta.com | https://status.okta.com/api/v2/summary.json | okta | IdP. Console-login clusters often start here. |
| Auth0 | https://status.auth0.com | https://status.auth0.com/api/v2/summary.json | auth0 | |
| Microsoft 365 / Entra | https://status.office.com or Service Health in admin center | public signal is thin | Microsoft365, AzureAD | Tenant-scoped. Do not invent a green global bill of health. |
| Datadog | https://status.datadoghq.com | https://status.datadoghq.com/api/v2/summary.json | datadoghq | Observability plane. A Datadog outage makes other outages look worse. |
| PagerDuty | https://status.pagerduty.com | Statuspage JSON | pagerduty | |
| Atlassian (Jira / Confluence / Statuspage) | https://status.atlassian.com | https://status.atlassian.com/api/v2/summary.json | Atlassian | |
| Stripe | https://status.stripe.com | https://status.stripe.com/api/v2/summary.json | Stripe | Payments. Only when named or when checkout threads explode. |
| Twilio | https://status.twilio.com | Statuspage JSON | twilio | |
| Docker Hub | https://www.dockerstatus.com | Statuspage JSON | Docker | Image pull failures during deploys. |
| npm | https://status.npmjs.org | Statuspage JSON | npmjs | |
| Let's Encrypt | https://letsencrypt.status.io | status.io page | letsencrypt | Cert issuance / renewal, not existing TLS. |
| さくらのクラウド | https://status.cloud.sakura.ad.jp | HTML | sakura_internet | Also check the メンテナンス・障害情報 page linked from cloud.sakura.ad.jp/faq. Tokyo / 石狩 zones. |
| IIJ | IIJ service-status / trouble pages on iij.ad.jp | HTML | IIJ_Official | Named-only. Public pages are fragmented per product. |

## How to read Statuspage JSON

From `/api/v2/summary.json`

- `status.indicator` — `none` (ok), `minor`, `major`, `critical`
- `status.description` — human summary
- `components[]` — ignore `operational`; list the rest with name + status (`degraded_performance`, `partial_outage`, `major_outage`, `under_maintenance`)
- `incidents[]` — keep items whose `status` is not `resolved` / `postmortem`
- `scheduled_maintenances[]` — keep `in_progress` or starting inside the window

Incident update statuses usually walk `investigating` → `identified` → `monitoring` → `resolved`.
