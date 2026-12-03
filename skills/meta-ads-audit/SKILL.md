---
name: meta-ads-audit
description: Meta Ads account audit (Facebook and Instagram) — campaign structure, budget and spend efficiency, audiences and overlap, creative fatigue, pixel and conversion tracking — ranked by estimated impact
version: "2.1.0"
author: Cogny AI
requires: cogny-mcp
platforms: [meta-ads]
user-invocable: true
argument-hint: "[full|structure|budget|audiences|creative|tracking]"
allowed-tools:
  - mcp__plugin_cogny_cogny__refresh_mcp_discovery
  - mcp__plugin_cogny_cogny__list_integrations
  - mcp__plugin_cogny_cogny__mcp__Meta_Ads__tool_list_ad_accounts
  - mcp__plugin_cogny_cogny__mcp__Meta_Ads__tool_get_campaigns
  - mcp__plugin_cogny_cogny__mcp__Meta_Ads__tool_get_ad_sets
  - mcp__plugin_cogny_cogny__mcp__Meta_Ads__tool_get_ads
  - mcp__plugin_cogny_cogny__mcp__Meta_Ads__tool_get_insights
  - mcp__plugin_cogny_cogny__mcp__Meta_Ads__tool_get_pixels
  - mcp__plugin_cogny_cogny__mcp__Meta_Ads__tool_get_custom_audiences
  - mcp__plugin_cogny_cogny__mcp__Meta_Ads__tool_get_facebook_pages
  - mcp__plugin_cogny_cogny__mcp__Meta_Ads__tool_get_ad_preview
---

# Meta Ads Audit

A read-only audit of a Meta Ads account. It changes nothing. It ends with a
short list of findings ranked by what they are likely worth, each with the
numbers behind it.

**Requires:** a Cogny account with Meta Ads connected (free for 15 MCP calls a
month, $9/mo without that limit) — [Sign up](https://cogny.com)

## Before you start

1. Call `list_integrations`. If Meta Ads is not connected, say so, offer to
   connect it with `start_integration_oauth`, and stop.
2. Call `tool_list_ad_accounts`. If there is more than one account, ask which
   one. Note the account's currency and time zone and use them in every figure.
3. Agree the period. Default: the last 30 days, compared with the 30 days
   before. Say the dates in the report.
4. Ask what counts as a result (purchase, lead, app install) if the account's
   campaigns don't make it obvious. Everything below is judged against it.

The argument picks one section; with no argument or `full`, run all five.

## 1. Structure

Pull campaigns, ad sets and ads (`tool_get_campaigns`, `tool_get_ad_sets`,
`tool_get_ads`). Look for:

- Campaigns whose objective does not match the result the business wants
  (traffic or engagement campaigns expected to produce sales).
- Too many ad sets for the budget: an ad set that gets fewer than about 50
  results a week rarely leaves the learning phase. Count them.
- Active campaigns or ad sets with no active ads, and ad sets with one ad.
- Names that don't say what a thing is. Note it once; don't list every one.

## 2. Budget and spend efficiency

Pull insights by campaign and by ad set for both periods (`tool_get_insights`).

- Rank by spend. For each of the top spenders give spend, results, cost per
  result and, where revenue is tracked, return on ad spend.
- Find spend with no results: ad sets over a meaningful spend (say three times
  the account's average cost per result) with zero results.
- Compare cost per result between ad sets in the same campaign. A spread of
  two times or more is a reallocation candidate.
- Check frequency. Above about 3 in prospecting over 30 days, rising with a
  falling click rate, means the audience is tired.
- Split by placement and by device where the breakdown is available, and name
  any placement that takes real spend at a much worse cost per result.

## 3. Audiences

Pull custom audiences (`tool_get_custom_audiences`) and the targeting on each
active ad set.

- Prospecting ad sets that don't exclude existing customers or recent buyers.
- Several ad sets aiming at the same or nearly the same audience (they bid
  against each other).
- Retargeting audiences that are too small to deliver, or windows so long
  (180 days) that they are no longer warm.
- Lookalikes built on a weak source (all visitors) when a customer or
  purchaser source exists.
- No retargeting at all in an account with meaningful traffic.

## 4. Creative

Pull insights by ad. Use `tool_get_ad_preview` for the few ads you discuss.

- Share of spend on the top ad in each ad set. One ad taking nearly all of it
  with nothing new in 30 days is a fatigue risk.
- Ads whose click rate has fallen period over period while frequency rose.
- Format mix: is everything one format (all static, or all video)?
- Ads still running that point to a broken or redirected landing page. Check
  the final URLs of the top ads.

## 5. Tracking

Pull pixels (`tool_get_pixels`).

- No pixel, or a pixel with no recent activity.
- The event campaigns optimise for is not firing, or fires far more or less
  often than the business's own numbers suggest (ask the user for a rough
  order or lead count to compare against).
- The same event counted twice (browser and server without deduplication):
  results roughly double the real figure is the sign.
- Campaigns optimising for an upper-funnel event (view content, add to cart)
  when enough purchases or leads exist to optimise for the real one.

## Report

Lead with the findings, not the method:

1. **Three to seven findings**, most valuable first. For each: what you saw,
   the numbers (with the dates and the account), what you would change, and a
   rough estimate of what it is worth, labelled as an estimate.
2. **What looks healthy**, in a few lines, so the user knows it was checked.
3. **What you could not check** and why (a breakdown that wasn't available, a
   number the user needs to confirm).

Rules:

- Say "likely" where the data only suggests a cause. Don't claim that a change
  caused a result without checking it; `check_change` tests that for free.
- Make no changes in this skill. If the user wants one made, state the exact
  change and wait for their yes. Cogny records each change and measures it
  afterwards.
- Keep the account's own currency. Don't mix periods in one comparison.
