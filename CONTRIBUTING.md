# Contributing to grok-skills

Thank you for considering a contribution. This repository collects self-made Grok Skills.

## What you can contribute

- New skills under `skills/<name>/`
- Improvements to existing skills (SKILL.md, references, evals)
- Documentation fixes (README, AGENTS.md, etc.)

## Skill structure

A skill should follow this layout:

```
skills/<name>/
├── SKILL.md          # required
├── CHANGELOG.md      # recommended
├── evals/            # optional
└── references/       # optional
```

### SKILL.md requirements

- YAML frontmatter with at least `name` and `description`
- `name` must match the directory name
- `description` should clearly state **what** it does and **when** to use it
- Keep the body focused and actionable

Example frontmatter:

```yaml
---
name: example-skill
description: "Short description of what it does. Use when the user asks for X or Y."
type: workflow
lifecycle: active
---
```

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat(skills): add morning-digest skill
fix(skills): correct trigger description in ai-outage-watch
docs: update README with new skill
```

## Pull request process

1. Fork the repository
2. Create a branch (`feat/skill-name` or `fix/description`)
3. Make your changes
4. Open a pull request against `main`
5. Describe what changed and why

### PR checklist

- [ ] SKILL.md has valid frontmatter (`name` + `description`)
- [ ] Directory name matches the `name` field
- [ ] CHANGELOG.md updated (if applicable)
- [ ] No secrets or credentials included
- [ ] Commit message follows Conventional Commits

## Questions

Open an issue if you have questions about contributing.
