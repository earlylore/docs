# Research method

Public references reviewed on **2026-12-16**:

- <https://earlylore.com/methodology>
- <https://earlylore.com/llms.txt>
- <https://earlylore.com/blog/how-to-validate-a-saas-idea>
- <https://earlylore.com/zh/blog/how-to-validate-a-saas-idea>

A useful research record answers three questions: **what was observed, when it was checked, and what that evidence can support.**

## What a research record contains

| Field | Meaning |
|---|---|
| Observed object | The product, brand studio, creator, category, or official page |
| Signal | Traffic estimate with its month (`YYYY-MM`), pricing captured from a public page (`captured_at`), or revenue when a verified or disclosed source exists |
| Evidence | Source link, observation date, and captured plan or design attributes |
| Boundary | What the record does not show, including `null` / undisclosed revenue |

Records are re-checked when current product data is refreshed. An observation stays separate from a conclusion drawn from it. EarlyLore's own pages ask for the same habit: keep the observation month, source, and scope on every cited figure.

## What the public product is for

- Compare an idea against live products, categories, pricing benchmarks, Official Brand Studios (`/brands/<handle>`), AI Product Breakdowns (`/products/<slug>?view=report`), and source-linked records.
- Read an evaluation report you already ran in your account, including the 5-dimension ratings, 8-seat roundtable Core Bet, consensus dealbreakers, and 4-week MVP prescription.
- Inspect first-screen Design DNA and 249-niche pricing benchmarks while designing a page.
- Follow a creator's public portfolio or inspect 1v1 comparisons (`/vs`) and alternatives (`/alternatives`).

EarlyLore does not promise that an idea will succeed. Where a product has not published revenue, the record says so (`null` / undisclosed). Traffic is an estimate, not server logs from the product. Design DNA describes a captured first screen. It is not permission to copy another product's brand, copy, or assets.

All idea evaluations run the same unified **8-seat orthogonal roundtable** and 5-dimension evaluation pipeline. Use the live [/mcp](https://earlylore.com/mcp), [/developers](https://earlylore.com/developers), and [/evaluate](https://earlylore.com/evaluate) pages for current capabilities.

## Research loop

1. **Search.** Describe an idea, product, or website, or open the category, brand studio, and creator directories.
2. **Compare.** Read who already addresses the same job, with pricing, traffic month, and any disclosed revenue.
3. **Evaluate & track.** Run a unified 8-seat evaluation or save notes in the signed-in workspace.
4. **Build from evidence.** When a coding agent is connected, use the hosted MCP server, Intel REST API v1, and the installable skills in [earlylore/earlylore-mcp](https://github.com/earlylore/earlylore-mcp) (`earlylore-product-architect`, `idea-validation`, `startup-signal-check`) or [earlylore-product-architect](../skills/earlylore-product-architect/SKILL.md). The default pass is the two-read lookup in [competitor-lookup.md](competitor-lookup.md). The hosted spec remains <https://earlylore.com/skill.md>. Setup is in [mcp-and-skill.md](mcp-and-skill.md). Missing traffic or revenue stays unknown.
