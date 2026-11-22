# idoneity — company context
_Read by every role skill. Top section is yours; everything below the line is rebuilt weekly by context-sync._

<!-- OWNER:START -->
## Owner-confirmed (Tyler edits this — the sync never changes it)
- Ideal customer:
- Pricing / target margins:
- Top 3 priorities right now:
- Tone / voice:
- Things we will not do:
- Key people & roles:
<!-- OWNER:END -->

---
## Auto facts (synced 2026-11-15)
### What it is / offer
- **Idoneity CMS**: contractor management, covering prequalification (PQF), training-record competency tracking and vendor risk ranking. Tagline: "Contractor management, without the ISN price tag" [idoneity-cms/README.md]
- Four modules: Risk Engine, Portable PQF, Insurance/COI, Site-Specific Safety. One flat annual fee, paid by either side [idoneity-cms/marketing/ads/launch-pack/idoneity-ad-copy.md]
- Two-sided pricing: contractors pay by workforce size; hiring clients pay by the number of contractors managed [idoneity-cms/src/lib/pricing-tiers.ts]
- Homepage copy (read 2026-11-08): subscription "sized by their own workforce — from $1,050 a year, and the first 500 signups pay no onboarding fee". Homepage returned 200 on 2026-11-15 [https://idoneity-cms.com]
- **Idoneity-EHS**: per-site EHS platform covering incidents, CAPA, inspections, observations, permits to work, PSM (MOC/PSSR, PHA, LOPA, SIL, bow-tie), chemicals and Tier II, waste clocks, obligations, RACI acknowledgements and an audit trail. Plus a back office: ledger, billing, funnel and 26 propose-only agents [idoneity-ehs/README.md; AGENTS.md]
- EHS tiers: Essential, Compliance, Complete, Assurance. Assurance adds ISO 9001/14001/45001 as one integrated system [idoneity-ehs/ledger/billing.py; site/public/pricing.html]
- EHS pitch: "the sticker is the whole price". Per-site price is published, the first 99 users per site are included, and the renewal cap is in the contract [idoneity-ehs/sales/talk-track.md]
- Marketplace success fee is tracked but not billed; collection waits on regulatory review [idoneity-cms/src/lib/pricing-tiers.ts; CORPORATE_STRUCTURE.md §3]

### Customers & market
- CMS buyers: EHS, safety and procurement managers at industrial firms. Secondary: contractors re-qualifying on every client portal [idoneity-cms/marketing/ads/launch-pack/idoneity-ad-copy.md]
- LinkedIn targeting: Construction, Oil & Gas, Manufacturing, Utilities; 51–1,000 employees [idoneity-cms/marketing/ads/launch-pack/idoneity-ad-copy.md]
- Outbound lead universe: EPA TRI facilities [leadgen/PLAYBOOK.md]
- EHS buyer: the safety/EHS owner at an operator with 3–30 sites and 200–5,000 workers. Published pricing covers sites up to 250 employees [idoneity-ehs/sales/talk-track.md; ledger/billing.py]
- No customers recorded: $0 revenue, no employees. EHS outputs run on seeded demo data [idoneity-cms/docs/COMPLIANCE_CALENDAR.md; idoneity-ehs/AGENTS.md]
- Standing rule (2026-09-13): no customer counts, testimonials or client-implying copy until real customers exist [idoneity-cms/docs/TODO.md]

### Pricing (as published)
- CMS /pricing **returned 200 on 2026-11-15** (500 on 11-08, 200 on 11-01). Repo card, annual [idoneity-cms/src/lib/pricing-tiers.ts; live check 2026-11-15]:
  - Contractor: Solo (1–5) $1,050 · Small (6–25) $2,100 · Mid-market (26–49) $3,050 · Large (50–149) $5,700 · National (150–499) $7,800 · National+ (500–1,999) $15,600 · Enterprise (2,000+) contact sales
  - Hiring client: Starter (≤5 contractors) $4,700 · Small (6–10) $9,450 · Growth (11–14) $13,150 · Large (15–20) $18,700 · National (21–30) contact/MSA · Enterprise (31+) contact
- CMS fees and add-ons [idoneity-cms/src/lib/pricing-tiers.ts]:
  - Onboarding $975 one-time, shown struck through as "waived · First 500"
  - Training Records Portal $1,250/yr; Orientation Hosting $650/yr
  - Video price is stored in the DB; the seed says $499 but live showed $199 (drift)
- CMS: price is locked at the signup year; the new-signup list rises 5% each January [idoneity-cms/src/lib/pricing-tiers.ts]
- EHS per site per month: Essential $595 (setup $495) · Compliance $995 (setup $995) · Complete $1,450 (setup $2,495) · Assurance $1,450 + $650 per ISO standard (setup $4,995) [idoneity-ehs/ledger/billing.py; site/public/pricing.html]
- **Owner EHS pricing decisions, 2026-11-13.** These are recorded in a CMS-side patch and are not live [idoneity-ehs/_build-transfer/cms-ehs-pricing-decisions.patch → idoneity-cms docs/EHS_INTEGRATION.md, src/lib/ehs-pricing.ts]:
  - The 30% first-year promotion (subscription, first 12 months) applies **only on a 3-year contract**; shorter terms pay list
  - $650 per certified ISO standard is **per site** per month (sites × standards × $650)
  - The **3% CMS-bundle discount is removed**. It is still in the EHS repo (`ledger/billing.py` CMS_BUNDLE_BP, concept/pricing.html) and on the live site until promoted
  - Live idoneity-cms.com/ehs returned 200 on 11-15 with no "30%" text, so the branch is not deployed [live check]
- EHS terms [idoneity-ehs/ledger/billing.py; site/public/pricing.html]:
  - First 99 users per site included; above that, one 15% size band plus $4/user/mo
  - List price +7% each January; increase for existing customers capped at 4.5%
  - Multi-year: 3-yr terms −3%/yr, 5-yr terms −5%/yr; 3% off for CMS customers (this 3% is now removed by the 11-13 owner decision, not yet applied in the EHS repo)
- EHS multi-site: the repo has a 1–3 site slider and no multi-site discount. **The live page still shows the old multi-site discount ("28%" still present, re-checked 2026-11-15)** [idoneity-ehs/site/public/pricing.html; https://idoneity-ehs.praesidium-holdings.workers.dev/pricing]
- EHS "whole price" (5-year) page is in the repo but still 404 live (2026-11-15) [idoneity-ehs/site/public/whole-price.html; live check]
- EHS visitor/site access add-on: $525/site/mo, included in Complete and Assurance. Code only [idoneity-ehs/ledger/billing.py]

### Product / tech status
- CMS stack: Next.js 16, React 19, TypeScript 7, Drizzle, Turso/libSQL, Stripe, Tailwind 4, on Cloudflare Workers via OpenNext. Workers: `idoneity` (idoneity-cms.com), `praesidium-admin`, `idoneity-dev` [idoneity-cms/package.json; wrangler.jsonc]
- **CMS prod healthy again.** On 2026-11-15 22:01 UTC, /api/health returned `{"ok":true}` and /pricing, /blog and /ehs returned 200 (health ok:false and /pricing 500 on 11-08). No source records why it recovered [https://idoneity-cms.com/api/health; live checks]
- **D1 cutover still not live.** The main `wrangler.jsonc` has no `DB_BACKEND` or `d1_databases`, so prod still runs on Turso [idoneity-cms/wrangler.jsonc, checked 2026-11-15]
  - A new worktree `blog-d1` was created this week (full checkout including docs/D1_CUTOVER.md) [idoneity-cms/.claude/worktrees/blog-d1/]
- Root cause of the Turso read-quota burn still not found (suspected: 15-minute crons scanning `job_runs`) [D1_CUTOVER.md]
- **Blog (commit 2026-11-09)**: /blog now reads articles automatically from the byryze-hosted blog (https://idoneity-cms.byryze.com), about an hour after its sitemap changes. Content is sanitised, links are rewritten to /blog/<slug>, and the blog is added to the sitemap [idoneity-cms/src/lib/blog-feed.ts; gitlog-idoneity.txt]
  - The `blog-d1` worktree's doc says something different: posts live in the app DB (`blog_posts`, migration 0112), are written in /admin/blog, and are syndicated by RSS (/blog/feed.xml) → Buffer/Zapier/Make → LinkedIn/Facebook pages [idoneity-cms/.claude/worktrees/blog-d1/docs/BLOG_SYNDICATION.md]
  - Live /blog returned 200 on 11-15 with no /blog/<slug> article links [live check]
- **CMS + EHS combine work (2026-11-11 → 11-13)**: patches and bundles for combining EHS into the CMS, an EHS "hosted mode" and the pricing decisions above are staged in idoneity-ehs/_build-transfer/. Nothing is live yet [idoneity-ehs/_build-transfer/ (cms-ehs-combine-2026-11-13.patch, ehs-hosted-mode-2026-11-13.patch, ehs-integrate-*.bundle)]
- Other idoneity-cms commits this week are autosaves only (11-09, 11-15) [gitlog-idoneity.txt]
- CMS TODOs only Tyler can do, unchanged [idoneity-cms/docs/TODO.md]:
  - Apply prod migrations 0104/0106/0107/0108
  - Set RESEND_API_KEY / IDONEITY_OUTBOUND_UNLOCK
  - Rotate exposed secrets; verify the prod AI key; find the other deployer
  - Security items: SEC-3b, SEC-11, ARC-1..3, PERF
- EHS stack: Python 3.9, FastAPI, Jinja2, SQLite [idoneity-ehs/requirements.txt; CLAUDE.md]
- EHS live is the marketing site only: Worker at idoneity-ehs.praesidium-holdings.workers.dev (200). The portal has no host, and idoneity-ehs.com still does not resolve (2026-11-15) [idoneity-ehs/deploy/GO-LIVE.md; live check]
- EHS daily builder ran only twice this week, 11-09 and 11-13 (no reports for 11-10/11/12/14/15). **Gate PASS** both times [idoneity-ehs/.claude/daily-builder/reports/2026-11-09.md, 2026-11-13.md]
  - 11-09: when a mentor is away, one staffing notice per cover names each open plan they mentor and a suggested replacement (new mentor_cover_marker table)
  - 11-13: a duty cycle signed by someone not qualified on its R is recorded with a warning note (duty_occurrence.performed_note); warned, not refused
- Builder skips [daily-builder/reports/2026-11-13.md; backlog.md]:
  - Items naming dependency branches (ehs/daily-2026-10-19 and later) are still skipped because those branches are not on the base branch
  - New open design question for Tyler: does a grandfathered person's record survive a role change?
- EHS self-identified gaps [idoneity-ehs/concept/SALES-BATTLECARDS.md §5.1]:
  - No mobile/offline, CMMS integration, bulk import, MOC approval chain, permit-conflict/LOTO object, or direct OSHA ITA submission
  - 300A view is current-year only, with no "annual average employees" box

### Sales & marketing activity
- Outbound **HOLD** still in force (since 2026-08-08). The hourly campaign job logs "HALTED" through 2026-11-15 16:29 [leadgen/HOLD; leadgen/out/_campaign_log.txt]
- Only send to date: 150 emails to Florida contacts on 2026-08-08 [leadgen/campaign_state.json]
- Daily lead job ran every day; last run 2026-11-15 07:30 [leadgen/heartbeat.json; out/_run_log.txt]
- Opt-out sync ran through 11-15; suppression.txt is up to date with the live opt-out list [leadgen/out/_optouts.log]
  - 1 opt-out record still matches no contact held (log says check before the next send)
  - Routing check 11-15: catch-all OK, "VERIFIED — every advertised opt-out channel has a live route" [leadgen/out/_routing_check.log]
- About 10,830 contacts; 727 sendable in Florida. Cadence: Thursdays, 5 states/week, ≤150 per state. The 3-email sequence is still a DRAFT [leadgen/RULES.md; SEQUENCE.md]
- LinkedIn is blocked on creating the Company Page. Audiences are ready: 2,808 companies / 4,646 contacts in FL, TX, LA, GA, NC [leadgen/LINKEDIN-CAMPAIGN.md]
- Meta/LinkedIn ad pack ready; the 10-second video is blocked on Replicate credit [idoneity-cms/marketing/ads/launch-pack/idoneity-ad-copy.md]
- **EHS desk, week of 11-03 (item 5): LinkedIn document/carousel pipeline** [idoneity-ehs/marketing/proposals/2026-11-03/SUMMARY.md]
  - Built: a 4-week calendar (9 slots, 10 Nov – 10 Dec: 5 READY, 1 skip, 3 HOLD); a deck on injury-log retention (5-year rule, quoted verbatim from 29 CFR 1904.33); a deck on 3 management-of-change questions; 3 text posts; a 6-slide template; a copy gate
  - TRIR deck not built: the formula could not be sourced from an OSHA page
  - Nothing was posted or scheduled. Tyler decides who posts (the desk recommends the company page) and must approve every post
  - Live 404s noted: /compliance-calendar/2027/, /regulatory-watch/, /tools/..., /security, /faq, /about; the December slots wait on the 2027 calendar page
  - "Do-not-claim" memory file is still missing from the EHS memory dir
  - Drafted-but-unbuilt backlog is now **eight** packages (was seven)
- **EHS desk, week of 11-10: LinkedIn slot #7 (Tue 1 Dec) drafted**, a 6-slide deck on the OSHA injury-tracking (ITA) window, with a source fixture [idoneity-ehs/marketing/proposals/2026-11-10/SUMMARY.md]
  - The deck names no 2027 date: only the 2026 cycle (opened 2 Jan, due 2 Mar 2026) could be confirmed
  - No size/industry thresholds, no 300A posting-period claim, no product claim
  - Waiting on Tyler: approve the copy, decide who posts (open since 11-03; the desk recommends the company page), build the PDF, re-verify on 1 Dec
  - "Nothing posts until Tyler decides": as of the 11-10 summary, no post from the 10 Nov calendar is recorded as published
- Blog syndication path planned: RSS → scheduler → LinkedIn Company Page + Facebook Page. No company page exists yet [idoneity-cms/.claude/worktrees/blog-d1/docs/BLOG_SYNDICATION.md; leadgen/LINKEDIN-CAMPAIGN.md]
- On-site lead capture: /scorecard, a "learn more" popup and a lead triage queue; nothing has been emailed to leads [idoneity-cms/docs/TODO.md]

### Competitors
- CMS: ISN, Avetta, Veriforce. Internal-only price references: ISN ~$875+/sub/yr, Avetta ~$450–900/sub/yr [idoneity-cms/README.md; docs/TODO.md]
- EHS (Capterra top 10, Aug 2026): SafetyCulture, Novara Flex, HSI Donesafe, SafetyAmp, SafetyIQ, Dakota ProActivity, VelocityEHS, Cority, Benchmark Gensuite, Intelex. Enterprise: Enablon, Sphera, ProcessMAP/UL, Origami Risk, Ideagen, Evotix, Quentic [idoneity-ehs/concept/COMPETITIVE-RESEARCH.md]
- EHS sourced price points: SafetyIQ $2,500/yr; SafetyAmp $4,800/yr; SafetyCulture $24/seat/mo; Intelex $44/user/mo (25-user min); VelocityEHS $1,455/yr [idoneity-ehs/concept/SALES-BATTLECARDS.md §3]
- Rule: never name competitors or their prices in public copy [leadgen/RULES.md §7; idoneity-ehs/CLAUDE.md]

### Key tools & systems
- Cloudflare: Workers, R2 (nightly backups), Email Routing, D1 (EHS leads; `idoneity-cms-prod` staged). Turso `idoneity-prod` is still the prod DB. Also Stripe, Resend, and an Anthropic usage ledger with an `AI_DISABLED` kill switch [idoneity-cms/CLAUDE.md; D1_CUTOVER.md]
- Off-box backup script `~/Scripts/backup-db-cloud.sh` is broken: it hardcodes the removed `~/Projects/idoneity` path [D1_CUTOVER.md]
- Owner console at /admin, scoped by `entity_id` [praesidium-brands/docs/OWNER_CONSOLE.md]
- leadgen: Python on launchd, EPA TRI data, suppression synced from opt-outs (the opt-out list lives in Turso) [leadgen/PLAYBOOK.md; out/_optouts.log]
- EHS: 26 propose-only agents on cron write to proposals.json; daily builder plus gate; planned prod host is a VM [idoneity-ehs/AGENTS.md; deploy/GO-LIVE.md]
- Taplio is connected, but scheduling a post stays with Tyler. No image model was used for the 11-03 decks (typography template) [idoneity-ehs/marketing/proposals/2026-11-03/SUMMARY.md]

### Regulatory / compliance notes
- Sunbiz: "IDONEITY LIMITED LIABILITY COMPANY" filed 2026-07-17, ownership to confirm. Invoices hard-code "Idoneity SaaS, LLC". First annual report due by 2027-05-01 [idoneity-cms/docs/COMPLIANCE_CALENDAR.md; docs/TODO.md]
- Idoneity is recorded as disregarded with no W-2 wages (migration 0107, not applied in prod) [idoneity-cms/docs/TODO.md]
- CAN-SPAM: PO Box address; US-only; opt-outs honoured within 24h. The opt-out sync ran clean all week [idoneity-cms/docs/EMAIL_SEND_HALT.md; leadgen/RULES.md; out/_optouts.log]
- CMS OSHA mapping: 1910.146/147/134/1030, 1926 Subpart M, HAZWOPER; no official OSHA 10/30 cards [idoneity-cms/src/lib/pricing-tiers.ts]
- EHS: 1904 recordability; 300/300A/301 generated; ITA computed but not filed; PSM 1910.119; RCRA 90-day clock; Tier II [idoneity-ehs/README.md]
- Injury-log retention: 5 years, quoted verbatim from 29 CFR 1904.33; re-check on posting day [idoneity-ehs/marketing/proposals/2026-11-03/fixtures/source-retention-1904-33.md]
- CMS: SOC 2 / ISO 27001 "on the roadmap"; SSO "planned before paid GA" [idoneity-cms/src/lib/pricing-tiers.ts]
- EHS legal docs are all drafts (Terms under attorney review; no privacy policy). Uploads go to Anthropic with no customer disclosure yet [idoneity-ehs/legal/]
- OSHA 2026 civil penalties held at 2025 levels ($16,550 serious; $165,514 willful/repeat); the January adjustment is due [https://www.osha.gov/memos/2026-05-21/2026-annual-adjustments-osha-civil-penalties]
- Heat:
  - The revised heat NEP was issued 2026-04-10 [https://www.mondaq.com/unitedstates/employee-rights-labour-relations/1778956/osha-refines-heat-enforcement-strategy-while-federal-heat-rule-remains-pending]
  - The federal heat rule is still not final, with no target date; a House subcommittee hearing on the proposal was held in early September 2026 [https://jjkellercompliancenetwork.com/news/oshas-proposed-heat-rule-debated-during-house-subcommittee-hearing; https://safetyregulatory.com/updates/osha-heat-illness-rulemaking-2026/]
- The regulatory agenda projects November 2026 final-stage items (administrative subpoenas, a Lockout/Tagout update, Tree Care, a Cranes & Derricks amendment). None was confirmed published as of 2026-11-15 [https://www.jjkeller.com/news/article/OSHA-publishes-long-awaited-Regulatory-Agenda_id-17aec528-f8cd-438b-d51b-b9f1d615560c]
- **HazCom 2024: the substance compliance date is 2026-11-20** (labels, written program, training); mixtures by 2027-11-19 [https://www.federalregister.gov/documents/2026/01/15/2026-00653/hazard-communication-standard; https://www.jacksonlewis.com/insights/countdown-compliance-employer-preparations-nov-2026-osha-hazcom-deadlines]
- 2027 OSHA ITA submission window: unconfirmed; last cycle closed 2 Mar 2026 [idoneity-ehs/marketing/proposals/2026-11-10/fixtures/source-ita-window.md]
- EPA items from the 10-27 digest (GHG reporting → 2027-03-10; FRP → 2030-06-01): the desk now flags them as needing re-verification against the Federal Register before any use. The TCE comment deadline (Nov 13) has been dropped as stale [idoneity-ehs/marketing/proposals/2026-11-03/SUMMARY.md]
- OSHA NPRM (2026-04-06) would remove the fixed-ladder fall-arrest compliance deadline [https://www.jdsupra.com/topics/rulemaking-process/osh-act/osha/]

## Changed this week
- CMS prod recovered: /api/health ok:true; /pricing, /blog and /ehs are 200 (11-08: ok:false, /pricing 500). Still on Turso, and no recorded cause for the recovery
- Owner EHS pricing decisions (11-13), staged in a CMS patch and not live:
  - 30% first-year promo only on 3-year contracts
  - $650 per ISO standard is per site per month
  - 3% CMS-bundle discount removed
- CMS+EHS combine, EHS hosted-mode and integrate bundles staged in idoneity-ehs/_build-transfer (11-11 → 11-13)
- Blog: /blog now auto-reads from the byryze-hosted blog (commit 11-09). A new `blog-d1` worktree documents a different design (DB-backed /admin/blog plus RSS syndication to LinkedIn/Facebook). Live /blog shows no articles yet
- EHS daily builder ran only twice (11-09, 11-13), gate PASS both. Added a mentor-away staffing notice and an unqualified-performer warning on duty cycles. New design question in the backlog (grandfathered person on role change)
- EHS marketing: LinkedIn slot #7 (1 Dec, ITA window deck) drafted. The 2027 ITA dates are unconfirmed; nothing posted
- EHS live pricing still shows the old multi-site discount; /whole-price still 404; idoneity-ehs.com still doesn't resolve
- Leadgen: HOLD unchanged; daily job and opt-out/routing checks clean through 11-15
- Regulatory: HazCom 2024 substance compliance date 2026-11-20 added; the November OSHA agenda items are still unpublished

## Open questions for Tyler
- Your 11-13 EHS pricing decisions (30% year-one only on 3-yr terms, $650/standard/site, no 3% CMS bundle) sit in a CMS patch, while the EHS repo and live page still carry the old 3% bundle and multi-site discounts. Should those decisions go into OWNER as the official EHS pricing, and when should the combine/hosted-mode branch be promoted?
- Which blog setup is the real one: articles pulled from the byryze host (what's on main), or posts written in /admin/blog with RSS syndication (the blog-d1 worktree)? Live /blog has no articles yet.
- CMS prod recovered on its own while still on Turso. Do you still want the D1 cutover run, or is it parked now that the site is up?
- Who posts the EHS LinkedIn decks (company page vs. your personal profile)? This has been open since 11-03 and slot #7 is dated 1 Dec. Do you want the Company Page created?
- What are this year's Idoneity targets (first paying customer date, CMS vs EHS focus, revenue)? The OWNER section is still blank.
