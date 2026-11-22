# acuere — company context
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
- Specialist recruiting for aerospace, defense, industrial and construction employers. Places contract engineers, technicians and safety staff (1099 or W-2) and runs confidential direct-hire searches. HQ on Florida's Space Coast, recruiting nationwide [acuere/src/lib/site-facts.ts; acuere/CLAUDE.md; https://acueretalent.com/]
- Services: contract and contract-to-hire; direct-hire search ("a few searches at a time"); executive/leadership search; confidential replacement searches; relocation help [acuere/CLAUDE.md; https://acueretalent.com/]
- Public board positioning (2026-11-11) [acuere/CLAUDE.md 2026-11-11; src/lib/sourcing/lanes.ts]:
  - The four lanes, plus director-level-and-up searches with a named function in any industry
  - Never clinical, consumer trades, teaching, tax/audit practice, or retail/hospitality
  - Max 2 listings per employer
- Live site 2026-11-15: homepage 200; /jobs lists 51 roles [https://acueretalent.com/; /jobs]
- Entity:
  - README: "Acuere, LLC (pending amendment to Acuere Talent, LLC)" [acuere/README.md]
  - Sunbiz: no Acuere entity ("planned") [idoneity-cms/docs/COMPLIANCE_CALENDAR.md]
  - The live site still prints "Acuere Talent, LLC" (4 places on the homepage, 2026-11-15) [https://acueretalent.com/]

### Customers & market
- No placements recorded. Desk run of 2026-11-15 [acuere/data/desk-status.json]:
  - 0 active contracts, 0 placements, 0 fees received, 0 referrals earned
  - **3 candidates in the pool (was 1 on 11-08)**
  - 122 matches total; today's match run saved 75 (59 strong) across 15,868 targets; 0 auto-applied
- Sourcing volume: 14,886 live postings (16,717 on 11-08); 795 new in 3 days [desk-status.json desk-hygiene]
  - Hygiene retired 600 reposts (same employer, title and city under a new link) and has 740 waiting; 21 postings expired
- Market research (14-day window, 11-15): 6,038 postings, 5,374 fee-worthy, 21 on the Space Coast; top employer by estimated fee: Merck. Daily target CSVs written 11-09 → 11-15 [desk-status.json; data/research/targets-2026-11-*.csv]
- **Pitch re-screen (11-15): 32 queued pitches scanned, 11 kept, 21 cancelled. Estimated fees $1,565,445 → $513,913** (11-08: 39 kept, $1.47M) [desk-status.json]
  - Of the 11 kept, the largest are exec/director roles (COO, Head of Manufacturing, GM), including some at employers outside the four lanes, such as Google and AstraZeneca [desk-status.json topKept]
- Board cleanup 2026-11-11: 32 of 50 open spec jobs were closed in D1 (reversible; ids in docs/board-cleanup-2026-11-11.json). The 11-15 desk still reports 50 open spec jobs at capacity 0, 0 published [acuere/CLAUDE.md; docs/board-cleanup-2026-11-11.json; desk-status.json]
- Target lanes: aerospace, defense, industrial, construction only; healthcare, finance, education, marketing, sales and software are never pitched [acuere/src/lib/sourcing/lanes.ts via CLAUDE.md]

### Pricing (as published)
- Website: no fees, rates or pay ("Don't show pricing. Ever."). Candidates are never charged [acuere/CLAUDE.md; https://acueretalent.com/]
- Employer emails and referral intros carry one terms line: direct hire at 19.5% of first-year base salary with a 90-day replacement guarantee; contract work billed hourly at a per-role rate [acuere/CLAUDE.md; src/lib/automation/email-templates.ts]
- The DB column default is still 2000 bps (20%); the code always passes 19.5% [acuere/CLAUDE.md]
- Trades tier: 12% fee in estimates [acuere/CLAUDE.md; src/lib/sourcing/fee-tier.ts]
- Internal defaults, not published [acuere/CLAUDE.md]:
  - 17% expense markup; 4% discount for veteran-owned clients; 14% W-2 burden
  - Net-7 invoices
  - Pitch floors: $28/hr for contract roles; $15k estimated fee for direct hire
- Client invoices go out weekly on Thursday (New York time) [acuere/src/lib/contractors/billing.ts]
- Referral bonuses are in code, not on the site: $500 per placed candidate (after 90 days); $1,000 per new client (after first paid invoice) [acuere/CLAUDE.md]

### Product / tech status
- Stack: Next.js 16, React 19, Tailwind 4, Drizzle; OpenNext on Cloudflare; D1 `acuere-db`, R2, Workers AI (free allowance only) [acuere/CLAUDE.md; package.json]
- Live health 2026-11-15 22:01 UTC [https://acueretalent.com/api/health]:
  - `ok: true` on D1 (`d1-binding`); latest migration `0029_spec_consent.sql`
  - **`site.formsDirect: true`**: public forms (employer brief, application, introduction, opt-out, job alert) now write straight to D1, with the R2 relay as fallback. `dbAvailable: false`: pages, portals and /admin still use the relay (LIVE_DB not set)
  - Email provider `stub` (live: false); autonomyMode `manual`
  - 31 pending approvals (36 on 11-08); 0 failed emails in 24h
  - Workers AI: 18 calls in 24h, 0 failures; 274 of 9,500 neurons used today. On 11-12 the daily free allowance ran out and work was deferred
- New on the live site (11-11 commits) [gitlog-acuere.txt]:
  - Uploaded job descriptions and contractor receipts go to the private R2 uploads bucket
  - Workers AI reads Word/OpenDocument JDs
  - Same edge rate limit on the direct application path
- **Deploy gate green: scenario backtest 135/135 (578 checks); deployed 2026-11-12 03:25 UTC.** The gate had failed since the reply-only commit [acuere/data/deploy.log; data/scenario-backtest.log]
- Desk run 2026-11-15: **0 failed steps**. "BD pitch drafts" is fixed: 27 considered, 10 drafted direct, 2 admin-forward [desk-status.json]
- Still failing: the end-to-end backtest, 98/101, last run 11-09. It crashed on a LIKE query that D1 rejects. That query was fixed in an 11-11 commit, but the backtest hasn't re-run [data/e2e.log; desk-issues.txt; gitlog-acuere.txt]
- Backup drive not reachable; the D1 dump still went offsite to R2 [desk-issues.txt]
- IndexNow pings return HTTP 403 for 40 URLs (8 on 11-08) [desk-status.json site-sync]
- Workers: `acuere` (site), `acuere-inbound` (email), `acuere-watchdog` (*/30), `acuere-cron`; their configs were modified this week [acuere/CLAUDE.md; file mtimes]
- Still blocked [desk-issues.txt; data/setup-services.txt 2026-11-15; /api/health]:
  - No email-provider credentials (`resend=false` every day through 11-15). New option: Cloudflare Email Service (CF_EMAIL_TOKEN + CF_ACCOUNT_ID)
  - No LinkedIn app (LINKEDIN_CLIENT_ID/SECRET unset)
  - LIVE_DB=1 not set
  - Mailing address: no record found this week that it is set

### Sales & marketing activity
- **New email policy, reply-only (2026-11-12)**: external mail goes only to people who have emailed Acuere first. Every external email carries the CAN-SPAM postal address and opt-out. Mail to Tyler is exempt; `REPLY_ONLY=off` lifts the rule [acuere/src/lib/automation/dispatcher.ts:136-148; gitlog-acuere.txt]
- Stale-mail guard: while no email provider is set, approved mail over 14 days old is cancelled (money/contract mail exempt), and owner briefs/digests are cancelled after 48h [gitlog-acuere.txt 11-11/11-12]
- Send queue 11-15: 3 approved emails held for "no email provider" (40 on 11-08). Hygiene shows 20 pending approval and 0 overdue to send [desk-status.json]
- Inbound: emailed resumes get an automatic acknowledgement; job seekers writing to talent@ are routed to candidate intake [gitlog-acuere.txt 11-11]
- New capture points (11-11) [acuere/CLAUDE.md]:
  - /jobs job-alert signup, capture only; nothing is emailed
  - /apply asks whether the candidate has already applied to, or is in contact with, any employers (fee protection)
- LinkedIn drafts: no pay, no referral amounts; account label "Personal profile". LinkedIn agent still not connected [acuere/CLAUDE.md; desk-status.json]
- Spec jobs: 0 published this run (capacity 0) [desk-status.json]
- Desk aliases (pen names, no invented bios): Claudia, Vivian, Rebecca, Genevieve, Eleanor, Margaret, Nora [acuere/CLAUDE.md]
- SEO: sitemap, AI-crawler robots, JSON-LD, llms.txt, local job pages, IndexNow (403 on 40 URLs) [acuere/CLAUDE.md; desk-status.json]
- Planned ads: free listings → Google/LinkedIn/Meta (~$45/day) → ChatGPT ads in month 2 [acuere/docs/NEXT_STEPS.md]

### Competitors
- Excluded from pitching as competitors: Robert Half, Kforce, Aerotek, Adecco, Randstad, Manpower, Kelly, Insight Global, TEKsystems, CyberCoders, Motion Recruitment, Apex Systems, Actalent, Allegis, Hays, Michael Page, Korn Ferry, Heidrick, Spencer Stuart, Jobot [acuere/src/lib/sourcing/enrich.ts]
- Site design modeled on Robert Half and Shirley Parsons [acuere/CLAUDE.md]

### Key tools & systems
- Cloudflare: Workers, D1, R2 (incl. private uploads bucket), Workers AI (Gemma 4 / Llama 3.1 8B / bge-m3; 9,500-neuron daily cap), Email Routing, Email Service (provider added 11-12, not configured), WAF (USA-only), Turnstile, Workflows, Browser Rendering [acuere/CLAUDE.md; /api/health; gitlog-acuere.txt]
- Data and sourcing: Adzuna, The Muse, JSearch, Apollo, Hunter, Firecrawl, Wikidata. Resend, Cal.com and Stripe are built but stay off until keys exist [acuere/docs/DATA_FEEDS_SETUP.md]
- Mac desk runner (launchd): daily full run plus a quick pass every 30 min. Nightly offsite D1 backups go to R2 `praesidium-db-backups` [acuere/CLAUDE.md; data/desk-daily.log]
- New reviewer agents: `acuere-contractor-pay` and `acuere-outreach-compliance` (files updated this week) [acuere/.claude/agents/]
- No GitHub for Acuere (decision 2026-10-17) [acuere/CLAUDE.md]
- Owner finance in Idoneity admin under `ent_acuere` [acuere/docs/OWNER_CONSOLE.md]

### Regulatory / compliance notes
- Florida: minimum wage $15.00/hr from 2026-09-30; no state employment-agency license; E-Verify for 25+ staff; CHOICE Act noncompetes up to 4 years [acuere/docs/compliance/florida-ledger.md (updated this week)]
- Florida new-hire reporting also covers independent contractors paid $600+ in a calendar year (reported to the FL Dept. of Revenue) [https://www.constangy.com/newsroom/newsletters/Florida-expands-requirement-for-reporting-new-hires-independent-contractors-to-Department-of-Revenue]
- Federal independent-contractor rule: DOL proposed (2026-02-26) rescinding the 2024 rule in favor of a 2021-style "core factors" test. Comments closed 2026-04-28. **Still no final rule found as of 2026-11-15**; the 2024 rule remains in effect [https://www.jacksonlewis.com/insights/dols-proposed-2026-independent-contractor-rule-what-employers-need-know; WebSearch 2026-11-15]
- TCPA: the FCC revoke-all rule starts 2027-01-31. FL FTSA: calls 8am–8pm, max 3 per 24h; no autodialer or AI voice to cell phones; no cold texts [acuere/docs/compliance/florida-ledger.md; docs/COLD_CALLING.md]
- CAN-SPAM: postal address and opt-out on every external email (now asserted by the dispatch scenario suite); no sends to Canada/EU/UK [acuere/CLAUDE.md; gitlog-acuere.txt 11-11]
- 1099/W-9: payouts held until a W-9 is on file; 1099-NEC threshold $2,000 from 2026; CA forced to W-2; 30% tax reserve [acuere/CLAUDE.md]
- EEO footer; pay-range rules by state; ITAR/clearance screening only when the posting requires it; client referrers certify they have no hiring role [acuere/CLAUDE.md]
- Before the first placement: attorney, CPA, GL + E&O insurance, payroll/EOR partner [acuere/docs/NEXT_STEPS.md]

## Changed this week
- New email policy, reply-only (11-12): external mail goes only to people who emailed Acuere first, and every external email carries a CAN-SPAM address and opt-out. This replaces the COLD_OUTREACH question for now
- Cloudflare Email Service added as a send provider (still `stub`: no credentials set)
- Stale-mail guard now cancels approved mail older than 14 days (money/contract mail exempt). Held approved emails: 40 → 3; pending approvals: 36 → 31
- Live public forms now write directly to D1 (`formsDirect: true`). JDs and receipts go to the private R2 bucket; pages, portals and admin are still on the relay
- Deploy gate green again: 135/135 scenarios, deployed 2026-11-12. The BD pitch-drafts step is fixed; the 11-15 desk run had 0 failures
- E2E backtest still 98/101 (from 11-09; the crash cause was fixed 11-11, not re-run)
- Candidate pool: 1 → 3. Live postings: 16,717 → 14,886 (600 reposts retired)
- Pitch re-screen kept 11 of 32 (est. fees $1.47M → $514k)
- Board: positioning screen and dedupe; 32 of 50 open spec jobs closed 11-11; max 2 per employer
- New job-alert capture on /jobs (nothing emailed); /apply asks about prior employer contact
- Inbound: emailed resumes auto-acknowledged; talent@ job seekers routed to intake
- IndexNow 403s: 8 → 40 URLs
- DOL independent-contractor rule: still not final (re-checked)

## Open questions for Tyler
- The desk is now reply-only: it emails only people who wrote first. Is that the long-term policy, or a hold until the email provider and mailing address are set? And which provider should be wired: Cloudflare Email Service (CF_EMAIL_TOKEN) or Resend?
- The re-screen keeps director/exec searches at employers outside the four lanes, such as Google and AstraZeneca, under the new "director-and-up in any industry" rule. Is that the intended ideal client, or should exec searches also need a lane employer?
- The pool has 3 candidates against ~14,900 postings. Is candidate sourcing now the priority over employer pitches, and what monthly placement target should the desk track?
- Which fee applies to trades clients: the 12% in estimates or the 19.5% / 90-day terms line? And what target gross margin should contract placements hit?
- The site still prints "Acuere Talent, LLC", but Sunbiz has no Acuere entity. When will it be filed, and which name should the site use until then?
