# template-nanopilot

A template for creating your own AI agent powered by [NanoPilot](https://github.com/floatingsidewal/nanopilot). No source code needed -- just define your agent's personality, skills, and configuration, then deploy with Docker.

## Getting Started

### 1. Create your repo

Click **"Use this template"** above to create your own repository from this template.

### 2. Define your agent

Edit the files in `workspace/` to customize your agent:

- **`workspace/personality.md`** -- Your agent's persona and system prompt. This is who your agent is.
- **`workspace/rules.md`** -- Behavioral rules enforced during reflection (optional feature).
- **`workspace/skills/*.md`** -- Skill files that get matched to user queries and injected into the prompt. Add as many as you need.

Update `agent.json` with your agent's name and description.

### 3. Configure credentials

```bash
cp .env.example .env
```

At minimum, set `GITHUB_TOKEN` -- a GitHub personal access token with Models API access. See [Getting a GitHub PAT](https://github.com/floatingsidewal/nanopilot#getting-a-github-personal-access-token).

### 4. Deploy

```bash
docker compose up -d
```

Verify it's running:

```bash
curl http://localhost:3978/health
docker compose logs -f
```

That's it. Your agent is live.

## Adding Channels

### Telegram

1. Create a bot via [@BotFather](https://t.me/BotFather) on Telegram
2. Set `TELEGRAM_BOT_TOKEN` in `.env`
3. Send `/start` to your bot, then `/chatid` to get your user ID
4. Set `NANOPILOT_TELEGRAM_ALLOWLIST` in `.env` (comma-separated user IDs)
5. `docker compose restart`

### Microsoft Teams

1. Create an Azure Bot resource and Entra app registration
2. Set `MICROSOFT_APP_ID`, `MICROSOFT_APP_PASSWORD`, `MICROSOFT_APP_TENANT_ID` in `.env`
3. `docker compose restart`

See the [NanoPilot README](https://github.com/floatingsidewal/nanopilot#teams-integration) for detailed Teams setup instructions.

## Skills

Skills are markdown files in `workspace/skills/` that get dynamically matched to user queries. When a user asks something relevant, the matching skill content is appended to the system prompt.

Example skill file (`workspace/skills/greet.md`):

```markdown
---
summary: User greets the bot or says hello
always: false
---

# Greeting

When the user greets you, respond warmly and ask how you can help.
```

- `summary` helps the LLM decide when to include this skill
- `always: true` means the skill is always included in every prompt
- The content after the frontmatter is what gets injected

## Configuration

All configuration is via environment variables in `.env`. See `.env.example` for the full list.

| Variable | Required | Description |
|----------|----------|-------------|
| `GITHUB_TOKEN` | Yes | GitHub PAT with Models API access |
| `NANOPILOT_VERSION` | No | Platform image tag (default: `latest`) |
| `TELEGRAM_BOT_TOKEN` | No | Telegram bot token |
| `NANOPILOT_TELEGRAM_ALLOWLIST` | No | Comma-separated Telegram user IDs |
| `NANOPILOT_COPILOT_MODEL` | No | LLM model (default: `gpt-4o`) |
| `NANOPILOT_API_ENDPOINT` | No | Custom OpenAI-compatible endpoint |
| `NANOPILOT_TOOL_EXECUTION` | No | Enable SSH command execution |
| `NANOPILOT_REFLECTION_ENABLED` | No | Validate responses against rules.md |

## Updating

```bash
docker compose pull    # pull latest NanoPilot platform image
docker compose up -d   # restart with new image
```

Pin a specific version by setting `NANOPILOT_VERSION=1.0.0` in `.env`.

## Structure

```
agent.json              # Agent metadata and platform version constraint
workspace/
  personality.md        # System prompt / persona
  rules.md              # Reflection rules
  skills/               # Skill files (*.md with YAML frontmatter)
docker-compose.yml      # Pulls NanoPilot image, mounts workspace
.env.example            # Configuration template
INSTALL.md              # Detailed setup guide (for humans and coding agents)
```

## Learn More

- [NanoPilot](https://github.com/floatingsidewal/nanopilot) -- The platform that powers this agent
- [INSTALL.md](INSTALL.md) -- Detailed installation guide with diagnostics and troubleshooting
