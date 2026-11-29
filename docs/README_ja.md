# Grok Skills

自前で作った Grok 用カスタム Skill を貯めるリポジトリ。

## 収録 Skill

| Skill | 説明 |
|-------|------|
| [grok-automation-recommender](skills/grok-automation-recommender/) | コードベースや現在の Grok セットアップを分析し、Skill / Bot / Automation / Connector を推奨する |

## インストール

### 特定の Skill だけ入れる場合

```bash
git clone https://github.com/da8ma/grok-skills.git
cp -R grok-skills/skills/grok-automation-recommender ~/.grok/skills/
```

### Grok Bot に読み込ませる場合

```
このURLのSKILL.mdを読み込んで、プライベートSkillとして保存して：
https://raw.githubusercontent.com/da8ma/grok-skills/main/skills/grok-automation-recommender/SKILL.md
```

## 新しい Skill を追加するとき

```
skills/
└── 新しいスキル名/
    ├── SKILL.md
    ├── CHANGELOG.md
    └── evals/   （任意）
```

追加後、この README の「収録 Skill」表を更新してください。

## ライセンス

MIT License

---

English version: [../README.md](../README.md)
