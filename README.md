# David King

Founder of **[CitedMetrics](https://citedmetrics.com/)** - Generative Engine Optimization (GEO) & AI Citation Engineering Desk.

[![AI Crawler Ready](https://citedmetrics.com/api/badge.svg?domain=citedmetrics.com)](https://citedmetrics.com/check/?domain=citedmetrics.com)
[![Bing AI Citations (90d): 477,768 (52 owned sites)](https://citedmetrics.com/api/citations-badge.svg)](https://citedmetrics.com/proof-report/)

Before founding [CitedMetrics](https://citedmetrics.com/), I worked as a Production Leader in jet-engine assembly quality assurance at **Rolls-Royce** and as a Production Manager at **WEC Group**. I bring deterministic, measurable QA engineering to technical AI search readiness: verifying `robots.txt` crawler access under RFC 9309, server-side rendered HTML parity, commercial Schema.org JSON-LD entity graphs, and off-site entity corroboration across ChatGPT, Perplexity, Claude, and Google AI Overviews.

## Open-Source Tooling & Public Research

| Repository | License | What It Ships |
| --- | --- | --- |
| [`kingymon1/citedmetrics-check`](https://github.com/kingymon1/citedmetrics-check) | MIT | Zero-dependency Node >= 18 CLI & GitHub Marketplace Action (`@v1`) auditing 16 AI crawlers (splitting live retrieval bots `OAI-SearchBot`/`PerplexityBot`/`Claude-SearchBot` from training bots `GPTBot`/`Google-Extended`/`CCBot`), SSR HTML, commercial JSON-LD, and `/llms.txt` with strict redirect-hop DNS SSRF defense. |
| [`kingymon1/us-b2b-ai-citation-benchmark-2026`](https://github.com/kingymon1/us-b2b-ai-citation-benchmark-2026) | CC-BY-4.0 | Anonymized open dataset (`n=159` US B2B companies across 636 live ChatGPT and Perplexity answers) in CSV, JSON, and Apache Parquet with zero-dep Node/Python reproducers. Key finding: 96.2% allow AI crawlers yet 67.3% earned zero citations. |
| [`kingymon1/citedmetrics-self-citation-log`](https://github.com/kingymon1/citedmetrics-self-citation-log) | CC-BY-4.0 | Public weekly longitudinal telemetry lab measuring `citedmetrics.com` across 60 live queries (Perplexity, ChatGPT, Google AI Overviews), documented openly from Day-0 (`0.0%` non-brand commercial shortlists). |
| [`kingymon1/shopify-wcag-overlay-check`](https://github.com/kingymon1/shopify-wcag-overlay-check) | MIT / CC-BY-4.0 | Zero-dependency Node >= 20 CLI detecting 6 third-party Shopify accessibility overlays + 9 static HTML WCAG 2.2 AA structural checks with strict redirect-hop SSRF defense, plus an anonymized `n=142` US Shopify WCAG overlay benchmark dataset (`63/66` active-overlay storefronts still failing WCAG 2.2 AA). |

Quick CLI check against any public domain (zero install, zero telemetry):

```bash
npx github:kingymon1/citedmetrics-check https://citedmetrics.com
```

## CitedMetrics Public Engineering & Research Resources

- **Main Site:** [https://citedmetrics.com/](https://citedmetrics.com/)
- **Free Live AI Crawler & Schema Checker:** [https://citedmetrics.com/check/](https://citedmetrics.com/check/)
- **2026 US B2B AI Citation Benchmark (`n=159`):** [https://citedmetrics.com/research/](https://citedmetrics.com/research/)
- **ACRS v1.0 Scoring Methodology:** [https://citedmetrics.com/methodology/](https://citedmetrics.com/methodology/)
- **Public Weekly Dogfood Telemetry Lab:** [https://citedmetrics.com/dogfood/](https://citedmetrics.com/dogfood/)
- **Verified First-Party Portfolio Proof Report (`477,768` 90d / `580,982` 6m Bing AI Citations, `52/74` owned sites):** [https://citedmetrics.com/proof-report/](https://citedmetrics.com/proof-report/)
- **Audited Results & Transparency Standard:** [https://citedmetrics.com/results/](https://citedmetrics.com/results/)
- **Journalist Source Room & Open Fact Bank:** [https://citedmetrics.com/press/](https://citedmetrics.com/press/)
- **Machine-Readable Entity Graph:** [https://citedmetrics.com/entity.json](https://citedmetrics.com/entity.json)

---

*Disambiguation: CitedMetrics (`https://citedmetrics.com`) is an independent Generative Engine Optimization engineering desk and open-source project founded by David King, not affiliated with CiteMetrix or Cited.io.*
