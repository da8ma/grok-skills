---
name: cloud-outage-watch
description: "クラウドおよびインフラの公式ステータスとリアルタイムのX報告を収集する。ユーザーがAWS、GCP、Azure、Cloudflare、GitHub、iCloudなどのクラウド/SaaSインフラがダウンしているかを尋ねたとき、または「クラウド障害」「リージョン障害」「東京リージョン」「AWS落ちてる」「outage status」「ライブのインフラインシデントダイジェスト」を求めたときに使う。公式ステータスとXの両方を確認し、未確認のものは「公式未確認」と明記する。日本リージョンを優先する。Downdetectorの色や少数の怒りのツイートを確認済みの障害として扱わない。AI製品の障害は ai-outage-watch を使う。"
type: workflow
lifecycle: active
---

# Cloud Outage Watch

クラウドおよびインフラの現在のダウンタイム / 劣化シグナルを収集する。常に公式ステータスとライブのX報告をペアで確認する。日本リージョンを優先。Downdetectorの色や少数の怒りのツイートを確認済みとして扱わない。

デフォルト言語は日本語。

## Goal

クラウド/インフラの現在の障害・劣化状況を、公式ステータスとX報告を突き合わせて正確に報告する。日本リージョンを優先して、未確認のものは「公式未確認」と明記する。

## Success criteria

- 公式ステータスを必ず確認している
- 日本リージョン（ap-northeast-1 など）を優先している
- 未確認のものを「障害確定」として扱っていない
- AI製品の障害は ai-outage-watch に振り分けている

## When to run

- AWS落ちてる？ / 東京リージョン障害？
- クラウド障害を確認して
- GCP / Azure / Cloudflare のステータス

## Workflow

1. 公式ステータスページを確認（references/sources.md 参照）
2. 日本リージョンを優先
3. Xで公式アカウントとユーザー報告を確認
4. ラベルを付けて報告

詳細は references/ を参照。
