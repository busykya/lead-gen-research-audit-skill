# Budget & funnel math

Run all of this in code (pandas). Never estimate in prose.

## Funnel metrics per campaign
- CPL = Spend / Leads
- QL% = QL / Leads; Cost per QL = Spend / QL
- Appointment% = Appointments / QL; Cost per appointment = Spend / Appointments
- Conversion% = Conversions / Appointments (or / Leads); Cost per conversion (CAC) = Spend / Conversions
- ROAS / ROI = (Conversions × average deal value) / Spend

## Working back from target CAC
Target CPL = Target CAC × (Leads→Conversion rate).
Example: CAC target ₹20,000, lead→conversion 4% → max CPL ₹800.

## Budget needed for a goal
Required leads = Target conversions / (Leads→Conversion rate).
Required budget = Required leads × expected CPL. Add 10–20% for testing.

## Learning-threshold check (rules of thumb, verify current platform guidance)
- Meta: ~50 optimization events per ad set per week → minimum weekly ad-set budget ≈ 50 × CPL.
- Google Smart Bidding: tCPA works better with ~30+ conversions/month per campaign.
- Daily budget below ~1× target CPA on any campaign usually starves it.

## Reallocation logic
1. Rank campaigns by Cost per QL (or CAC if available).
2. Flag: spend share > conversion share by 1.5× → cut candidate.
3. Flag: best Cost per QL and "Limited by budget" / lost IS (budget) > 20% → scale candidate (+15–20% per step, not more, to protect learning).
4. Zero QL after spend ≥ 3× target cost per QL → pause candidate.
5. Show before/after budget table and projected leads/QL at current rates (label as projection).

## Pacing
Month-to-date spend / (days elapsed / days in month) vs monthly plan. Flag > ±10%.

## Joining CRM to campaigns
Join key priority: utm_campaign → campaign ID → campaign name (normalized lower-case, trimmed). Report unmatched leads as "unattributed" with count and share.
