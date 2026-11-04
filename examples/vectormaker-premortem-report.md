# Pre-Mortem Risk Audit Report: VectorMaker (vector-maker.com)

- **Audit Date:** 2026-11-02
- **Audit Target:** `vector-maker.com` (Client-side WebAssembly CAD/CAM Converter)
- **Primary Acquisition:** Organic Programmatic SEO (US Craft / Vinyl / Laser / Embroidery)
- **Primary Monetization:** Paddle Billing v2 (Zero-Subscription, Pay-As-You-Make Credits)
- **Architecture:** Next.js Static Export (`output: 'export'`) on Cloudflare Pages + In-Browser WASM ($0.00 Server Compute)
- **Evaluation Horizons:** Month 1 (Launch & Core Survival) · Month 3 (SEO Ingestion & Revenue Funnel) · Month 6 (Algorithmic Scale & Hardware Safety)
- **Audit Status:** **CONDITIONALLY VIABLE (2 Launch-Blocking Tigers Identified)**
- **Audit Hub:** [VectorMaker Pre-Mortem Audit Hub](https://andrewzhigun.com/uk/projects/vector-maker-premortem)
- **Block R0 Engineering Report:** [VectorMaker Block R0 Mitigation Log](https://andrewzhigun.com/uk/projects/vector-maker-block-r0)

---

## 1. Audit Context & Prospective Hindsight Framing

> *"It is 3 to 6 months (Month 3 – Month 6) after launch. VectorMaker has failed: organic traffic from the US craft niche stalled in Google's indexing sandbox, viral traffic from Reddit and craft forums caused massive browser crashes on mobile devices without generating revenue, and serial Etsy sellers extracted thousands of commercial cut files without paying a single dollar. Why did this happen?"*

By working backward from this prospective failure scenario, this audit separates real, evidenced engineering threats (**Tigers**) from unfounded anxieties (**Paper Tigers**) and surfaces critical monetization truths (**Elephants**).

---

## 2. 🐅 Tigers Registry (Real Threats with Technical Evidence)

| # | Kill-Vector | Concrete Failure Scenario | Technical / Market Evidence | Triage Urgency | Engineering / Growth Mitigation |
|---|---|---|---|---|---|
| **T-01** | **Vector 4: Client Performance** | **Mobile Safari OOM Crash on iPhone Photos.** Standard iPhone photos (12MP, $4032 \times 3024\text{ px}$) bypass the 4096px downscale guard. Allocating multiple 50MB+ `Uint8ClampedArray` buffers for K-Means clustering and Marching Squares in Safari crashes the tab (*"A problem repeatedly occurred"*). | Current clamp in `ConvertStudio.tsx` triggers only above 4096px. An uncompressed 12MP image occupies $\sim 48.7\text{ MB}$ raw RAM per buffer stage; mobile Safari hard-limits active canvas memory to 256MB–384MB. | **LAUNCH-BLOCKING** | **Hard-clamp downscale threshold to 2048px** in `ConvertStudio.tsx` inside `OffscreenCanvas` before WASM ingestion. Reduces RAM footprint by $\sim 75\%$ with zero loss in cutter blade precision. |
| **T-02** | **Vector 3: Paywall Security** | **Trivial Free-Quota Circumvention.** Craft makers and micro-businesses process dozens of SVGs daily for free by clearing `localStorage` or opening Incognito tabs, leaking all commercial credit revenue. | `canExport()` in `useUsageLimits.ts` checks only client-side `localStorage.vm_usage_v1`. No IP hashing, signed session cookies, or edge token validation exists. | **LAUNCH-BLOCKING** | Deploy a lightweight Cloudflare Worker + KV edge rate-limiter: hash `client_ip + user_agent` to issue a cryptographically signed 24h JWT token required by the client to unpack the final export Blob. |
| **T-03** | **Vector 1: Traffic Acquisition** | **Programmatic SEO Sandbox Stagnation.** 25+ machine-specific landing pages get stuck in `Discovered – currently not indexed` due to repetitive template boilerplates and low unique textual depth. | Domain age is ~1 month. Google Search Console coverage data shows programmatic leaf pages queuing in crawl backlogs while root authority (DR < 10) is insufficient to force indexing. | **FAST-FOLLOW** | Enrich each machine landing page with unique hardware specs: blade offset angle (30°/45°/60°), material presets (HTV, 651 Vinyl, 3mm Birch), and embedded schema `SoftwareApplication` + `HowTo`. Link from `/guides` hub. |
| **T-04** | **Vector 5: Trademark Compliance** | **Ecosystem DMCA / Trademark Strike.** Direct brand naming in programmatic slugs and H1 tags (e.g., `Cricut Vector Converter`) triggers trademark infringement notices from corporate legal teams (Cricut / Silhouette / Brother). | Craft hardware manufacturers actively enforce trademark guidelines against third-party converters claiming direct brand integration. | **FAST-FOLLOW** | Audit all page titles, URLs, and metadata to strictly enforce compatibility framing: *"SVG Cut File Converter — Compatible with Cricut & Silhouette"* with a visible legal disclaimer in the footer. |
| **T-05** | **Vector 2: Conversion Funnel** | **Canvas Screenshot & Vector Sniffing.** Technical users inspect the SVG DOM elements rendered on the Canvas preview or screenshot high-contrast vector paths, bypassing the download button entirely. | `Cut Path` view renders vector outlines via standard SVG/Canvas paths at 1:1 scale on screen before the paywall modal triggers. | **TRACK** | Render the client preview onto a rasterized, watermarked `<canvas>` element with subtle grid overlays. Only generate clean vector Blobs (SVG/DXF/DST) upon successful quota deduction or credit burn. |

---

## 3. 🐘 Elephants in the Room (Unspoken Strategic Truths)

### Elephant 1: The "Free Hobbyist" Trap vs. Commercial Conversion
* **The Uncomfortable Reality:** Crafting niches (Cricut, Silhouette) have notoriously low conversion rates ($<1.5\%$) for digital utilities because hobbyists expect free tools and actively search for workarounds.
* **The Month 3 Danger:** VectorMaker may accumulate 10,000 monthly visits from search queries like *"free image to svg for cricut"*, but achieve near-zero sales of the $6.99 / $19.99 packs because the free daily tier satisfies 90% of casual hobbyists.
* **Required Strategic Pivot:** Anchor the marketing and SEO positioning around **Commercial Makers & Micro-Businesses (Etsy sellers, sign shops, custom apparel decorators)**. Emphasize physical machine labor savings: *"Stop wasting 30 minutes hand-weeding torn vinyl or breaking embroidery needles."* Position the $6.99 Maker Pack as a business expense that pays for itself on the first ruined sheet of Oracal 651.

### Elephant 2: Zero-Server Infrastructure Limits Paywall Enforcement
* **The Uncomfortable Reality:** The $0.00 compute architecture (Cloudflare Pages + WASM) is a double-edged sword. Without a stateful backend database or mandatory user authentication, 100% airtight paywall protection is mathematically impossible.
* **The Month 6 Danger:** If edge verification (Cloudflare Workers) is delayed, serial Etsy vector sellers will exploit the tool as a free automated backend, draining organic bandwidth without contributing to Paddle revenue.
* **Required Strategic Pivot:** Accept client-side leakage for casual hobbyists as top-of-funnel discovery, but enforce strict Cloudflare Workers KV gating for batch processing, high-density Tatami embroidery exports, and DXF exports.

---

## 4. 🐅📄 Paper Tigers to Ignore (Do NOT Waste Engineering Time)

1. **Premature Cloud / GPU Server Scaling:**
   - *Anxiety:* "What if 50,000 users upload files simultaneously and crash our servers?"
   - *Reality:* VectorMaker uses 100% client-side WebAssembly. The user's device provides the CPU/RAM. 50,000 concurrent visitors cost $0.00 in backend computation on Cloudflare Pages. Do not build an AWS/EC2 auto-scaling backend.
2. **Complex Enterprise Multi-Tenant Authentication (Auth0 / Clerk):**
   - *Anxiety:* "We need passwords, email verification, social logins, and account dashboards before launching."
   - *Reality:* Mandatory sign-up kills conversion for single-purpose web utilities by 40–60%. Keep the zero-registration workflow. The current credit-token model tied to Paddle transaction IDs is faster and friction-free.
3. **Fear of Google Banning Static SSG Sites:**
   - *Anxiety:* "Google might penalize static Next.js exports because they don't have dynamic server-side rendering (SSR)."
   - *Reality:* Google prioritizes Core Web Vitals, TTFB, and DOM render speed. Static HTML on Cloudflare Pages delivers sub-100ms TTFB worldwide, which is optimal for indexing.

---

## 5. 72-Hour Action Plan (High-Leverage Fixes)

```bash
# Priority 1: Eliminate Mobile Safari OOM Crashes (T-01)
[ ] File: src/components/ConvertStudio.tsx
    Action: Reduce downscaleMaxDimension from 4096px down to 2048px.
    Impact: Immediate 75% reduction in client peak RAM usage; eliminates iOS tab crashes.

# Priority 2: Harden Daily Export Counter against Trivial Abuse (T-02)
[ ] File: src/hooks/useUsageLimits.ts & Cloudflare Pages Functions
    Action: Implement lightweight IP/User-Agent day-hash check via Cloudflare Edge Worker
            before dispensing un-watermarked export Blobs.
    Impact: Closes the Incognito / localStorage.clear() revenue leak.

# Priority 3: Enforce Trademark Framing Across All Programmatic Slugs (T-04)
[ ] File: src/data/projectsUk.ts & src/data/projects.ts
    Action: Update all H1/meta titles to "Compatible with [Brand]" format and ensure
            prominent disclaimer placement in the universal footer.
    Impact: Complete legal shielding against DMCA / trademark takedowns.