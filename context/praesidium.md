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
## Auto facts (synced 2026-11-15)
### What it is / offer
- Praesidium Holdings, LLC is a Florida holding company for "a family of operating brands covering the workforce-safety, compliance, learning, and hiring stack" [praesidium-brands/README.md]
- Brands: Idoneity (contractor-management SaaS + EHS module), Bidwell (bid marketplace), Arete Lyceum (safety/technical LMS), Acuere Talent (specialist recruiting), Prometheus Risk Management (OSHA/safety consulting, Viera FL) [praesidium-brands/README.md]
- Planned structure: Praesidium → Idoneity Holdings, LLC → Idoneity SaaS / Idoneity Marketplace (Bidwell) / Arete / Acuere, with PRM alongside as a peer. Praesidium has no customer revenue; Idoneity Holdings is meant to own the brand/IP and take license + management fees [praesidium-brands/README.md; idoneity-cms/CORPORATE_STRUCTURE.md]
- Each brand keeps its own users, database and billing; brands interoperate via API and data portability [praesidium-brands/README.md]
- No public Praesidium website. The holdings console runs as worker `praesidium-admin` (owner-only) [idoneity-cms/CLAUDE.md; praesidium-brands/docs/OWNER_CONSOLE.md]

### Customers & market
- The holding company has no customers [idoneity-cms/CORPORATE_STRUCTURE.md]
- Portfolio roll-up: still no paying customers recorded at any brand [runs/2026-11-15/*.auto.md]
  - Idoneity: $0 revenue, no employees
  - Acuere: 0 placements, 0 active contracts, 3 candidates (1 last week); 14,886 live sourced postings; re-screen kept 11 pitches (est. fees $514k, down from $1.47M), none sent
  - Bidwell: counts can't be read (prod DB down 2 weeks running)
  - PRM: counts can't be read (prod DB down 5 weeks running)
  - Arete: coming-soon page with an interest-list form only
- Common market: industrial and construction contractors and the operators who hire them, Florida first [brand repos]

### Pricing (as published)
- Holding company: n/a
- Roll-up:
  - Idoneity CMS: from $1,050/yr; /pricing back to 200 on 2026-11-15 [https://idoneity-cms.com/pricing]
  - Idoneity-EHS: from $595/site/month; the live page still shows the old multi-site discounts. Owner decisions on 11-13 (30% year-one only on 3-yr contracts; $650/standard/site; 3% CMS bundle removed) are staged, not live [https://idoneity-ehs.praesidium-holdings.workers.dev/pricing; idoneity-ehs/_build-transfer/cms-ehs-pricing-decisions.patch]
  - Bidwell: success fee of 7.25% → 5% → 3% on wins, plus a 3.5% prepay lane [https://bidwell.praesidium-holdings.workers.dev/]
  - Acuere: no public pricing [https://acueretalent.com]
  - Arete, PRM: no published prices [live sites]
- Intercompany plan: subs pay Holdings a quarterly IP license fee (typically 10–20% of net revenue) plus a management fee [idoneity-cms/CORPORATE_STRUCTURE.md]

### Product / tech status
- Live custom domains: idoneity-cms.com and acueretalent.com. Bidwell, Arete, PRM and Idoneity-EHS run on *.praesidium-holdings.workers.dev; idoneity-ehs.com and prometheusriskmgmt.com still don't resolve [live checks 2026-11-15]
- Health 2026-11-15 22:01 UTC [live checks]:
  - **Idoneity CMS: ok:true; /pricing, /blog, /ehs all 200** (recovered from 11-08; no recorded cause)
  - **Bidwell: ok:false, DB not ok, /opportunities 500** (second week)
  - **PRM: ok:false, DB down** (fifth weekly check in a row)
  - Acuere: ok:true on D1 (migration 0029); public forms now write straight to D1
  - Arete: coming-soon page returns 200; no health route
- Two of the three Turso-backed brands are still failing; Idoneity CMS (Turso) recovered. Acuere (D1) is healthy [live checks]
- Database decision of 2026-10-25: "all data lives in Cloudflare; stay off paid Turso" [D1_CUTOVER.md]
  - Idoneity's D1 cutover is still not live (no D1 binding in the main wrangler.jsonc, 11-15) [idoneity-cms/wrangler.jsonc]
  - Bidwell, PRM and Arete are still on Turso, and Arete shares Idoneity's DB [brand configs]
- Idoneity: blog now auto-reads from a byryze-hosted blog (11-09). CMS+EHS combine, EHS hosted mode and EHS pricing patches staged 11-11 → 11-13, not live [idoneity-cms/src/lib/blog-feed.ts; idoneity-ehs/_build-transfer/]
- Idoneity-EHS: builder ran 11-09 and 11-13 only, gate PASS both; daily branches still not merged [idoneity-ehs/.claude/daily-builder/reports/]
- Acuere: deploy gate green (135/135 scenarios), deployed 11-12; desk run 0 failures on 11-15; end-to-end backtest still 98/101 from 11-09 [acuere/data/deploy.log; desk-status.json; e2e.log]
- Common stack: Next.js 16 + OpenNext on Cloudflare Workers; Idoneity-EHS is Python/FastAPI [brand package.json / requirements.txt]
- Commits 11-08 → 11-15 [gitlog-*.txt]:
  - Acuere: 14 commits, covering direct D1 forms, R2 uploads, reply-only email, the Cloudflare Email Service provider, board positioning and hygiene
  - idoneity-cms: blog feed (11-09) plus autosaves
  - idoneity-ehs: marketing-doc autosaves on 11-10, plus daily-builder branches
  - leadgen and praesidium-brands: autosaves (11-08)
  - none in Bidwell, Arete or PRM
- Shared owner console (books separated by `entity_id`): corporate vault, compliance calendar, audit log, AP, AR, 9-step close, cash-basis P&L, CSV exports [praesidium-brands/docs/OWNER_CONSOLE.md]

### Sales & marketing activity
- Outbound is paused everywhere [runs/2026-11-15/idoneity.auto.md; acuere.auto.md]:
  - Idoneity leadgen: HOLD since 2026-08-08; opt-out sync and routing check clean through 11-15
  - Acuere: now **reply-only** (external mail only to people who emailed first, from 11-12); 3 approved emails held because no email provider is set (40 last week, after stale mail was cancelled)
- Idoneity-EHS desk: LinkedIn pipeline has a 4-week calendar from 10 Nov; slot #7 (1 Dec, ITA window deck) was added on 11-10. Still waiting on Tyler to decide who posts and to approve [idoneity-ehs/marketing/proposals/2026-11-03/SUMMARY.md; 2026-11-10/SUMMARY.md]
- No LinkedIn Company Page or app exists for Idoneity or Acuere [leadgen/LINKEDIN-CAMPAIGN.md; acuere desk-status.json]
- Dead contact paths [live sites 2026-11-08; prometheusriskmgmt.com re-checked 2026-11-15, still not resolving]:
  - Bidwell's "Book a walkthrough" still opens an email to hello@bidwell.com
  - PRM's only contact runs through the dead prometheusriskmgmt.com domain
- PRM is positioned as a design-partner/referral channel for Idoneity [idoneity-cms/CORPORATE_STRUCTURE.md]

### Competitors
- (no source found) at the holding-company level; see the per-brand files

### Key tools & systems
- Cloudflare: Workers, D1, R2, Email Routing, Workers AI, Workflows, Browser Rendering [brand CLAUDE.md / wrangler configs]
- Turso is being phased out under the 10-25 decision, but is still prod for 3 brands [brand configs]
- Stripe (planned/partial) [brand repos]
- Resend: keys missing at several brands [brand configs; live health endpoints]
- AI providers [brand configs; live health endpoints]:
  - Anthropic at CMS, Bidwell and PRM; keys unset on live Bidwell and PRM
  - Acuere uses Workers AI
- Shared R2 bucket `praesidium-db-backups` for offsite DB dumps [acuere/CLAUDE.md]
- GitHub org praesidium-holdings (Acuere excluded by decision) [praesidium-brands/README.md; acuere/CLAUDE.md]
- Taplio connected for LinkedIn; publishing stays with Tyler [idoneity-ehs/marketing/proposals/2026-11-03/SUMMARY.md]
- Accounting: QuickBooks Online or Xero planned [idoneity-cms/CORPORATE_STRUCTURE.md]

### Regulatory / compliance notes
- Sunbiz (looked up 2026-09-13) [idoneity-cms/docs/COMPLIANCE_CALENDAR.md]:
  - PRAESIDIUM HOLDINGS LLC filed 2026-07-14; first annual report due by 2027-05-01
  - IDONEITY LIMITED LIABILITY COMPANY filed 2026-07-17 (ownership to confirm)
  - PROMETHEUS HOLDINGS LLC (PRM, renamed 2026-07-16) filed 2025-04-28, two managing members
  - Idoneity Holdings, Bidwell/Idoneity Marketplace, Arete Lyceum and Acuere Talent are not filed
- Live footers: Acuere's still prints "Acuere Talent, LLC" (unfiled; re-checked 2026-11-15); Arete's prints the filed "Praesidium Holdings, LLC" [https://acueretalent.com; https://arete.praesidium-holdings.workers.dev]
- FL annual report window: 1 Jan – 1 May; $400 late fee after 1 May [idoneity-cms/docs/COMPLIANCE_CALENDAR.md]
- Structure: FL-only "Path B", Praesidium single-member; attorney + CPA review recommended before intercompany agreements [idoneity-cms/CORPORATE_STRUCTURE.md]
- The kids-FICA exemption depends on PRM staying a separate disregarded/peer entity; the two-member Sunbiz record conflicts with that [prm/docs/OWNER_CONSOLE.md; idoneity-cms/docs/TODO.md]
- Industry:
  - Federal heat rule still not final, with no target date (House hearing early September 2026); revised heat NEP from 2026-04-10 in force [https://jjkellercompliancenetwork.com/news/oshas-proposed-heat-rule-debated-during-house-subcommittee-hearing; mondaq 1778956]
  - November 2026 agenda items (subpoenas, LOTO update, Tree Care, Cranes) still projections; none confirmed published 2026-11-15 [https://www.jjkeller.com/news/article/OSHA-publishes-long-awaited-Regulatory-Agenda_id-17aec528-f8cd-438b-d51b-b9f1d615560c]
  - HazCom 2024 substance compliance date 2026-11-20; mixtures 2027-11-19 [https://www.federalregister.gov/documents/2026/01/15/2026-00653/hazard-communication-standard]
  - 2026 OSHA penalties unchanged from 2025; January adjustment due [https://www.osha.gov/memos/2026-05-21/2026-annual-adjustments-osha-civil-penalties]
- Employment:
  - Florida requires reporting contractors paid $600+ in a year to the Dept. of Revenue [constangy.com]
  - DOL independent-contractor rule: proposed 2026-02-26, comments closed 2026-04-28, still no final rule found as of 2026-11-15 [https://www.jacksonlewis.com/insights/dols-proposed-2026-independent-contractor-rule-what-employers-need-know; WebSearch 2026-11-15]

## Changed this week
- Idoneity CMS recovered (ok:true; /pricing 200). Bidwell (2nd week) and PRM (5th week) are still down on Turso
- Acuere was the active brand this week (14 commits): reply-only email, direct D1 forms, deploy gate green, 3 candidates
- Owner EHS pricing decisions recorded 2026-11-13 (staged, not live). CMS+EHS combine work staged
- Idoneity blog now auto-reads from a byryze-hosted blog
- Outbound still paused everywhere. Acuere's held queue fell 40 → 3 after the stale-mail cancel
- Regulatory: HazCom 2024 compliance date 2026-11-20 noted; DOL contractor rule still not final; the November OSHA agenda items are unpublished

## Open questions for Tyler
- Idoneity's Turso DB recovered on its own, but Bidwell and PRM are still down. Is a D1 migration still the plan for all three, and in what order?
- Which brand gets focus and money this quarter? This week's work went to Acuere and the Idoneity CMS+EHS combine. What portfolio targets should the CFO and analyst skills track (revenue, runway, first-customer dates)?
- LinkedIn is the one channel Idoneity-EHS, the Idoneity blog syndication and Acuere are all waiting on, and it needs Company Pages. Should the pages be created, and under which entity names (filed vs. unfiled)?
- Entities: Sunbiz shows only Praesidium, Idoneity and PRM. Should Acuere's footer stop printing "Acuere Talent, LLC", or is that entity being filed?
- PRM's two-member Sunbiz record vs. the single-member/kids-FICA plan, and the Path B attorney/CPA review: has either been done?
