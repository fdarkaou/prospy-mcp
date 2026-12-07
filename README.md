# Prospy MCP Server

[![Prospy MCP connector](https://glama.ai/mcp/connectors/io.prospy/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.prospy/mcp)
[![fdarkaou/prospy-mcp MCP server](https://glama.ai/mcp/servers/fdarkaou/prospy-mcp/badges/score.svg)](https://glama.ai/mcp/servers/fdarkaou/prospy-mcp)

Official remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server for **[Prospy](https://prospy.io/mcp)**: social listening, AI buying-intent lead discovery, live thread dossiers, Google-ranking thread alerts, and AI search visibility (GEO) across **12 public platforms**.

- **MCP Overview & Setup:** [prospy.io/mcp](https://prospy.io/mcp)
- **Remote MCP Endpoint (Streamable HTTP):** `https://prospy.io/api/mcp`
- **Discovery Manifest:** `https://prospy.io/.well-known/mcp.json`
- **Technical Documentation:** [prospy.io/docs/mcp](https://prospy.io/docs/mcp)
- **Pricing & Plans:** [prospy.io/pricing](https://prospy.io/pricing)
- **Website:** [prospy.io](https://prospy.io)
- **Trust & Security:** [prospy.io/is-prospy-legit](https://prospy.io/is-prospy-legit)

---

## Supported Platforms (12 Public Sources)

Reddit, X (Twitter), LinkedIn, Hacker News, YouTube, Bluesky, Threads, TikTok, Quora, Product Hunt, GitHub, and Medium.

## Key Capabilities

- **AI-Scored Buying-Intent Leads:** `find_reply_opportunities`, `list_leads`, `get_lead`, `list_mentions`
- **Live Thread Dossiers:** `get_thread_dossier` returns the full post, live top 20 comments, lock/archive status, competitor presence, subreddit self-promotion rules, and your project's Brand Voice Brief (`get_brand_brief`, resource `prospy://projects/{projectId}/brand-brief`)
- **Google-Ranking SEO Opportunities:** Surface Reddit, Hacker News, and YouTube threads that already rank on Google for buyer keywords
- **AI Search Citation Gaps (GEO):** `get_ai_visibility_summary` and `find_ai_citation_opportunities` reveal community threads cited by ChatGPT, Perplexity, Gemini, and Claude where your brand is missing
- **Guided Human-in-the-Loop Prompts:** `reply-plan`, `daily-brief`, `reply-to-thread`

> **Strictly Read & Plan Only:** Prospy exposes zero posting, commenting, voting, or DM tools and never asks for your social credentials. Your AI agent researches and drafts; you stay in control of every reply.

---

## Quick Setup

### Claude Code

```bash
claude mcp add --transport http prospy https://prospy.io/api/mcp
```

### Cursor / VS Code / Windsurf (`mcp.json`)

```json
{
  "mcpServers": {
    "prospy": {
      "url": "https://prospy.io/api/mcp"
    }
  }
}
```

### Claude.ai & ChatGPT

1. Open **Settings → Connectors** (or **Apps / MCP Servers**).
2. Add remote server URL: `https://prospy.io/api/mcp`
3. Sign in via **OAuth 2.1 (PKCE S256 + Dynamic Client Registration)**.

### Bearer API Key (Alternative to OAuth)

Create an API key (`read` or `full` scope) in Prospy under **Settings → API keys** and pass:

```json
{
  "mcpServers": {
    "prospy": {
      "url": "https://prospy.io/api/mcp",
      "headers": {
        "Authorization": "Bearer psy_your_api_key_here"
      }
    }
  }
}
```

---

## Authentication & Discovery Metadata

- **OAuth Protected Resource Metadata:** `https://prospy.io/.well-known/oauth-protected-resource/api/mcp`
- **OAuth Authorization Server Metadata:** `https://prospy.io/.well-known/oauth-authorization-server`
- **MCP Discovery Manifest:** `https://prospy.io/.well-known/mcp.json`

## Try on Glama

View the [Prospy MCP Server listing on Glama](https://glama.ai/mcp/servers/fdarkaou/prospy-mcp) (and the [hosted connector page](https://glama.ai/mcp/connectors/io.prospy/mcp)) to:

- Browse available tools and inspect the server quality score
- Test the server online with [MCP Inspector](https://glama.ai/mcp/inspector)

## License

MIT - © FD Digital (`https://prospy.io`)
