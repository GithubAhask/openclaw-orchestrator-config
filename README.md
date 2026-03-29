# OpenClaw Orchestrator Config

A production-tested OpenClaw configuration running an orchestrator agent pattern on a Mac Mini (M4, 16GB). Built for managing real-world projects via Telegram.

## Architecture

- **Orchestrator (Okto)** — Claude Sonnet 4.6 as the coordinator. Triages requests, spawns subagents, manages workflow.
- **Subagents** — Claude Haiku 4.5 by default, Sonnet/Opus when tasks need more reasoning.
- **Local fallback** — Qwen3 8B via Ollama for offline/free use.
- **Search** — Serper.dev API via curl (OpenClaw 2026.3.x doesn't have native Serper support).
- **Messaging** — Telegram bot interface.
- **Email** — Gmail via IMAP/SMTP skill.

## What's Included

### Workspace Files
| File | Purpose | Size |
|---|---|---|
| `SOUL.md` | Agent identity — personality only, no procedures | ~240 chars |
| `AGENTS.md` | Orchestrator logic, subagent rules, project pointers | ~2.4k chars |
| `TOOLS.md` | Available tools and environment notes | ~500 chars |
| `USER.md` | User profile template | ~300 chars |
| `IDENTITY.md` | Agent self-discovery (name, vibe, emoji) | ~350 chars |
| `DEVELOPMENT.md` | Architecture best practices for the agent to reference | ~4k chars |

### Skills
- `serper-search` — Google Search via Serper API using curl/process
- `cost-tracker` — Track API spending across conversations

### Project Template
- `renovation/` — Example project structure with contractor tracker, RFP template, and negotiation playbook

### Config
- `openclaw.json.example` — Sanitized config with model tiering, prompt caching, and compaction settings

## Key Design Decisions

1. **SOUL.md is tiny** (<500 chars) — personality only. All procedures live in AGENTS.md.
2. **Subagents are freeform** — no rigid predefined roles. The orchestrator creates whatever it needs.
3. **Search via curl** — Serper isn't a built-in provider, so we use the `process` tool with curl. Works perfectly.
4. **Prompt caching** — `cacheRetention: "long"` (1 hour) for 90% savings on repeated system prompts.
5. **128k context** — large enough to avoid constant compaction, with memory flush before compaction.
6. **Heartbeat on Haiku** — every 2h instead of every 30m on Sonnet. Saves ~$5-10/month.

## Setup

1. Copy workspace files to `~/.openclaw/workspace/`
2. Copy `openclaw.json.example` to `~/.openclaw/openclaw.json` and fill in your tokens
3. Set up your API keys (Anthropic, Serper, Gmail)
4. `openclaw gateway restart`

## Cost Optimization

| Component | Model | Cost |
|---|---|---|
| Orchestrator | Sonnet 4.6 | $3/$15 per MTok |
| Default subagent | Haiku 4.5 | $1/$5 per MTok |
| Heavy reasoning | Opus 4.6 | $5/$25 per MTok |
| Heartbeat | Haiku 4.5 every 2h | ~$1/month |
| Offline fallback | Qwen3 8B (local) | $0 |
| Search | Serper.dev | 2,500 free/month |

## License

MIT
