---
name: lead-gen-research-audit
description: Lead-generation market research and paid-ads audit. Researches the market and competitors with free tools, then audits existing Meta, Google, LinkedIn and other ad campaigns for lead-gen objective fit, settings, tracking, budget and funnel outcome (leads, qualified leads, appointments, conversions). Use when the user says "audit my campaigns", "why is CPL high", "research my competitors' ads", "check my Meta lead settings", "is my Google Ads setup right for leads", "market research for lead gen", or "full lead-gen audit".
---

# Lead-Gen Research & Ad Audit

A 6-phase workflow a senior performance marketer would run before touching a lead-gen budget.
Run all phases for a "full audit", or jump to one phase when the user asks for just that.

**Ground rules**
- Read-only by default. Never change a live campaign, budget or bid without an explicit "yes" for that specific change.
- Never invent a number. Every metric comes from a connector, an export (CSV/XLSX/screenshot) or the user. Mark estimates as estimates.
- Judge campaigns on business outcome (qualified lead, appointment, sale/admission), not on raw leads or CTR alone.
- Default currency INR and time zone IST unless the user says otherwise.
- Cite every external fact (competitor ad, benchmark, policy) with its source link.

## Phase 0 — Intake (ask once, in one message)

Collect, or infer from files the user shared:
1. Business, offer, locations served, average deal value (or fee/ticket size).
2. Funnel stages they track, e.g. Raw lead → Qualified lead (QL) → Appointment → Walk-in/Visit → Conversion.
3. Target CPL / cost per QL / cost per conversion, and monthly budget by platform.
4. Platforms in use (Meta, Google, LinkedIn, Microsoft, YouTube, others) and how data reaches Claude: connector/MCP, CSV export, or screenshots.
5. 3–5 known competitors (or "find them for me").
6. Date range to audit (default: last 90 days vs previous 90).

If the user is not around to answer, use the defaults above and state the assumptions at the top of the report.

## Phase 1 — Market understanding

Goal: size demand, seasonality and buyer language. Use the free tools in `references/free-tools.md`.
- Demand & seasonality: Google Trends (5-year view, region filter), Keyword Planner volumes/CPC ranges.
- Buyer questions & pain points: Google "People also ask", AnswerThePublic (free tier), Reddit/Quora, review sites, YouTube comments.
- Audience size: Meta Ads Manager audience estimate, LinkedIn Campaign Manager forecast.
- Output a **Market Snapshot**: demand trend, peak months, top 20 high-intent keywords with CPC range, top 10 buyer questions, audience sizes.

## Phase 2 — Competition research

For each competitor:
- **Ads they run now**: Meta Ad Library (all ads, active duration — ads running 30+ days are usually winners), Google Ads Transparency Center, LinkedIn Ad Library.
- **Offer & hook**: headline, offer (free consultation, discount, scholarship, demo), CTA, form type (instant form vs landing page).
- **Landing page**: speed (PageSpeed Insights), form length, trust signals, WhatsApp/call options.
- **Search footprint**: Ubersuggest / Semrush free queries / Similarweb free for traffic and paid keyword hints.
- Output a **Competitor Matrix** table and a list of **gaps to exploit** (offers, angles, keywords, placements nobody owns).

If a Semrush, Facebook (Ad Library) or similar connector is available, prefer it over manual browsing.

## Phase 3 — Toolkit plan

Recommend only free/free-tier tools that fit the gaps found, from `references/free-tools.md`. Give each: what it answers, the exact report/view to open, time needed.

## Phase 4 — Campaign settings & configuration audit

Pull account structure and settings via connector (Facebook/Meta MCP, Google Ads MCP, Adplane, etc.) or ask for exports. Then run the checklists:
- Meta: `references/meta-lead-checklist.md`
- Google: `references/google-lead-checklist.md`
- LinkedIn, Microsoft, YouTube, others: `references/other-platforms-checklist.md`

Score each check **Pass / Warn / Fail** with the evidence (setting value seen). Tracking and conversion setup is checked first — if conversion signals are wrong, every performance number after it is suspect.

## Phase 5 — Performance, outcome & budget audit

Use `references/budget-funnel-math.md`.
1. Build a per-campaign table: Spend, Impressions, CTR, Leads, CPL, QL, QL%, Cost/QL, Appointments, Conversions, Cost/Conversion, trend vs previous period.
2. If CRM data exists (CSV of leads with source/campaign/status), join it to campaigns by UTM/campaign name and compute lead quality per campaign. Lead quality beats CPL.
3. Budget checks: pacing vs plan, spend share vs conversion share, campaigns starved below learning thresholds, campaigns limited by budget that convert well, money spent on campaigns with zero QL.
4. Wasted-spend list: search terms, placements, audiences, ads with spend and no QL.
5. Do the arithmetic in code (Python/pandas), never by eye.

## Phase 6 — Report & action plan

Use `templates/audit-report-template.md`. Deliver:
- Executive summary (5 lines): health score, top 3 problems, rupee impact.
- Scorecard by platform (Pass/Warn/Fail counts).
- Findings with evidence → fix → expected impact → effort.
- 30-day action plan: Week 1 fixes tracking & settings, Week 2 budget reallocation, Weeks 3–4 tests (creative, offer, landing page).
- Budget reallocation proposal with numbers.

Prefer a shareable doc or sheet for the report; keep raw data in a CSV next to it.

## Health score (0–100)

| Area | Weight |
|---|---|
| Tracking & conversion setup | 25 |
| Objective / bidding fit for leads | 15 |
| Targeting & structure | 15 |
| Budget efficiency & pacing | 15 |
| Lead quality & funnel outcome | 20 |
| Creative, offer & landing page | 10 |

Pass = full points, Warn = half, Fail = 0, per check within each area. A: 85+, B: 70–84, C: 55–69, D: below 55.
