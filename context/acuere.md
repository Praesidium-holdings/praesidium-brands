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
## Auto facts (synced 2026-11-22)
### What it is / offer
- Specialist recruiting for aerospace, defense, industrial and construction employers. Places contract engineers, technicians and safety staff (1099 or W-2) and runs confidential direct-hire searches. HQ on Florida's Space Coast, recruiting nationwide [acuere/src/lib/site-facts.ts; acuere/CLAUDE.md; https://acueretalent.com/]
- Live hero (2026-11-22): "Specialist recruiting for the people who build, test and launch." [https://acueretalent.com/]
- Services: contract and contract-to-hire; direct-hire search ("a few searches at a time"); executive/leadership search; confidential replacement searches; relocation help [acuere/CLAUDE.md; https://acueretalent.com/]
- Public board positioning (2026-11-11) [acuere/CLAUDE.md; src/lib/sourcing/lanes.ts]:
  - The four lanes, plus director-level-and-up searches with a named function in any industry
  - Never clinical, consumer trades, teaching, tax/audit practice, or retail/hospitality
  - Max 2 listings per employer
- Live site 2026-11-22: homepage 200; /jobs lists 51 roles [https://acueretalent.com/; /jobs]
- Entity:
  - README: "Acuere, LLC (pending amendment to Acuere Talent, LLC)" [acuere/README.md]
  - Sunbiz: no Acuere entity ("planned") [idoneity-cms/docs/COMPLIANCE_CALENDAR.md]
  - The live site still prints "© 2026 Acuere Talent, LLC" in the footer (now once on the homepage; 4 places on 11-15) [https://acueretalent.com/]

### Customers & market
- No placements recorded. Desk run of 2026-11-22 [acuere/data/desk-status.json]:
  - 0 active contracts, 0 placements, 0 fees received, 0 referrals earned
  - **4 candidates in the pool (3 on 11-15)**
  - Match run: 100 saved (84 strong) across 16,938 targets; 0 auto-applied, 0 pitched. 57 skipped because the location was unconfirmed; 12 hit the candidate weekly cap
  - 162 matches total
- Sourcing volume: 16,493 live postings (14,886 on 11-15); 879 new in 3 days [desk-status.json desk-hygiene]
- Market research (14-day window, 11-22): 5,482 postings, 4,829 fee-worthy, 23 on the Space Coast. Top employer by estimated fee: **Northrop Grumman** (Merck on 11-15) [desk-status.json roles]
- **Pitch re-screen (11-22): 29 scanned, 25 kept, 4 cancelled. Estimated fees $1,321,068 → $1,130,028** (11-15: 11 kept, $514k) [desk-status.json]
  - Largest kept: COO at Atomic Machines; Head of Planning Automation at Google (listed twice); Head of Manufacturing at Powertown; a Senior Director at AstraZeneca; VP Surety; GM at Plexus
  - Some of these employers are outside the four lanes and pass under the director-and-up rule [desk-status.json topKept]
- Spec board: 50 open spec jobs, capacity 0, 0 published (unchanged) [desk-status.json]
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
- Stack: Next.js 16 (**bumped to 16.2.12 on 11-16**), React 19, Tailwind 4, Drizzle; OpenNext on Cloudflare; D1 `acuere-db`, R2, Workers AI (free allowance only) [acuere/package.json; gitlog-acuere.txt]
- Live health 2026-11-22 21:56 UTC [https://acueretalent.com/api/health]:
  - `ok: true` on D1 (`d1-binding`); latest migration `0029_spec_consent.sql`
  - `formsDirect: true`; `dbAvailable: false` (pages, portals and admin still on the R2 relay; LIVE_DB not set)
  - Email provider `stub` (live: false); autonomyMode `manual`
  - **40 pending approvals (31 on 11-15)**; 0 failed emails in 24h. The desk reports 39 drafts waiting in /admin/review
  - **Workers AI: 3 calls in 24h, all 3 failed** (18 calls, 0 failures on 11-15); 0 of 9,500 neurons used today
- **Deploy gate green: 147/147 scenarios (659 checks); deployed 2026-11-17 03:37 UTC** (135/135 on 11-12) [acuere/data/deploy.log]
- **End-to-end backtest 171/171 PASS (2026-11-16)**, up from 98/101 on 11-09 [acuere/data/e2e.log]
- Desk run 2026-11-22: **0 failed steps**. BD pitch drafts: 36 considered, 3 drafted direct, 1 admin-forward [desk-status.json]
- New 11-16 commits [gitlog-acuere.txt]:
  - Response emails: send bypasses closed; held (veto-window) replies to candidates and employers
  - A website form now counts as "writing in" under the reply-only rule; signups get a held confirmation
  - Inbox ignores bounces and no-reply senders
  - The interview-stage flip on send was restored
  - The candidate resume ack and employer intake ack moved into email-templates.ts
- Backup drive not reachable; the D1 dump was staged locally and still went offsite to R2 (dumps for 11-15 → 11-18 in data/backups) [desk-issues.txt; data/backups/]
- IndexNow pings return HTTP 403 for 40 URLs (unchanged) [desk-status.json site-sync]
- Workers: `acuere` (site), `acuere-inbound` (email), `acuere-watchdog` (*/30), `acuere-cron`; configs touched this week [acuere/CLAUDE.md; file mtimes]
- Still blocked [data/setup-services.txt 2026-11-22; desk-status.json; /api/health]:
  - No email-provider credentials. The setup report lists only Resend (RESEND_API_KEY + ACUERE_SEND_DOMAIN) as still needed
  - No LinkedIn app (LINKEDIN_CLIENT_ID/SECRET unset)
  - LIVE_DB=1 not set
  - Mailing address: no record found that it is set
  - Domain, D1, reply routing and watchdog are all ✓ in the setup report

### Sales & marketing activity
- **Email policy: reply-only (since 2026-11-12).** External mail goes only to people who emailed Acuere first, **or (from 11-16) who submitted a website form**. Every external email carries the CAN-SPAM postal address and opt-out. `REPLY_ONLY=off` lifts the rule [acuere/src/lib/automation/dispatcher.ts; gitlog-acuere.txt]
- Responses to candidates and employers are now held drafts with a veto window, not sent directly [gitlog-acuere.txt 11-16]
- Send queue 11-22: 0 scanned, 0 sent. 39 pending approval, 0 overdue [desk-status.json]
- Stale-mail guard: while no email provider is set, approved mail over 14 days old is cancelled (money/contract mail exempt). 0 cancelled this run [desk-status.json; acuere/CLAUDE.md]
- Inbound: emailed resumes get an automatic acknowledgement; talent@ job seekers are routed to intake. Reply agent processed 0 messages this run [gitlog-acuere.txt; desk-status.json]
- Capture points: /jobs job-alert signup (capture only); /apply asks about prior employer contact (fee protection) [acuere/CLAUDE.md]
- LinkedIn drafts: no pay, no referral amounts; account label "Personal profile". LinkedIn agent still not connected [acuere/CLAUDE.md; desk-status.json]
- Desk aliases (pen names, no invented bios): Claudia, Vivian, Rebecca, Genevieve, Eleanor, Margaret, Nora [acuere/CLAUDE.md]
- SEO: sitemap, AI-crawler robots, JSON-LD, llms.txt, local job pages, IndexNow (403 on 40 URLs) [acuere/CLAUDE.md; desk-status.json]
- Planned ads: free listings → Google/LinkedIn/Meta (~$45/day) → ChatGPT ads in month 2 [acuere/docs/NEXT_STEPS.md]

### Competitors
- Excluded from pitching as competitors: Robert Half, Kforce, Aerotek, Adecco, Randstad, Manpower, Kelly, Insight Global, TEKsystems, CyberCoders, Motion Recruitment, Apex Systems, Actalent, Allegis, Hays, Michael Page, Korn Ferry, Heidrick, Spencer Stuart, Jobot [acuere/src/lib/sourcing/enrich.ts]
- Site design modeled on Robert Half and Shirley Parsons [acuere/CLAUDE.md]

### Key tools & systems
- Cloudflare: Workers, D1, R2 (incl. private uploads bucket), Workers AI (Gemma 4 / Llama 3.1 8B / bge-m3; 9,500-neuron daily cap), Email Routing, Email Service (provider added 11-12, not configured), WAF (USA-only), Turnstile, Workflows, Browser Rendering [acuere/CLAUDE.md; /api/health]
- Data and sourcing: Adzuna, The Muse, JSearch, Apollo, Hunter, Firecrawl, Wikidata. Resend, Cal.com and Stripe are built but stay off until keys exist [acuere/docs/DATA_FEEDS_SETUP.md]
- Mac desk runner (launchd): daily full run (11-22: ~22 min, sourcing sweep ~16 min) plus a quick pass every 30 min. Nightly offsite D1 backups go to R2 `praesidium-db-backups` [acuere/CLAUDE.md; desk-status.json]
- Reviewer agents: `acuere-recruiting-reviewer`, `acuere-contractor-pay`, `acuere-outreach-compliance` (the last two updated this week) [acuere/.claude/agents/]
- Worktrees: cf-replies, next-security-bump, response-emails [acuere/.claude/worktrees/]
- No GitHub for Acuere (decision 2026-10-17) [acuere/CLAUDE.md]
- Owner finance in Idoneity admin under `ent_acuere` [acuere/docs/OWNER_CONSOLE.md]

### Regulatory / compliance notes
- Florida: minimum wage $15.00/hr from 2026-09-30; no state employment-agency license; E-Verify for 25+ staff; CHOICE Act noncompetes up to 4 years [acuere/docs/compliance/florida-ledger.md]
- Florida new-hire reporting also covers independent contractors paid $600+ in a calendar year [https://www.constangy.com/newsroom/newsletters/Florida-expands-requirement-for-reporting-new-hires-independent-contractors-to-Department-of-Revenue]
- **Federal independent-contractor rule: DOL announced a final rule on 2026-11-19** [https://www.littler.com/news-analysis/asap/dol-releases-final-rule-regarding-independent-contractor-status; https://ogletree.com/?p=94919; https://www.cupahr.org/?p=91273]:
  - It rescinds the 2024 rule and largely restores the 2021 framework: an economic-reality test with two core factors (control, and opportunity for profit or loss), no bright-line test
  - A contractor agreement alone does not decide status
  - Effective 60 days after Federal Register publication (date not confirmed). Until then WHD enforces under its 2025 Field Assistance Bulletin
  - Litigation is possible, and state law (e.g. CA ABC) can still make a worker an employee
- TCPA: the FCC revoke-all rule starts 2027-01-31. FL FTSA: calls 8am–8pm, max 3 per 24h; no autodialer or AI voice to cell phones; no cold texts [acuere/docs/compliance/florida-ledger.md; docs/COLD_CALLING.md]
- CAN-SPAM: postal address and opt-out on every external email; no sends to Canada/EU/UK [acuere/CLAUDE.md]
- 1099/W-9: payouts held until a W-9 is on file; 1099-NEC threshold $2,000 from 2026; CA forced to W-2; 30% tax reserve [acuere/CLAUDE.md]
- EEO footer; pay-range rules by state; ITAR/clearance screening only when the posting requires it; client referrers certify they have no hiring role [acuere/CLAUDE.md]
- Before the first placement: attorney, CPA, GL + E&O insurance, payroll/EOR partner [acuere/docs/NEXT_STEPS.md]

## Changed this week
- E2E backtest now 171/171 PASS (11-16); it was 98/101
- Deploy gate 147/147 scenarios (659 checks); deployed 11-17 (was 135/135 on 11-12)
- 11-16 commits:
  - Held (veto-window) replies to candidates and employers
  - A website form now counts as "writing in" under reply-only
  - Inbox ignores bounces and no-reply senders
  - Interview-stage flip restored
  - Next.js 16.2.12
- Candidate pool 3 → 4; live postings 14,886 → 16,493; matches 122 → 162
- Pitch re-screen kept 25 of 29 (est. fees $1.13M; 11 kept / $514k last week)
- Top employer in market research is now Northrop Grumman (was Merck)
- Pending approvals 31 → 40 (desk: 39 drafts in /admin/review)
- Workers AI: 3 calls, 3 failures in the last 24h (was 18 calls, 0 failures)
- Live footer: "Acuere Talent, LLC" now appears once (was 4 places)
- Setup report: Resend key + send domain is the only service still listed as needed (LinkedIn and LIVE_DB still unset)
- DOL independent-contractor final rule announced 11-19 (two core factors; effective 60 days after FR publication)

## Open questions for Tyler
- 40 approvals are pending and nothing can send until an email provider is set. The setup report now asks only for a Resend key and a send domain. Will you add those (and the mailing address), or should the desk wire Cloudflare Email Service instead?
- The re-screen kept 25 pitches worth an estimated $1.13M, led by director/exec searches at employers outside the four lanes (Google, AstraZeneca, Atomic Machines). Is "director-and-up in any industry" the ideal client you want, or should exec searches also need a lane employer?
- With 4 candidates against ~16,500 postings, what monthly placement target, and what candidate-sourcing target, should the desk track?
- With the DOL's 11-19 final rule restoring the two-core-factor test, do you want the 1099-first default and the classification checks reviewed by counsel before the first contract placement? What target gross margin should contract placements hit?
- The footer still prints "Acuere Talent, LLC", but Sunbiz has no Acuere entity. When will it be filed, and which name should the site use until then?
