# AVENOR (`avenor.site`) — 30-Day Advanced SEO Plan & Daily Execution Tracker

**Brand:** Avenor (`https://avenor.site/`)  
**Founder:** Sahid Akhtar  
**Primary Goal:** Own Page 1 globally whenever any client searches **"Avenor"**, **"Avenor web design"**, **"Avenor agency"**, or **"Avenor portfolio"**, and rank for commercial web design & SEO keywords **across Europe (UK, Ireland, DACH, Benelux, France, Spain) and Worldwide**.  
**Plan Start Date:** `2026-12-18`  
**Target Review Date:** `2027-01-17`

---

## Why "Avenor" Was Not Showing on Google (Diagnosis & Fixes Already Applied)

1. **Brand Name Collision + Missing Entity Signals:** "Avenor" competes with unrelated companies globally. Your site had no `WebSite` schema (which tells Google your official site name is **Avenor**), no `Person` schema for **Sahid Akhtar**, and no `alternateName` / `knowsAbout` / `areaServed` entity graph.
2. **Broken `og:image` Across Main Pages:** `index.html`, `google-ads.html`, `meta-ads.html`, and `automation.html` pointed to `https://avenor.site/assets/og-image.png`, which did not exist (404). **Fixed:** Generated a 1200×630 `assets/og-image.png`.
3. **Broken & Stale `sitemap.xml` + Cloudflare `.html` 308 Redirects:** `/blog/small-business-web-design-2026` was missing `.html` while other URLs had `.html`, `<lastmod>` was stale (`2026-10-16`), and Cloudflare Pages automatically `308` redirects `.html` URLs to extensionless paths (`/performance`, `/contact`, etc.). **Fixed:** Standardized `sitemap.xml`, `canonical`, `hreflang`, `og:url`, and JSON-LD URLs to the exact extensionless `200 OK` URLs and updated `<lastmod>` to `2026-12-18`.
4. **Local India Geo-Schema Suppressing Europe & Global Reach:** `google-ads.html`, `meta-ads.html`, and `automation.html` hardcoded `ProfessionalService` with `addressLocality: Kolkata, addressCountry: IN`, telling Google the agency was strictly local to Kolkata. **Fixed:** Replaced with global `Organization` + `areaServed` covering **Europe (UK, Ireland, Germany, Netherlands, France, Spain)** and **Worldwide**.
5. **Missing Canonical, OG & Schema on Key Pages:** `performance.html`, `contact.html`, `blog/index.html`, and both blog articles had zero canonicals, zero Open Graph tags, and zero structured data. **Fixed:** Added canonicals, `hreflang="en"` / `x-default`, OG/Twitter tags, and `CollectionPage`, `ContactPage`, `BlogPosting`, and `BreadcrumbList` schemas.
6. **Uncaught JavaScript Error on Homepage:** `index.html` called `form.addEventListener(...)` on `#leadForm` even after the form was moved to `contact.html`, causing a JS error on load. **Fixed:** Guarded with `if (form)`.
7. **Unblocked Receipt & Template Files:** `pay.html`, `receipt.html`, `receipt_template.html`, `green_nature_receipt.html`, `power_paving_receipt.html`, `logos.html`, `social_post.html` had no `noindex` tag. **Fixed:** Added `<meta name="robots" content="noindex, nofollow">` and blocked receipt PDFs in `robots.txt`.
8. **Missing Europe Positioning on Homepage:** Homepage `trust-strip` and `About` section didn't mention Europe (UK, Ireland, Germany, Netherlands, France, Spain). **Fixed:** Updated homepage copy and trust strip for Europe + Worldwide.

---

## How to Use This Tracker Every Day

- Change `- [ ]` to `- [x]` as you complete each task.
- Update the **Status** (`TODO` → `IN PROGRESS` → `DONE`) and write what you did, URLs/proof links, and **Future Follow-ups** inside each day's **Daily Notes** box.
- **Golden Rule:** Never skip **Google Search Console → Request Indexing** whenever you publish or update a page, and never buy spam/PBN backlinks.

---

## Quick Progress Summary

| Week | Focus Area | Days | Status | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Week 1** | Technical Verification, Indexing & Brand Entity Lock-In | Day 1 – Day 7 | `DONE` (GSC/Bing manual checks pending) | `avenor.site` now appears in `"Avenor web design"` search! |
| **Week 2** | Europe & Global Trust Directories + Client Backlinks | Day 8 – Day 14 | `IN PROGRESS` | Next up: Day 8 (Clutch & GoodFirms) |
| **Week 3** | Europe Landing Pages, Case Studies & Speed Optimization | Day 15 – Day 21 | `TODO` | |
| **Week 4** | Global Content, Video/Social Proof & Ongoing Monthly SOP | Day 22 – Day 30 | `TODO` | |

---

# WEEK 1: Indexing, Search Console & Brand Entity Lock-In (Days 1–7)

## Day 1 — Deploy SEO Fixes & Force Google Indexing
**Status:** `IN PROGRESS` (Code deployed live; GSC submission remaining) | **Date Completed:** `2026-12-18 (partial)`
- [x] Commit and push all updated files (`index.html`, `sitemap.xml`, `robots.txt`, `assets/og-image.png`, service pages, blog pages) to GitHub (`git push origin main`).
- [x] Verify live in browser / HTTP (`200 OK`):
  - `https://avenor.site/`
  - `https://avenor.site/sitemap.xml`
  - `https://avenor.site/robots.txt`
  - `https://avenor.site/assets/og-image.png`
- [ ] Open **Google Search Console (GSC)** (`https://search.google.com/search-console`) → verify both `avenor.site` (Domain property via DNS TXT) and `https://avenor.site/` (URL prefix).
- [ ] Submit `https://avenor.site/sitemap.xml` under **Sitemaps** in GSC.
- [ ] Use **URL Inspection → Test Live URL → Request Indexing** on:
  - `https://avenor.site/`
  - `https://avenor.site/performance`
  - `https://avenor.site/contact`
  - `https://avenor.site/blog/`

**Daily Notes (What I did / Issues / Future To-Dos):**
> - Done today: Committed & pushed SEO overhaul to `main`, verified live Cloudflare Pages deployment (`200 OK` on `/`, `/sitemap.xml`, `/robots.txt`, `/assets/og-image.png`), discovered Cloudflare Pages `308` redirects `.html` -> extensionless URLs, and fixed `sitemap.xml` + all `canonical`/`og:url`/JSON-LD URLs to extensionless `200 OK` paths.
> - Proof / Links: `https://avenor.site/`, `https://avenor.site/sitemap.xml`, `https://avenor.site/assets/og-image.png`
> - Do later: Log into Google Search Console, submit `sitemap.xml`, and click Request Indexing on `/`, `/performance`, `/contact`, and `/blog/`.

---

## Day 2 — Bing Webmaster Tools, DuckDuckGo, Ecosia & Analytics Setup
**Status:** `IN PROGRESS` (IndexNow + `GTM-KC4NNT67` Analytics + SERP baseline done; Bing Webmaster import remaining) | **Date Completed:** `2026-12-19 (partial)`
- [ ] Open **Bing Webmaster Tools** (`https://www.bing.com/webmasters`) → Sign in and **Import from Google Search Console** (this also feeds DuckDuckGo, Yahoo, Ecosia, and Copilot Search across Europe!).
- [x] Deploy **IndexNow** key (`e8f4a9c2d1b74056a3c8e9d2f1a4b6c7.txt`) and ping `api.indexnow.org` for all 9 URLs (instantly notifies Bing, DuckDuckGo, Ecosia, Seznam & Yandex).
- [ ] Submit `https://avenor.site/sitemap.xml` in Bing Webmaster Tools (after GSC import).
- [x] Install **Google Tag / Tag Manager (`GTM-KC4NNT67`)** across all 9 public HTML pages + WhatsApp click event tracking in `main.js`.
- [x] Run search `site:avenor.site` and competitor brand check (`"Avenor web design"`) and record baseline below.

**Daily Notes (What I did / Issues / Future To-Dos):**
> - Indexed pages on `site:avenor.site`: 7+ URLs already indexed on Google (including updated UK/Ireland/Europe copy!).
> - Brand competitors currently ranking for `"Avenor web design"` / `"Avenor agency"`: `avenor.studio`, `agencyavenor.com`, `avenor.com.tr`, `avenorr.com`, plus Webflow & Framer "Avenor" templates.
> - Done today: Installed `GTM-KC4NNT67` across all 9 public pages + WhatsApp click `dataLayer` tracking, ran `site:avenor.site` & `"Avenor web design"` SERP baseline, created & deployed IndexNow key file (`https://avenor.site/e8f4a9c2d1b74056a3c8e9d2f1a4b6c7.txt`), and submitted all 9 URLs to `api.indexnow.org`.
> - Do later: Log into Bing Webmaster Tools (`Import from GSC`) and confirm GA4 tag is firing inside `GTM-KC4NNT67` in Google Tag Manager (`tagmanager.google.com`).

---

## Day 3 — Lock In Brand Entity Profiles (`sameAs` Consistency)
**Status:** `IN PROGRESS` (Company LinkedIn, IG, FB & GitHub synced; personal LinkedIn founder link remaining) | **Date Completed:** `2026-12-20 (partial)`
*Why: Google ranks your brand name faster when every social profile matches your JSON-LD `sameAs` URLs word-for-word.*
- [x] Run brand entity audit: `"avenorsite"` currently has 0 indexed results on LinkedIn/Instagram/Facebook, and `"Sahid Akhtar" "Avenor"` has 0 public Google association yet.
- [x] Add `sameAs` (`https://github.com/akhtarsahid7595-create`) to `Person` schema for Sahid Akhtar + visible `rel="me"` GitHub & `hello@avenor.site` links in `index.html` and `contact.html`.
- [x] Verify or create these exact handles, make them public, and link back to `https://avenor.site/`:
  - [x] LinkedIn Company Page: `https://www.linkedin.com/company/avenorsite` (created & linked in `sameAs` + footer `rel="me"`)
  - [x] Instagram: `https://www.instagram.com/theavenorsite/` (synced to `sameAs` + footer `rel="me"`)
  - [x] Facebook Page: `https://www.facebook.com/profile.php?id=61597647788710` (synced to `sameAs` + footer `rel="me"`)
- [ ] Update your personal LinkedIn (`Sahid Akhtar`) headline & Experience to: **Founder & Web Developer at Avenor (`avenor.site`) — High-Converting Websites & SEO for Europe & Worldwide**.
- [x] Use the exact same bio across all profiles: *"Avenor builds high-converting websites, technical SEO, and growth systems for businesses across Europe and worldwide."*

**Daily Notes (What I did / Issues / Future To-Dos):**
> - Active social URLs confirmed: `https://www.linkedin.com/company/avenorsite`, `https://www.instagram.com/theavenorsite/`, `https://www.facebook.com/profile.php?id=61597647788710`.
> - Done today: Created Avenor LinkedIn Company Page (`/company/avenorsite`), synced LinkedIn + IG + FB across JSON-LD `sameAs` and visible `rel="me noopener"` footer links on `index.html` (removed GitHub link from public site per preference).
> - Do later: Link your personal LinkedIn (`Sahid Akhtar`) Experience to the new `Avenor` company page (`avenorsite`) and claim `@theavenorsite` username on Facebook when eligible. Ready for Day 4!

---

## Day 4 — GitHub Authority & Public Repo Cleanup
**Status:** `SKIPPED` (Per user instruction on 2026-12-22) | **Date Completed:** `SKIPPED`
- [ ] Update GitHub profile (`https://github.com/akhtarsahid7595-create`): set Website to `https://avenor.site/`, Company to `Avenor`, Bio to `Founder of Avenor — Web Design & SEO Agency for Europe & Worldwide`.
- [ ] Pin the `AVENOR` repository on your GitHub profile and verify `README.md` mentions **Avenor**, `https://avenor.site/`, and your Europe/Global focus.
- [ ] Security/SEO Hygiene: Move private client PDFs (`AVENOR_Receipt_AV-2026-0407.pdf`, `green_nature_receipt.pdf`, `power_paving_receipt.pdf`) and receipt HTML files out of the public website repo (or into a private repo) so client receipts never appear in Google search results!

**Daily Notes (What I did / Issues / Future To-Dos):**
> - Done today: Skipped per user request (GitHub links also removed from public `index.html`).
> - Do later: Revisit receipt PDF cleanup later if you want private receipts out of public Git history.

---

## Day 5 — Validate Structured Data, Rich Results & Social Cards
**Status:** `IN PROGRESS` (Live schema & OG image validation passed 9/9; manual GSC Request Indexing remaining) | **Date Completed:** `2026-12-22`
- [x] Validate `https://avenor.site/` structured data live → `HTTP=200`, `canonical=https://avenor.site/`, JSON-LD valid (`WebSite`, `ProfessionalService`, `Person`, `WebPage`).
- [x] Validate all 8 subpages live (`/performance`, `/contact`, `/google-ads`, `/meta-ads`, `/automation`, `/blog/`, `/blog/local-seo-service-business-ireland`, `/blog/small-business-web-design-2026`) → all `HTTP=200`, valid `canonical`, `BlogPosting` + `BreadcrumbList` + `FAQPage` + `Service` schemas parsed cleanly.
- [x] Verify social card tags & live OG images (`og-image.png` 234 KB, `blog-local-seo.png` 981 KB, `blog-performance.png` 699 KB) → all `HTTP=200` (`image/png`) + `twitter:card=summary_large_image`.
- [ ] Optional visual check in **Google Rich Results Test** (`https://search.google.com/test/rich-results`) & **LinkedIn Post Inspector** (`https://www.linkedin.com/post-inspector/`).
- [ ] Request indexing in GSC for `/google-ads`, `/meta-ads`, `/automation`, `/blog/local-seo-service-business-ireland`, and `/blog/small-business-web-design-2026`.

**Daily Notes (What I did / Issues / Future To-Dos):**
> - Schema test result: 9/9 live URLs passed JSON-LD parsing, extensionless canonical checks, and `200 OK`.
> - Social card preview check: All 9 pages have `og:title`, `og:description`, `og:image`, and `twitter:card=summary_large_image`; all 3 OG PNG files return `200 OK`. Also confirmed `GTM-KC4NNT67` fires GA4 (`G-DX8RR747QR`) on live load.
> - Do later: Click "Request Indexing" in GSC for the service and blog URLs above.

---

## Day 6 — Core Web Vitals & Mobile Speed Audit
**Status:** `DONE` (Baseline Web Vitals audited + image `width`/`height` & lazy-loading applied) | **Date Completed:** `2026-12-22`
- [x] Audit `https://avenor.site/` on Mobile (`390×844`) and Desktop (`1440×900`) — *(Google PSI API returned `429` daily anonymous quota, so ran live headless Chromium Web Vitals + network payload audit).*
- [x] Record Mobile & Desktop Core Web Vitals baseline below.
- [x] Inspect the 4 live `<iframe>` portfolio previews on `index.html` (`greennaturegarden.com`, `thecleanmachineglasgow.co.uk`, `bgpavingandlandscaping.com`, `powerlandscapingdublin.com`) — **Critical finding:** `greennaturegarden.com` & `powerlandscapingdublin.com` fail with `ERR_BLOCKED_BY_RESPONSE` inside iframes, and the remaining iframes trigger 66–67 third-party requests (~10.7 MB) and 17 long tasks (`2.7s–2.87s` blocking)! Scheduled for replacement with static `.webp` screenshots on Day 20.
- [x] Add explicit `width`/`height` + `loading="lazy"` + `decoding="async"` on all 8 below-the-fold images and `fetchpriority="high"` on the hero mockup image in `index.html`.

**Daily Notes (What I did / Issues / Future To-Dos):**
> - Baseline Mobile (`390×844`): TTFB `3182ms` | FCP `4664ms` | LCP `5340ms` (`H1.hero-heading`) | CLS `0.0022` | Long Tasks `17` (`2718ms`) | `80` requests (`16.3 MB` total, `10.7 MB` 3rd-party).
> - Baseline Desktop (`1440×900`): TTFB `224ms` | FCP `1492ms` | LCP `1492ms` | CLS `0.0011` | Long Tasks `17` (`2868ms`) | `86` requests (`19.8 MB` total, `10.9 MB` 3rd-party).
> - Bottlenecks found: (1) 4 external `<iframe>` embeds (2 blocked by `X-Frame-Options`/`CSP`, 2 adding ~10.7 MB + Google Ads/GTM third-party bloat); (2) Oversized PNGs (`1254×1254` / `1536×1024` rendered at `60×60` logos; `1024×1024` capability PNGs).
> - Done today: Audited live Mobile/Desktop Web Vitals and added `width`/`height`/`loading="lazy"`/`fetchpriority="high"` across all 9 `<img>` tags in `index.html`. *(Follow-up on 2026-12-23: Replaced the 2 blocked `ERR_BLOCKED_BY_RESPONSE` iframes — `greennaturegarden.com` and `powerlandscapingdublin.com` — with crisp `1280×800` local JPEG previews so both cards render reliably!)*
> - Do later: On Day 20, replace the remaining 2 heavy `<iframe>` embeds (`thecleanmachineglasgow.co.uk` and `bgpavingandlandscaping.com`) with `.webp` screenshots and compress oversized PNGs/logos to `.webp`.

---

## Day 7 — Week 1 Search Console & Brand Search Check
**Status:** `DONE` (Live search progression & technical audit logged; manual GSC check noted) | **Date Completed:** `2026-12-23`
- [ ] Open GSC → **Pages (Indexing)** report → inspect any excluded/not-indexed URLs.
- [ ] Check GSC → **Performance** → record baseline Impressions & Clicks (even if 0–10).
- [x] Search Google across brand terms (`site:avenor.site`, `"Avenor web design"`, `"Avenor"`, `"theavenorsite"` / LinkedIn) and compare vs Day 2 baseline.
- [x] Log what currently ranks for `"Avenor"` and `"Avenor web design"` so you know which competitors sit above you going into Week 2.

**Daily Notes (What I did / Issues / Future To-Dos):**
> - Indexed URLs status: `site:avenor.site` indexed cleanly with Europe/UK/Ireland copy; all 9 sitemap pages + `sitemap.xml` + `robots.txt` live (`200 OK`).
> - Huge Week 1 Win (`"Avenor web design"`): On Day 2 `avenor.site` did NOT appear at all for `"Avenor web design"`; on Day 7 `avenor.site` now appears in result #2 alongside `avenor.studio`, `avenore.in`, `avenor.com.tr`, Webflow, and Framer!
> - Top results currently showing for `"Avenor"` alone: `avenor.sbs`, `avenor.dev`, `avenor.systems`, `avenorresearch.com`, `avenorcollection.com`, `avenor.store`, `avenorglobal.co.in`, `avenore.in` (all have stronger external authority/backlinks). New LinkedIn/Instagram handles not indexed yet (normal for 3-day-old profiles).
> - Done today: Completed Week 1 brand search benchmark + verified live URLs and prepared transition to Week 2 off-page authority building.
> - Do later: Check GSC **Pages** & **Performance** tabs once 7+ days of data accumulate, and start **Day 8** (Clutch.co & GoodFirms) to overtake the other "Avenor" brands.

---

# WEEK 2: Europe & Global Brand Authority Directories + Backlinks (Days 8–14)

*Why Week 2 matters most: When a client searches "Avenor", Google shows the entity with the strongest external trust cluster (Clutch, Crunchbase, Trustpilot, Sortlist, LinkedIn, Behance, and real client website backlinks).*

## Day 8 — Clutch.co & GoodFirms Agency Profiles
**Status:** `IN PROGRESS` (Competitor audit & ready-to-paste profile pack prepared; account signup & email verification remaining) | **Date Completed:** `2026-12-25 (partial)`
- [x] Audit existing directory competition: `clutch.co/profile/avenor-research` (Avenor Research) currently ranks via Clutch, while **GoodFirms has zero "Avenor" listings** — wide open for `avenor.site`!
- [ ] Create agency profile on **Clutch.co** (`https://clutch.co/` → **Get Listed** / `https://account.clutch.co/`) as **Avenor** (`https://avenor.site/`):
  - Sign up using your `@avenor.site` email (`hello@avenor.site`) + connect LinkedIn (`https://www.linkedin.com/company/avenorsite`) for faster moderator approval.
  - Service Focus (must total 100%): `Web Design 40%`, `Web Development 25%`, `Search Engine Optimization 25%`, `Pay Per Click (Google/Meta Ads) 10%`.
  - Target markets: **Europe (United Kingdom, Ireland, Germany, Netherlands, France, Spain)** & **Worldwide**.
- [ ] Create agency profile on **GoodFirms** (`https://www.goodfirms.co/get-listed`) linking to `https://avenor.site/`.
- [ ] Upload **3 Portfolio Case Studies** on both Clutch & GoodFirms using exact verified metrics from `/performance`:
  1. **Green Nature Garden** (`https://greennaturegarden.com/`) — *45.2K Google impressions, 561 clicks, 9.6 avg position, 986 active users, 146 key events in 3 months.*
  2. **Power Landscaping Dublin** (`https://powerlandscapingdublin.com/`) — *44.8K Google impressions, 340 clicks, 479 active users, 378 organic sessions in 6 months.*
  3. **BG Paving & Landscaping / The Clean Machine Glasgow** (`https://bgpavingandlandscaping.com/` & `https://www.thecleanmachineglasgow.co.uk/`) — *Conversion-focused local service builds across Ireland & UK.*

**Daily Notes (What I did / Issues / Future To-Dos):**
> - Audit findings: `Avenor` (`avenor.site`) is not yet on Clutch or GoodFirms. Adding both gives high-authority Page-1 brand backlinks to overtake `avenor.sbs`/`avenorresearch.com`.
> - Clutch URL: *(paste once submitted)*
> - GoodFirms URL: *(paste once submitted)*
> - Do later: Once Clutch & GoodFirms approve your profiles, paste both URLs here so I can add them to your `sameAs` schema and `SEO-30-DAY-PLAN.md`, and send review verification links to 2–3 clients!

---

## Day 9 — European Agency Directories: Sortlist & TechBehemoths
**Status:** `TODO` | **Date Completed:** `____-__-__`
- [ ] Create 100% completed profile on **Sortlist** (`https://www.sortlist.com/`) — huge organic authority across UK, France, Germany, Netherlands, Belgium, and Spain.
- [ ] Create 100% completed profile on **TechBehemoths** (`https://techbehemoths.com/`) — strong European agency rankings on Google.
- [ ] Create profile on **DesignRush** (`https://www.designrush.com/`) with full description, services, and `https://avenor.site/` link.

**Daily Notes (What I did / Issues / Future To-Dos):**
> - Sortlist / TechBehemoths / DesignRush URLs:
> - Do later:

---

## Day 10 — Crunchbase & Trustpilot (Page 1 Brand SERP Anchors)
**Status:** `TODO` | **Date Completed:** `____-__-__`
*Why: Crunchbase and Trustpilot pages almost ALWAYS rank on Page 1 of Google for brand names.*
- [ ] Create Organization profile on **Crunchbase** (`https://www.crunchbase.com/`) for **Avenor** (`https://avenor.site/`), Founder: **Sahid Akhtar**.
- [ ] Claim **Trustpilot Business** (`https://business.trustpilot.com/`) for `avenor.site` and complete company verification.
- [ ] Send Trustpilot review invite links to 3–5 past clients (Green Nature Garden, B Collins Plumbing, Power Landscaping Dublin, BG Paving, Clean Machine Glasgow).

**Daily Notes (What I did / Issues / Future To-Dos):**
> - Crunchbase URL:
> - Trustpilot URL & invites sent:
> - Do later:

---

## Day 11 — Behance & Dribbble Portfolio Authority
**Status:** `TODO` | **Date Completed:** `____-__-__`
- [ ] Create **Behance** profile (`https://www.behance.net/`) named **Avenor** (`avenor.site`).
- [ ] Publish 2 high-res portfolio projects on Behance (e.g., *"Avenor — Green Nature Garden Conversion Website & SEO"* and *"Avenor — Course Platform UI Design"*), linking back to `https://avenor.site/` and `https://avenor.site/performance.html`.
- [ ] Create **Dribbble** profile (`https://dribbble.com/`) named **Avenor** with 2 UI shots + link to `https://avenor.site/`.

**Daily Notes (What I did / Issues / Future To-Dos):**
> - Behance URL:
> - Dribbble URL:
> - Do later:

---

## Day 12 — European & Global Business Profiles (Bark, AgencySpotter, Wikidata/About.me)
**Status:** `TODO` | **Date Completed:** `____-__-__`
- [ ] Create profile on **AgencySpotter** or **The Manifest** (powered by Clutch).
- [ ] Create **About.me** (`https://about.me/avenor` or `sahidakhtar`) and **Linktree / Bento** (`avenor`) pointing to `https://avenor.site/`, `performance.html`, `contact.html`, and LinkedIn.
- [ ] If eligible in UK/Ireland/EU or remotely, check **Google Business Profile** requirements (only verify if you have a real staffed office/address per Google guidelines — never use a fake address!).

**Daily Notes (What I did / Issues / Future To-Dos):**
> - Profiles created:
> - Do later:

---

## Day 13 — Client Website Footer Backlinks ("Website by Avenor")
**Status:** `TODO` | **Date Completed:** `____-__-__`
*Why: Real, contextual backlinks from live UK/Irish/Global business websites are the single strongest SEO signal for a web agency.*
- [ ] Audit every live client website you built and request/add a subtle footer credit: `Website by <a href="https://avenor.site/" target="_blank" rel="noopener">Avenor</a>`:
  - [ ] `greennaturegarden.com`
  - [ ] `bcollinsplumbing.com`
  - [ ] `pfmroofingandrepairs.com`
  - [ ] `platinumpressurewashingservices.com`
  - [ ] `thecleanmachineglasgow.co.uk`
  - [ ] `bgpavingandlandscaping.com`
  - [ ] `powerlandscapingdublin.com`
  - [ ] `the-secret-society.netlify.app` & `raivan.netlify.app`

**Daily Notes (What I did / Issues / Future To-Dos):**
> - Sites updated with Avenor backlink:
> - Sites waiting on client approval:
> - Do later:

---

## Day 14 — Week 2 Brand SERP Audit (Europe + Global)
**Status:** `TODO` | **Date Completed:** `____-__-__`
- [ ] Check Google Incognito for `"Avenor"`, `"Avenor agency"`, `"Avenor web design"`, `"avenor.site"` across UK (`?gl=gb`), Ireland (`?gl=ie`), Germany (`?gl=de`), Netherlands (`?gl=nl`), and US (`?gl=us`).
- [ ] Check GSC **Links** report & **Performance** report for brand impressions.
- [ ] Ensure every directory profile created in Week 2 is indexed (share links once on X/LinkedIn to trigger crawling).

**Daily Notes (What I did / Issues / Future To-Dos):**
> - Brand SERP positions (UK / IE / DE / US):
> - GSC impressions this week:
> - Do later:

---

# WEEK 3: Europe-Focused Landing Pages, Case Studies & Speed (Days 15–21)

*Why Week 3 matters: Having dedicated regional + case study pages lets you rank for non-branded buyer keywords across Europe (e.g., "web design agency UK Ireland", "local SEO web design Europe", "landscaping website case study") AND expands your site's sitelinks.*

## Day 15 — Build Case Study #1: Green Nature Garden (45.2K Impressions)
**Status:** `TODO` | **Date Completed:** `____-__-__`
- [ ] Create `/case-studies/green-nature-garden.html` (or `/blog/green-nature-garden-seo-case-study.html`).
- [ ] Include: Challenge, Technical Web + SEO Architecture Built by Avenor, Verified GSC/GA4 Metrics (`561 clicks`, `45.2K impressions`, `9.6 avg position`, `986 active users`, `146 key events`), screenshots from `assets/results/`, and `Article` + `BreadcrumbList` JSON-LD.
- [ ] Link to it from `index.html`, `performance.html`, and `contact.html`.

**Daily Notes (What I did / Issues / Future To-Dos):**
> - URL created:
> - Done today:
> - Do later:

---

## Day 16 — Build Case Study #2: Power Landscaping Dublin (Ireland)
**Status:** `TODO` | **Date Completed:** `____-__-__`
- [ ] Create `/case-studies/power-landscaping-dublin.html` showcasing Irish market SEO results (`44.8K impressions`, `340 clicks`, `479 active users`, `378 organic sessions`).
- [ ] Target keywords: `"web design Dublin"`, `"landscaping SEO case study Ireland"`, `"Avenor Ireland"`.
- [ ] Cross-link with `blog/local-seo-service-business-ireland.html` and `performance.html`.

**Daily Notes (What I did / Issues / Future To-Dos):**
> - URL created:
> - Done today:
> - Do later:

---

## Day 17 — Build Regional Landing Page: Web Design & SEO for UK & Ireland
**Status:** `TODO` | **Date Completed:** `____-__-__`
- [ ] Create `/web-design-uk-ireland.html` targeting UK & Irish service businesses and B2B brands.
- [ ] Highlight UK & Ireland proof (`The Clean Machine Glasgow`, `BG Paving & Landscaping Dublin`, `Power Landscaping Dublin`).
- [ ] Add `Service` schema (`areaServed: ["United Kingdom", "Ireland"]`), `FAQPage` schema (pricing, timelines, free demo workflow), canonical URL, OG image, and clean internal links from footer/nav.

**Daily Notes (What I did / Issues / Future To-Dos):**
> - URL created:
> - Done today:
> - Do later:

---

## Day 18 — Build Regional Landing Page: Web Design & SEO for Europe & Worldwide
**Status:** `TODO` | **Date Completed:** `____-__-__`
- [ ] Create `/web-design-europe.html` targeting pan-European English searches (`"conversion web design agency Europe"`, `"custom websites for European businesses"`, `"international SEO agency"`).
- [ ] Address EU buyer concerns directly: GDPR-friendly lightweight architecture (minimal bloat/cookies), fast Core Web Vitals, multi-timezone communication, try-before-you-pay free demo.
- [ ] Add `Service` schema covering Germany, Netherlands, France, Spain, Belgium, Switzerland, Nordics, and Worldwide.

**Daily Notes (What I did / Issues / Future To-Dos):**
> - URL created:
> - Done today:
> - Do later:

---

## Day 19 — Build Dedicated "About Avenor & Why Trust Us" Page
**Status:** `TODO` | **Date Completed:** `____-__-__`
*Why: When skeptical prospects Google "Avenor" or "Is Avenor legit?", an About + Trust page with FAQ schema gives them immediate third-party-style proof and answers.*
- [ ] Create `/about.html` featuring Sahid Akhtar's founder story, agency process, client proof links (`performance.html`), verified live client domains, and an FAQ section with `FAQPage` JSON-LD:
  - *"Who is Avenor?"*
  - *"Which countries does Avenor serve?"*
  - *"How does Avenor's free custom demo work?"*
  - *"Where can I see Avenor's verified SEO results?"*

**Daily Notes (What I did / Issues / Future To-Dos):**
> - URL created:
> - Done today:
> - Do later:

---

## Day 20 — Image Compression (WebP) & Speed Optimization Pass
**Status:** `TODO` | **Date Completed:** `____-__-__`
- [ ] Convert large `.png` images in `assets/portfolio/` and `assets/capabilities/` to `.webp` (keeping dimensions & adding `width`/`height` + `loading="lazy"` below the fold).
- [ ] Replace the 4 heavy third-party `<iframe>` embeds on `index.html` with crisp local `.webp` screenshots (generated with `take_screenshots.js`) so `index.html` loads in < 1.2s on mobile!
- [ ] Re-run PageSpeed Insights and compare Mobile Score vs Day 6 baseline.

**Daily Notes (What I did / Issues / Future To-Dos):**
> - New Mobile Score: ___ / 100 | New Desktop Score: ___ / 100
> - Done today:
> - Do later:

---

## Day 21 — Sitemap Refresh & Bulk GSC Indexing Request
**Status:** `TODO` | **Date Completed:** `____-__-__`
- [ ] Update `sitemap.xml` with every new Week 3 URL (`about.html`, `web-design-uk-ireland.html`, `web-design-europe.html`, both case studies) and set `<lastmod>` to current date.
- [ ] Verify 0 broken internal links across all HTML files.
- [ ] Push to GitHub, resubmit `sitemap.xml` in GSC & Bing, and run **Request Indexing** on all new URLs.

**Daily Notes (What I did / Issues / Future To-Dos):**
> - Total URLs in sitemap:
> - GSC inspection status:
> - Do later:

---

# WEEK 4: Worldwide Content, Multi-Platform Brand Proof & Ongoing Engine (Days 22–30)

## Day 22 — Publish High-Intent European Commercial Blog Post
**Status:** `TODO` | **Date Completed:** `____-__-__`
- [ ] Write & publish `/blog/website-cost-europe-small-business-2026.html`:
  - Title: *"How Much Does a High-Converting Business Website Cost in Europe in 2026?"*
  - Cover EUR/GBP benchmarks, cheap templates vs custom conversion architecture, ROI math, and Avenor's free demo model.
  - Add `BlogPosting` + `FAQPage` + `BreadcrumbList` schema, update `blog/index.html` & `sitemap.xml`, and Request Indexing.

**Daily Notes (What I did / Issues / Future To-Dos):**
> - URL published & indexed:
> - Done today:
> - Do later:

---

## Day 23 — Publish Worldwide Technical SEO Guide
**Status:** `TODO` | **Date Completed:** `____-__-__`
- [ ] Write & publish `/blog/technical-seo-checklist-europe-global.html`:
  - Title: *"The 2026 Technical SEO Checklist for Businesses Targeting Europe & Worldwide"*
  - Include real examples from Avenor's builds (`Organization` schema, Core Web Vitals, `hreflang`, clean URLs, internal linking).
  - Internal link to `performance.html`, `web-design-europe.html`, and `contact.html`.

**Daily Notes (What I did / Issues / Future To-Dos):**
> - URL published & indexed:
> - Done today:
> - Do later:

---

## Day 24 — LinkedIn Authority Post + Case Study Distribution
**Status:** `TODO` | **Date Completed:** `____-__-__`
- [ ] Publish a LinkedIn post from **Sahid Akhtar** (tagging **Avenor** company page) breaking down real Search Console growth (`45.2K impressions`, `9.6 avg position`) with a link to `https://avenor.site/performance.html`.
- [ ] Share the same case study on **Instagram**, **Facebook**, and **X/Twitter** with `#Avenor` and `https://avenor.site/`.
- [ ] Connect with 15–20 founders/agency owners/trades & service business owners in the UK, Ireland, Germany, and Netherlands.

**Daily Notes (What I did / Issues / Future To-Dos):**
> - Post URLs:
> - Engagement / leads:
> - Do later:

---

## Day 25 — Technical Article Syndication (Dev.to & Hashnode with Canonical)
**Status:** `TODO` | **Date Completed:** `____-__-__`
*Why: Dev.to and Hashnode have high domain authority and rank within 24–72 hours for brand + author names while passing canonical credit to `avenor.site`.*
- [ ] Create **Dev.to** (`dev.to`) and **Hashnode** accounts under `Avenor` / `Sahid Akhtar` linking to `https://avenor.site/`.
- [ ] Republish your technical SEO / web performance article with `canonical_url` set to your `avenor.site/blog/...` URL!
- [ ] Add an author bio linking to `https://avenor.site/` and `https://avenor.site/performance.html`.

**Daily Notes (What I did / Issues / Future To-Dos):**
> - Dev.to / Hashnode URLs:
> - Done today:
> - Do later:

---

## Day 26 — YouTube Video Proof for Brand SERP Dominance
**Status:** `TODO` | **Date Completed:** `____-__-__`
*Why: YouTube is owned by Google and frequently appears on Page 1 for brand searches (`"Avenor portfolio"`, `"Avenor web design"`).*
- [ ] Record a crisp 2–3 minute screen-share walkthrough (Loom/OBS): *"Avenor Portfolio Walkthrough — How We Built Websites That Earned 79.9K+ Google Impressions"*.
- [ ] Upload to YouTube channel named **Avenor (`@avenorsite`)**:
  - Put `https://avenor.site/` as the **very first line** in the description.
  - Mention `Avenor`, `Sahid Akhtar`, `Europe`, `UK`, `Ireland`, `Worldwide`.
- [ ] Embed or link the video on `about.html` or `performance.html`.

**Daily Notes (What I did / Issues / Future To-Dos):**
> - YouTube video URL:
> - Done today:
> - Do later:

---

## Day 27 — Verified Client Testimonials & Trust Proof Upgrade
**Status:** `TODO` | **Date Completed:** `____-__-__`
- [ ] Collect 3–5 real client testimonials (name, company, city/country, quote) from your completed projects.
- [ ] Add a clean Testimonials section on `index.html` and `about.html` showing real client names + countries (Dublin, Glasgow, UAE, etc.).
- [ ] Only add `Review` / `AggregateRating` schema if reviews are genuine, visibly displayed on the page, and follow Google's self-serving review rules (`Organization` / `Product` / `Service` guidelines).

**Daily Notes (What I did / Issues / Future To-Dos):**
> - Testimonials collected:
> - Added to pages:
> - Do later:

---

## Day 28 — International GSC Country Performance & Backlink Check
**Status:** `TODO` | **Date Completed:** `____-__-__`
- [ ] Open Google Search Console → **Performance → Countries**:
  - Filter and log Impressions, Clicks, and Avg Position for: **United Kingdom, Ireland, Germany, Netherlands, France, Spain, United States, UAE, Australia**.
- [ ] Open GSC → **Queries**: check if `"avenor"`, `"avenor.site"`, `"avenor web design"` appear and at what position.
- [ ] Check **Bing Webmaster Tools → Backlinks** to confirm your directory and client footer links are being discovered.

**Daily Notes (What I did / Issues / Future To-Dos):**
> - Top countries in GSC:
> - Branded query impressions & position:
> - Do later:

---

## Day 29 — Global Brand Search Audit (Client Trust Simulation)
**Status:** `TODO` | **Date Completed:** `____-__-__`
*Simulate exactly what happened when your lost client searched your brand name.*
- [ ] Open Incognito and search across regions (`?gl=gb`, `?gl=ie`, `?gl=de`, `?gl=nl`, `?gl=us`, `?gl=ae`):
  - `"avenor.site"`
  - `"Avenor web design"`
  - `"Avenor agency"`
  - `"Avenor portfolio"`
  - `"Avenor"`
- [ ] Take screenshots of Page 1 results and verify what shows up (your website, LinkedIn, Clutch, Crunchbase, Behance, YouTube, GitHub).
- [ ] Note any weak slots on Page 1 that need another authoritative profile or PR mention.

**Daily Notes (What I did / Issues / Future To-Dos):**
> - Page 1 check for `"Avenor web design"`:
> - Page 1 check for `"Avenor"`:
> - Gaps remaining:

---

## Day 30 — Month 1 Review & Ongoing Monthly SEO Routine (Forever Plan)
**Status:** `TODO` | **Date Completed:** `____-__-__`
- [ ] Complete 30-day review: Compare Day 1 vs Day 30 indexed pages, GSC impressions, branded rankings, referring domains, and PageSpeed scores.
- [ ] Share your live Google Page 1 presence and `performance.html` in your sales follow-ups (even re-contact the lost client once `"Avenor"` / `"Avenor web design"` shows strongly!).
- [ ] Commit to the **Ongoing Monthly SEO SOP** below.

**Daily Notes (What I did / Issues / Future To-Dos):**
> - Day 1 vs Day 30 summary:
> - Next month's top 3 priorities:

---

# Ongoing SEO Plan (Month 2 and Beyond)

Repeat this schedule every month so **Avenor** compounds authority across Europe and worldwide:

### Weekly (30–45 mins every Friday)
- [ ] Publish 1 LinkedIn + social post showing a real client build or GSC metric, linking to `avenor.site`.
- [ ] Check Google Search Console for crawl errors, indexing drops, or rising queries (positions 8–20 = quick-win optimization targets).
- [ ] Ensure every newly launched client website has `Website by Avenor` linked to `https://avenor.site/` (with client permission).

### Monthly (2–3 hours, 1st Monday of every month)
- [ ] Publish **2 new SEO articles or regional guides** (e.g., Germany/DACH, Netherlands, France, SaaS landing pages, Conversion Rate Optimization) + update `sitemap.xml` + Request Indexing.
- [ ] Publish **1 new real client case study** with verified Search Console / Analytics / conversion metrics.
- [ ] Build **2 high-trust off-page mentions** (podcast guest, design award submission like Awwwards/CSSDA/OnePageLove, guest post, or European agency directory update).
- [ ] Collect **1–2 new verified client reviews** on Trustpilot / Clutch / Google.
- [ ] Run PageSpeed Insights + broken-link check on `avenor.site`.
