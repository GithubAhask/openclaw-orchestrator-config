---
name: serper-search
description: Google Search via Serper API using curl/process. Use for web search, news, and Google Maps places with ratings/reviews/contact info.
metadata:
  openclaw:
    emoji: "🔍"
---

# Serper Google Search (via process/curl)

Search Google using the [Serper.dev](https://serper.dev) API. This skill uses the `process` tool to run curl commands — no custom plugin required. Works with OpenClaw 2026.3.x which doesn't have native Serper support.

## Setup

1. Get a free API key at [serper.dev](https://serper.dev) (2,500 searches/month free)
2. Set it in your `openclaw.json`:
```json
{
  "env": {
    "vars": {
      "SERPER_API_KEY": "your-api-key-here"
    }
  }
}
```
3. Make sure `exec` is NOT in your `tools.deny` list (the `process` tool needs to run curl)
4. Copy this skill to `~/.openclaw/workspace/skills/serper-search/SKILL.md`

## How to Search

### Web Search
```bash
curl -s -X POST "https://google.serper.dev/search" -H "X-API-KEY: $SERPER_API_KEY" -H "Content-Type: application/json" -d '{"q": "your search query", "num": 5}'
```

### News Search
```bash
curl -s -X POST "https://google.serper.dev/news" -H "X-API-KEY: $SERPER_API_KEY" -H "Content-Type: application/json" -d '{"q": "your search query", "num": 5}'
```

### Places Search (Google Maps — ratings, reviews, phone, address)
```bash
curl -s -X POST "https://google.serper.dev/places" -H "X-API-KEY: $SERPER_API_KEY" -H "Content-Type: application/json" -d '{"q": "contractors near me", "num": 10}'
```

**Use Places for finding local businesses.** Returns rating, review count, phone number, address, and website for each result.

## When to Use Which Endpoint
- `/search` — general web queries, research, how-to questions
- `/news` — current events, recent articles
- `/places` — local businesses, contractors, restaurants. Best for anything with a physical location.

## Why This Exists

OpenClaw 2026.3.x doesn't have Serper as a built-in search provider (only Brave, Tavily, Exa, Perplexity, Firecrawl, and DuckDuckGo). DuckDuckGo frequently rate-limits automated requests. This skill gives your agent real Google search results via Serper's API using simple curl calls through the `process` tool.

## Cost

- Free tier: 2,500 searches/month
- Paid: $1 per 1,000 searches
- Each endpoint call (search, news, places) counts as one search

## Rules
- Max 3 searches per task — refine queries, don't repeat them
- Results come back as JSON — parse and present relevant fields
- If using in subagents, include the curl commands and API key reference in the task prompt
