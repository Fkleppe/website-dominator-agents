# Website Dominator Agent for Claude Code

A production-grade multi-agent SEO audit system that runs inside Claude Code. One orchestrator + 7 specialized sub-agents analyze websites across 10 categories and produce scored, actionable reports.

## Architecture

```
website-dominator (Opus) — orchestrator, synthesis, scoring
├── seo-technical    (Sonnet) — crawl, index, AI crawlers, llms.txt, images, redirects
├── seo-content      (Sonnet) — E-E-A-T, content quality, AI citation, search intent
├── seo-schema       (Sonnet) — JSON-LD, entity consistency, Knowledge Graph
├── seo-sitemap      (Sonnet) — sitemap, hreflang, canonicals, quality gates
├── seo-visual       (Sonnet) — screenshots, mobile, WCAG 2.2, accessibility
├── seo-performance  (Sonnet) — Core Web Vitals, Lighthouse, PageSpeed Insights API
└── seo-competitive  (Sonnet) — SERP comparison, content gaps (optional)
```

## Installation

1. Copy all `.md` files (except this README) to `~/.claude/agents/`:

```bash
cp website-dominator.md seo-*.md ~/.claude/agents/
```

2. Create the agent memory directory:

```bash
mkdir -p ~/.claude/agent-memory/website-dominator
```

3. Get a free PageSpeed Insights API key from https://developers.google.com/speed/docs/insights/v5/get-started and replace `YOUR_PAGESPEED_API_KEY` in `seo-performance.md`.

4. Install the CLI tools the agents use (optional but recommended):

```bash
npm install -g lighthouse    # Performance audits
npm install -g pa11y         # WCAG accessibility testing
npm install -g linkinator    # Broken link crawling
pip install playwright && playwright install chromium  # Screenshots
```

5. Restart Claude Code to pick up the new agents.

## Usage

Just describe the task — Claude will automatically spawn the agent:

- "Run a full SEO audit on evpricehunt.com"
- "Quick check after deploy" (runs only technical + performance)
- "Give me a content blueprint for 20 comparison articles"

## 3 Modes

- **Full audit**: Spawns 6-7 sub-agents in parallel, produces scored report with 10 categories
- **Quick audit**: Only technical + performance (post-deploy verification)
- **Content planning**: Provides blueprints with word count, structure, keywords, schema, internal links

## 10 Audit Categories

| # | Category | Weight | Assessed by |
|---|----------|--------|-------------|
| 1 | Technical SEO | 12% | seo-technical |
| 2 | On-Page SEO | 12% | orchestrator |
| 3 | Content Quality | 18% | seo-content |
| 4 | E-E-A-T Signals | 8% | seo-content |
| 5 | Spam Prevention | 8% | orchestrator |
| 6 | AI Search (GEO) | 7% | seo-content |
| 7 | Design & UX | 8% | seo-visual |
| 8 | Language | 5% | orchestrator |
| 9 | Conversion | 7% | orchestrator |
| 10 | Growth Strategy (Q&S) | 15% | orchestrator |

Category 10 incorporates the David Quaid & Edward Sturm SEO playbook (2025-2026): Compact Keywords, Magic Pill URL republishing, citation decay awareness, Query Fan-Out, interactive tools, video gap analysis, and more.

## Real Tools (not just HTML guessing)

- **PageSpeed Insights API** — real CrUX field data + Lighthouse lab data
- **npx lighthouse** — deep performance analysis
- **npx pa11y** — automated WCAG 2.2 AA testing
- **npx linkinator** — recursive broken link crawling
- **Playwright** — real browser screenshots at 4 viewports

## Output

Reports are saved to `./audits/YYYY-MM-DD_domain.md` and include:
- Overall score (0-100) with letter grade
- Per-category scores
- Delta since last audit
- Critical/High/Improvement findings with confidence levels
- Growth Opportunities (Q&S Playbook)
- Prioritized action plan

## Requirements

- Claude Code with Opus model access (orchestrator uses Opus, sub-agents use Sonnet)
- Node.js (for lighthouse, pa11y, linkinator)
- Python + Playwright (optional, for screenshots)
- Free PageSpeed Insights API key

## License

Free to use. No restrictions.
