> **This is the official EarlyLore docs and public resources repository.** The EarlyLore application source is proprietary and is not published here. For the dedicated hosted MCP configuration, Intel REST snippets, and Agent Skills repo, see [earlylore/earlylore-mcp](https://github.com/earlylore/earlylore-mcp); for open CC BY 4.0 SaaS/Design benchmark CSV & JSON snapshots, see [earlylore/saas-benchmarks](https://github.com/earlylore/saas-benchmarks). [CC BY 4.0](LICENSE) covers the text in this repository.

# EarlyLore

[![EarlyLore MCP connector](https://glama.ai/mcp/connectors/io.github.jiangqizheng/earlylore/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.jiangqizheng/earlylore)
[![MCP Badge](https://lobehub.com/badge/mcp/earlylore-earlylore-mcp)](https://lobehub.com/mcp/earlylore-earlylore-mcp)
[![MCPVault: claimed](https://mcpvault.io/badge/earlylore-mcp.svg)](https://mcpvault.io/servers/earlylore-mcp/health?utm_source=external_badge&utm_medium=referral&utm_campaign=mcp_health_report)
[![Context7](https://img.shields.io/badge/Context7-indexed-0f766e)](https://context7.com/earlylore/docs)

**[EarlyLore](https://earlylore.com/) is live in commercial production.** It is a product-discovery, idea-validation, and competitive-intelligence workspace used to validate a software idea against live products, pricing benchmarks, website traffic estimates, first-fold Design DNA, Official Brand Studios, and AI Product Breakdowns—and to bring that evidence into coding agents via the **Intel REST API v1** and the **13-tool Streamable HTTP MCP server**.

Public pages were synced for this file on **2026-12-16**. The public changelog's latest dated entry is **v1.13 (2026-12-02)**, with live pricing updated on **2026-12-07** on [/pricing](https://earlylore.com/pricing).

![EarlyLore mark](https://earlylore.com/earlylore-mark.png)

## What the public product covers

The authoritative short index is [earlylore.com/llms.txt](https://earlylore.com/llms.txt) (extended reference: [llms-full.txt](https://earlylore.com/llms-full.txt)). All public figures use consistent definitions across the website, Intel REST API, MCP server, and public docs:

| Metric / Topic | Unified public scope | Canonical page |
| --- | --- | --- |
| Total tracked catalog | **560,000+ (`560K+`)** tracked software products | [/products](https://earlylore.com/products) |
| Categories & creators | **249** taxonomy niches (`248` public browsable excluding `adult`) · **90,000+** creators | [/categories](https://earlylore.com/categories) · [/creators](https://earlylore.com/creators) |
| First-fold Design DNA | **130,000+ (`130K+`)** analyzed sites across **12** visual styles (`:root` CSS tokens & hero patterns) | [/design](https://earlylore.com/design) |
| AI Idea Evaluations | Unified **8-seat** orthogonal roundtable + 5-dimension ratings & 4-week MVP blueprint | [/evaluate](https://earlylore.com/evaluate) |
| AI Product Breakdowns | Deep positioning, GTM, pricing & moat teardowns for live products | [/products/stripe-com?view=report](https://earlylore.com/products/stripe-com?view=report) |
| Official Brand Studios | Verified X brand studio profiles & public product rosters | [/brands](https://earlylore.com/brands) |
| Revenue evidence | **10,000+** products with disclosed or payment-verified revenue (~3.6% of browse products; optional dimension, undisclosed when absent) | [/products?list=revenue](https://earlylore.com/products?list=revenue) |
| Intel REST API v1 | OpenAPI 3.1 (`/api/openapi.json`), **8 token-free demo domains**, single-domain & 50-domain `/batch` (Max) | [/developers](https://earlylore.com/developers) |
| Hosted MCP & Agent Skills | **13 hosted MCP tools** at `https://earlylore.com/api/mcp` + `earlylore-product-architect`, `idea-validation`, and `startup-signal-check` | [/mcp](https://earlylore.com/mcp) · [/skill.md](https://earlylore.com/skill.md) |
| Markdown & RSS feeds | Public research routes serve `text/markdown` (via `.md` suffix or `Accept: text/markdown`) + `/rss.xml` | [/llms.txt](https://earlylore.com/llms.txt) · [/rss.xml](https://earlylore.com/rss.xml) |

Traffic figures are provider estimates from [Vaneform](https://vaneform.com) and require an observation month (`YYYY-MM`). Revenue is cited only when payment-verified or publicly disclosed with a source and date. Missing revenue means undisclosed.

## Key pages

| Page | URL |
| --- | --- |
| Home (English) | <https://earlylore.com/> |
| 中文首页 | <https://earlylore.com/zh> |
| Evaluate an idea | <https://earlylore.com/evaluate> |
| Products directory (560K+) | <https://earlylore.com/products> |
| Software categories (249) | <https://earlylore.com/categories> |
| Official Brand Studios | <https://earlylore.com/brands> |
| Software alternatives (140+ incumbents) | <https://earlylore.com/alternatives> |
| 1v1 comparisons | <https://earlylore.com/vs> |
| Design DNA showcase (130K+) | <https://earlylore.com/design> |
| Open-source & COSS | <https://earlylore.com/open-source> |
| Monthly market reports & RSS | <https://earlylore.com/reports> · <https://earlylore.com/rss.xml> |
| Plans & pricing | <https://earlylore.com/pricing> |
| Public changelog | <https://earlylore.com/changelog> |
| Research guides | <https://earlylore.com/blog> |
| Intel REST API v1 & OpenAPI 3.1 | <https://earlylore.com/developers> · <https://earlylore.com/api/openapi.json> |
| Hosted MCP guide | <https://earlylore.com/mcp> |
| Official MCP & Skills repo | <https://github.com/earlylore/earlylore-mcp> |
| Open benchmark dataset (CC BY 4.0) | <https://github.com/earlylore/saas-benchmarks> |
| MCP server card | <https://earlylore.com/api/mcp/server-card> |
| Skill spec | <https://earlylore.com/skill.md> |
| LLM index | <https://earlylore.com/llms.txt> |
| About, Methodology, Terms & Privacy | <https://earlylore.com/about> · <https://earlylore.com/methodology> · <https://earlylore.com/terms> · <https://earlylore.com/privacy> |
| Account (personal API key) | <https://earlylore.com/account> |
| English demo | [Research Before You Build](https://www.youtube.com/watch?v=MZESeiHWNgY) |
| 中文演示 | [先看清对手怎么涨起来](https://www.youtube.com/watch?v=j19cvUtrtnY) |
| Traffic data partner | [Vaneform](https://vaneform.com) |

The application and public research corpus are published in **2 active bilingual languages**: English (root `/`) and Simplified Chinese (`/zh`). Legacy `/zh-TW`, `/ja`, `/ko`, `/es`, `/pt`, `/fr`, and `/de` URLs permanently redirect (`301`) to `/zh` or English.

## Docs in this repo

- [Research method](docs/research-method.md)
- [Data sources and attribution](docs/data-sources-and-attribution.md)
- [Hosted MCP and Skill quickstart](docs/mcp-and-skill.md)
- [Look up one competitor](docs/competitor-lookup.md)
- [Skill source of truth](docs/skill-source.md)
- [CHANGELOG.md](CHANGELOG.md)
- [Research guide index](articles/README.md)

## Install the skills & MCP config

Install the focused Agent Skills from [earlylore/earlylore-mcp](https://github.com/earlylore/earlylore-mcp):

```bash
npx skills add earlylore/earlylore-mcp --skill earlylore-product-architect
npx skills add earlylore/earlylore-mcp --skill idea-validation
npx skills add earlylore/earlylore-mcp --skill startup-signal-check
```

Or install the CC BY 4.0 documentation copy at [skills/earlylore-product-architect](skills/earlylore-product-architect/SKILL.md):

```bash
npx skills add earlylore/docs --skill earlylore-product-architect
```

Client config files for Meta Muse, Grok Bot, Claude Code, Cursor, Codex, Antigravity, Windsurf, and Cline live in [earlylore/earlylore-mcp](https://github.com/earlylore/earlylore-mcp). Save-folder aliases `.claude/skills/earlylore/SKILL.md` and `.agents/skills/earlylore/SKILL.md` are also recognized; details are in [docs/skill-source.md](docs/skill-source.md).

The default read-only lookup workflow is documented in [docs/competitor-lookup.md](docs/competitor-lookup.md). The sample response [examples/fast-search.synthetic.json](examples/fast-search.synthetic.json) is synthetic and is an illustration only.

Checks that do not install anything:

```bash
node tests/validate-skill.mjs
node tests/check-skill-drift.mjs
```

## Research guides

Research guides are published bilingually on [/blog](https://earlylore.com/blog) ([中文](https://earlylore.com/zh/blog)). Dates, titles, and bilingual URLs are indexed in [articles/README.md](articles/README.md). The website is the canonical text.

<!-- articles:start -->
- [Web Checkout vs. IAP Break-Even Calculation](https://earlylore.com/blog/web-checkout-vs-in-app-purchase-break-even)
- [SaaS Landing Page & Hero Design Examples](https://earlylore.com/blog/saas-landing-page-design-and-hero-examples)
- [Automate SaaS Research in Meta Muse with MCP](https://earlylore.com/blog/meta-muse-earlylore-mcp-saas-competitor-research)
- [Meta Muse vs Claude Code vs Grok Bot for SaaS](https://earlylore.com/blog/meta-muse-vs-claude-code-vs-grok-bot-saas-intelligence)
- [SaaS Domain Enrichment & Traffic API Guide](https://earlylore.com/blog/saas-domain-enrichment-and-competitor-intelligence-api-guide)
- [3 Semrush Alternatives by SEO Task](https://earlylore.com/blog/semrush-alternatives-for-rank-tracking-traffic-and-backlinks)
- [AI SaaS Pricing: Usage vs Seat vs Hybrid (2026)](https://earlylore.com/blog/ai-saas-pricing-page-teardown-usage-vs-seat)
- [Build an Evidence-Backed SaaS Competitor Matrix](https://earlylore.com/blog/how-to-build-a-saas-competitor-matrix-before-mvp)
- [Developer Tools & MCP Distribution Playbook](https://earlylore.com/blog/mcp-and-api-developer-tools-distribution-playbook)
- [SaaS Competitor Research & 249-Niche Benchmarks](https://earlylore.com/blog/saas-competitor-research-and-249-niche-benchmarks-guide)
- [SaaS Dev Stack Pricing & Alternatives (2026)](https://earlylore.com/blog/saas-dev-stack-pricing-and-alternatives-clerk-resend-supabase-plausible)
- [Indie SaaS Acquisition Channels & Revenue](https://earlylore.com/blog/indie-hacker-acquisition-channels-and-revenue-signals)
- [7 Fastest-Growing Micro-SaaS Niches (2026)](https://earlylore.com/blog/micro-saas-ideas-and-fastest-growing-niches)
- [How to Validate a Startup or SaaS Idea](https://earlylore.com/blog/how-to-validate-a-saas-idea)
- [Best MCP Servers for Cursor & Claude (2026)](https://earlylore.com/blog/best-mcp-servers-for-cursor-claude-code-and-product-research)
- [Best Startup Idea Validation Tools (2026)](https://earlylore.com/blog/best-startup-idea-validation-and-market-research-tools-compared)
- [GEO & llms.txt Playbook for SaaS Products](https://earlylore.com/blog/generative-engine-optimization-and-llms-txt-guide)
- [Cursor vs Windsurf vs Bolt vs Lovable](https://earlylore.com/blog/cursor-vs-windsurf-vs-bolt-vs-lovable-traffic-and-pricing-benchmark)
- [High-ARPU Micro-SaaS Under 10K Visits](https://earlylore.com/blog/lean-high-arpu-micro-saas-case-studies-under-10k-visits)
- [Supabase, Clerk, Resend & PostHog COSS Cases](https://earlylore.com/blog/supabase-clerk-resend-posthog-coss-growth-and-pricing-case-studies)
- [SaaS Competitor Analysis: Traffic & Pricing](https://earlylore.com/blog/saas-competitor-analysis-traffic-and-pricing-monitoring)
- [SaaS Pricing Models & Benchmarks (249 Niches)](https://earlylore.com/blog/saas-pricing-benchmarks-and-models)
- [One-Person AI Company & Solo SaaS Playbook](https://earlylore.com/blog/solo-founder-and-one-person-ai-company-playbook)
- [Vertical AI & Voice Agent SaaS Niches (2026)](https://earlylore.com/blog/vertical-ai-agents-and-voice-agent-saas-niches)
- [Vibe Coding Research with MCP & Claude Code](https://earlylore.com/blog/vibe-coding-market-research-with-mcp-and-claude-code)
<!-- articles:end -->

## Plans, Pricing & Legal Disclosures

Synced on **2026-12-16** against [/pricing](https://earlylore.com/pricing):

- **Free (`$0`)**: Browse Top 15 across all 249 niches & creators, 7-chapter macro overviews (15-row slice previews), 3 basic product dossiers/day + 1 daily free sample, 1 lifetime full AI breakdown unlock, 1 lifetime unified 8-seat AI idea evaluation, single-report Markdown export, 5 AI Copilot turns/day, compare 2 products, and `20` own-workspace Agent MCP calls/day.
- **Pro (`$9` first month, then `$19/month`; or `$144/year`)**: Full 560K+ & creator rankings across all 249 niches, 130K+ Design DNA CSS & prompts, `1,000` full dossiers/month, 30 unified 8-seat AI evaluations/month, fair-use AI breakdowns (100/mo gen cap) & AI Copilot (100/day), 5-way compare, Markdown export, and `200` Agent MCP calls/day.
- **Max (`$39` first month, then `$79/month`; or `$588/year`)**: `10,000` full dossiers/month, 150 AI evaluations/month, 200/day AI Copilot, 300/mo breakdown gens, 8-way compare, CSV/MD batch exports, and `1,000` shared calls/day across Agent MCP, production **Intel REST API v1**, and 50-domain `/api/v1/intel/domains/batch`.
- **Optional 30-Day & 1-Year One-Time Passes**: Available on Pro and Max (USD Card/Apple Pay/Google Pay/Link, HKD Alipay/WeChat Pay/card) with zero auto-renewal. First-order intro rates (`$9` Pro / `$39` Max) apply automatically for new accounts with 0 prior paid plan orders.

Custom data feeds and licensing terms are at <https://earlylore.com/pricing#custom-data-api> (`hello@earlylore.com`).

**Operator & Legal Entities**: EarlyLore is operated by [Kai Jiang](https://jqzdev.com/) through **Dancheng County Qiannuo Network Technology Studio**（郸城县千诺网络技术工作室）, registered in Dancheng County, Zhoukou City, Henan Province, China. Billing, refunds, governing law (PRC), and data retention terms are published at [/about](https://earlylore.com/about), [/terms](https://earlylore.com/terms), and [/privacy](https://earlylore.com/privacy) (`support@earlylore.com` · `hello@earlylore.com` · `security@earlylore.com`).

## License

Text in this repository is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribute EarlyLore and link to the specific `earlylore.com` page you used. The EarlyLore application, its source code, private account data, and the live catalog are not licensed by this repository.

## 中文

**[EarlyLore](https://earlylore.com/zh) 现已正式商业化运营**，用于在写代码之前对照真实软件产品做立项验证与竞品调研。公开站点提供统一 8 席 AI 立项评估（`/evaluate`）、56 万+ 产品与 9 万+ 创作者目录、AI 产品深度拆解（`/products/<slug>?view=report`）、官方 X 品牌工作室（`/brands/<handle>`）、13 万+ 首屏 Design DNA（`/design`）、平替图谱（`/alternatives`）、1v1 对比战卡（`/vs`）、Intel REST API v1（`/developers`，含 8 个免密钥示例域名）与 13 工具托管 MCP 服务（`/api/mcp`）。本仓库同步公开说明，应用源码不在这里；独立 MCP 配置与 Agent Skills 仓库请看 [earlylore/earlylore-mcp](https://github.com/earlylore/earlylore-mcp)，开放 SaaS 与 Design DNA 基准数据集请看 [earlylore/saas-benchmarks](https://github.com/earlylore/saas-benchmarks)。

本文件对照公开页面的同步日期是 **2026-12-16**。网站采用双语架构（英文 `/` 与简体中文 `/zh`）。免费版（`$0`）含每日 3 份基础档案 + 1 篇限免样本、1 次完整 AI 拆解与 1 次 8 席 AI 立项评估、每日 20 次 Agent MCP；**Pro** 首月 `$9`（次月 `$19/月` 或 `$144/年`，每月 1,000 份档案、每日 200 次 MCP）；**Max** 首月 `$39`（次月 `$79/月` 或 `$588/年`，每月 10,000 份档案、每日 1,000 次 REST API 与 MCP 共用额度及 50 域名批量补全），另提供支持支付宝与微信支付的 30 天 / 1 年一次性通行证（到期不续费）。流量来自 Vaneform 估算并带观察月份；缺失收入记录表示未公开披露。

托管 MCP 说明见 [docs/mcp-and-skill.md](docs/mcp-and-skill.md)，运营主体（Kai Jiang / 郸城县千诺网络技术工作室，中国河南省周口市郸城县，[jqzdev.com](https://jqzdev.com/)）、退款政策与数据保留细则见 <https://earlylore.com/zh/about>、<https://earlylore.com/zh/terms> 与 <https://earlylore.com/zh/privacy>（`hello@earlylore.com` · `support@earlylore.com`）。

本仓库文字使用 [CC BY 4.0](LICENSE)。该许可仅覆盖文档正文，商业产品源码、账户数据与线上全库版权归 EarlyLore 所有。
