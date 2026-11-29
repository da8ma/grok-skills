# Grok Skills

A personal repository for collecting custom Grok Skills.

## Included Skills

| Skill | Description |
|-------|-------------|
| [grok-automation-recommender](skills/grok-automation-recommender/) | Analyzes a codebase or current Grok setup and recommends Skills, Bots, Automations, and Connectors |

## Installation

### Install a single skill

```bash
git clone https://github.com/da8ma/grok-skills.git
cp -R grok-skills/skills/grok-automation-recommender ~/.grok/skills/
```

### Load into a Grok Bot

```
Read the SKILL.md from this URL and save it as a private skill:
https://raw.githubusercontent.com/da8ma/grok-skills/main/skills/grok-automation-recommender/SKILL.md
```

## Adding a New Skill

```
skills/
└── new-skill-name/
    ├── SKILL.md
    ├── CHANGELOG.md
    └── evals/   (optional)
```

After adding, update the "Included Skills" table in this README.

## License

MIT License

---

日本語版: [docs/README_ja.md](docs/README_ja.md)
