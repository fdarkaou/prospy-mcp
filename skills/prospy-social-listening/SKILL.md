---
name: prospy-social-listening
description: Find high-intent B2B buyers, Google-ranking community threads, and LLM citation gaps across Reddit, X, LinkedIn, Hacker News, YouTube, and 7 more public platforms using Prospy's remote MCP server, then draft non-spammy, subreddit-compliant human replies.
---

# Prospy Social Listening & Reply Drafting Skill

Use this skill when a user wants to find warm buying-intent conversations, monitor competitors, discover Reddit/HN/YouTube threads that rank on Google or get cited by ChatGPT/Perplexity/Claude/Gemini, or draft authentic community replies without getting banned.

## Prerequisites

Connect the remote Prospy MCP server (`https://prospy.io/api/mcp`):

```bash
claude mcp add --transport http prospy https://prospy.io/api/mcp
```

Authenticate via OAuth 2.1 (one-click browser sign-in) or a Bearer API key from Prospy **Settings → API keys**.

## Workflow

1. **Load brand voice & positioning first:**
   - Read the project's Brand Voice Brief via `get_brand_brief` (or MCP resource `prospy://projects/{projectId}/brand-brief`) so every drafted reply matches the user's real tone, product claims, and disclosure rules.
2. **Pull ranked reply opportunities:**
   - Call `find_reply_opportunities` or `list_leads` to retrieve AI-scored buying-intent mentions across all 12 supported platforms (Reddit, X, LinkedIn, Hacker News, YouTube, Bluesky, Threads, TikTok, Quora, Product Hunt, GitHub, Medium).
   - For evergreen SEO & AI search leverage, call `get_ai_visibility_summary` and `find_ai_citation_opportunities` to prioritize threads already cited by ChatGPT, Perplexity, Gemini, and Claude where competitors appear and the user's brand is missing.
3. **Inspect the full live thread before drafting:**
   - Call `get_thread_dossier` on the chosen mention to fetch the complete original post, live top 20 comments, lock/archive status, competitor mentions, and subreddit self-promotion rules.
   - Skip locked, archived, or strictly no-self-promo threads unless the user can answer helpfully with zero links.
4. **Draft human-in-the-loop replies:**
   - Lead with direct, helpful advice that answers the OP's question even if they never click a link.
   - Disclose founder/team affiliation clearly whenever mentioning the product.
   - Never auto-post — Prospy is strictly read and plan only; present the draft and thread URL so the human posts from their own account.
