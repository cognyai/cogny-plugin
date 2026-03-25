# Cogny — Claude Code Plugin

AI marketing agent for Claude Code. Connect your Google Ads, Meta Ads, and Search Console via hosted MCP servers. Analyze, strategize, and execute ad optimizations — all from your terminal.

## Install

```
/plugin install cogny@cognyai
```

Or from the plugin marketplace: search for "cogny" in `/plugin` → Discover.

## Setup

1. **Get your API key** at [cogny.com/agent](https://cogny.com/agent)
2. **Set the env var**:
   ```bash
   export COGNY_API_KEY=cogny_lite_xxxxx
   ```
   Or add to your shell profile (`~/.zshrc` / `~/.bashrc`).

3. **Connect your accounts** in the [Cogny dashboard](https://app.cogny.com) — OAuth for Google Ads, Meta Ads, Search Console.

4. **Run** `/cogny` in Claude Code.

## What's Included

### Skills (9 total)

**Free — works without Cogny account:**

| Skill | What it does |
|-------|-------------|
| `/cogny:seo-audit` | Technical + content SEO analysis of any website |
| `/cogny:landing-page-review` | CRO review with conversion recommendations |
| `/cogny:competitor-analysis` | Market research and positioning gaps |
| `/cogny:lead-qualification` | Research and qualify B2B leads |
| `/cogny:ad-copy-writer` | Generate ad copy for Google/Meta/LinkedIn |

**Premium — requires Cogny Agent ($9/mo per channel):**

| Skill | MCP Server | What it does |
|-------|-----------|-------------|
| `/cogny:google-ads-audit` | Google Ads | Deep account audit — keywords, QS, budgets |
| `/cogny:meta-ads-audit` | Meta Ads | Audience, creative, budget analysis |
| `/cogny:seo-monitor` | Search Console | Rankings, queries, indexing |
| `/cogny:cogny` | All | Full autonomous agent with task scheduling |

### MCP Server

The plugin auto-configures a connection to Cogny's hosted MCP servers. One endpoint multiplexes:

- **Task queue** — get_next_task, complete_task, get_queue_status
- **Findings** — create_finding, list_findings, update_finding_status
- **Google Ads** — GAQL queries, campaign management, keyword tools
- **Meta Ads** — campaigns, ad sets, insights, audiences
- **Search Console** — queries, pages, indexing status

All read-only tools are auto-approved. Write/mutation tools prompt for your approval.

### Permissions

The plugin pre-approves all read-only MCP tools so analysis runs smoothly. Write tools (bid changes, campaign pauses, targeting updates) always prompt you first.

## How It Works

```
Your Claude Code ──MCP──> Cogny (app.cogny.com/api/lite/mcp) ──OAuth──> Ad Platforms
    (local)                     (hosted proxy)                       (your accounts)
```

1. **Analysis** — Scheduled skills query your ad accounts, find issues
2. **Strategy** — Agent reviews findings, prioritizes actions
3. **Execution** — Agent proposes changes, you approve, it executes via MCP
4. **Monitoring** — Post-action analysis checks impact after a few days

## Pricing

- **Free**: SEO audit, landing page review, competitor analysis, ad copy, lead qualification
- **$9/mo per channel**: Google Ads, Meta Ads, Search Console, GA4

[Start free trial →](https://cogny.com/agent)

## Links

- [Cogny Agent Dashboard](https://app.cogny.com)
- [Skills Repository](https://github.com/cognyai/claude-code-marketing-skills)
- [Documentation](https://cogny.com/docs)

## License

MIT
