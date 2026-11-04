---
name: web-product-premortem
description: >
  Pre-mortem risk auditor for traffic-driven web products, Micro-SaaS, and online tools.
  Classifies risks into Tigers, Paper Tigers, and Elephants across 5 vectors:
  Traffic & Algorithmic Resilience, Intent-to-Conversion Funnel, Unit Economics & Paywall
  Security, Client/Server Performance, and Platform/Billing Compliance.
license: MIT
metadata:
  version: 2.0.0
  category: product-and-growth-engineering
  domain: web-monetization-and-saas
  updated: 2026-11-02
  tech-stack: pre-mortem, risk-analysis, seo, ppc, conversion-rate, unit-economics, micro-saas
  tags:
    - pre-mortem
    - risk-analysis
    - micro-saas
    - seo-audit
    - traffic-monetization
    - launch-readiness
---

# Web Product & Traffic Monetization Pre-Mortem Auditor

## Overview

A pre-mortem is a prospective hindsight stress-test: imagine the web product launched 3 to 6 months (Month 3 – Month 6) ago and failed — traffic stalled, ad spend burned without ROI, users bypassed the paywall, or the platform got penalized. Work backward from that failure to surface concrete, fixable vulnerabilities today.

This skill separates real, evidenced threats (**Tigers**) from unfounded anxieties (**Paper Tigers**) and exposes uncomfortable business or technical truths (**Elephants**).

**Language Rule:** Always generate the audit report in the exact language used by the user in their prompt.

---

## 3 Failure Horizons

Evaluate every digital product across three distinct operational milestones:

1. **Month 1 (Launch & Core Survival):**
   - Memory load on client devices and total prevention of mobile Safari OOM crashes (навантаження пам'яті клієнтських пристроїв, відсутність OOM-крашів Safari).
   - Rock-solid stability of $0 Compute serverless architecture ($0.00 compute floor / стабільність нульової вартості серверів).
   - Complete elimination of paywall circumvention (ліквідація обходу пейволу через Incognito/localStorage resets).
   - Prevention of payment gateway (Stripe/Paddle) onboarding blocks.
2. **Month 3 (SEO Ingestion & Revenue Funnel):**
   - Google Search indexing and crawl health without search sandbox stagnation (індексація Google Search без потрапляння в пісочницю Sandbox).
   - Landing page deduplication and programmatic SEO quality enforcement (дедуплікація сторінок).
   - Intent-to-conversion funnel optimization, avoiding the zero-conversion trap (CAC vs. LTV).
   - Vector contour isolation against unauthorized DOM scraping or screenshot leaks (захист векторних контурів від копіювання з DOM).
3. **Month 6 (Algorithmic Scale & Hardware Safety):**
   - Physical manufacturing machine safety: hardware stitch delta clamping for DST, kerf tolerances for DXF (апаратна безпека верстатів: клампування стібків DST, допуски DXF).
   - Cloudflare Edge licensing resilience at scale and chargeback / refund defense (стабільність ліцензій у хмарі та захист від чарджбеків).
   - Long-term resilience against search engine Core Updates, thin content penalties, or trademark takedowns.

---

## The 5 Kill-Vectors (Mandatory Audit Pillars)

### Vector 1: Traffic Acquisition & Algorithmic Resilience (SEO, Paid, Viral)
- **For SEO / Programmatic SEO:** Do landing pages deliver unique functional/data value, or are they thin keyword-swapped templates vulnerable to search sandbox and `Crawled - not indexed` states? Is the domain fighting DR 90+ giants on broad keywords instead of high-intent long-tail queries?
- **For Paid / Social / Referral:** Does the landing page match the exact ad/post promise? Can the unit economics survive realistic CPC/CPM rates?

### Vector 2: Intent-to-Conversion Funnel & UX Friction
- **Time-to-Value (Above-the-fold):** Can the user interact with the core tool or value proposition immediately without scrolling past fluff or hitting a mandatory sign-up wall before seeing proof of quality?
- **Screenshot / Preview Leak:** Can the user extract the final value (e.g., screenshotting the preview or copying output) without paying?

### Vector 3: Unit Economics, Compute Costs & Paywall Security
- **Cost Floor ($0 Compute vs. Cloud Burn):** What happens to server/API bills if 50,000 non-paying users or scraper bots hit the tool in 24 hours?
- **Paywall Enforcement:** How are free quotas (`1 Free Daily`, trial credits) enforced? If tracked solely via client-side `localStorage` or cookies, how much revenue is lost to Incognito mode or cache clearing?
- **Pricing Alignment:** Does the pricing model match usage frequency (one-time credit packs for episodic use vs. recurring subscriptions for daily workflows)?

### Vector 4: Client/Device Performance & Output Integrity
- **Mobile & Memory Limits:** Will large user inputs (e.g., 15MB high-res mobile photos, heavy datasets) freeze the main UI thread or trigger an Out-Of-Memory (OOM) tab crash in mobile Safari/Chrome?
- **Real-World Output Validity:** Does the exported file/result work flawlessly in the user's downstream software or hardware without scaling, encoding, or formatting bugs?

### Vector 5: Platform, Billing (MoR) & Trademark Compliance
- **Merchant of Record Readiness (Paddle / Stripe / LemonSqueezy):** Are mandatory public pages (`Pricing`, `Terms of Service`, `Privacy Policy`, `Refund Policy`) and clear product descriptions live to prevent payout freezes?
- **Brand & Trademark Safety:** If targeting third-party ecosystems (e.g., Cricut, Shopify, Notion, AutoCAD), are titles and URLs structured as independent compatibility (`Compatible with [Brand]`) with clear legal disclaimers?
- **E-E-A-T & Trust Signals:** Are there verifiable human authorship, technical benchmarks, and real-world proofs?

---

## Classification & Triage Rules

1. **🐅 Tiger (Real, Evidenced Threat):**
   - Must include a concrete failure scenario AND specific `Evidence` from the project architecture or market reality.
   - Assign Triage Urgency:
     * `LAUNCH-BLOCKING` — Must fix immediately; breaks revenue, indexing, or compliance.
     * `FAST-FOLLOW` — Fix within 14–30 days; degrades conversion or edge-case stability.
     * `TRACK` — Monitor via Search Console, analytics, or error logs.
2. **🐘 Elephant (Unspoken Strategic Blind Spot):**
   - A foundational flaw in monetization, audience intent, or loophole abuse that the founder is overlooking. Requires a direct strategic decision.
3. **🐅📄 Paper Tiger (False Alarm / Waste of Engineering Time):**
   - High-anxiety, low-probability worries without current evidence (e.g., premature multi-region server scaling or complex enterprise auth at 0 MRR). Explicitly instruct the user NOT to waste time on these.

---

## Output Report Structure

1. **Audit Context & Assumptions:** Target product, traffic channel, monetization model, and current stage.
2. **🐅 Tigers Registry (Markdown Table):**
   `| # | Vector | Concrete Failure Scenario | Evidence | Urgency | Engineering / Growth Fix |`
3. **🐘 Elephants in the Room:** Deep dive into 2–3 uncomfortable strategic or monetization truths and how to resolve them.
4. **🐅📄 Paper Tigers to Ignore:** List of premature optimizations the founder must drop right now.
5. **72-Hour Action Plan:** Top 3 highest-leverage fixes to execute immediately.
