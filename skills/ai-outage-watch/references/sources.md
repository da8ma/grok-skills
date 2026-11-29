# Official sources

Machine-readable feeds beat HTML. Statuspage hosts almost always expose `/api/v2/summary.json`.

Handles change. If a `from:` search returns nothing, search the product name plus `status` rather than inventing a new handle.

## Core set (always check on a general "AI down?" request)

| Service | Official status | Machine-readable | Official X (priority order) | Notes |
|---|---|---|---|---|
| OpenAI / ChatGPT / API / Sora / Codex | https://status.openai.com | https://status.openai.com/api/v2/summary.json | OpenAI, ChatGPTapp | Split ChatGPT vs API vs Sora vs Codex components. |
| Anthropic / Claude / Claude Code | https://status.claude.com | https://status.claude.com/api/v2/summary.json | AnthropicAI, claudeai | Older URLs used status.anthropic.com. Prefer status.claude.com. |
| Google Gemini / AI Studio / Vertex Gemini | https://status.cloud.google.com | https://status.cloud.google.com/incidents.json | GeminiApp, GoogleAIStudio, GoogleAI | Filter incidents to Gemini / Vertex AI Gemini / Generative Language / AI Studio. Consumer Gemini app outages are often missing from Cloud JSON — lean on X. |
| xAI / Grok | https://status.x.ai | https://status.x.ai/feed.xml | xai, grok | HTML page may be Cloudflare-blocked. Use RSS, then X. |
| Cursor | https://status.cursor.com | https://status.cursor.com/api/v2/summary.json | cursor_ai | IDE vs Cloud Agents vs CLI are separate components. |
| GitHub Copilot | https://www.githubstatus.com | https://www.githubstatus.com/api/v2/summary.json | GitHubStatus, GitHubCopilot | Only the Copilot / Copilot model-provider components. Ignore Actions/Packages unless asked. |
| DeepSeek | https://status.deepseek.com | https://status.deepseek.com/api/v2/summary.json | deepseek_ai | Web chat vs API are separate. |
| Mistral / Le Chat | https://status.mistral.ai | HTML first (Checkly, not always Statuspage) | MistralAI | If JSON 404s, parse the HTML page. |
| Perplexity | no reliable first-party status page as of skill authoring | — | perplexity_ai | Official X + user reports. Do not invent a status URL. |

## Extended set (check when named, or when the user asked for 全部)

| Service | Official status | Official X | Notes |
|---|---|---|---|
| Hugging Face | https://status.huggingface.co | huggingface | Spaces / Inference / Hub are different. |
| Groq | https://status.groq.com | GroqInc | Fast inference API. |
| OpenRouter | https://status.openrouter.ai | OpenRouterAI | Downstream of other providers — a red OpenRouter is not proof the origin model is down. |
| ElevenLabs | https://status.elevenlabs.io | elevenlabsio | Voice. |
| Midjourney | Discord + https://www.midjourney.com plus community status chatter | midjourney | Weak official status page historically. Weight Discord/X more. |
| Character.AI | https://status.character.ai | characterai | |
| Microsoft Copilot / M365 Copilot | https://www.microsoft.com/en-us/microsoft-365/blog and https://portal.office.com/servicestatus | Microsoft365, GitHubCopilot | Tenant-scoped M365 status often needs the admin portal. Public signal is thin. |
| Notion AI | https://www.notion-status.com | NotionHQ | |
| Cohere | https://status.cohere.com | cohere | |
| Replicate | https://status.replicate.com | replicate | |
| Together AI | https://status.together.ai | togethercompute | |
| Fireworks | https://status.fireworks.ai | FireworksAI_HQ | |
| Runway | https://status.runwayml.com | runwayml | |
| Suno | look for status.suno.com; else official X | SunoMusic | |
| Kimi / Moonshot | look for status.moonshot.ai or Moonshot site | moonshotai | JP/CN user reports matter more. |
| Qwen / DashScope | Alibaba Cloud status | Alibaba_Qwen | |
| AWS Bedrock | https://health.aws.amazon.com/health/status | AWSCloud | Public events only; account-health is private. |
| Azure OpenAI | https://azure.status.microsoft | AzureSupport | Filter to Azure OpenAI / Cognitive Services. |
