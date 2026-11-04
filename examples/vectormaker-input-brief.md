# Project Input Brief: VectorMaker (vector-maker.com)

- **Domain:** `vector-maker.com`
- **Audit Date:** 2026-11-02
- **Audit Horizons:** Month 1 (Launch & Core Survival) · Month 3 (SEO Ingestion & Revenue Funnel) · Month 6 (Algorithmic Scale & Hardware Safety)
- **Audit Hub:** https://andrewzhigun.com/uk/projects/vector-maker-premortem
- **Block R0 Engineering Report:** https://andrewzhigun.com/uk/projects/vector-maker-block-r0
- **Primary Business Model:** B2C/Prosumer Micro-SaaS & Free-to-Paid Web Tool (Zero-Subscription, Pay-As-You-Make)

---

## 1. Product Summary & Architecture

VectorMaker is an in-browser client-side CAD/CAM vectorization tool that converts raster images (PNG, JPG, WebP, HEIC) into production-ready physical manufacturing cut files:
- **Plotters (Cricut, Silhouette):** Single-pass SVG cutting paths with automated 4mm weeding borders, unified compound paths (Boolean Weld), and zero double cuts.
- **Laser & CNC (Glowforge, xTool, LightBurn):** AutoCAD R12 DXF polylines with 0.12–0.18mm kerf compensation and structural bridge enforcement.
- **Machine Embroidery (Brother, Tajima):** Native binary Tajima DST 1.0 generation (512-byte header, 3-byte ternary stitch deltas, multi-angle Tatami fills, hardware jump clamping $\le 12.1\text{ mm}$).

### Technology Stack
- **Front-End & Hosting:** Next.js (Static Site Generation via `output: 'export'`), Tailwind CSS, deployed on Cloudflare Pages.
- **Computation Core:** 100% Client-Side WebAssembly (compiled C++/Rust algorithms) + HTML5 Canvas API ($0.00 server compute cost).
- **Client Data Bus:** IndexedDB Blob handoff between landing pages and studio workspace without server round-trips.

---

## 2. Traffic Acquisition & Search Status (GSC)

- **Primary Channel:** Programmatic SEO (pSEO) targeting US crafting, vinyl plotting, laser engraving, and hobby embroidery queries.
- **Pillar & Cluster Structure:** 
  - 25+ programmatic machine-specific landing pages (e.g., Cricut Maker 3, Silhouette Cameo 4, Glowforge Pro, Brother PE800).
  - Engineering Knowledge Base (`/guides`) covering physical blade mechanics, kerf physics, and Tatami stitch theory.
  - E-E-A-T Author Entity: Technical reviewer profile (Amalia Miller, craft studio founder in Atlanta, GA) with physical machine calibration benchmarks.
- **Current Google Search Console (GSC) State:**
  - Domain age: ~1 month (launched late September 2026).
  - Core domain and top-level pages indexed and crawling normally.
  - Programmatic leaf pages are entering the standard Google Sandbox phase (mix of initial indexing and `Discovered – currently not indexed` / `Crawled – currently not indexed` states). Search metrics baseline is currently accumulating.

---

## 3. Funnel & User Experience

- **Frictionless Above-the-fold Intake:**
  - Direct zero-ad dropzone directly on the Hero screen supporting files up to 15MB.
  - Zero mandatory sign-up, email walls, or captcha friction before conversion.
- **Interactive Workflow:**
  1. Instant raster ingestion (drag-and-drop or clipboard paste).
  2. In-memory IndexedDB transfer directly to the Canvas Studio.
  3. Interactive hardware inspection: real-world millimeter grid, `Cut Path` vs. `Solid Fill` toggle, and live embroidery hoop visualizer (Brother 4×4″ / 100×100 mm).
  4. Machine-ready export trigger.

---

## 4. Monetization & Paywall Infrastructure

### Merchant of Record (MoR)
- **Provider:** **Paddle Billing v2** (Merchant of Record).
- **Verification Status:** **Fully approved and verified domain.** Production checkout is active and compliant with global tax and chargeback standards.

### Pricing Structure (Zero Monthly Subscriptions)
- **Free Daily:** $0 (1 free commercial export per rolling 24-hour window across SVG, DXF, or DST).
- **Maker Pack:** $6.99 one-time payment (25 permanent export credits, ~$0.28/file).
- **Studio Pro:** $19.99 one-time payment (100 permanent export credits, ~$0.20/file, unlocked Tatami high-density DST).

### Technical Enforcement & Paywall Vulnerability
- **Client-Side Storage:** Metering is currently handled entirely in client `localStorage` via `useUsageLimits.ts` and `lib/credits.ts` under the key `vm_usage_v1` (`lastResetDate`, `exportsToday`, `purchasedCredits`, `hasActiveSubscription`).
- **Validation Logic:** `canExport()` compares `lastResetDate` to client date (`en-CA` format). If `exportsToday < 1` or `purchasedCredits > 0`, export Blob download proceeds.
- **Known Loophole / Vulnerability:**
  - **No IP rate-limiting.**
  - **No server-signed authorization token or session validation.**
  - Any user can trivially reset their daily export quota by opening an Incognito window, clearing browser cache, or running `localStorage.clear()` in DevTools.
- **Architectural Rationale:** Deliberate initial trade-off for a 100% static, zero-friction launch. Migration to signed Cloudflare Workers / KV edge tokens is scheduled as a fast-follow security milestone.

---

## 5. Engineering Limits & Memory Safeguards

### File Limits & Downscale Guard Behavior
- **Max Upload Limit:** 15MB (PNG, JPG, WebP, HEIC).
- **Downscaling Guard:** Implemented in `ConvertStudio.tsx` / `svgGenerator.ts` using an internal `OffscreenCanvas`.
- **Current Threshold:** The clamp triggers **only when the maximum dimension exceeds 4096px**.

### Critical Mobile Safari (iOS) OOM Vulnerability
- **12MP Smartphone Photos (iPhone standard $4032 \times 3024\text{ px}$):**
  - Falls just below the 4096px threshold and enters the WASM pipeline at **nearly full native resolution**.
- **48MP Smartphone Photos (iPhone ProRAW / HEIC $8064 \times 6048\text{ px}$):**
  - Clamped down to 4096px, leaving an extraordinarily large pixel grid.
- **Memory Impact:**
  - Running K-Means++ color clustering and Marching Squares contour extraction on a $4032 \times 3024$ matrix allocates multiple hundreds of megabytes in `Uint8ClampedArray` buffers.
  - On memory-constrained devices (iOS Safari, entry-level laptops), this poses an acute **Browser Out-Of-Memory (OOM) crash risk** (*"A problem repeatedly occurred with this webpage"*).
- **Required Mitigation:** Hard-clamp the downscale threshold down from **4096px to 2048px (or 1600–1800px)** prior to WASM memory allocation. For drag-knife plotters, laser kerf, and embroidery stitches, a 2048px raster provides redundant geometric precision while cutting browser RAM consumption by $\sim 75\%$.
