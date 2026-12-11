# Google Ads lead-gen checklist

Record the actual setting value as evidence. Pass / Warn / Fail.

## A. Tracking & conversions (check first)
1. Conversion actions: only real lead actions (form submit, qualified call, WhatsApp click if meaningful) set as **Primary**; page views, scrolls, micro-events set as Secondary.
2. No duplicated counting (GA4 import + Google tag counting the same form). Count = "One" for leads.
3. Enhanced conversions for leads enabled and status healthy.
4. Offline conversion import (GCLID/GBRAID or enhanced-conversions-for-leads upload) sends QL/appointment/conversion back from CRM.
5. Conversion values assigned by stage (e.g. QL = higher value than raw lead) when using value-based bidding.
6. Auto-tagging on; GA4 linked; Consent Mode v2 implemented where required.
7. Call tracking: Google forwarding numbers / call conversions with minimum duration set (e.g. 60s).

## B. Campaign settings
8. Bid strategy matches data: Maximize conversions → Target CPA once ~30+ conversions/month; tCPA not set far below actual CPA.
9. Networks: Search campaigns have **Display Network off**; Search Partners reviewed by performance.
10. Location option = **Presence: people in or regularly in** (not "presence or interest").
11. Language and location match the market; radius/locations exclude areas you don't serve.
12. Ad schedule matches when the team can answer calls/leads; bid adjustments by hour reviewed.
13. Auto-applied recommendations reviewed/off for items that change budget, keywords or match types.
14. Campaign budgets: none "Limited by budget" while hitting target CPA; none overspending with poor CPA.

## C. Keywords & queries
15. Search terms report reviewed for last 30–90 days; negatives added (jobs, free, salary, course-material, DIY, competitors if not intended).
16. Shared negative keyword lists applied.
17. Match types: broad match only with Smart Bidding and good conversion data; otherwise phrase/exact.
18. Brand vs non-brand split into separate campaigns; brand CPL not hiding non-brand losses.
19. Quality Score: flag keywords <5 with spend; check expected CTR, ad relevance, landing page experience.
20. Impression share lost to budget vs rank noted for top campaigns.

## D. Ads & assets
21. Each ad group has an RSA with Good/Excellent ad strength and keyword-relevant headlines.
22. Assets: sitelinks, callouts, structured snippets, call asset, lead form asset (where suitable), images.
23. Final URLs go to a focused landing page (not the homepage) with a short form above the fold.

## E. Performance Max / Demand Gen / YouTube
24. PMax: brand exclusions set, search themes added, audience signals from CRM lists, final URL expansion reviewed, placement and search-term insights checked for junk.
25. PMax optimizes for the same Primary lead conversions; not for micro-events.
26. Demand Gen/YouTube judged on QL, not view-through leads alone.

## F. Landing page
27. Mobile PageSpeed score and LCP acceptable; form works on mobile; thank-you page fires conversion.
28. Message match: ad promise = page headline = form offer.

## G. Outcome
29. Cost per QL and cost per conversion per campaign (from offline import or CRM join).
