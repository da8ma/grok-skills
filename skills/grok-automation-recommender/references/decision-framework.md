# Decision Framework

Use this when deciding which automation type to recommend.

## When to recommend what

| Condition | Prefer | Why |
|-----------|--------|-----|
| Repeatable steps that fit in one session | Custom Skill | Loads on demand, no memory needed |
| Needs memory across turns or runs while user is away | Grok Bot | Owns standing duties and routines |
| Pure schedule (daily digest, weekly check) with no complex logic | Automation | Lightweight, runs via Automations connector |
| Needs external service (email, calendar, GitHub, Drive) | Connector first | Reuse existing connection before building new logic |
| Multi-step + schedule + memory | Bot + routine | Bot owns the duty; routine triggers it |

## Prefer reuse over new

Before recommending a new Skill or Bot:

1. Check existing skills (local server-skills or ~/.grok/skills)
2. Search existing bots with bot_search_agents
3. Check connected services with search_connected_tools

If something close exists, recommend "reuse or extend" instead of creating new.

## Edge cases

| Situation | What to do |
|-----------|------------|
| No project directory / codebase | Skip code analysis. Focus on existing Grok assets and user-described workflows. |
| No existing skills or bots | Still recommend 1-2 high-value items. Note that the setup is sparse. |
| User asks for one category only | Output only that category (up to 3-5 items). |
| Connector not connected | Recommend it and note "not currently connected". Do not invent workarounds. |
| Ambiguous request | Ask one clarifying question (e.g. "codebase or existing Grok setup?") before recommending. |

## Output quality bar

- Each recommendation must have a clear "Why" tied to an observed signal.
- Do not recommend more than 1-2 items per category unless the user asked for more.
- Prefer concrete names and places (e.g. `skills/morning-digest/SKILL.md`) over vague ideas.
