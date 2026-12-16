# EarlyLore changelog

User-facing changes published on the [public changelog](https://earlylore.com/changelog) and [/pricing](https://earlylore.com/pricing). Each product date below is the date printed on those pages. Labels v1.5–v1.13 mirror the public changelog.

**Documentation sync: 2026-12-16.** Aligned with <https://earlylore.com/changelog>, <https://earlylore.com/pricing>, <https://earlylore.com/developers>, <https://earlylore.com/mcp>, <https://earlylore.com/terms>, <https://earlylore.com/privacy>, and <https://earlylore.com/about>.

<!-- changelog:start -->
## 2026-12-07

- **Updated Max plan pricing on [/pricing](https://earlylore.com/pricing):** Max is priced at **$39** first month, then **$79/mo** (`$588/yr`), with **10,000 full dossiers/month** and **1,000 shared REST + MCP calls/day** (including 50-domain `/api/v1/intel/domains/batch`). Pro is priced at **$9** first month, then **$19/mo** (`$144/yr`), with **1,000 full dossiers/month** and **200 Agent MCP calls/day**. Free (`$0`) includes **3 basic dossiers/day + 1 daily free sample**, **1 lifetime full AI breakdown unlock**, **1 lifetime 8-seat AI idea evaluation**, and **20 Agent MCP calls/day**.
- **Unified full-quality evaluations & expanded catalog scope:** All accounts run the unified 8-seat AI idea evaluation quality across **560,000+** tracked software products, **249** niches, and **130,000+** Design DNA profiles, alongside AI Product Breakdowns (`/products/<slug>?view=report`) and Official Brand Studios (`/brands/<handle>`).

## 2026-12-02

Public changelog label: v1.13, "Pricing Convergence, Intel REST API & Platform-Wide UI Polish".

- **Pricing Convergence & Bilingual EN/ZH Surface:** Converged public pricing into Free / Pro / Max subscriptions plus optional **30-day & 1-year one-time passes** (card, Apple Pay, Google Pay, Alipay, WeChat Pay; zero auto-renewal), retired pay-per-evaluation packs, standalone API packs, and the 7-day Pro Trial, and converged the web app to bilingual **English (`/`) + Simplified Chinese (`/zh`)** (with `301` redirects from retired `/zh-TW`, `/ja`, `/ko`, `/es`, `/pt`, `/fr`, and `/de` routes).
- **Intel REST API v1 (`/developers`):** Unified `el_live_` tokens with full domain dossiers, Design DNA tokens, OpenAPI 3.1 (`/api/openapi.json`), **8 token-free demo domains**, and 50-domain `POST /api/v1/intel/domains/batch` lookups (Max).
- **Platform & Agent Discovery Polish:** Upgraded Live API Explorer, added confirmation guards on destructive API key actions, and refreshed `/llms.txt`, `/mcp-quickstart.md`, and `/skill.md`.

## 2026-11-23

- **Terms of Service (`/terms`), Privacy Policy (`/privacy`), About (`/about`) & Footer disclosures:** Added refund policy and request workflow, automatic fault credit restoration, PRC governing law and venue, concrete retention schedules (email codes 7 days, session cookies 30 days, SHA-256 MCP keys, deleted workspaces 30 days, billing/tax records 5–7 years, operational logs 12–24 months), AI sub-processor terms, and studio entity details (Kai Jiang / Dancheng County Qiannuo Network Technology Studio, Dancheng County, Zhoukou City, Henan Province, China).

## 2026-11-22

Public changelog label: v1.12, "Software Alternatives (/alternatives), 1v1 Battlecards (/vs), and 13-Tool MCP Expansion".

- Launched `/alternatives` hubs for 140+ commercial software incumbents and `/vs` empirical 1v1 product battlecards comparing Vaneform monthly visits, TrustMRR verified MRR, starter pricing, acquisition channels, and open-source challengers.
- Expanded `/api/mcp` to **13 hosted tools** by adding `earlylore_get_incumbent_alternatives` and `earlylore_get_product_comparison`, plus full `SKILL.md` delivery via `earlylore://skill/product-architect`.
- Added `/alternatives` and `/vs` to `Accept: text/markdown` content negotiation and allowed `/api/mcp/server-card` in `robots.txt`.

## 2026-11-21

Public changelog label: v1.11, "2026-11-21 Plan Quota Calibration and Internationalization Cleanup".

- Standardized legacy `es`/`pt`/`fr`/`de` prefixes with 301 redirects, removed untranslated Chinese taglines outside Chinese locales, and aligned canonical/hreflang tags across UI and corpus pages (superseded on 2026-12-02 by v1.13's unified EN/ZH model and subscription convergence).

## 2026-11-10

Public changelog label: v1.10, "Verified Revenue Quick Lenses (<10K Visits High-ARPU Gems), Auto-Deep Evaluation Default & Competitor Case Studies".

- Added Verified Revenue quick lenses inside `/products?list=revenue` (`<10K` visits high-ARPU dark horses, Rising revenue stars, `$10K–$50K` and `$50K+` MRR bands).
- Published 4 head-to-head research comparisons and COSS / lean micro-SaaS case studies on `/blog`.

## 2026-11-08

Public changelog label: v1.9, "8-Seat Orthogonal Argon Roundtable & Brand Studio".

- Consolidated idea evaluation around the 8-seat orthogonal roundtable (4 domain experts and 4 buyers) and MVP blueprint.
- `/design` added the App Logo & Icon Studio and the AI naming studio with catalog collision checks and live multi-TLD DNS checks.

## 2026-11-07

Public changelog label: v1.8, "Dynamic Share Posters, Full-Spectrum Revenue Evidence & Research Guides".

- Revenue evidence tiered into verified MRR, verified 30-day/ARR payment feeds, and dated founder disclosures with the original quote.
- Public pages gained share cards (`1200×630` Open Graph) and QR posters (`1080×1350`); launched `/blog`, `/changelog`, `/llms.txt`, and bilingual `/sitemap.xml`.

## 2026-11-06

Public changelog label: v1.7, "Argon Idea Evaluation Engine, MCP Server & Claude Code Skill".

- Launched the hosted HTTP MCP server at `/api/mcp`, guide at `/mcp`, and skill spec at `/skill.md` (subsequently expanded to 13 tools in `v1.12`), alongside founder domain claim + Stealth Mode.

## 2026-11-05

Public changelog label: v1.6, "First-Fold Design DNA Profiles, 12 Style Playbooks & Trending Feed".

- `/design` published computed desktop (`1440×900`) and mobile (`390×844`) first-screen styles across 12 visual playbooks (expanded to 130K+ analyzed sites today), style craft notes, copyable design briefs, and `/trending`.

## 2026-11-04

Public changelog label: v1.5, "Research Notes Drawer, 1-on-1 AI Product Chats & Monthly Market Reports".

- Organized signed-in workspaces around chats, following, and `/notes`, and launched monthly market reports at `/reports`.

## 2026-10-18

- Per-language `1200×630` social cards, Chinese hreflang and structured data polish; field-note layout fixed on tablets.

## 2026-10-17

- Initial research preview live in English and Chinese with Vaneform credited as the traffic data source.
<!-- changelog:end -->
<!-- docs-sync: 2026-12-16 -->
