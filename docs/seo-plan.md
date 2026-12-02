# Second Query SEO plan

This is the working plan for organic search. The weekly SEO task reads it at the start of every run, works through it, and adds a line to the log at the bottom. Sam can edit any of it.

## Goal

Rank as high as possible in Google and Bing (UK) for generic searches by two audiences, and turn that traffic into briefs: UK businesses looking for independent Google Ads and Microsoft Advertising help, and in-house PPC teams looking for a senior second opinion, training or ongoing advice. Give both audiences real attention; until now most pages have served businesses, so favour PPC-team pages where the demand is there. Pages win by being the most useful, specific and trustworthy answer, not by repeating keywords.

## Rules

- Every page must be genuinely useful on its own and clearly different from every other page. No doorway pages, no near-duplicate city or industry pages, no keyword stuffing, no hidden text.
- Never invent anything: no testimonials, reviews, ratings, client names, logos, results, statistics, awards, certifications or years of experience that Sam hasn't confirmed. No `AggregateRating` or `Review` schema.
- Never mention or hint at Sam's employer, its clients or any account he works on.
- `/case-notes/` holds three anonymised case notes from Sam's earlier agency roles, approved by Sam on 21 November 2026: sector descriptions, Sam's role, percentages and the periods compared, never client names, logos or amounts. Link to them where they genuinely help, but don't add new case notes, change their figures or make them more identifiable.
- Facts about Google Ads or Microsoft Advertising must come from a source read in that run, ideally official help pages. Paraphrase; at most one quote under 15 words per source.
- Don't change prices, service terms, the Account X-ray logic or the games. The monthly best-practice task owns the X-ray rules.
- UK English, plain and direct, no em dashes. Match the voice of the existing pages.
- One primary query per page (see the map). If a new page would compete with an existing one, improve the existing page instead.
- No link buying, link exchanges or automated outreach. Off-site ideas go to Sam as suggestions.
- When a page changes, set `reviewed:` in its front matter to that day's date. It drives the sitemap `lastmod` and, on pages that include `{{byline}}`, the visible author and "Last reviewed" line. Don't bump it without a real check or change.
- GEO work (AI answers and citations) is planned in `docs/geo-plan.md`; its rules apply alongside these.

## Keyword map

| Page | Primary query | Supporting queries |
| --- | --- | --- |
| `/` | independent google ads consultant uk | google ads consultant, google ads expert uk, ppc consultant uk |
| `/services/` | google ads consultancy services and prices | ppc consultancy, google ads consultant cost |
| `/google-ads-audit/` | google ads audit | ppc audit uk, google ads account audit, independent google ads audit |
| `/performance-max-audit/` | performance max audit | is performance max taking credit for brand, performance max search terms, performance max brand exclusions, performance max uplift experiment |
| `/google-ads-agency-review/` | is my google ads agency doing a good job | google ads agency review, how to evaluate a ppc agency |
| `/ppc-teams/` | google ads consultant for in-house teams | ppc second opinion, google ads training for teams, ppc mentor |
| `/fractional-head-of-ppc/` | fractional head of ppc | fractional ppc director uk, part-time head of paid search, interim head of ppc |
| `/microsoft-advertising/` | microsoft ads consultant uk | bing ads consultant, microsoft advertising audit |
| `/sample-decision-review/` | google ads review example | ppc audit report example |
| `/case-notes/` | google ads case study | ppc case study uk |
| `/tools/` | free google ads audit tool | google ads account checker, google ads health check |
| `/google-ads-report-template/` | google ads looker studio template | google ads data studio template, ppc report template, google ads monthly report template |
| `/approach/` | how an independent google ads review works | |
| `/about/` | sam hitchmough | second query |
| `/insights/` | google ads news uk | google ads updates |

## Backlog (top first)

Build one per run, or substantially improve an existing page if that's the better use of the run.

1. `/google-ads-test-plan/` - google ads testing framework; google ads experiment plan. For in-house teams, with a copyable test-plan template (linkable asset) and a link to the Strategy second opinion. GEO prompt 18 returns only Google's own pages in the 2026-12-02 proxy check, so there's a gap for a practical, independent guide. Re-read Experiments FAQs and the Uplift and optimisation experiment pages that day.
2. `/bringing-ppc-in-house/` - bringing ppc in-house; in-house vs agency google ads. A practical guide with a checklist. Serves both audiences. GEO prompt 13 results are mostly old trade articles (2026-12-02 proxy).
3. Improve `/microsoft-advertising/` rather than building a separate consultant page: microsoft advertising consultant uk; bing ads consultant. It's the closest non-brand page to page one in Google (average position 17.5, 4 impressions, GSC 4 Nov to 2 Dec 2026). Add answer-first blocks (GEO prompt 6) and re-check facts on Microsoft's help pages.
4. `/google-ads-plan-for-leadership/` - how to present a google ads plan or budget case to leadership. For in-house teams; the current results are thin and dated (2026-11-25 research; prompt 15 proxy on 2026-12-02 shows only jdrgroup.co.uk and Google's own pages). Ties to the Strategy second opinion and GEO prompt 15.
5. Improve `/google-ads-report-template/` for the queries it already appears for: google ads report template, google ads looker studio template (70 impressions at positions 70 to 90, mostly outside the UK, GSC 4 Nov to 2 Dec 2026). Add an answer-first "What should a monthly Google Ads report include?" block and a short note on adapting it for a leadership audience. PPC-team audience.
6. `/google-ads-for-small-business/` - google ads help for small business uk. Ties to the £295 consultation and Focused Review.
7. `/should-you-bid-on-your-brand/` - should I bid on my own brand name in google ads. Include a small interactive estimate. Link to `/performance-max-audit/` for brand exclusions.
8. `/google-ads-budget/` - how much should I spend on google ads; where should extra budget go.
9. `/ppc-agency-pitch/` - how to run a ppc agency pitch; ppc agency rfp questions. A shareable question list (linkable asset).
10. `/smart-bidding-learning-period/` - google ads learning period; how long does smart bidding take to learn. Link the learning clock.
11. Insights post idea: Dynamic Search Ads campaigns are upgraded to AI Max automatically from February 2027 (Google Ads Help, read 2026-11-25). What in-house teams should test before then.

Add new ideas to the end when research shows real demand and a gap in what currently ranks.

Built: `/fractional-head-of-ppc/` (2026-11-25), `/performance-max-audit/` (2026-12-02).

## Off-site ideas for Sam (he decides and acts)

- LinkedIn: share each Insights post in his own words.
- Pitch short expert comments or guest pieces to UK marketing and PPC titles.
- Podcasts and webinars on paid search for UK marketing leaders.
- A profile on relevant consultant directories where listing is free and honest. Clutch appears for several target prompts; Sortlist and the Semrush agency directory also appear for prompt 1 (2026-12-02).
- Answer in-house PPC questions on Reddit (r/PPC) or LinkedIn in his own name, within each community's self-promotion rules.

## Log

- 2026-11-21: Foundations set up: search-friendly titles and descriptions, Organisation, WebSite, Breadcrumb, FAQ, Person and BlogPosting structured data, share image, IndexNow pings to Bing after each deploy, cookie-free Cloudflare analytics. New pages: `/google-ads-audit/` and `/google-ads-agency-review/`.
- 2026-11-21: Plan widened to in-house PPC teams (goal, keyword map and backlog). New pages added outside the weekly task: `/sample-decision-review/` (illustrative), `/case-notes/` (anonymised, approved by Sam) and `/microsoft-advertising/`.
- 2026-11-22: `/google-ads-report-template/` built (free Data Studio template: weekly pulse + leadership summary). Staged: goes live, with its footer link, once Sam approves sharing the report and `REPORT_TEMPLATE` in build.py is set.
- 2026-11-25: Built `/fractional-head-of-ppc/` (for in-house teams; the UK results are mostly job ads and three thin provider pages) with an answer-first definition, a four-way comparison table, set-up steps from Google Ads Help and GOV.UK, and PAA. Linked it from `/ppc-teams/`, the homepage FAQ and the footer. Answer-first "What is" and "Is it worth it" blocks on `/google-ads-audit/`. Author and "Last reviewed" line on five pages. Sitemap `lastmod` now comes from a `reviewed:` date instead of the build date. Dated update on the AI Max post (new search terms and ad combinations view; DSA upgrades to AI Max from February 2027). Data: GSC 13 impressions and 0 clicks in the site's first days, Bing none yet, Ahrefs on the Free plan (DR 0).
- 2026-12-02: Built `/performance-max-audit/` (both audiences; GEO prompt 8): answer-first definition and brand answer, six checks, a report-by-question table, an Uplift experiment section and PAA, all facts from Google Ads Help read that day. Linked from `/google-ads-audit/`, `/services/`, `/ppc-teams/`, `/google-ads-agency-review/`, the AI Mode post and the footer. Answer-first blocks on `/ppc-teams/` (prompts 10 and 11) and `/google-ads-agency-review/` (prompts 2 and 5). Dated update on the AI Mode post (UK still not listed). Link-only edits didn't bump `reviewed:`. Technical check clean. Data: GSC about 170 impressions (up from 13 last week), 0 clicks, 4 Nov to 2 Dec, most for the report template (70, mostly outside the UK) and the AI Mode post (24); Bing none; Ahrefs Free (Keywords Explorer, SERP overview and Brand Radar not on the plan; DR 0). Backlog reordered towards in-house team gaps.
