# Cogny plugin

Marketing for your AI agent. This plugin adds the [Cogny](https://cogny.com)
MCP server and a small set of marketing skills to Claude Code, Cursor and
other clients that load agent plugins.

- **One connection, 100+ marketing tools.** Google Ads, Meta Ads, LinkedIn
  Ads, TikTok Ads, GA4, Search Console, Bing, Mailchimp and more, through one
  endpoint: `https://app.cogny.com/mcp`.
- **OAuth sign-in.** No API key to copy. The first time your agent uses a
  Cogny tool, your client opens a browser sign-in.
- **Read and write.** Your agent reads performance data and makes changes:
  budgets, keywords, ads, audiences, posts.
- **Every change measured.** Each change is recorded on a ticket and measured
  afterwards, with a verdict on whether it worked.

## What's in it

| Part | File | What it does |
|---|---|---|
| MCP server | `mcp.json` | Connects your agent to Cogny |
| `cogny` skill | `skills/cogny` | Where to start: status, connected accounts, finding tools |
| `google-ads-audit` | `skills/google-ads-audit` | Account audit ranked by estimated impact (needs Google Ads connected) |
| `meta-ads-audit` | `skills/meta-ads-audit` | Facebook and Instagram account audit: structure, spend, audiences, creative, tracking (needs Meta Ads connected) |
| `linkedin-ads-audit` | `skills/linkedin-ads-audit` | LinkedIn Ads account audit (needs LinkedIn Ads connected) |
| `ga4-audit` | `skills/ga4-audit` | GA4 configuration and data-quality audit (needs GA4 connected) |
| `gtm-audit` | `skills/gtm-audit` | Tag Manager container audit (needs Google Tag Manager connected) |
| `seo-monitor` | `skills/seo-monitor` | Rankings, queries and indexing (needs Search Console connected) |
| `seo-audit` | `skills/seo-audit` | Technical and content SEO review of any site |
| `landing-page-review` | `skills/landing-page-review` | Conversion review of a page |
| `competitor-analysis` | `skills/competitor-analysis` | Market and positioning research |
| `lead-qualification` | `skills/lead-qualification` | Research and qualify a B2B lead |
| `ad-copy-writer` | `skills/ad-copy-writer` | Ad copy for Google, Meta and LinkedIn |

The last five work without a Cogny account.

## Install

**Cursor**: install Cogny from the marketplace, or add this repository as a
plugin.

**Claude Code**:

```
/plugin marketplace add cognyai/cogny-plugin
/plugin install cogny@cogny
```

The first time a Cogny tool is used, run `/mcp` and sign in to the `cogny`
server.

**Any other MCP client**: add the server by hand:

```json
{
  "mcpServers": {
    "cogny": { "url": "https://app.cogny.com/mcp" }
  }
}
```

Then run the `cogny` skill, or ask your agent to "check my Cogny status".

## More on Cogny Cloud

This plugin works while your agent is open. On [Cogny Cloud](https://cogny.com/cloud),
Cogny's own agents also work on a schedule: loops and automations that produce
recurring reports, find opportunities, create tickets and carry them out, and
measure each result. Start with the plugin; move to Cloud when you want the
work to keep running without you.

## Good to know

- Cogny does not hold a write for a second approval. Your agent asks you, then
  acts.
- A Cogny account is required for the connected tools. The Free plan includes
  15 MCP calls a month; paid plans start at $9 a month. Prices:
  https://cogny.com/pricing
- Every tool, listed by integration: https://cogny.com/integrations/tools
- Docs: https://cogny.com/docs/mcp
- Privacy: https://cogny.com/privacy

## One repository, several clients

- `plugin.json` and `mcp.json` follow the open
  [Agent Plugins](https://agent-plugins.org) format.
- `.claude-plugin/plugin.json` and `.mcp.json` are the same thing for Claude
  Code.

More skills: https://github.com/cognyai/claude-code-marketing-skills

## License

MIT
