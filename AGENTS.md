# Agent Instructions

## Purpose
This repository stores self-made Grok Skills.
Follow these rules when adding or updating skills.

## Layout
- `skills/<name>/SKILL.md` — required
- `skills/<name>/CHANGELOG.md` — recommended
- `skills/<name>/evals/` — optional
- `skills/<name>/references/` — optional

## Rules
- Use Conventional Commits for commit messages
- Write clear trigger conditions in the `description` of SKILL.md
- Update CHANGELOG.md before overwriting an existing skill
- Keep full content in `references/` (do not leave abbreviated versions)

## Do not
- Break the YAML frontmatter of SKILL.md
- Add unnecessary implementation code (e.g. .py files) to this repository
- Commit secrets or credentials
