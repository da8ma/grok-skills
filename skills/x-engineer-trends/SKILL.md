---
name: x-engineer-trends
description: "X（Twitter）上でエンジニアが議論している投稿を収集・要約する。ユーザーが「テックTwitterトレンド」「エンジニア向けポスト」「話題の技術ツイート」「Xで話題の開発者投稿」「AI/LLM/infra/frontendのバズ」「今エンジニアが議論していることのダイジェスト」などを求めたときに使う。純粋な求人、ギブアウェイ、技術的内容のないプロモーション、エンジニアリング以外の話題には使わない。"
type: workflow
lifecycle: active
---

# X Engineer Trends

X上でエンジニアが議論している投稿を収集・要約する。

## Goal

エンジニア向けの有用なX投稿ダイジェストを作成する。

## When to run

- テックTwitterトレンド
- エンジニア向けポスト
- Xで話題の開発者投稿
- AI/LLM/infra/frontendのバズ

## Workflow

1. references/queries.md のクエリを使ってXを検索
2. 技術的内容のある投稿を抽出
3. カテゴリごとに要約
4. 代表的な投稿のリンクを付ける

純粋な求人やギブアウェイは除外。
