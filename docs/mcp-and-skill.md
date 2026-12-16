# Hosted MCP server and Skill

Reviewed and synced on **2026-12-16** against <https://earlylore.com/mcp>, <https://earlylore.com/zh/mcp>, <https://earlylore.com/developers>, <https://earlylore.com/skill.md>, <https://earlylore.com/llms.txt>, and <https://earlylore.com/pricing>. For ready-to-copy client config files (`Meta Muse`, `Grok Bot`, `Claude Code`, `Cursor`, `generic-mcp`), the MCP Registry card (`server.json`), and all three installable Agent Skills, see [earlylore/earlylore-mcp](https://github.com/earlylore/earlylore-mcp).

This repository also keeps a [CC BY 4.0](../LICENSE) installable lookup skill at [earlylore-product-architect](../skills/earlylore-product-architect/SKILL.md). How the website copy and docs copy compare is recorded in [skill-source.md](skill-source.md).

No authenticated call was made to the MCP endpoint while writing this page. Examples use the placeholder `el_live_YOUR_TOKEN` only.

## Endpoint and key

EarlyLore hosts a stateless Streamable HTTP MCP server (`com.earlylore/research`, `13` tools) and the **Intel REST API v1** for coding agents and research bots.

| Item | Value |
| --- | --- |
| Endpoint | `https://earlylore.com/api/mcp` |
| Auth | `Authorization: Bearer el_live_...` |
| Server card | <https://earlylore.com/api/mcp/server-card> (`/.well-known/mcp/server-card.json`) |
| OpenAPI 3.1 (REST API v1) | <https://earlylore.com/api/openapi.json> · <https://earlylore.com/developers> |
| AI catalog & skills index | <https://earlylore.com/.well-known/ai-catalog.json> · <https://earlylore.com/.well-known/agent-skills/index.json> |
| Where the key is created | <https://earlylore.com/account> |
| Product guide | <https://earlylore.com/mcp> ([中文](https://earlylore.com/zh/mcp)) |
| Hosted setup & Skills repo | <https://github.com/earlylore/earlylore-mcp> |
| Skill spec | <https://earlylore.com/skill.md> |
| Installable Skills | `earlylore-product-architect` · `idea-validation` · `startup-signal-check` |

Personal tokens start with `el_live_`, are hashed at rest (SHA-256), and consume the same account quotas as web evaluation reports, Design DNA extractions, and full product dossiers. Keep real tokens local—never commit one to Git or paste one into a pull request.

Eight curated demo domains (`cal.com`, `linear.app`, `clerk.com`, `raycast.com`, `postiz.com`, `resend.com`, `linkie.bio`, `turbostarter.dev`) work token-free on `GET https://earlylore.com/api/v1/intel/domain/{domain}` and `GET https://earlylore.com/api/v1/intel/design-dna/{domain}`. Full-catalog REST and 50-domain `POST /api/v1/intel/domains/batch` lookups are included on **Max**. Bulk custom feeds are documented on <https://earlylore.com/pricing#custom-data-api> (`hello@earlylore.com`). Vaneform's separate API and MCP docs are linked from [data-sources-and-attribution.md](data-sources-and-attribution.md).

Supported clients include **Meta Muse, Grok Bot, Claude Code, Codex, Cursor, Antigravity, Windsurf, and Cline**, plus any MCP client supporting Streamable HTTP (`2025-11-25`, `2025-06-18`, `2025-03-26`) with a Bearer token.

## Connect Claude Code

```bash
claude mcp add --transport http earlylore https://earlylore.com/api/mcp \
  --header "Authorization: Bearer el_live_YOUR_TOKEN"
```

## Connect Cursor, Codex, Antigravity, Windsurf, Cline, Meta Muse, or Grok Bot

Add this JSON block to `.cursor/mcp.json` (Cursor), `mcp_config.json` (Antigravity), or your client's `mcpServers` config (templates in [earlylore/earlylore-mcp/configs](https://github.com/earlylore/earlylore-mcp/tree/main/configs)):

```json
{
  "mcpServers": {
    "earlylore": {
      "url": "https://earlylore.com/api/mcp",
      "headers": {
        "Authorization": "Bearer el_live_YOUR_TOKEN"
      }
    }
  }
}
```

## Install the Agent Skills

Install from [earlylore/earlylore-mcp](https://github.com/earlylore/earlylore-mcp):

```bash
npx skills add earlylore/earlylore-mcp --skill earlylore-product-architect
npx skills add earlylore/earlylore-mcp --skill idea-validation
npx skills add earlylore/earlylore-mcp --skill startup-signal-check
```

Or install the CC BY 4.0 lookup skill from this repository:

```bash
npx skills add earlylore/docs --skill earlylore-product-architect
```

Save-folder aliases on `.claude/skills/earlylore/SKILL.md` and `.agents/skills/earlylore/SKILL.md` also work locally; see [skill-source.md](skill-source.md).

The default safe lookup flow reads only public catalog evidence ([competitor-lookup.md](competitor-lookup.md)); saving notes, running new evaluations, live capture, and paid Design DNA extraction should wait for explicit user intent.

## Access and usage on 2026-12-16

Synced with <https://earlylore.com/pricing> and <https://earlylore.com/mcp>:

| Plan | Price | MCP / API calls | Product dossiers | Key allowances |
| --- | --- | --- | --- | --- |
| **Free** | `$0` | `20 / day` Agent MCP | `3 / day` basic (+ 1 daily free sample) | 1 lifetime AI breakdown unlock · 1 lifetime 8-seat AI evaluation · 5 AI Copilot turns/day · Compare 2 |
| **Pro** | `$9` first month, then `$19/mo` (`$144/year`) | `200 / day` Agent MCP | `1,000 / month` full dossiers | Unlimited Design DNA · 30 unified 8-seat AI evaluations/mo · 100 AI Copilot turns/day · Compare 5 · Export |
| **Max** | `$39` first month, then `$79/mo` (`$588/year`) | `1,000 / day` REST API & MCP shared (+ 50-domain `/batch`) | `10,000 / month` full dossiers | Unlimited Design DNA · 150 AI evaluations/mo · 200 AI Copilot turns/day · Compare 8 · CSV/MD batch exports |

Optional **30-Day** and **1-Year One-Time Passes** are available on Pro and Max with zero auto-renewal (card, Apple Pay, Google Pay, Link, Alipay, and WeChat Pay). First-order intro pricing (`$9` Pro / `$39` Max) applies automatically for new accounts with 0 prior paid plan orders. Always confirm <https://earlylore.com/pricing> before purchasing.

## Tools and quotas (13 tools)

Argument schemas are documented in [the skill tool reference](../skills/earlylore-product-architect/references/tools.md).

| Tool | Availability | Quota cost |
| --- | --- | --- |
| `earlylore_list_my_workspace` | All plans | Daily MCP call (no evaluation or dossier credit) |
| `earlylore_get_evaluation` | All plans | Daily MCP call (reads stored report) |
| `earlylore_get_design_dna` | Free / Pro / Max (130K+ analyzed sites) | Design DNA allowance on Free; unlimited on Pro / Max |
| `earlylore_get_niche_benchmark` | Pro / Max (249 niches) | Daily MCP call |
| `earlylore_search_products` | Free top results; Pro / Max full filters across 560K+ products | Daily MCP call |
| `earlylore_inspect_product` | Free 3/day basic + sample; Pro 1,000/mo; Max 10,000/mo | Monthly dossier quota (with deduplication) |
| `earlylore_inspect_creator` | Free profiles; Pro / Max full filters | Daily MCP call |
| `earlylore_get_market_pulse` | Free macro view; Pro / Max 249 niches | Daily MCP call |
| `earlylore_compare_products` | Free 2 / Pro 5 / Max 8 products | Monthly dossier quota for new inspections |
| `earlylore_save_note_or_evaluate` | Notes on all plans; new evaluations consume eval credits | Notes free; new evaluations consume an eval credit |
| `earlylore_get_marketing_playbook` | Free macro view & samples; Pro / Max 249 niches | Daily MCP call |
| `earlylore_get_incumbent_alternatives` | All plans (140+ commercial software incumbents) | Daily MCP call |
| `earlylore_get_product_comparison` | All plans (empirical 1v1 battlecards) | Daily MCP call |

The live `earlylore_get_evaluation` blueprint summarizes EarlyLore's unified 8-seat AI evaluation architecture (5-dimension scores, Core Bet, consensus dealbreakers, two strategic paths, 4-week MVP prescription, and expert/buyer roundtable).

## Example: evaluation prescription to a hero and pricing page

This matches Workflow A in `/skill.md` and requires a completed evaluation stored in the workspace linked to your API key:

1. Connect MCP with your personal key (`el_live_YOUR_TOKEN`).
2. Run the prompt below so the agent calls `earlylore_get_evaluation` and `earlylore_get_design_dna` (plus `earlylore_get_niche_benchmark` on Pro or Max):

```text
Call earlylore_get_evaluation to read my latest completed idea evaluation report.
Extract the Core Bet and the MVP prescription (headline, subheadline, and tier structure),
and keep the consensus dealbreakers out of the MVP scope.
Then call earlylore_get_design_dna for the style or competitor named in that report,
and apply the returned :root CSS variables to this project's global styles.
Build the hero and pricing page for this project.
Keep the product name, copy, and assets original to this project.
```

The skill's additional published workflows on `/skill.md` are:

- **Workflow B**: Search the 560K+ catalog and inspect a competitor dossier, alternatives, 1v1 comparisons, and optional Design DNA.
- **Workflow C**: Audit your local landing page and pricing against live competitors and optionally write workspace notes via `earlylore_save_note_or_evaluate`.
- **Workflow D**: Draft channel launch posts from your local repo using `earlylore_get_marketing_playbook`.

For a read-only walkthrough, see [competitor-lookup.md](competitor-lookup.md), [Automate SaaS & AI Competitor Research in Meta Muse](https://earlylore.com/blog/meta-muse-earlylore-mcp-saas-competitor-research), and [Vibe Coding with Market Intelligence](https://earlylore.com/blog/vibe-coding-market-research-with-mcp-and-claude-code) ([中文](https://earlylore.com/zh/blog/vibe-coding-market-research-with-mcp-and-claude-code)).
