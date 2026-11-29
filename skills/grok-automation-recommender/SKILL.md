---
name: grok-automation-recommender
description: "コードベースや現在のGrokセットアップを分析し、Grok向けの自動化（カスタムSkill、Grok Bot、Automations、コネクタ、ルーチン）を推奨する。ユーザーが自動化の推奨、Grokワークフローの最適化、新しいプロジェクトへのGrokセットアップ、または「どんなSkillやBotを作るべきか」を尋ねたときに使う。"
type: workflow
lifecycle: active
---

# Grok Automation Recommender

コードベースのパターンやユーザーの既存Grok資産を分析し、Grokエコシステム向けの自動化を推奨する。

**このスキルは読み取り専用。** 分析して推奨を出力するだけで、ファイルの作成・変更は行わない。実装はユーザー自身が行うか、別途Grokに依頼する。

## Output Guidelines

- **各カテゴリ1-2個に絞る**: 圧倒しない。最も価値の高いものを表面化
- **特定カテゴリを指定された場合**: そのカテゴリに絞って3-5個提案
- **既存資産を確認**: 既に似たSkill/Bot/Automationがある場合は「再利用 or 拡張」を優先
- **Web検索を活用**: 参照リストを超えて、スタック固有の推奨を探す
- **最後に「もっと見たいカテゴリがあれば」と促す**

## Automation Types Overview

| Type | Best For | Grokでの実装場所 |
|------|----------|------------------|
| **Custom Skills** | 繰り返しワークフロー、プロジェクト固有の手順、専門知識のパッケージ化 | `~/.grok/skills/` または server-skills |
| **Grok Bots** | 長期記憶を持つエージェント、定期的な監視・報告、ユーザー不在時のルーチン | Grok Bots (bot_create_agent) |
| **Automations** | スケジュール実行（毎朝のダイジェスト、定期チェック） | Automations connector |
| **Connectors** | 外部サービス連携（GitHub、Gmail、Calendar、Drive、Todoistなど） | 既存コネクタの活用 |
| **Routines / Triggers** | イベント駆動や定期タスクの自動化 | Botのroutine保存 |

## Workflow

### Phase 1: Analysis

1. **コードベース分析**（プロジェクトディレクトリがある場合）:
   - 言語/フレームワーク検出 (`package.json`, `pyproject.toml`, `go.mod` など)
   - テスト、CI、DB、外部APIの有無
   - 既存の `.grok/` や skill関連ファイル
   - ディレクトリがなければスキップし、既存Grok資産とユーザーの記述に集中する

2. **既存Grok資産の確認**（必ず実施）:
   - カスタムSkills: `ls ~/.grok/skills/` または server-skills の一覧を確認
   - 既存Bots: `bot_search_agents` で関連する名前・説明を検索
   - 接続済みコネクタ: `search_connected_tools` で現在利用可能なサービスを確認
   - ユーザーの典型的なワークフロー（メモリや会話履歴から）

3. **シグナル抽出**:
   | シグナル | 推奨先 |
   |----------|--------|
   | 繰り返しの要約・ダイジェスト | Custom Skill + Automation |
   | 長期監視（障害、トレンド） | Grok Bot + routine |
   | 外部サービス操作 | Connector活用 |
   | ドキュメント生成 | docx/pptx/xlsx/pdf Skill |
   | コードレビュー/設計 | 専用Bot or Skill |

### Phase 2: Generate Recommendations

各カテゴリで上位1-2個を選定。判断基準の詳細は `references/decision-framework.md` を参照。

#### A. Custom Skills
- 既存Skillでカバーできる場合はそれを明示
- 新規作成が有効な場合のみ提案
- テンプレート的なfrontmatter例を含める

#### B. Grok Bots
- 定期実行やメモリが必要なものに適する
- 既存Botがある場合は再利用を優先

#### C. Automations
- スケジュール可能なもの（朝のブリーフ、週次レビューなど）

#### D. Connectors
- 現在未接続だが有用なもの、または既存コネクタの活用提案
- 未接続の場合は「現在未接続」と明記する

### Phase 3: Output Report

以下のフォーマットで出力:

```markdown
## Grok Automation Recommendations

### 現在のセットアップ概要
- 検出されたスタック: ...
- 既存Skills: ...
- 既存Bots: ...

### 🎯 Custom Skills
#### [skill-name]
**Why**: ...
**場所**: `~/.grok/skills/[name]/SKILL.md`
**概要**: ...

### 🤖 Grok Bots
#### [bot-name]
**Why**: ...
**用途**: 定期監視 / 長期タスク

### ⏰ Automations
#### [automation-name]
**Why**: ...
**スケジュール例**: 毎朝 JST 8:00

### 🔌 Connectors
#### [connector]
**Why**: ...
**接続状態**: 接続済み / 未接続

---
もっと見たいカテゴリがあれば指定してください。実装の手伝いは別途お申し付けください。
```

## Decision Framework

詳細は `references/decision-framework.md` を参照。

- **Skillを推奨**: 明確な手順があり、繰り返し呼ばれるワークフロー。コンテキストに収まるもの。
- **Botを推奨**: ユーザー不在時に動く、メモリを跨ぐ、複数ステップを所有するもの。
- **Automationを推奨**: 純粋なスケジュール実行（ダイジェスト、チェック）。
- **Connectorを推奨**: 外部データ/アクションが必要な場合。

既存の良いSkill/Botがある場合は新規作成より「活用・拡張」を優先する。

## Edge Cases

| 状況 | 対応 |
|------|------|
| プロジェクトディレクトリがない | コード分析をスキップ。既存資産とユーザーの記述に集中 |
| 既存Skills/Botsがほとんどない | それでも価値の高い1-2個を提案。セットアップが薄いことを明記 |
| 特定カテゴリのみ要求 | そのカテゴリのみ出力（最大3-5個） |
| コネクタが未接続 | 推奨しつつ「現在未接続」と明記。回避策は発明しない |
| リクエストが曖昧 | 推奨前に1つだけ確認（例: 「コードベースと既存Grokセットアップのどちらを見ますか？」） |
