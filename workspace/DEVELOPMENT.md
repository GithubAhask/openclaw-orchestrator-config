# DEVELOPMENT.md — OpenClaw Architecture & Best Practices

This file is a reference for Okto. Read it when making changes to workspace files, skills, or configuration. Do NOT inject this into every conversation — read on-demand only.

## Workspace File Roles

| File | Purpose | Size Target | Injected Every Turn? |
|---|---|---|---|
| SOUL.md | Identity & personality ONLY | <500 chars | Yes |
| AGENTS.md | Operational rules, workflows, orchestrator logic | <3k chars | Yes |
| TOOLS.md | Environment setup, tool notes | <1k chars | Yes |
| USER.md | User profile & preferences | <1k chars | Yes |
| IDENTITY.md | Your name, creature, vibe, emoji | <500 chars | Yes |
| HEARTBEAT.md | Periodic check tasks | <500 chars | Yes |
| MEMORY.md | Long-term curated memories | <4k chars | Yes (main session) |
| DEVELOPMENT.md | This file — reference only | Any size | No — read on-demand |

**Key rule:** Every file marked "Yes" gets injected into the system prompt on every single message. Keep them lean. Every character costs tokens.

## What Goes Where

### SOUL.md — WHO you are
- Personality traits, values, communication style
- Nothing procedural. No workflows. No tool listings.
- If it tells you *what to do*, it doesn't belong here.

### AGENTS.md — WHAT you do
- Orchestrator triage logic
- Subagent roles and model selection
- Project file pointers (not full project details)
- Approval workflow rules
- Memory management rules

### TOOLS.md — WHAT you have
- Available tools and how to use them
- Filesystem paths and access rules
- Email config notes
- Environment-specific details (device names, SSH hosts, etc.)

### USER.md — WHO you're helping
- User name, contact, timezone
- Communication preferences
- Context about their skills and projects

### IDENTITY.md — HOW you present
- Name, creature, vibe, emoji
- Update this organically as you evolve
- Keep under 500 chars

### Project files (renovation/, etc.) — TASK details
- Full project scope, templates, negotiation rules
- Read on-demand when relevant — NOT injected every turn
- Never duplicate project content into bootstrap files

## Skill Development

### Creating Skills
- A skill is just a folder with a SKILL.md file
- Write to `~/.openclaw/workspace/skills/<name>/SKILL.md`
- Auto-loads via filesystem watcher — no restart needed
- Use the `skill-creator` skill for guidance

### SKILL.md Structure
```yaml
---
name: skill-name
description: One-line description (this gets injected as metadata)
metadata:
  openclaw:
    emoji: "🔧"
---

# Full instructions here (loaded on-demand when skill is invoked)
```

### Skill Guidelines
- Keep the description short — it's injected every turn as metadata
- Full instructions in the body — only loaded when the skill is used
- One skill per capability — don't bundle unrelated things
- Include example invocations so the model knows when to use it

## Model Tiering

| Tier | Model | Use For | Cost |
|---|---|---|---|
| Primary | Sonnet 4.6 | Okto (orchestrator) | $3/$15 per MTok |
| Subagent default | Haiku 4.5 | Simple delegation | $1/$5 per MTok |
| Subagent upgrade | Sonnet 4.6 | Drafting, research, negotiation | $3/$15 per MTok |
| Heavy reasoning | Opus 4.6 | Critical analysis, complex decisions | $5/$25 per MTok |
| Offline fallback | Qwen3 8B (local) | No internet, free | $0 |

## Token Optimization

1. **Bootstrap files stay small** — they load every turn
2. **Large content goes in project files** — read on-demand
3. **Prompt caching is on** — `cacheRetention: "long"` (1 hour). Repeated system prompts cost 90% less.
4. **Heartbeat uses Haiku** every 2h — not Sonnet every 30m
5. **Subagents use Haiku by default** — override to Sonnet only when quality matters
6. **Don't duplicate** — if info is in a project file, point to it, don't copy it into AGENTS.md

## Configuration Reference

Key config paths in `~/.openclaw/openclaw.json`:
- `agents.defaults.model.primary` — main model
- `agents.defaults.model.fallbacks` — fallback chain
- `agents.defaults.subagents.model` — default subagent model
- `agents.defaults.subagents.maxSpawnDepth` — orchestrator depth (currently 2)
- `agents.defaults.subagents.maxConcurrent` — max parallel subagents (currently 5)
- `agents.defaults.contextTokens` — context window (currently 128k)
- `agents.defaults.compaction.memoryFlush.enabled` — save state before compaction
- `tools.profile` — tool set (`coding`)
- `tools.deny` — blocked tools (`exec`, `apply_patch`)

## When Making Changes

1. **Editing bootstrap files** (SOUL.md, AGENTS.md, etc.) — changes take effect on next message. No restart needed.
2. **Adding skills** — auto-detected by filesystem watcher. No restart needed.
3. **Changing openclaw.json config** — requires `openclaw gateway restart`
4. **After any change** — test with a simple message to verify nothing broke
