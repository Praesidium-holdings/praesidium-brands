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
## Auto facts (synced 2026-11-22)
### What it is / offer
- **Idoneity CMS**: contractor management, covering prequalification (PQF), training-record competency tracking and vendor risk ranking. Tagline: "Contractor management, without the ISN price tag" [idoneity-cms/README.md]
- **Owner direction, 2026-11-22: "CMS" now means Centralized Management System.** Idoneity-CMS becomes one integrated platform, and contractor management becomes one module in the same catalog as the EHS modules (Today, Safety, Site access, Work & permits, Process safety, Occupational health, Sustainability, Environmental, Compliance, RACI, Assurance). Marketing is to stop presenting two products. This is a plan only and is not live [idoneity-cms/.claude/worktrees/ehs-see-your-side/docs/COMBINE_PLAN.md §Owner direction]
- Live CMS homepage (2026-11-22): "Contractor management, made simple". Pricing "from $1,050 a year", plus a one-time $975 onboarding fee; "the first 500 signups pay no onboarding fee" [https://idoneity-cms.com]
- Four modules: Risk Engine, Portable PQF, Insurance/COI, Site-Specific Safety. One flat annual fee, paid by either side [idoneity-cms/marketing/ads/launch-pack/idoneity-ad-copy.md]
- Two-sided pricing: contractors pay by workforce size; hiring clients pay by the number of contractors managed [idoneity-cms/src/lib/pricing-tiers.ts]
- **Idoneity-EHS**: per-site EHS platform covering incidents, CAPA, inspections, observations, permits to work, PSM (MOC/PSSR, PHA, LOPA, SIL, bow-tie), chemicals and Tier II, waste clocks, obligations, RACI acknowledgements and an audit trail. Plus a back office: ledger, billing, funnel and 26 propose-only agents [idoneity-ehs/README.md; AGENTS.md]
- **EHS marketing site moved to https://ehs.idoneity-cms.com (2026-11-22).** Owner direction: "dont show the holdings company at all". The *.praesidium-holdings.workers.dev address is switched off and now returns 404 [idoneity-ehs/site/wrangler.jsonc; live check 2026-11-22]
  - Live hero: "You run safety for two thousand people. Your software is a spreadsheet." No entity name or address in the footer [https://ehs.idoneity-cms.com]
- CMS /ehs is a "coming soon" page: "From $595" per site/month, 99 users included, 4.5% renewal cap, early-list signup, "no hosted portal to sign into today". It links to ehs.idoneity-cms.com [https://idoneity-cms.com/ehs]
- EHS tiers: Essential, Compliance, Complete, Assurance. Assurance adds ISO 9001/14001/45001 [https://ehs.idoneity-cms.com/pricing]
- Marketplace success fee is tracked but not billed; collection waits on regulatory review [idoneity-cms/src/lib/pricing-tiers.ts; CORPORATE_STRUCTURE.md §3]

### Customers & market
- CMS buyers: EHS, safety and procurement managers at industrial firms. Secondary: contractors re-qualifying on every client portal [idoneity-cms/marketing/ads/launch-pack/idoneity-ad-copy.md]
- LinkedIn targeting: Construction, Oil & Gas, Manufacturing, Utilities; 51–1,000 employees [idoneity-cms/marketing/ads/launch-pack/idoneity-ad-copy.md]
- Outbound lead universe: EPA TRI facilities [leadgen/PLAYBOOK.md]
- EHS buyer: the safety/EHS owner at an operator with 3–30 sites and 200–5,000 workers [idoneity-ehs/sales/talk-track.md]
- No customers recorded: $0 revenue, no employees. EHS outputs run on seeded demo data [idoneity-cms/docs/COMPLIANCE_CALENDAR.md; idoneity-ehs/AGENTS.md]
- Standing rule (2026-09-13): no customer counts, testimonials or client-implying copy until real customers exist [idoneity-cms/docs/TODO.md]

### Pricing (as published)
- CMS /pricing returned 200 on 2026-11-22. Repo card, annual [idoneity-cms/src/lib/pricing-tiers.ts; live check]:
  - Contractor: Solo (1–5) $1,050 · Small (6–25) $2,100 · Mid-market (26–49) $3,050 · Large (50–149) $5,700 · National (150–499) $7,800 · National+ (500–1,999) $15,600 · Enterprise (2,000+) contact sales
  - Hiring client: Starter (≤5 contractors) $4,700 · Small (6–10) $9,450 · Growth (11–14) $13,150 · Large (15–20) $18,700 · National (21–30) contact/MSA · Enterprise (31+) contact
- CMS fees and add-ons [idoneity-cms/src/lib/pricing-tiers.ts; https://idoneity-cms.com]:
  - Onboarding $975 one-time, waived for the first 500 signups
  - Training Records Portal $1,250/yr; Orientation Hosting $650/yr
  - Video price is stored in the DB; the seed says $499 but live showed $199 (drift; last checked 11-08)
- CMS: price is locked at the signup year; the new-signup list rises 5% each January [idoneity-cms/src/lib/pricing-tiers.ts]
- Live EHS pricing, per site per month (2026-11-22): Essential $595 (setup $495) · Compliance $995 (setup $995) · Complete $1,450 (setup $2,495) · Assurance $1,450 + $650 per standard (setup $4,995) [https://ehs.idoneity-cms.com/pricing]
  - "Published pricing covers one to three sites. Above that, ask us." No multi-site discount on /pricing
  - **3% CMS discount still live**: "3% off, every year you hold both"
  - Multi-year: 3-year term 3% lower each year; 5-year term 5% lower each year
  - No 30% first-year promotion shown; the $650 is described per standard, not per site
- **/whole-price is now live (200)** and shows a five-year cost for a two-site Compliance example: $131,635.52 at the capped-renewal ceiling vs $109,037.48 on a five-year committed term. **It also states "Above five sites a 15% multi-site discount applies, and above ten it is 28%", which contradicts /pricing ("ask us" above three sites)** [https://ehs.idoneity-cms.com/whole-price; /pricing]
- **Owner EHS pricing decisions of 2026-11-13 are still not live**: the 30% first-year promo only on 3-year contracts, $650 per ISO standard per site, and no 3% CMS bundle. The live site still carries the 3% bundle [idoneity-ehs/_build-transfer/cms-ehs-pricing-decisions.patch; live check 2026-11-22]
  - The combine plan puts "one price book" in Phase 3. Two price books exist today (Python ledger/billing.py and TS ehs-pricing.ts). The EHS branch `feat/module-pricing` is "pricing in progress" [COMBINE_PLAN.md]
  - Open owner questions in the plan: the contractor module's price, and whether it sits in the base [COMBINE_PLAN.md]
- EHS terms: first 99 users per site included; list price +7% each January; renewal increase capped at 4.5% [idoneity-ehs/ledger/billing.py; https://idoneity-cms.com/ehs]
- EHS visitor/site access add-on: $525/site/mo, included in Complete and Assurance. Code only [idoneity-ehs/ledger/billing.py]

### Product / tech status
- CMS stack: Next.js 16, React 19, TypeScript, Drizzle, Stripe, Tailwind 4, on Cloudflare Workers via OpenNext. Workers: `idoneity` (idoneity-cms.com), `praesidium-admin`, `idoneity-dev` [idoneity-cms/package.json; wrangler.jsonc]
- CMS prod health 2026-11-22 21:56 UTC: `{"ok":true}`. /, /pricing, /ehs, /blog all 200 [https://idoneity-cms.com/api/health; live checks]
- **Database, sources conflict:**
  - The combine plan says "CMS runs on D1 now (`DB_BACKEND=d1`, since 11-15)" [COMBINE_PLAN.md]
  - Worktree configs bind D1 `idoneity-cms-prod` with `DB_BACKEND: "d1"` [idoneity-cms/.claude/worktrees/ehs-see-your-side/wrangler.jsonc]
  - The main checkout's wrangler.jsonc has no D1 binding or DB_BACKEND [idoneity-cms/wrangler.jsonc, checked 2026-11-22]
  - The plan flags that migration 0112 (`product_entitlements`) "may be missing on prod D1" [COMBINE_PLAN.md]
- **Deploy hygiene, from the combine plan (2026-11-22)** [COMBINE_PLAN.md]:
  - GitHub was retired 2026-11-15. CMS production code exists only on the laptop (local main is 24 commits ahead of origin)
  - All 5 prod deploys since then used `PROD_DEPLOY_FORCE` to bypass the guard
  - Choosing a new remote is a Tyler decision (Phase 0.2)
- **CMS + EHS combine: plan written 2026-11-22, "PLAN ONLY — nothing executed"** [COMBINE_PLAN.md]:
  - Recommendation: one repository, with CMS as the single front door and EHS staying Python behind it. No TypeScript port (~87.7k lines of Python, 192 tables, 312 UI routes)
  - Phases: 0 sources of truth → 1 one repo → 2 one marketing surface (CMS /ehs to become a 301 to ehs.idoneity-cms.com) → 3 one price book → 4 CMS front door live → 5 shared plumbing
  - CMS half of the front door is on main: HMAC identity header, /ehs/ui forwarders, `product_entitlements`. EHS hosting has never been built
  - Duplicates to remove: two price books, two marketing sites, two lead pens, two Resend senders (both off), two AI paths (EHS extract.py calls Anthropic with no usage ledger), two auth systems
- **idoneity-ehs repo archived (read-only) on 2026-11-22.** EHS is to live in idoneity-cms/ehs, imported with history from branch trunk/2026-11. Backups are on the Desktop and an external drive [idoneity-ehs/ARCHIVED - EHS MOVED TO idoneity-cms ehs folder.txt]
  - The main idoneity-cms checkout has no `ehs/` folder yet; it is present in the `ehs-see-your-side` worktree [file check 2026-11-22]
- EHS live site is deployed by raw `npx wrangler deploy` from whatever checkout is open, not from git. On 11-22 concept/index.html was brought up to what is live [COMBINE_PLAN.md; gitlog-idoneity.txt]
- The live EHS `run.py` on `feat/graphics` serves no portal (UI router commented out since 2026-09-17) [COMBINE_PLAN.md]
- CMS work this week (autosave commits, 11-21/22) [gitlog-idoneity.txt; file mtimes]:
  - /admin/money gained AR-aging buckets, a bar chart and plain-language "what to decide" lines (money-insights.ts)
  - /ehs gained a "contractor side" graphics band (11-22) restating already-published CMS claims
- **Blog: live /blog shows "The latest posts couldn't be loaded just now"** with no article titles (2026-11-22). The byryze feed design is on main; the DB-backed `blog-d1` worktree design is still unmerged [https://idoneity-cms.com/blog; idoneity-cms/src/lib/blog-feed.ts]
- CMS TODOs only Tyler can do, unchanged [idoneity-cms/docs/TODO.md]:
  - Apply prod migrations 0104/0106/0107/0108
  - Set RESEND_API_KEY / IDONEITY_OUTBOUND_UNLOCK
  - Rotate exposed secrets; verify the prod AI key; find the other deployer
  - Security items: SEC-3b, SEC-11, ARC-1..3, PERF
- EHS stack: Python 3.9, FastAPI, Jinja2, SQLite. Leads go to D1 `idoneity-ehs-leads` [idoneity-ehs/CLAUDE.md; site/wrangler.jsonc]
- idoneity-ehs.com still does not resolve (2026-11-22) [live check]
- EHS daily builder ran 11-16, 11-17 and 11-22. **Gate PASS** on 11-22 (31 suites) [idoneity-ehs/.claude/daily-builder/reports/]
  - 11-22 was research only, with no code change. Ranked feature gaps added to the backlog: offline capture; SSO (SAML/OIDC, needs Tyler's scoping); scheduled/saved reports; ergonomics; contractor pre-qualification scoring; an incident-to-retraining link [reports/2026-11-22.md]
  - The builder still branches from a base frozen on 10-18, so its daily work never stacks [COMBINE_PLAN.md]
- Branch sprawl: CMS has 104 local branches and 8 worktrees; EHS has 101 local branches and 34 worktrees (~30 stale) [COMBINE_PLAN.md]
- EHS self-identified gaps [idoneity-ehs/concept/SALES-BATTLECARDS.md §5.1]:
  - No mobile/offline, CMMS integration, bulk import, MOC approval chain, permit-conflict/LOTO object, or direct OSHA ITA submission
  - 300A view is current-year only

### Sales & marketing activity
- Outbound **HOLD** still in force (since 2026-08-08). The hourly campaign job logs "HALTED" through 2026-11-22 16:34 [leadgen/HOLD; leadgen/out/_campaign_log.txt]
- Only send to date: 150 emails to Florida contacts on 2026-08-08 [leadgen/campaign_state.json]
- Daily lead job last ran 2026-11-22 07:30 [leadgen/heartbeat.json]
- Opt-out sync and routing check ran clean daily through 11-22 ("VERIFIED — every advertised opt-out channel has a live route") [leadgen/out/_optouts.log; _routing_check.log]
  - 1 opt-out record still matches no contact held (flagged daily: check before the next send)
- **New: cold-email templates, DRAFT rev 5 (2026-11-22)** [leadgen/TEMPLATES-2026-11-22.md]:
  - Four one-off alternatives in a peer safety-practitioner voice: gate call, expired COI, leading indicators, rate card. One email per person, ever. Not wired into any sender and not scheduled
  - Signed "Owner, Idoneity / Certified Safety Professional (CSP)" with no personal name. The CSP credential was confirmed by the owner on 11-22
  - Footer: commercial-message notice from Idoneity Limited Liability Company, postal address, unsubscribe link
  - Guardrails: re-run the outreach-compliance and copy reviews before use; FL only unless counsel clears other states; follow the cold pilot's excluded states
  - Open owner decision: From address (default: a marketing subdomain)
- About 10,830 contacts; 727 sendable in Florida. Cadence plan: Thursdays, 5 states/week, ≤150 per state [leadgen/RULES.md; SEQUENCE.md]
- LinkedIn is blocked on creating the Company Page. Audiences are ready: 2,808 companies / 4,646 contacts in FL, TX, LA, GA, NC [leadgen/LINKEDIN-CAMPAIGN.md]
- **EHS desk, week of 11-17: LinkedIn calendar 15 Dec – 14 Jan drafted** [idoneity-ehs/marketing/proposals/2026-11-17/SUMMARY.md]:
  - 8 slots: 4 ready, 2 skipped (holiday weeks), 2 held because the calendar page is 404
  - A 6-slide 300A posting deck for Tue 5 Jan 2027, plus 3 text posts (15 Dec, 17 Dec, 7 Jan)
  - 300A posting wording (post by Feb 1, keep up through Apr 30, certified by a company executive) was confirmed on OSHA's regulation text
  - Not confirmed: the Tier II due date and recipients (EPA URLs 404), and any 2027 ITA date
  - Still waiting on Tyler: company page vs personal profile (open since 11-03), approve copy, build the PDF, post by hand
  - The drafted-but-unbuilt backlog is now nine packages. The desk says the bigger lever is the domain, or shipping /compliance-calendar/2027/
  - The "do-not-claim" memory file is still missing
- Earlier EHS decks (11-03 calendar, slot #7 ITA-window deck for 1 Dec): nothing recorded as posted [idoneity-ehs/marketing/proposals/2026-11-03/, 2026-11-10/]
- Meta/LinkedIn ad pack ready; the 10-second video is blocked on Replicate credit [idoneity-cms/marketing/ads/launch-pack/idoneity-ad-copy.md]
- On-site lead capture: /scorecard, a "learn more" popup, a lead triage queue and the /ehs early-list form; nothing has been emailed to leads [idoneity-cms/docs/TODO.md; https://idoneity-cms.com/ehs]

### Competitors
- CMS: ISN, Avetta, Veriforce. Internal-only price references: ISN ~$875+/sub/yr, Avetta ~$450–900/sub/yr [idoneity-cms/README.md; docs/TODO.md]
- EHS (Capterra top 10, Aug 2026): SafetyCulture, Novara Flex, HSI Donesafe, SafetyAmp, SafetyIQ, Dakota ProActivity, VelocityEHS, Cority, Benchmark Gensuite, Intelex. Enterprise: Enablon, Sphera, ProcessMAP/UL, Origami Risk, Ideagen, Evotix, Quentic [idoneity-ehs/concept/COMPETITIVE-RESEARCH.md]
- EHS sourced price points: SafetyIQ $2,500/yr; SafetyAmp $4,800/yr; SafetyCulture $24/seat/mo; Intelex $44/user/mo (25-user min); VelocityEHS $1,455/yr [idoneity-ehs/concept/SALES-BATTLECARDS.md §3]
- 11-22 gap research (vendor marketing, directional only): leading suites have offline capture, SSO, scheduled reports, ergonomics, contractor pre-qual scoring and incident-to-retraining links [idoneity-ehs/.claude/daily-builder/reports/2026-11-22.md]
- Rule: never name competitors or their prices in public copy [leadgen/RULES.md §7; idoneity-ehs/CLAUDE.md]

### Key tools & systems
- Cloudflare: Workers, R2 (nightly backups), Email Routing (catch-all → idoneity-inbound-mail), D1 (`idoneity-ehs-leads`; `idoneity-cms-prod`). Also Stripe, Resend (off) and an Anthropic usage ledger with an `AI_DISABLED` kill switch [idoneity-cms/CLAUDE.md; idoneity-ehs/site/wrangler.jsonc; leadgen/out/_routing_check.log]
- GitHub retired for CMS on 2026-11-15; there is no remote for production code yet [COMBINE_PLAN.md]
- Global autosave hooks commit every tracked-modified file (CMS .git user.name=autosave) [COMBINE_PLAN.md]
- Off-box backup script `~/Scripts/backup-db-cloud.sh` is broken: it hardcodes the removed `~/Projects/idoneity` path [D1_CUTOVER.md, last read 11-15]
- Owner console at /admin (now with AR aging and money insights), scoped by `entity_id` [praesidium-brands/docs/OWNER_CONSOLE.md; idoneity-cms/src/app/admin/money/page.tsx]
- leadgen: Python on launchd, EPA TRI data, suppression synced from opt-outs [leadgen/PLAYBOOK.md]
- EHS: 26 propose-only agents on cron write to proposals.json; daily builder plus gate [idoneity-ehs/AGENTS.md]
- Taplio is connected, but scheduling a post stays with Tyler. No image model was used for the 11-17 decks [idoneity-ehs/marketing/proposals/2026-11-17/SUMMARY.md]

### Regulatory / compliance notes
- Sunbiz: "IDONEITY LIMITED LIABILITY COMPANY" filed 2026-07-17, ownership to confirm. Invoices hard-code "Idoneity SaaS, LLC". First annual report due by 2027-05-01 [idoneity-cms/docs/COMPLIANCE_CALENDAR.md; docs/TODO.md]
- The 11-22 cold templates name the filed entity "Idoneity Limited Liability Company" in the footer [leadgen/TEMPLATES-2026-11-22.md]
- Idoneity is recorded as disregarded with no W-2 wages (migration 0107, not applied in prod) [idoneity-cms/docs/TODO.md]
- CAN-SPAM [idoneity-cms/docs/EMAIL_SEND_HALT.md; leadgen/RULES.md; leadgen/TEMPLATES-2026-11-22.md]:
  - Postal mailbox address; US-only; opt-outs honoured within 24h
  - Templates require List-Unsubscribe plus one-click headers
  - CT, OK and ND would need "ADV:" in the subject
- CMS OSHA mapping: 1910.146/147/134/1030, 1926 Subpart M, HAZWOPER; no official OSHA 10/30 cards [idoneity-cms/src/lib/pricing-tiers.ts]
- EHS: 1904 recordability; 300/300A/301 generated; ITA computed but not filed; PSM 1910.119; RCRA 90-day clock; Tier II [idoneity-ehs/README.md]
- 300A: post by Feb 1 and keep up through Apr 30 at each establishment, certified by a company executive (verified on OSHA's text 11-17) [idoneity-ehs/marketing/proposals/2026-11-17/fixtures/source-300a-posting.md]
- ITA: the user guide says data is due by March 2 of the year after the covered year. That implies 2 Mar 2027 for 2026 data, but OSHA has not posted a 2027-specific date [https://www.osha.gov/injuryreporting; https://www.osha.gov/sites/default/files/ita_user_guide.pdf]
- Injury-log retention: 5 years (29 CFR 1904.33) [idoneity-ehs/marketing/proposals/2026-11-03/fixtures/source-retention-1904-33.md]
- CMS: SOC 2 / ISO 27001 "on the roadmap"; SSO "planned before paid GA" [idoneity-cms/src/lib/pricing-tiers.ts]
- EHS legal docs are all drafts (Terms under attorney review; no privacy policy). Uploads go to Anthropic with no customer disclosure yet [idoneity-ehs/legal/]
- **HazCom 2024: the substance compliance date (labels, written program, training) passed on 2026-11-20 and is now in effect**; mixtures by 2027-11-19 [https://www.federalregister.gov/documents/2026/01/15/2026-00653/hazard-communication-standard]
- OSHA 2026 civil penalties held at 2025 levels ($16,550 serious; $165,514 willful/repeat); the January adjustment is due [https://www.osha.gov/memos/2026-05-21/2026-annual-adjustments-osha-civil-penalties]
- Regulatory agenda: Subpoenas interim final rule listed for Nov 2026; Emergency Response final rule April 2027; heat rule slated for finalization October 2027. No new OSHA final rule was found published in November as of 2026-11-22 [https://www.jjkeller.com/news/article/OSHA-publishes-long-awaited-Regulatory-Agenda_id-17aec528-f8cd-438b-d51b-b9f1d615560c; WebSearch 2026-11-22]
- Revised heat NEP issued 2026-04-10 [https://www.mondaq.com/unitedstates/employee-rights-labour-relations/1778956/osha-refines-heat-enforcement-strategy-while-federal-heat-rule-remains-pending]
- OSHA NPRM (2026-04-06) would remove the fixed-ladder fall-arrest compliance deadline [https://www.jdsupra.com/topics/rulemaking-process/osh-act/osha/]
- EPA items (GHG reporting, FRP) still need re-verification against the Federal Register before use; EPA Tier II pages returned 404 on 11-17 [idoneity-ehs/marketing/proposals/2026-11-03/SUMMARY.md; 2026-11-17/SUMMARY.md]

## Changed this week
- EHS marketing site moved to ehs.idoneity-cms.com (11-22). The praesidium-holdings workers.dev address is switched off (404), per "dont show the holdings company at all"
- The idoneity-ehs repo was archived read-only (11-22). EHS moves into idoneity-cms/ehs; the import sits in a worktree, not yet on the main checkout
- CMS+EHS combine plan written (11-22; plan only, nothing executed): one repo, CMS front door, EHS stays Python, one price book later
- Owner direction: "CMS" now means Centralized Management System, and contractor management becomes one module among the EHS modules
- /whole-price is now live (was 404). It prints a 15%/28% multi-site discount that contradicts /pricing ("ask us" above 3 sites). The live site still shows the 3% CMS bundle, and the 11-13 owner pricing decisions are still not live
- Database: the combine plan says CMS prod has been on D1 since 11-15 (last week we recorded Turso), but the main checkout's wrangler.jsonc has no D1 binding. Sources conflict
- GitHub was retired 11-15. Production code exists only on the laptop, and 5 prod deploys used PROD_DEPLOY_FORCE
- Live /blog now shows "The latest posts couldn't be loaded" (last week: 200 with no articles)
- Admin Money page gained AR-aging buckets and "what to decide" insights; /ehs gained a contractor-side graphics band
- Leadgen: cold-email templates drafted (rev 5, 11-22). They are signed as the owner with CSP (confirmed 11-22), are not wired to any sender, and the HOLD is unchanged
- EHS marketing: Dec 15 – Jan 14 LinkedIn calendar plus a 300A posting deck drafted (11-17); nothing posted
- EHS builder: 11-16, 11-17 and 11-22 runs, gate PASS. 11-22 added ranked feature gaps (offline, SSO, scheduled reports, ergonomics, contractor pre-qual scoring, incident→retraining)
- Regulatory: the HazCom 2024 substance date (11-20) has passed. The agenda now shows heat finalization slated for Oct 2027. The 2027 ITA date is still unposted (inferred 2 Mar 2027)

## Open questions for Tyler
- The live EHS pages disagree. /pricing says "ask us" above 3 sites and offers 3% off for CMS customers, while /whole-price prints 15% (5+ sites) and 28% (10+ sites) discounts. Your 11-13 decisions (30% year-one only on 3-yr terms, $650 per standard per site, no 3% bundle) are still not live. Which is the official EHS price book, and should the live pages be corrected now or wait for Phase 3?
- The combine plan says CMS prod has run on D1 since 11-15, but the main checkout's wrangler.jsonc shows no D1 binding. Which database is prod on right now, and has migration 0112 been applied to it?
- Since GitHub was retired, production code lives only on your laptop and every deploy has forced the guard. Which remote should hold it (new private repo, Gitea, or a bare repo on a backup drive)?
- Under the "one integrated system" direction, what should the contractor-management module cost, and does it sit in the base? Should CMS /ehs now become a redirect to ehs.idoneity-cms.com?
- Still open since 11-03: who posts the LinkedIn decks (company page or personal profile)? And which From address should the 11-22 cold templates use when the HOLD lifts?
