# X query recipes

Always attach a time bound. Default `within_time:12h`. Widen to `24h` or `48h` only if the 12h slice is empty or the user asked for a daily recap.

`OR` must be uppercase. Parentheses group. `-filter:replies` unless you are hunting an official acknowledgement thread.

## Official accounts

Swap the handle. No engagement floor.

```
from:OpenAI (status OR incident OR outage OR investigating OR identified OR restored OR mitigated OR 障害 OR 復旧) within_time:24h
```

```
from:AnthropicAI OR from:claudeai (incident OR outage OR investigating OR restored OR status) within_time:24h
```

```
from:xai OR from:grok (status OR incident OR outage OR down OR restored) within_time:24h
```

```
from:cursor_ai (status OR incident OR outage OR degraded OR restored) within_time:24h
```

```
from:GitHubStatus Copilot within_time:24h
```

```
from:perplexity_ai (status OR down OR outage OR incident) within_time:24h
```

Also run a no-keyword latest fetch when you need the raw last posts

```
from:OpenAI within_time:12h
```

## User reports — Japanese

```
(ChatGPT OR GPT OR OpenAI OR "チャットGPT") (落ち OR 落ちた OR 障害 OR 繋がら OR エラー OR 使えない) lang:ja -filter:replies within_time:12h
```

```
(Claude OR クロード OR Anthropic OR "Claude Code") (落ち OR 障害 OR エラー OR 使えない OR 遅い) lang:ja -filter:replies within_time:12h
```

```
(Gemini OR ジェミニ OR Bard) (落ち OR 障害 OR エラー OR 使えない) lang:ja -filter:replies within_time:12h
```

```
(Grok OR xAI OR "Grok が") (落ち OR 障害 OR エラー OR 使えない) lang:ja -filter:replies within_time:12h
```

```
(Cursor OR Copilot OR Perplexity OR DeepSeek) (落ち OR 障害 OR エラー OR 使えない) lang:ja -filter:replies within_time:12h
```

Broader sweep when the user asked for all AI services

```
(生成AI OR ChatGPT OR Claude OR Gemini OR Grok) (障害 OR ダウン OR 落ちてる OR 繋がらない) lang:ja min_faves:3 within_time:12h
```

## User reports — English

```
(ChatGPT OR "OpenAI API" OR Codex OR Sora) (down OR outage OR "is down" OR "not working" OR "500" OR overloaded) min_faves:10 -filter:replies within_time:12h
```

```
(Claude OR "Claude Code" OR Anthropic) (down OR outage OR "not working" OR overloaded OR "api error") min_faves:8 -filter:replies within_time:12h
```

```
(Gemini OR "Google AI Studio" OR "Gemini API") (down OR outage OR "not working") min_faves:8 -filter:replies within_time:12h
```

```
(Grok OR "xAI API") (down OR outage OR "not working" OR overloaded) min_faves:8 -filter:replies within_time:12h
```

```
(Cursor OR "github copilot" OR Perplexity OR DeepSeek) (down OR outage OR "not working") min_faves:8 -filter:replies within_time:12h
```

## Semantic seeds

Use `x_semantic_search` with `from_date` / `to_date` covering the same window.

Japanese

- ChatGPTやClaudeが今障害で使えないという報告
- GeminiやGrokがエラーや接続できないという投稿
- CursorやCopilotが今日動かないという開発者の報告

English

- people reporting ChatGPT or OpenAI API is down right now
- Claude or Anthropic outage reports from the last few hours
- developers saying Cursor or Copilot is failing today

## Noise to drop after search

- Model-quality dunks ("it's so dumb now")
- Pricing / quota / Plus billing arguments with no availability symptom
- "Anybody else?" with zero follow-up detail and no seconders
- Posts dated outside the window that got quote-tweeted today
- Reports that name a gateway (OpenRouter, Poe, a Japanese reseller) as if it were the origin lab — keep them, but label the layer
