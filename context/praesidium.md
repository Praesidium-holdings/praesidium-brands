# praesidium — company context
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
- Praesidium Holdings, LLC is a Florida holding company for "a family of operating brands covering the workforce-safety, compliance, learning, and hiring stack" [praesidium-brands/README.md]
- Brands: Idoneity (contractor-management SaaS + EHS module), Bidwell (bid marketplace), Arete Lyceum (safety/technical LMS), Acuere Talent (specialist recruiting), Prometheus Risk Management (OSHA/safety consulting, Viera FL) [praesidium-brands/README.md]
- Planned structure: Praesidium → Idoneity Holdings, LLC → Idoneity SaaS / Idoneity Marketplace (Bidwell) / Arete / Acuere, with PRM alongside as a peer. Praesidium has no customer revenue; Idoneity Holdings is meant to own the brand/IP and take license + management fees [praesidium-brands/README.md; idoneity-cms/CORPORATE_STRUCTURE.md]
- Each brand keeps its own users, database and billing; brands interoperate via API and data portability [praesidium-brands/README.md]
- **Owner direction, 2026-11-22: "dont show the holdings company at all."** Applied so far only to Idoneity-EHS, whose site moved to ehs.idoneity-cms.com and off the praesidium-holdings workers.dev subdomain [idoneity-ehs/site/wrangler.jsonc]
  - Still showing the holding company: Bidwell, Arete and PRM run on *.praesidium-holdings.workers.dev, and the Arete and PRM footers print "© 2026 Praesidium Holdings, LLC." [live checks 2026-11-22]
- No public Praesidium website. The holdings console runs as worker `praesidium-admin` (owner-only) [idoneity-cms/CLAUDE.md; praesidium-brands/docs/OWNER_CONSOLE.md]

### Customers & market
- The holding company has no customers [idoneity-cms/CORPORATE_STRUCTURE.md]
- Portfolio roll-up: still no paying customers recorded at any brand [runs/2026-11-22/*.auto.md]
  - Idoneity: $0 revenue, no employees; outbound on HOLD; cold templates drafted 11-22
  - Acuere: 0 placements, 0 active contracts, 4 candidates (3 last week); 16,493 live sourced postings; re-screen kept 25 pitches (est. fees $1.13M), none sent
  - Bidwell: counts can't be read (prod DB down 3 weeks running)
  - PRM: counts can't be read (prod DB down 6 weeks running)
  - Arete: coming-soon page with an interest-list form only
- Common market: industrial and construction contractors and the operators who hire them, Florida first [brand repos]

### Pricing (as published)
- Holding company: n/a
- Roll-up:
  - Idoneity CMS: from $1,050/yr plus $975 onboarding (waived for the first 500) [https://idoneity-cms.com]
  - Idoneity-EHS: $595–$1,450/site/month plus setup [https://ehs.idoneity-cms.com/pricing]
    - The live pages disagree on multi-site discounts: /pricing says "ask us" above 3 sites; /whole-price says 15% above 5 and 28% above 10
    - The 3% CMS bundle is still live. The owner's 11-13 pricing decisions are still not live
  - Bidwell: success fee of 7.25% → 5% → 3% on wins, plus a 3.5% prepay lane [https://bidwell.praesidium-holdings.workers.dev/]
  - Acuere: no public pricing [https://acueretalent.com]
  - Arete, PRM: no published prices [live sites]
- Intercompany plan: subs pay Holdings a quarterly IP license fee (typically 10–20% of net revenue) plus a management fee [idoneity-cms/CORPORATE_STRUCTURE.md]

### Product / tech status
- Live custom domains: idoneity-cms.com, **ehs.idoneity-cms.com (new 11-22)** and acueretalent.com. Bidwell, Arete and PRM run on *.praesidium-holdings.workers.dev. idoneity-ehs.com and prometheusriskmgmt.com still don't resolve [live checks 2026-11-22]
- Health 2026-11-22 21:56 UTC [live checks]:
  - Idoneity CMS: ok:true; /, /pricing, /ehs, /blog 200 (the /blog feed shows "posts couldn't be loaded")
  - Idoneity-EHS site: 200 at ehs.idoneity-cms.com; the old workers.dev address is now 404 by design
  - **Bidwell: ok:false, DB not ok, /opportunities 500** (third week)
  - **PRM: ok:false, DB down** (sixth weekly check in a row)
  - Acuere: ok:true on D1; 40 pending approvals; Workers AI 3/3 calls failed in 24h
  - Arete: coming-soon page 200; no health route
- Database decision of 2026-10-25: "all data lives in Cloudflare; stay off paid Turso" [D1_CUTOVER.md]
  - Idoneity CMS: the combine plan says prod has been on D1 since 11-15, but the main checkout's wrangler.jsonc shows no D1 binding (sources conflict) [idoneity-cms/.claude/worktrees/ehs-see-your-side/docs/COMBINE_PLAN.md; idoneity-cms/wrangler.jsonc]
  - Acuere is on D1. Bidwell and PRM are still on Turso and down. Arete's config still points at the shared Turso DB [brand configs]
- **Idoneity consolidation (11-22)**: idoneity-ehs repo archived read-only; EHS moves into idoneity-cms/ehs. A combine plan was written (plan only): one repo, CMS front door, EHS stays Python [idoneity-ehs/ARCHIVED…txt; COMBINE_PLAN.md]
- **Source-control risk**: GitHub was retired for CMS on 11-15. CMS production code exists only on the laptop, and 5 prod deploys forced the guard. The EHS live site is deployed from whatever checkout is open, not from git [COMBINE_PLAN.md]
- Acuere: deploy gate 147/147 scenarios (deployed 11-17); E2E 171/171 (11-16); desk run 0 failures on 11-22 [acuere/data/deploy.log; e2e.log; desk-status.json]
- Common stack: Next.js 16 + OpenNext on Cloudflare Workers; Idoneity-EHS is Python/FastAPI [brand package.json / requirements.txt]
- Commits 11-15 → 11-22 [gitlog-*.txt]:
  - Acuere: 5 commits (11-16), covering response emails, held replies, inbox filtering and the Next.js bump
  - idoneity-cms: autosaves (admin Money page, /ehs graphics)
  - idoneity-ehs: site move to ehs.idoneity-cms.com, concept/index.html synced to live, archive notice
  - leadgen: cold-template drafts, heartbeat
  - none in Bidwell, Arete, PRM or praesidium-brands
- Shared owner console (books separated by `entity_id`): corporate vault, compliance calendar, audit log, AP, AR (now with aging buckets), 9-step close, cash-basis P&L, CSV exports [praesidium-brands/docs/OWNER_CONSOLE.md; idoneity-cms/src/lib/ar-aging-buckets.ts]

### Sales & marketing activity
- Outbound is paused everywhere [runs/2026-11-22/idoneity.auto.md; acuere.auto.md]:
  - Idoneity leadgen: HOLD since 2026-08-08; opt-out sync and routing check clean through 11-22. Four cold templates drafted 11-22, not wired
  - Acuere: reply-only (website forms now count as writing in, from 11-16); no email provider, 40 approvals pending
- Idoneity-EHS desk: a LinkedIn calendar for 15 Dec – 14 Jan plus a 300A deck were drafted 11-17. Nothing posts until Tyler decides company page vs personal profile (open since 11-03) [idoneity-ehs/marketing/proposals/2026-11-17/SUMMARY.md]
- No LinkedIn Company Page or app exists for Idoneity or Acuere [leadgen/LINKEDIN-CAMPAIGN.md; acuere desk-status.json]
- Dead contact paths [live sites 2026-11-22]:
  - Bidwell's "Book a walkthrough" opens an email to hello@bidwell.com
  - PRM's only contact runs through the dead prometheusriskmgmt.com domain
- PRM is positioned as a design-partner/referral channel for Idoneity [idoneity-cms/CORPORATE_STRUCTURE.md]

### Competitors
- (no source found) at the holding-company level; see the per-brand files

### Key tools & systems
- Cloudflare: Workers, D1, R2, Email Routing, Workers AI, Workflows, Browser Rendering [brand CLAUDE.md / wrangler configs]
- Turso is being phased out under the 10-25 decision; it is still configured for Bidwell, PRM and Arete [brand configs]
- Stripe (planned/partial) [brand repos]
- Resend: keys missing at several brands; it is the only service Acuere's setup report still lists [brand configs; acuere/data/setup-services.txt]
- AI providers [brand configs; live health endpoints]:
  - Anthropic at CMS, Bidwell and PRM; keys unset on live Bidwell and PRM. EHS extract.py calls Anthropic with no usage ledger [COMBINE_PLAN.md]
  - Acuere uses Workers AI
- Shared R2 bucket `praesidium-db-backups` for offsite DB dumps [acuere/CLAUDE.md]
- Source control: GitHub org praesidium-holdings, but GitHub was retired for CMS on 11-15 and Acuere never used it [praesidium-brands/README.md; COMBINE_PLAN.md; acuere/CLAUDE.md]
- Taplio connected for LinkedIn; publishing stays with Tyler [idoneity-ehs/marketing/proposals/2026-11-17/SUMMARY.md]
- Accounting: QuickBooks Online or Xero planned [idoneity-cms/CORPORATE_STRUCTURE.md]
- Business connectors (QuickBooks, Gmail, Stripe) were not available to this sync; no connector data used [this run]

### Regulatory / compliance notes
- Sunbiz (looked up 2026-09-13) [idoneity-cms/docs/COMPLIANCE_CALENDAR.md]:
  - PRAESIDIUM HOLDINGS LLC filed 2026-07-14; first annual report due by 2027-05-01
  - IDONEITY LIMITED LIABILITY COMPANY filed 2026-07-17 (ownership to confirm)
  - PROMETHEUS HOLDINGS LLC (PRM, renamed 2026-07-16) filed 2025-04-28, two managing members
  - Idoneity Holdings, Bidwell/Idoneity Marketplace, Arete Lyceum and Acuere Talent are not filed
- Live footers (2026-11-22) [live sites]:
  - Acuere prints "Acuere Talent, LLC" (unfiled)
  - Arete and PRM print "Praesidium Holdings, LLC"
  - EHS shows no entity
  - Idoneity's cold templates name "Idoneity Limited Liability Company" [leadgen/TEMPLATES-2026-11-22.md]
- FL annual report window: 1 Jan – 1 May; $400 late fee after 1 May. All filed entities are due in the 2027 window [idoneity-cms/docs/COMPLIANCE_CALENDAR.md]
- Structure: FL-only "Path B", Praesidium single-member; attorney + CPA review recommended before intercompany agreements [idoneity-cms/CORPORATE_STRUCTURE.md]
- The kids-FICA exemption depends on PRM staying a separate disregarded/peer entity; the two-member Sunbiz record conflicts with that [prm/docs/OWNER_CONSOLE.md; idoneity-cms/docs/TODO.md]
- Industry:
  - HazCom 2024 substance compliance date passed 2026-11-20 (now in effect); mixtures 2027-11-19 [https://www.federalregister.gov/documents/2026/01/15/2026-00653/hazard-communication-standard]
  - Heat rule slated for finalization October 2027 per the regulatory agenda; revised heat NEP from 2026-04-10 in force [https://www.jjkeller.com/news/article/OSHA-publishes-long-awaited-Regulatory-Agenda_id-17aec528-f8cd-438b-d51b-b9f1d615560c; mondaq 1778956]
  - Subpoenas interim final rule listed for November 2026; no new OSHA final rule found published as of 2026-11-22 [jjkeller agenda; WebSearch 2026-11-22]
  - 2027 ITA deadline not yet posted; the standing rule implies 2 Mar 2027 [https://www.osha.gov/injuryreporting]
  - 2026 OSHA penalties unchanged from 2025; January adjustment due [https://www.osha.gov/memos/2026-05-21/2026-annual-adjustments-osha-civil-penalties]
- Employment:
  - **DOL independent-contractor final rule announced 2026-11-19**: it rescinds the 2024 rule, restores a two-core-factor test, and takes effect 60 days after Federal Register publication [https://www.littler.com/news-analysis/asap/dol-releases-final-rule-regarding-independent-contractor-status; https://ogletree.com/?p=94919]
  - Florida requires reporting contractors paid $600+ in a year to the Dept. of Revenue [constangy.com]

## Changed this week
- Owner direction "dont show the holdings company at all" (11-22): applied to Idoneity-EHS (moved to ehs.idoneity-cms.com). Bidwell, Arete and PRM still show the praesidium-holdings URL, and Arete and PRM show its footer
- Idoneity consolidation: idoneity-ehs archived; CMS+EHS combine plan written (plan only); "CMS" redefined as Centralized Management System
- Source-control risk surfaced: GitHub retired for CMS on 11-15; prod code only on the laptop; 5 forced prod deploys
- DB status: Idoneity CMS reportedly on D1 since 11-15 (config conflict). Bidwell (3rd week) and PRM (6th week) still down on Turso
- Acuere: E2E 171/171, gate 147/147 (deployed 11-17); 4 candidates; re-screen kept 25 pitches (~$1.13M est.); approvals pending 31 → 40
- EHS live pricing pages now contradict each other on multi-site discounts; the 11-13 owner decisions are still not live
- Regulatory: HazCom 2024 substance date passed (11-20); DOL independent-contractor final rule announced 11-19; heat rule slated Oct 2027

## Open questions for Tyler
- "Dont show the holdings company at all" was applied to EHS on 11-22. Should it apply across the portfolio? Bidwell, Arete and PRM still run on praesidium-holdings.workers.dev, and Arete/PRM print "Praesidium Holdings, LLC" in the footer. If so, which name and domain should each use?
- Production code for Idoneity CMS now exists only on one laptop (GitHub retired 11-15, deploys forcing the guard). What off-machine remote or backup should every brand repo use?
- Bidwell (3 weeks) and PRM (6 weeks) are still down on Turso, while Idoneity is reportedly on D1 and Acuere is on D1. Are Bidwell and PRM parked, or should they be migrated, and in what order?
- Which brand gets focus and money this quarter (this week went to the Idoneity CMS+EHS combine and Acuere)? What portfolio targets (revenue, runway, first-customer dates) should the CFO and analyst skills track?
- Entities: Sunbiz still shows only Praesidium, Idoneity and Prometheus Holdings. Has the attorney/CPA review of Path B, PRM's two-member record, or any filing for Acuere, Arete or Bidwell started?
