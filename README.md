# State of SaaS & Developer Launch Readiness (2027 Benchmark)

> Live deterministic 25-point audit of **29 leading developer, open-source SaaS, and AI infrastructure homepages** run on **2026-12-16 14:59 UTC** using [LaunchShield](https://audit.ii-x.com) (0 LLMs, 100% verifiable HTTP headers, HTML structure, legal compliance, EAA accessibility & AI Search GEO `/llms.txt`).

## Executive Summary (Observed Data)

- **Sites Audited Successfully**: `29 / 30`
- **Average Launch Readiness Score**: **`76.3 / 100`**
- **Grade A (`>=90`)**: `7 / 29` (24.1%)
- **Perfect `100 / 100`**: `0 / 29`

Even among elite developer companies, **security headers (CSP), payment/legal trust disclosures (`/refund`), and AI Search readiness (`/llms.txt`)** are routinely missed on production homepages.

## Most Commonly Missed Checks Across Top SaaS Homepages

| Check ID | Category | Check | FAIL | WARN | PASS | Miss Rate |
|---|---|---|---:|---:|---:|---:|
| `SEO-SPEED` | None | Fast Initial Server Response (<= 1,800 ms) | 0 | 26 | 3 | **89.7%** |
| `PAY-REFUND` | None | Refund / Cancellation Policy Disclosure | 0 | 22 | 7 | **75.9%** |
| `A11Y-IMG-ALT` | None | Image Alt-Text Coverage (>= 85%) | 0 | 17 | 12 | **58.6%** |
| `SEC-CSP` | None | Content-Security-Policy (CSP) Header | 0 | 16 | 13 | **55.2%** |
| `SEC-FRAME` | None | Clickjacking Protection (X-Frame-Options / frame-ancestors) | 0 | 13 | 16 | **44.8%** |
| `SEC-NOSNIFF` | None | X-Content-Type-Options: nosniff | 0 | 12 | 17 | **41.4%** |
| `SEO-SITEMAP` | None | XML Sitemap Available (/sitemap.xml) | 0 | 11 | 18 | **37.9%** |
| `GEO-JSONLD` | None | Structured Data (JSON-LD Schema) | 0 | 9 | 20 | **31.0%** |
| `GEO-LLMS` | None | /llms.txt AI Discovery Manifest Present | 0 | 8 | 21 | **27.6%** |
| `SEC-HSTS` | None | Strict-Transport-Security (HSTS) Header | 0 | 7 | 22 | **24.1%** |

## Full Live Leaderboard

| Rank | Site | Category | Score | Grade | PASS | WARN | FAIL | Key Gaps |
|---:|---|---|---:|---|---:|---:|---:|---|
| 1 | [FacturFlow](https://einvoice.ii-x.com) | EU E-Invoice SaaS | **97** | `A` | 24 | 1 | 0 | `SEO-SPEED` |
| 2 | [Twenty CRM](https://twenty.com) | Open-Source CRM | **93** | `A` | 23 | 2 | 0 | `A11Y-IMG-ALT, SEO-SPEED` |
| 3 | [Apify](https://apify.com) | Automation Store | **92** | `A` | 23 | 2 | 0 | `PAY-REFUND, SEO-SPEED` |
| 4 | [Formbricks](https://formbricks.com) | Open-Source SaaS | **92** | `A` | 23 | 2 | 0 | `PAY-REFUND, SEO-SPEED` |
| 5 | [Infisical](https://infisical.com) | Secrets OSS | **92** | `A` | 23 | 2 | 0 | `PAY-REFUND, SEO-SPEED` |
| 6 | [Creem](https://creem.io) | Merchant of Record | **91** | `A` | 22 | 3 | 0 | `SEC-NOSNIFF, A11Y-IMG-ALT, SEO-SPEED` |
| 7 | [LaunchShield](https://audit.ii-x.com) | Pre-Launch Auditor | **91** | `A` | 23 | 2 | 0 | `GEO-LLMS, SEO-SPEED` |
| 8 | [Plane](https://plane.so) | Open-Source PM | **88** | `B` | 22 | 3 | 0 | `SEC-CSP, PAY-REFUND, SEO-SPEED` |
| 9 | [Trigger.dev](https://trigger.dev) | Background Jobs | **88** | `B` | 21 | 4 | 0 | `SEC-NOSNIFF, GEO-OG, SEO-TITLE, SEO-SPEED` |
| 10 | [Payload CMS](https://payloadcms.com) | Next.js CMS | **86** | `B` | 21 | 4 | 0 | `SEC-NOSNIFF, PAY-REFUND, GEO-JSONLD, GEO-CANONICAL` |
| 11 | [Supabase](https://supabase.com) | BaaS / Postgres | **84** | `B` | 21 | 4 | 0 | `PAY-REFUND, A11Y-IMG-ALT, SEO-TITLE, SEO-SPEED` |
| 12 | [Resend](https://resend.com) | Email API | **83** | `B` | 21 | 3 | 0 | `PAY-REFUND, A11Y-VIEWPORT, SEO-SPEED` |
| 13 | [Vercel](https://vercel.com) | Hosting / Frontend | **81** | `B` | 20 | 5 | 0 | `PAY-REFUND, A11Y-VIEWPORT, A11Y-IMG-ALT, SEO-SITEMAP, SEO-SPEED` |
| 14 | [Next.js](https://nextjs.org) | Framework | **80** | `B` | 20 | 5 | 0 | `PAY-REFUND, A11Y-IMG-ALT, GEO-ROBOTS, SEO-SITEMAP, SEO-SPEED` |
| 15 | [n8n](https://n8n.io) | Automation | **79** | `C` | 20 | 5 | 0 | `SEC-CSP, A11Y-IMG-ALT, GEO-LLMS, SEO-DESC, SEO-SPEED` |
| 16 | [Cal.com](https://cal.com) | Open-Source SaaS | **75** | `C` | 18 | 7 | 0 | `SEC-CSP, SEC-NOSNIFF, SEC-FRAME, PAY-REFUND, A11Y-IMG-ALT` |
| 17 | [Directus](https://directus.io) | Headless CMS | **74** | `C` | 18 | 7 | 0 | `SEC-CSP, SEC-FRAME, PAY-REFUND, A11Y-IMG-ALT, A11Y-H1` |
| 18 | [Strapi](https://strapi.io) | Headless CMS | **74** | `C` | 18 | 7 | 0 | `SEC-CSP, SEC-NOSNIFF, SEC-FRAME, PAY-REFUND, A11Y-IMG-ALT` |
| 19 | [Appwrite](https://appwrite.io) | BaaS OSS | **73** | `C` | 17 | 8 | 0 | `SEC-HSTS, SEC-CSP, SEC-NOSNIFF, SEC-FRAME, PAY-REFUND` |
| 20 | [Medusa](https://medusajs.com) | Commerce OSS | **72** | `C` | 18 | 6 | 0 | `SEC-CSP, SEC-FRAME, PAY-REFUND, A11Y-IMG-ALT, A11Y-H1` |
| 21 | [Coolify](https://coolify.io) | Self-Hosting OSS | **69** | `C` | 16 | 8 | 0 | `SEC-HSTS, SEC-CSP, SEC-NOSNIFF, SEC-FRAME, A11Y-IMG-ALT` |
| 22 | [PostHog](https://posthog.com) | DevTools SaaS | **69** | `C` | 17 | 6 | 0 | `SEC-CSP, SEC-NOSNIFF, SEC-FRAME, PAY-REFUND, A11Y-IMG-ALT` |
| 23 | [Documenso](https://documenso.com) | Open-Source SaaS | **68** | `C` | 17 | 8 | 0 | `SEC-CSP, SEC-FRAME, PAY-REFUND, A11Y-IMG-ALT, A11Y-H1` |
| 24 | [Plausible](https://plausible.io) | Analytics SaaS | **66** | `C` | 16 | 9 | 0 | `SEC-HSTS, SEC-CSP, SEC-NOSNIFF, SEC-FRAME, PAY-REFUND` |
| 25 | [Astro](https://astro.build) | Framework | **63** | `D` | 15 | 10 | 0 | `SEC-HSTS, SEC-CSP, SEC-NOSNIFF, SEC-FRAME, PAY-REFUND` |
| 26 | [FastAPI](https://fastapi.tiangolo.com) | Python Framework | **55** | `D` | 14 | 9 | 0 | `SEC-HSTS, SEC-CSP, SEC-FRAME, PAY-REFUND, GEO-LLMS` |
| 27 | [PocketBase](https://pocketbase.io) | BaaS OSS | **49** | `F` | 13 | 10 | 0 | `SEC-HSTS, SEC-CSP, PAY-REFUND, A11Y-H1, GEO-LLMS` |
| 28 | [Svelte](https://svelte.dev) | Framework | **46** | `F` | 11 | 11 | 0 | `SEC-CSP, SEC-NOSNIFF, SEC-FRAME, PAY-REFUND, A11Y-H1` |
| 29 | [Hono](https://hono.dev) | Edge Framework | **43** | `F` | 10 | 12 | 0 | `SEC-HSTS, SEC-CSP, SEC-NOSNIFF, SEC-FRAME, PAY-REFUND` |

## Test Your Own Site in 10 Seconds (Free + GitHub Action + MCP)

- **Instant Live Audit**: [https://audit.ii-x.com](https://audit.ii-x.com) (25 deterministic checks: Security & Secret Leaks, Stripe/Creem Payment Approval, EAA/WCAG Accessibility, AI Search GEO `/llms.txt`)
- **Automate on Every PR (GitHub Action)**: `uses: iix-ai/launchshield-action@v1`
- **Run Inside Claude / Cursor (MCP Server)**: [iix-ai/launchshield-mcp](https://github.com/iix-ai/launchshield-mcp) (Listed on [Glama](https://glama.ai/mcp/servers/iix-ai/launchshield-mcp))

---
*Methodology: Public GET/HEAD requests only, no credentialed probes, no intrusive scanning. Scores reflect homepage-level deterministic checks on the scan date above.*
