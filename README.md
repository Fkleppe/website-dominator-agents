# Website Dominator Agent for Claude Code

**The most comprehensive SEO audit system you can run inside Claude Code.** One orchestrator agent coordinates 7 specialized sub-agents in parallel to audit your website across 10 categories — then delivers a scored, prioritized action plan.

Built for developers and SEO professionals who want real data, not guesswork.

---

## What It Does

You say: *"Run a full SEO audit on mysite.com"*

Website Dominator spawns 7 specialized agents **in parallel**, each analyzing a different aspect of your site with real tools — not just reading HTML and guessing. When they're done, the orchestrator synthesizes everything into a single scored report with a prioritized action plan.

### What You Get

```
Website Audit: mysite.com — 2026-04-09

Overall: 72/100 (C)

Category Scores
| #  | Category              | Score | Grade |
|----|----------------------|-------|-------|
| 1  | Technical SEO        | 85    | B     |
| 2  | On-Page SEO          | 78    | C     |
| 3  | Content Quality      | 65    | D     |
| ...                                       |
| 10 | Growth Strategy      | 45    | F     |

Critical Issues (3)
1. No hreflang reciprocals on /de/ pages — Confirmed — [exact fix]
2. LCP 4.2s on mobile (hero image unoptimized) — Confirmed — [exact fix]
3. 23 broken internal links found — Confirmed — [list]

Growth Opportunities (Q&S Playbook)
- 8 pages are Magic Pill candidates (stale, should republish on new URLs)
- No interactive tools found (calculators are most AI-resilient content)
- Zero video content (YouTube is #1 cited source in LLMs)
- Bing Webmaster Tools not configured (free AI citation data)
```

Every finding includes a **confidence level** (Confirmed / Likely / Hypothesis) and a **specific fix instruction** — not vague advice like "improve your content."

---

## Architecture

```
website-dominator (Opus) ─── orchestrator, synthesis, scoring
│
├── seo-technical    (Sonnet) ─── crawlability, indexability, robots.txt,
│                                  llms.txt, AI crawlers, security, redirects,
│                                  image optimization, broken link crawling
│
├── seo-content      (Sonnet) ─── E-E-A-T signals, readability, content depth,
│                                  AI citation readiness, thin/duplicate content,
│                                  search intent classification, 70% Rule check
│
├── seo-schema       (Sonnet) ─── JSON-LD validation, schema.org types,
│                                  entity consistency, Knowledge Graph signals
│
├── seo-sitemap      (Sonnet) ─── XML sitemap validation, hreflang alternates,
│                                  lastmod accuracy, canonical consistency
│
├── seo-visual       (Sonnet) ─── screenshots at 4 viewports, mobile rendering,
│                                  above-the-fold analysis, WCAG 2.2 accessibility
│
├── seo-performance  (Sonnet) ─── Core Web Vitals (real field data via PSI API),
│                                  Lighthouse audits, bundle analysis, caching
│
└── seo-competitive  (Sonnet) ─── content depth vs competitors, schema gaps,
                                   topic coverage analysis (optional)
```

**Cost-optimized**: The orchestrator runs on Opus (deep reasoning for synthesis). All 7 sub-agents run on Sonnet (3x cheaper, fast enough for analysis). Sub-agents run in parallel, so a full audit takes roughly the same time as a single agent.

---

## 10 Audit Categories

| # | Category | Weight | What It Checks |
|---|----------|--------|----------------|
| 1 | Technical SEO | 12% | Crawlability, robots.txt, llms.txt, AI crawler management (GPTBot, ClaudeBot, PerplexityBot), indexability, redirects, HTTPS, security headers, image optimization, broken links, JS rendering |
| 2 | On-Page SEO | 12% | Title tags, meta descriptions, heading hierarchy, URL structure, internal linking, Open Graph, keyword placement |
| 3 | Content Quality | 18% | People-first content, originality, factual accuracy, readability, content depth, AI slop detection |
| 4 | E-E-A-T Signals | 8% | Experience evidence, author credentials, authoritativeness, trustworthiness, about page, editorial policy |
| 5 | Spam Prevention | 8% | Keyword stuffing, doorway pages, cloaking, link schemes, affiliate disclosure compliance |
| 6 | AI Search (GEO) | 7% | Citability for AI Overviews, Query Fan-Out readiness, citation decay, factual density |
| 7 | Design & UX | 8% | Visual hierarchy, navigation, accessibility (WCAG 2.2), dark patterns, mobile responsiveness |
| 8 | Language | 5% | Grammar, tone consistency, localization quality, correct lang attributes |
| 9 | Conversion | 7% | Value proposition clarity, trust signals before CTAs, affiliate link handling |
| 10 | Growth Strategy | 15% | Quaid & Sturm playbook — see below |

### Category 10: The Quaid & Sturm Growth Playbook

Category 10 is unique. Instead of just finding problems, it identifies **growth opportunities** based on the David Quaid & Edward Sturm SEO framework (2025-2026):

- **Compact Keywords** — Are you targeting bottom-funnel (purchase intent) queries that are resilient to AI Overview traffic loss? Or wasting effort on informational queries that AI answers directly?
- **Magic Pill** — Which pages have been live 6+ months but rank poorly? These are candidates for URL republishing with a fresh start.
- **Citation Decay** — 85% of AI citations come from content less than 2 years old. Which pages are going stale?
- **Interactive Tools** — Calculators and tools lose only 3% CTR to AI Overviews vs 45% for definitions. Does your site have any?
- **Video Gap** — YouTube is the most cited source in LLMs. Do you have video content?
- **Analytics Setup** — Is Bing Webmaster Tools configured? It's the only tool showing real AI citation data with search volumes.
- **Authority Awareness** — Backlinks from credible sources remain the #1 ranking factor. What's your link-building strategy?
- **PAA Opportunities** — People Also Ask questions you should be answering with dedicated pages.

---

## Real Tools, Not Guesswork

Most SEO "audits" just read your HTML and apply heuristics. Website Dominator uses actual measurement tools:

| Tool | What It Measures | Agent |
|------|-----------------|-------|
| **PageSpeed Insights API** | Real Core Web Vitals field data (CrUX 75th percentile) + Lighthouse lab data, both mobile and desktop | seo-performance |
| **Lighthouse 13** | Deep performance diagnostics, opportunities, scoring | seo-performance |
| **pa11y** | Automated WCAG 2.2 Level AA accessibility testing with exact element selectors and fix instructions | seo-visual |
| **linkinator** | Recursive broken link crawling — finds 404s, redirect chains, mixed content across your entire site | seo-technical |
| **Playwright** | Real browser screenshots at 4 viewports (desktop, laptop, tablet, mobile) for visual analysis | seo-visual |

The PageSpeed Insights API requires a free API key (takes 30 seconds to get). The other tools are npm packages that install in one command.

---

## 3 Modes

### Full Audit
Spawns 6-7 sub-agents in parallel. Comprehensive analysis across all 10 categories. Saves report to `./audits/YYYY-MM-DD_domain.md`. Use for thorough site reviews.

> "Run a full SEO audit on perpfinder.com"

### Quick Audit
Only spawns 2-3 agents (technical + performance + optionally schema). Fast post-deploy verification. Use after pushing changes to production.

> "Quick check after deploy"

### Content Planning
No sub-agents. The orchestrator directly provides content blueprints with exact specifications: word count, structure, keywords, schema requirements, internal linking targets, E-E-A-T signals needed.

> "Give me a content blueprint for 20 comparison articles targeting bottom-funnel keywords"

---

## Installation

### 1. Copy agent files

```bash
# Clone this repo
git clone https://github.com/Fkleppe/website-dominator-agents.git

# Copy agent files to Claude Code
cp website-dominator-agents/*.md ~/.claude/agents/

# Don't copy the README
rm ~/.claude/agents/README.md
```

### 2. Create memory directory

```bash
mkdir -p ~/.claude/agent-memory/website-dominator
```

### 3. Add your PageSpeed Insights API key

Get a free key at [Google's PageSpeed docs](https://developers.google.com/speed/docs/insights/v5/get-started), then edit `~/.claude/agents/seo-performance.md` and replace `YOUR_PAGESPEED_API_KEY` with your key.

### 4. Install CLI tools (recommended)

```bash
# Core Web Vitals + performance auditing
npm install -g lighthouse

# WCAG accessibility testing
npm install -g pa11y

# Broken link crawling
npm install -g linkinator

# Screenshots (optional)
pip install playwright && playwright install chromium
```

### 5. Restart Claude Code

The agents are loaded at session start. Open a new Claude Code session to pick them up.

---

## Usage

You don't need to reference the agent by name. Just describe what you want and Claude will automatically spawn it:

```
# Full audit
"Run a full SEO audit on mysite.com"
"Audit the SEO of this project"

# Quick check
"Quick SEO check after deploy"
"Verify the deploy looks good"

# Content planning
"Give me a content plan for 10 new comparison pages"
"What should the schema look like for our product pages?"

# Targeted
"Check the hreflang implementation on this site"
"Are there any broken links?"
```

---

## Requirements

- **Claude Code** with access to Opus (orchestrator) and Sonnet (sub-agents)
- **Node.js** — for lighthouse, pa11y, linkinator
- **Python + Playwright** — optional, for screenshots
- **PageSpeed Insights API key** — free, for real CWV data

---

## How It Works Under the Hood

1. You describe a task that matches the agent's description
2. Claude spawns `website-dominator` as an Opus agent
3. The orchestrator reads your project's key files to understand the tech stack
4. It spawns 6-7 Sonnet sub-agents **in parallel**, each with a focused prompt
5. Sub-agents run real tools (PSI API, Lighthouse, pa11y, linkinator, Playwright)
6. Each sub-agent returns a structured report with PASS/NEEDS_IMPROVEMENT/CRITICAL per item
7. The orchestrator synthesizes all reports + adds its own assessment of categories sub-agents don't cover
8. It checks its persistent memory for previous audits and includes a delta section
9. Final scored report is saved to `./audits/` and presented to you

If a sub-agent fails, the orchestrator produces a partial report with the remaining results rather than failing entirely.

---

## Scoring

Each category is scored 0-100:

| Score | Grade | Meaning |
|-------|-------|---------|
| 90-100 | A | Production-perfect, competitive advantage |
| 80-89 | B | Solid, minor optimizations possible |
| 70-79 | C | Functional but leaving ranking potential on the table |
| 60-69 | D | Significant issues affecting visibility |
| 0-59 | F | Critical problems, likely penalized or invisible |

The overall score is a weighted average across all 10 categories. Content Quality has the highest weight (18%) because Google's Helpful Content System is the dominant ranking signal. Growth Strategy is second (15%) because identifying opportunities matters as much as fixing problems.

Schema markup is deliberately de-weighted. Per David Quaid: *"Schema helps Google parse structured data for SERPs — LLMs are trained on raw text."* A missing BreadcrumbList is a nice-to-have, not a critical failure.

---

## Persistent Memory

The orchestrator has persistent file-based memory at `~/.claude/agent-memory/website-dominator/`. It remembers:

- Previous audit scores per domain (enables delta tracking)
- Recurring patterns across your projects
- SEO configurations specific to your tech stack

This means the second audit of the same site is smarter than the first — it knows what changed.

---

## Supported Tech Stacks

The agents understand and check for stack-specific issues:

- **Next.js** (App Router, Pages Router) — layout metadata inheritance, generateStaticParams, ISR/SSG, sitemap.ts
- **Vercel** — headers, redirects, cleanUrls, edge config
- **Static sites** — HTML structure, sitemap.xml, robots.txt
- **Any URL** — fetched via curl, analyzed as rendered HTML

---

## Credits

- SEO framework informed by **David Quaid** (AI SEO, PageRank analysis) and **Edward Sturm** (Compact Keywords, The Edward Show)
- Built for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) by Anthropic
- Core Web Vitals thresholds per [web.dev](https://web.dev/vitals/) (2026 standards, INP not FID)
- WCAG 2.2 Level AA per [W3C](https://www.w3.org/TR/WCAG22/)

---

## License

MIT — free to use, modify, and distribute.
