# prm — company context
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
- Solo safety/OSHA consultancy for Florida industrial contractors, "delivered solo, with the discipline of a much larger firm". Tagline: "If OSHA shows up, I show up" [prm/src/app/page.tsx]
- Live hero (2026-11-22): "Safety and OSHA consulting for Florida industrial contractors." [https://prm.praesidium-holdings.workers.dev]
- Four services on the homepage [prm/src/app/page.tsx; live site]:
  - Written safety programs (IIPP, HAZCOM, LOTO, confined space, fall protection)
  - Site audits & gap analysis
  - Training & toolbox talks (OSHA 10/30)
  - Incident response (root cause, CAPA, follow-up filings)
- The brand-family footer card also lists fractional safety leadership, citation defense and incident forensics [prm/src/components/brand-family-footer.tsx]
- The README's offer is broader, adding training coordination and "OSHA/EPA compliance support" for construction, energy and industrial clients [prm/README.md]
- Engagement flow: free 30-min discovery call → scoped proposal → field work/documents → signed programs + audit-ready binder [prm/src/app/page.tsx]

### Customers & market
- Target: small industrial contractors with 10–150 crew (mechanical, electrical, controls, insulation, millwright) and no full-time safety hire [prm/src/app/page.tsx]
- Also: crews needing ISN/Avetta/Veriforce approval, and firms recovering from an incident [prm/src/app/page.tsx]
- Geography: the live site says the practice area is "FL-only" (re-read 2026-11-22); the README says "across the Southeast" [https://prm.praesidium-holdings.workers.dev; prm/README.md]
- No clients table yet; active clients are inferred from unpaid AR plus "Closed Won" opportunities [prm/src/lib/osha-deadlines.ts]
- Client and engagement counts can't be read: the prod DB health check is still failing (2026-11-22) [https://prm.praesidium-holdings.workers.dev/api/health]
- The corporate doc positions PRM as Idoneity's design-partner and referral channel [idoneity-cms/CORPORATE_STRUCTURE.md]
- Related: the 11-22 Idoneity cold templates sign as the owner with a CSP credential (confirmed 11-22). PRM's site still cites no credentials [leadgen/TEMPLATES-2026-11-22.md; prm/src/app/page.tsx]

### Pricing (as published)
- No dollar figures in the repo or on the live site. Model: "scoped fees for one-time deliverables, monthly retainer for ongoing coverage" [prm/src/app/page.tsx]
- The discovery call is free [prm/src/app/page.tsx]
- No rate card in the repo; changing a rate card is approval-gated (CHANGE_RATE_CARD) [prm/src/lib/autonomy-policy.ts]

### Product / tech status
- Stack: Next.js 16.2.9, React 19, Tailwind v4, Drizzle, Turso (prod) / SQLite (local), Anthropic SDK; OpenNext on Cloudflare Workers [prm/package.json; prm/CLAUDE.md]
- Live only on prm.praesidium-holdings.workers.dev, with no custom domain or route. Homepage 200 on 2026-11-22 [prm/wrangler.jsonc; live check]
- Prod health 2026-11-22 21:56 UTC: **ok:false**, DB not ok, latestMigration null, aiDisabled:true. This is the **sixth straight weekly check** with the DB failing [https://prm.praesidium-holdings.workers.dev/api/health]
  - ANTHROPIC_API_KEY not set; Turso URL/token, cron, cookie and principal secrets are set
- Still on Turso. The portfolio decision of 2026-10-25 is "all data lives in Cloudflare; stay off paid Turso" [prm/wrangler.jsonc; D1_CUTOVER.md]
- Notes typecheck PR #1 has been open since 07-24 [prm/.git/COMMIT_EDITMSG]
- No commits since 2026-10-18, and no files modified since 2026-11-01 (re-checked 2026-11-22) [gitlog-prm.txt; file mtimes]
- Billing and proposals modules are "scaffolded"; Stripe webhooks are stubs only [prm/src/app/autonomy/page.tsx]
- Scheduled jobs: nightly AR aging (08:00 UTC) and a weekly OSHA-deadline recommender (Mon 10:00 UTC), in GitHub Actions and wrangler crons [prm/.github/workflows/cron.yml; prm/wrangler.jsonc]
- `/api/leads` imports zod, which is not in package.json [prm/src/app/api/leads/route.ts; prm/package.json]

### Sales & marketing activity
- The only CTA is "Book a discovery call", a mailto at prometheusriskmgmt.com [https://prm.praesidium-holdings.workers.dev, 2026-11-22]
- prometheusriskmgmt.com still doesn't resolve (2026-11-22, fourth weekly check), so the site's only contact address is dead [live check]
- A `/api/leads` capture endpoint exists, but no public form posts to it [prm/src/app/api/leads/route.ts]
- Header nav and CTAs send public visitors to the internal "Autonomy" login [prm/src/app/layout.tsx]
- The brand-family footer cross-promotes Idoneity, Bidwell and Acuere; Arete is hidden as "coming-soon" [prm/src/components/brand-family-footer.tsx]
- Seasonal hook: the 300A posting window (Feb 1 – Apr 30) is about 10 weeks away. ITA e-filing is by Mar 2 per the hardcoded rule [prm/src/lib/osha-deadlines.ts]
  - The 300A posting wording was verified on OSHA's text on 11-17 (post by Feb 1, keep up through Apr 30, certified by a company executive) [idoneity-ehs/marketing/proposals/2026-11-17/fixtures/source-300a-posting.md]

### Competitors
- (no source found). The repo names no competitors; ISN/Avetta/Veriforce appear only as platforms clients need approval on [prm/src/app/page.tsx]

### Key tools & systems
- Finance (AP, invoices, proposals, compliance calendar) runs in the Idoneity owner console, scoped to `entity_id = ent_prm` [prm/docs/OWNER_CONSOLE.md]
- PRM /autonomy hub: approvals, tasks, discovery calls, marketing, CRM, quotes, billing, AR, AP, client health, AI usage [prm/src/app/autonomy/page.tsx]
- Cloudflare Workers + R2 cache, Turso, GitHub Actions cron; Anthropic claude-haiku-4-5 is the default model [prm/wrangler.jsonc; prm/docs/AI_OPERATIONS.md]
- Repo agent `prm-safety-consultant`; skill `prm-status` [prm/.claude/]

### Regulatory / compliance notes
- AI labeling rule: the deadline and AR recommenders are rules-based and never called "AI-powered". Only `osha_brief` is AI, and it is titled "(AI-drafted)". AI output is "a planning aid, not compliance advice" [prm/CLAUDE.md; prm/docs/AI_OPERATIONS.md]
- 12 sensitive actions require principal approval (audit findings, OSHA notices, invoices, refunds, legal escalation) [prm/src/lib/autonomy-policy.ts]
- Hero art conflicts with the repo's no-certifying-compliance rule. **"AUDIT CLEAR" badges and "29 CFR 1910 COMPLIANT" are both on the live page (2026-11-22)**, with no disclaimer [https://prm.praesidium-holdings.workers.dev; prm/.claude/agents/prm-safety-consultant.md]
- The site advertises OSHA 10/30 delivery but cites no consultant credentials (CSP, OSHA Outreach trainer) [prm/src/app/page.tsx]
- Live footer: "© 2026 Praesidium Holdings, LLC.", not PRM's filed entity [https://prm.praesidium-holdings.workers.dev, 2026-11-22]
- Hardcoded deadlines: 300A posting Feb 1 – Apr 30; ITA e-filing by Mar 2; quarterly TRIR review [prm/src/lib/osha-deadlines.ts]
- ITA: OSHA's user guide sets submission by March 2 of the following year. That implies 2 Mar 2027, but no 2027-specific notice is posted yet [https://www.osha.gov/injuryreporting; https://www.osha.gov/sites/default/files/ita_user_guide.pdf]
- Injury logs must be kept 5 years (29 CFR 1904.33) [idoneity-ehs/marketing/proposals/2026-11-03/fixtures/source-retention-1904-33.md]
- PRM docs: a single-member disregarded LLC, a peer of Idoneity Holdings, for the FICA/FUTA exemption on wages paid to children under 18 [prm/docs/OWNER_CONSOLE.md; prm/CLAUDE.md]
- Sunbiz (2026-09-13 lookup): PROMETHEUS HOLDINGS LLC (renamed 2026-07-16), filed 2025-04-28, with **two managing members**. That means partnership (1065) treatment by default; tax treatment is unset pending the CPA [idoneity-cms/docs/COMPLIANCE_CALENDAR.md; docs/TODO.md]
- The 2026 FL annual report was filed 2026-01-22; the next is due 1 Jan – 1 May 2027 [idoneity-cms/docs/COMPLIANCE_CALENDAR.md]
- **HazCom 2024: the substance compliance date passed on 2026-11-20** (updated labels, written programs and training now required); mixtures by 2027-11-19. This is a client hook for written-program and training gap work [https://www.federalregister.gov/documents/2026/01/15/2026-00653/hazard-communication-standard; https://www.haynesboone.com/news/alerts/oshas-hazcom-clock-is-ticking-what-employers-must-do-by-november-20]
- OSHA 2026 civil penalties are held at 2025 levels ($16,550 serious; $165,514 willful/repeat). The January adjustment is due [https://www.osha.gov/memos/2026-05-21/2026-annual-adjustments-osha-civil-penalties]
- Heat:
  - The revised Heat NEP was issued 2026-04-10 [https://www.mondaq.com/unitedstates/employee-rights-labour-relations/1778956/osha-refines-heat-enforcement-strategy-while-federal-heat-rule-remains-pending]
  - The regulatory agenda now slates the heat rule for finalization in October 2027. A January 2026 bill would bar finalizing it [https://www.jjkeller.com/news/article/OSHA-publishes-long-awaited-Regulatory-Agenda_id-17aec528-f8cd-438b-d51b-b9f1d615560c; https://aggregatesandminingtoday.com/2026/01/bill-aimed-at-ending-osha-efforts-to-finalize-proposed-heat-rule/]
  - Florida preempts local heat ordinances [osha.gov/heat-exposure/rulemaking; mondaq 1778956]
- The agenda lists an administrative Subpoenas interim final rule for November 2026 (relevant to citation defense); Emergency Response final rule April 2027. No new OSHA final rule was found published in November as of 2026-11-22 [jjkeller agenda article; WebSearch 2026-11-22]
- DOL independent-contractor final rule announced 2026-11-19 (two core factors; effective 60 days after FR publication). Relevant if PRM uses subcontracted trainers or consultants [https://www.littler.com/news-analysis/asap/dol-releases-final-rule-regarding-independent-contractor-status]
- OSHA NPRM (2026-04-06) on Walking-Working Surfaces would drop the fixed-ladder fall-arrest deadline [https://www.jdsupra.com/topics/rulemaking-process/osh-act/osha/]

## Changed this week
- Prod DB failed a sixth straight weekly check; prometheusriskmgmt.com still doesn't resolve
- Newly recorded from the live page: the footer prints "© 2026 Praesidium Holdings, LLC." Both "AUDIT CLEAR" and "29 CFR 1910 COMPLIANT" are confirmed on the live page
- The owner's CSP credential was confirmed on 11-22 (in the Idoneity cold templates); the PRM site still cites no credentials
- Regulatory:
  - The HazCom 2024 substance date (11-20) has passed and is now in effect
  - The agenda slates the heat rule for Oct 2027
  - 300A posting wording verified on OSHA's text (11-17)
  - 2027 ITA inferred as 2 Mar 2027, not yet posted
  - DOL contractor final rule announced 11-19
- No commits or file changes in the repo

## Open questions for Tyler
- PRM's prod DB has failed six weekly checks in a row and its only contact domain doesn't resolve, with the 300A season starting Feb 1. Is PRM deliberately parked? If not, should it move to D1 and get a working contact address first?
- The PRM footer prints "Praesidium Holdings, LLC" and the site runs on the praesidium-holdings workers.dev address. For EHS you said "dont show the holdings company at all". Should PRM show its own filed name instead, and is that "Prometheus Holdings LLC"?
- Sunbiz shows Prometheus Holdings LLC with two managing members, while the PRM docs say single-member disregarded (for the kids-FICA exemption). Has the CPA weighed in?
- You confirmed your CSP credential on 11-22. Should the PRM site cite it (and any OSHA Outreach trainer status behind the OSHA 10/30 claim), and should the "29 CFR 1910 COMPLIANT" / "AUDIT CLEAR" hero art come down?
- What retainer and scoped-fee rates (and target margin) should the sales/CFO skills quote? Do you want a post-11-20 HazCom gap-check offer or a 300A/ITA-season offer?
