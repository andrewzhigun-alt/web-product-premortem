# Web Product & Traffic Monetization Pre-Mortem Auditor

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Framework: Gary Klein Pre-Mortem](https://img.shields.io/badge/Framework-Gary%20Klein-orange.svg)](#framework-overview)
[![Domain: Micro-SaaS & SEO](https://img.shields.io/badge/Domain-Micro--SaaS%20%26%20Traffic-emerald.svg)](#the-5-kill-vectors)

A technical prospective hindsight risk auditor engineered specifically for **traffic-driven web utilities, Programmatic SEO (pSEO) engines, and Micro-SaaS products**.

Unlike generic corporate pre-mortems that produce vague meeting notes ("improve communication", "align stakeholders"), this skill rigorously stress-tests the real engineering and economic failure points of web software: **client-side memory exhaustion (OOM), paywall circumvention, programmatic search sandboxes, DOM scraping, and Merchant of Record billing compliance**.

---

## Framework Overview: Tigers, Paper Tigers & Elephants

The auditor operates under a prospective hindsight prompt:
> *"It is 3 to 6 months (Month 3 – Month 6) after launch. The product has failed. Traffic flatlined, ad spend burned without conversion, mobile browsers crashed, or the billing platform froze payouts. Why did this happen?"*

All surfaced risks are strictly triaged across three product failure horizons and three threat categories:

### 3 Product Failure Horizons
- **Month 1 (Launch & Core Survival):** Client device memory load, complete prevention of mobile Safari OOM crashes, rock-solid stability of $0 Compute architecture, and complete elimination of paywall circumvention.
- **Month 3 (SEO Ingestion & Revenue Funnel):** Google Search indexing without search sandbox stagnation, programmatic page deduplication, intent-to-conversion funnel optimization, and DOM vector contour isolation against scraping.
- **Month 6 (Algorithmic Scale & Hardware Safety):** Physical machine safety (DST stitch delta clamping, DXF kerf tolerances), resilient Cloudflare Edge licensing at scale, and defense against chargebacks or search algorithmic penalties.

### Triage Classification
1. **🐅 Tigers (Real Evidenced Threats):** Vulnerabilities backed by concrete technical or market proof. Classified as `LAUNCH-BLOCKING` (must fix before traffic opens), `FAST-FOLLOW` (fix in 14–30 days), or `TRACK` (monitor metrics).
2. **🐘 Elephants in the Room:** Uncomfortable strategic truths regarding audience willingness to pay, loophole exploitation, or foundational business flaws that founders avoid discussing.
3. **🐅📄 Paper Tigers:** High-anxiety, low-probability worries (e.g., premature multi-region GPU auto-scaling, complex auth at 0 MRR) that the team is **explicitly prohibited** from spending engineering time on.

---

## The 5 Kill-Vectors

Every web product is audited across five mandatory operational pillars:

```text
┌────────────────────────────────────────────────────────────────────────┐
│                        5 KILL-VECTORS AUDIT                           │
├────────────────────────────────────────────────────────────────────────┤
│ 1. Traffic & Algorithmic Resilience (SEO, pSEO, Google Sandbox, Paid) │
│ 2. Intent-to-Conversion Funnel (Time-to-Value, UX Friction, Previews) │
│ 3. Unit Economics & Paywall Security ($0 Compute, Token Leakage, MoR)  │
│ 4. Client/Device Performance (Mobile Safari RAM, WebKit OOM, Canvas)   │
│ 5. Platform, Billing & Trademark Compliance (Paddle, Terms, DMCA)      │
└────────────────────────────────────────────────────────────────────────┘
```

## Repository Structure

```text
web-product-premortem/
├── README.md                          # Repository documentation & guide
├── SKILL.md                           # Core AI agent prompt specification
├── LICENSE                            # MIT License
├── templates/
│   ├── 01-project-input-brief.md      # Blank input brief questionnaire
│   └── 02-premortem-report-template.md# Clean Markdown report template
└── examples/
    ├── vectormaker-input-brief.md     # Production case study: VectorMaker input
    ├── vectormaker-premortem-report.md# Production case study: 5-vector audit report
    └── vectormaker-mitigation-log.md  # Production case study: TypeScript code mitigations
```

## How to Install and Use

### 1. In AI-Assisted IDEs (Antigravity, Cursor, Windsurf)
Copy the `SKILL.md` file into your agent instruction folder:

```bash
# Example for Antigravity / Cursor
mkdir -p .agents/skills/web-product-premortem
cp ~/Developer/web-product-premortem/SKILL.md .agents/skills/web-product-premortem/SKILL.md
```

### 2. In Claude Projects / Custom GPTs
1. Create a new Project or Custom GPT named **Web Product Pre-Mortem Auditor**.
2. Paste the contents of `SKILL.md` into the Instructions / System Prompt window.
3. Attach `templates/01-project-input-brief.md` as reference knowledge.

### 3. Quick-Start Execution Prompt
To run an audit on any web product, send the following prompt along with your completed brief:

```markdown
Act as the Web Product & Traffic Monetization Pre-Mortem Auditor defined in SKILL.md.
Run a complete stress-test on the attached project brief across all 5 Kill-Vectors.
Triage all findings into Tigers (LAUNCH-BLOCKING / FAST-FOLLOW), Elephants, and Paper Tigers.
Provide a 72-hour engineering action plan.
```

---

## Real-World Case Study: VectorMaker

Explore the `examples/` directory to see a complete, verified execution on a production WebAssembly SaaS (`vector-maker.com`):

- **Input Brief:** 100% client-side WASM architecture, Paddle v2 MoR, programmatic SEO.
- **Pre-Mortem Audit Report:** Identified two LAUNCH-BLOCKING tigers: iPhone 12MP photos bypassing 4096px downscale guards to crash mobile Safari, and localStorage quota leakage.
- **Engineering Mitigation Log:** Production TypeScript code implementing dual-clamp downscaling (`imageSafeguard.ts`), DOM Canvas path isolation (`Path2D`), and Cloudflare Edge KV licensing (`verify-export.ts`).

### Canonical Live Case Studies & Engineering Reports
- **Audit Hub:** [VectorMaker Pre-Mortem Audit Case Study](https://andrewzhigun.com/uk/projects/vector-maker-premortem)
- **Engineering Report (Block R0):** [VectorMaker Block R0 Mitigation Log](https://andrewzhigun.com/uk/projects/vector-maker-block-r0)

---

## Web Product Growth Skills Suite

| Skill | Focus | Status |
| :--- | :--- | :--- |
| **web-product-premortem** | Pre-launch risk audit across SEO, UX, paywall, performance & billing | **Current** |
| [multilocale-pseo-architect](https://github.com/andrewzhigun-alt/multilocale-pseo-architect) | Multi-locale pSEO, 301 anti-cannibalization, `hreflang` & zero-orphan crawl | Live |
| [rich-snippets-jsonld-scaler](https://github.com/andrewzhigun-alt/rich-snippets-jsonld-scaler) | Scaling localized `Product` JSON-LD with EUR/USD offers & cluster reviews | Live |
| [local-market-competitor-benchmark](https://github.com/andrewzhigun-alt/local-market-competitor-benchmark) | Country-level competitor & keyword cluster research before locale launch | Live |
| [utility-saas-cro-auditor](https://github.com/andrewzhigun-alt/utility-saas-cro-auditor) | Above-the-fold dropzone UX, pricing alignment & conversion optimization | Live |

---

## License

This project is licensed under the MIT License.

