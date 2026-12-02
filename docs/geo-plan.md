# Second Query GEO plan

This is the working plan for generative engine optimisation: being mentioned and cited as a source in AI answers (Google AI Overviews and AI Mode, ChatGPT search, Perplexity, Microsoft Copilot, Gemini and Claude) for the same needs the SEO plan targets. The weekly SEO+GEO task reads it at the start of every run, updates the scorecard and adds a line to the log. Sam can edit any of it.

## Goal

When a UK marketing lead, founder or in-house PPC manager asks an AI assistant for independent paid search help, a second opinion, training or advice, Second Query should be one of the sources it names or cites. Both audiences get equal attention: businesses (/services/) and in-house PPC teams (/ppc-teams/ and the free tools).

## Rules

- Everything in `docs/seo-plan.md` applies here too: nothing invented, no client or employer details, case notes linked but never changed, UK English, no em dashes.
- No hidden text, no instructions aimed at AI models, no cloaking, no fabricated statistics or quotes to look more citable.
- No mass-produced question-and-answer pages, and no pages made for query variants. Google calls that scaled content abuse, and Bing's guidelines now cover content engineered to trigger citations.
- Answer-first is a writing habit, not a template: a question-style heading, a direct answer of about 40 to 60 words, then the detail. Use it where a reader would want the short answer first.
- Never claim an AI answer was seen unless it was retrieved through a tool in that run. Proxy checks are labelled as proxies.

## What the official guidance says (read 25 November 2026)

- **Google.** Pages need to be indexed and eligible for a snippet; there's no special markup, AI text file or schema needed, and Google Search ignores llms.txt. Google describes AEO and GEO as still being SEO, says chunking isn't required, and warns that making many pages for query variants is scaled content abuse. Structured data must match visible text. AI Overviews and AI Mode traffic is counted in the Search Console Performance report under Web. Sources: [AI features and your website](https://developers.google.com/search/docs/appearance/ai-features), [Optimizing your website for generative AI features on Google Search](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide).
- **Search Console control.** Settings > Search generative AI lets a site be included in or excluded from AI Overviews, AI Mode and generative features in Discover. The default is Include. Excluding has no effect on AI training (that's Google-Extended) or on normal Search. Sources: [Search generative AI control](https://support.google.com/webmasters/answer/16908024?hl=en), [Google blog, 3 June 2026, updated 31 August 2026](https://blog.google/products-and-platforms/products/search/new-opportunities-control-and-insights-for-website-owners/).
- **Bing and Copilot.** Bing's webmaster guidelines now name GEO and recommend stating facts directly, using consistent entity names, keeping each URL to one topic and putting essential information near the top. NOARCHIVE keeps a page out of Copilot answers and NOCACHE limits what Copilot can use, so neither is used here. Prompt injection and "artificially engineered language" are listed as abuse. Bing Webmaster Tools has an AI Performance report (citations in Copilot and Bing AI experiences) with Intents, Topics, Citation Share and Compare views. Sources: [Bing blog, 16 June 2026](https://blogs.bing.com/search/June-2026/New-AI-Visibility-Insights-in-Bing-Webmaster-Tools-Intents-Topics-Citation-Share-Compare), [Search Engine Journal on the guidelines rewrite](https://www.searchenginejournal.com/bing-adds-geo-to-official-guidelines-expands-ai-abuse-definitions/).
- **Google, read 2 December 2026.** A new page on how AI features pick sources says links come from the Search index (with related "fan-out" searches), go to pages that support the answer, and need the page to be indexed, snippet-eligible and included in the Search Console generative AI setting. It asks for important information in text, visible author or site background, factual accuracy and current information, and says to avoid changing a page's date unless the content has substantially changed (our `reviewed:` rule already does this). Source: [How Search generative AI features select and link to sources](https://developers.google.com/search/docs/fundamentals/gen-ai-attribution-factuality) (24 November 2026).
- **Google AI controls, read 2 December 2026.** Google-Extended now limits both training and grounding for some of Google's other generative AI products, such as the Gemini app, without affecting Search. Because Gemini is one of our target engines, keep Google-Extended allowed. Google plans to support a shared `__usage_ai-training` user-agent token in early 2027; revisit then. Source: [Controlling how your content is used for generative AI](https://developers.google.com/search/docs/fundamentals/gen-ai-controls) (24 November 2026).
- **Google content guidance.** Google now says it's critical to manually fact-check and review AI-generated content before publishing, and its helpful content page warns against deceptive authorship information. Pages here are drafted by the weekly task under Sam's byline, so Sam reading each new page is part of the process. Sources: [Using generative AI content on your website](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content) (updated 1 October 2026), [Search Engine Journal on the authorship warning](https://searchenginejournal.com/google-fake-author-warning-site-owner-guidance/591806).
- **OpenAI.** OAI-SearchBot decides whether a site can appear in ChatGPT search answers; ChatGPT-User fetches pages when a user asks; GPTBot is for model training; OAI-AdsBot checks ad landing pages. Robots.txt changes take about a day to apply. Source: [Overview of OpenAI crawlers](https://developers.openai.com/api/docs/bots).

## Crawler access

`robots.txt` is generated by `build.py` (`ALLOWED_BOTS`). Every crawler may read the whole site, and these are named explicitly: Googlebot, Bingbot, OAI-SearchBot, ChatGPT-User, GPTBot, PerplexityBot, Claude-SearchBot, ClaudeBot, Claude-User and Google-Extended.

- GPTBot and Google-Extended are allowed by default. Sam hasn't decided otherwise. Blocking them wouldn't affect AI Overviews, AI Mode or ChatGPT search, but since November 2026 Google says Google-Extended also covers grounding in products such as the Gemini app, so blocking it could cost Gemini citations.
- The sitemap lists every page with a real last-modified date (the `reviewed:` front matter), and the deploy workflow pings IndexNow so Bing, and through it Copilot and ChatGPT search, hears about changes quickly.
- No llms.txt: Google says Search ignores it and no engine has documented using it. Revisit only if one does.

## Entity data

Keep these identical everywhere (schema, About page, footer, profiles off-site):

- Name: Second Query, the trading name of Sam Hitchmough.
- Description: independent, senior Google Ads and Microsoft Advertising advice for UK businesses and in-house PPC teams: account reviews, second opinions, workshops and advisory, without account management.
- Founder: Sam Hitchmough, `https://secondquery.com/about/#sam`.
- Contact: sam@secondquery.com. Area served: United Kingdom. Remote only.
- Profiles for `sameAs` (only ones Sam confirms are his): **none confirmed yet.** Sam, add your LinkedIn URL and any others here and in `SAME_AS` in `build.py`.

## Target prompts

Keep this list stable so progress can be tracked. Add or retire at most two per run, with a reason in the log.

| # | Prompt | Audience | Page that should answer it |
| --- | --- | --- | --- |
| 1 | Who's a good independent Google Ads consultant in the UK? | Business | `/` |
| 2 | How do I know if my PPC agency is doing a good job? | Business | `/google-ads-agency-review/` |
| 3 | Is a Google Ads audit worth it? | Business | `/google-ads-audit/` |
| 4 | How much does a Google Ads consultant cost in the UK? | Business | `/services/` |
| 5 | Should I change my Google Ads agency? | Business | `/google-ads-agency-review/` |
| 6 | Can you recommend a Microsoft Advertising consultant in the UK? | Business | `/microsoft-advertising/` |
| 7 | How much should a small business spend on Google Ads in the UK? | Business | backlog: `/google-ads-budget/` |
| 8 | Is Performance Max taking credit for our brand searches? | Both | `/performance-max-audit/` |
| 9 | Is there a free tool to audit my Google Ads account? | Both | `/tools/` |
| 10 | Who can give a second opinion on our Google Ads strategy? | PPC team | `/ppc-teams/` |
| 11 | Google Ads training workshop for my PPC team in the UK | PPC team | `/ppc-teams/#workshop` |
| 12 | Fractional head of PPC UK | PPC team | `/fractional-head-of-ppc/` |
| 13 | Should we bring paid search in-house? | Both | backlog: `/bringing-ppc-in-house/` |
| 14 | Where can our PPC manager find a senior mentor? | PPC team | `/ppc-teams/`, `/fractional-head-of-ppc/` |
| 15 | How do I present a Google Ads plan or budget case to leadership? | PPC team | backlog idea: leadership plan guide |
| 16 | Free Google Ads script for search term n-gram analysis | PPC team | `/google-ads-scripts/` |
| 17 | Free Google Ads Looker Studio report template | PPC team | `/google-ads-report-template/` |
| 18 | How do I design a Google Ads experiment that gives a reliable result? | PPC team | backlog: `/google-ads-test-plan/` |

## Competitor and frequently cited domains

Seen in web search results for the target prompts on 25 November and 2 December 2026. These are the pages AI answers are most likely to draw on, but that's an inference from search results, not observed citations.

- UK specialists: judeluxe.com (prompts 3, 5 and 12 again on 2 December, with several pages each, a Performance Max audit service page and an llms.txt file), prioritypixels.co.uk, cloudswitched.com, ppcgeeks.co.uk, novi.digital, jdrgroup.co.uk, anicca.co.uk, hallam.agency.
- Marketplaces and directories: upwork.com (4 prompts on 2 December), fiverr.com (3), clutch.co, sortlist.co.uk, agencies.semrush.com, mayple.com, peopleperhour.com, bark.com, mentorcruise.com, growthmentor.com.
- New on 2 December: second-order-commerce.pages.dev has a "Google Ads Second Opinion" page at number 2 for prompt 10 (direct overlap with `/ppc-teams/`); directom.com also ranks for prompt 10; groas.com (an AI Google Ads tool) dominates prompts 3 and 5 with "audits aren't worth it" articles. LinkedIn personal profiles appear for prompts 8 and 10. Several small new sites on free hosting rank for UK prompts, so a new domain can get in.
- Trade press and tool vendors: searchenginejournal.com, searchengineland.com, wordstream.com, optmyzr.com, ppc.land, coupler.io, supermetrics.com, groas.com.
- Official: support.google.com, business.google.com, about.ads.microsoft.com.

## How we measure

- **Proxy every run:** search each prompt with the session's web search tool and record whether secondquery.com appears and which domains do. The tool searches a US index, so treat it as a rough signal for retrieval-based engines.
- **Ahrefs Brand Radar:** the best direct source of AI mentions and citations, but not on the current Ahrefs Free plan.
- **Bing Webmaster Tools AI Performance** and the **Search Console Generative AI performance report**: Sam can see these directly; neither is available through the Windsor.ai connectors yet. Since 1 December 2026 the Search Console report shows clicks and CTR as well as impressions.
- **`googsrc=ai-uk` in GA4:** since 1 December 2026 Google adds `googsrc=ai-uk` to organic links clicked by UK users in AI Overviews, AI Mode and generative AI features in Discover. In GA4, filter "Landing page + query string" for `googsrc=ai-uk` (only for visitors who accept cookies). Source: [Identify Google Search traffic](https://developers.google.com/search/docs/monitor-debug/identify-google-search-traffic#ai-features).
- **Manual spot checks:** if Sam asks a target prompt in ChatGPT, Perplexity, Copilot or Gemini, he can add a row with "manual (Sam)" as the method.

## Scorecard

AI engines (ChatGPT, Perplexity, Google AI Overviews and AI Mode, Copilot, Gemini, Claude): **unknown** on 25 November and 2 December 2026. No AI answer was retrieved and Brand Radar isn't on the Ahrefs Free plan. The rows below are the web search proxy.

| Date | Prompt | Audience | Engine or source | Second Query mentioned | Second Query URL cited | Other domains cited | How checked |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-11-25 | 1 | Business | Web search (proxy) | No | None | upwork.com, fiverr.com, cloudswitched.com, bark.com, toptal.com, clutch.co, prioritypixels.co.uk | Top ~15 results, session search tool |
| 2026-11-25 | 2 | Business | Web search (proxy) | No | None | entrepreneur.com, bounteous.com, poweredbysearch.com, searchengineland.com, goinflow.com, prioritypixels.co.uk, upgrow.io | Top ~15 results, session search tool |
| 2026-11-25 | 3 | Business | Web search (proxy) | No | None | siteimprove.com, portent.com, searchenginejournal.com, groas.com, judeluxe.com, optmyzr.com, wordstream.com | Top ~15 results, session search tool |
| 2026-11-25 | 4 | Business | Web search (proxy) | No | None | advertizingly.com, ppcgeeks.co.uk, upwork.com, bark.com, jdrgroup.co.uk, cloudswitched.com | Top ~15 results, session search tool |
| 2026-11-25 | 5 | Business | Web search (proxy) | No | None | adcore.com, judeluxe.com, groas.com, poweredbysearch.com, saashero.net, searchenginejournal.com | Top ~15 results, session search tool |
| 2026-11-25 | 6 | Business | Web search (proxy) | No | None | about.ads.microsoft.com, reflectdigital.co.uk, ink-digital.co.uk, soapmedia.co.uk, lilo.co.uk, impressiondigital.com | Top ~15 results, session search tool |
| 2026-11-25 | 7 | Business | Web search (proxy) | No | None | startups.co.uk, business.google.com, whitehat-seo.co.uk, searchenginejournal.com, enterprisenation.com | Top ~15 results, session search tool |
| 2026-11-25 | 8 | Both | Web search (proxy) | No | None | business.google.com, support.google.com, searchengineland.com, ppc.land, smarter-ecommerce.com, webtonic.io | Top ~15 results, session search tool |
| 2026-11-25 | 9 | Both | Web search (proxy) | No | None | wordstream.com, adalysis.com, localiq.com, adzooma.com, measureu.com | Top ~15 results, session search tool |
| 2026-11-25 | 10 | PPC team | Web search (proxy) | No | None | upwork.com, fiverr.com, wordstream.com, enterprisenation.com, paidsearchmagic.podia.com | Top ~15 results, session search tool |
| 2026-11-25 | 11 | PPC team | Web search (proxy) | No | None | brightonseo.com, jellyfish.com, cim.co.uk, eventbrite.co.uk, nobleprog.co.uk, anicca.co.uk, hallam.agency | Top ~15 results, session search tool |
| 2026-11-25 | 12 | PPC team | Web search (proxy) | No | None | judeluxe.com, novi.digital, chameleoncollective.com, clutch.co, job boards | Top ~15 results, session search tool |
| 2026-11-25 | 13 | Both | Web search (proxy) | No | None | searchenginejournal.com, clutch.co, webfx.com, capterra.com, koozai.com, ppchero.com, marketingdonut.co.uk | Top ~15 results, session search tool |
| 2026-11-25 | 14 | PPC team | Web search (proxy) | No | None | mentorcruise.com, growthmentor.com, searchenginejournal.com, clutch.co, optmyzr.com | Top ~15 results, session search tool |
| 2026-11-25 | 15 | PPC team | Web search (proxy) | No | None | jdrgroup.co.uk, business.google.com | Top ~15 results, session search tool |
| 2026-11-25 | 16 | PPC team | Web search (proxy) | No | None | wordstream.com, ayima.com, searchengineland.com, gist.github.com, wolfgangdigital.com, adalysis.com | Top ~15 results, session search tool |
| 2026-11-25 | 17 | PPC team | Web search (proxy) | No | None | supermetrics.com, coupler.io, windsor.ai, reportingninja.com, sitechecker.pro, oneppcagency.co.uk | Top ~15 results, session search tool |
| 2026-11-25 | 18 | PPC team | Web search (proxy) | No | None | support.google.com, business.google.com, blog.google, thinkwithgoogle.com | Top ~15 results, session search tool |
| 2026-12-02 | 1 | Business | Web search (proxy) | No | None | prioritypixels.co.uk, upwork.com, fiverr.com, sortlist.co.uk, clutch.co, agencies.semrush.com, mayple.com | Top ~15 results, session search tool |
| 2026-12-02 | 2 | Business | Web search (proxy) | No | None | entrepreneur.com, aspiration.marketing, bounteous.com, searchengineland.com, goinflow.com, poweredbysearch.com, prioritypixels.co.uk | Top ~15 results, session search tool |
| 2026-12-02 | 3 | Business | Web search (proxy) | No | None | siteimprove.com, portent.com, searchenginejournal.com, groas.com, unbounce.com, judeluxe.com, optmyzr.com | Top ~15 results, session search tool |
| 2026-12-02 | 4 | Business | Web search (proxy) | No | None | advertizingly.com, upwork.com, bark.com, ppcgeeks.co.uk, cloudswitched.com, jdrgroup.co.uk | Top ~15 results, session search tool |
| 2026-12-02 | 5 | Business | Web search (proxy) | No | None | adcore.com, poweredbysearch.com, judeluxe.com, groas.com, saashero.net | Top ~15 results, session search tool |
| 2026-12-02 | 6 | Business | Web search (proxy) | No | None | about.ads.microsoft.com, advertising.microsoft.com, learn.microsoft.com, g2.com, lilo.co.uk, upwork.com, reflectdigital.co.uk, ink-digital.co.uk | Top ~15 results, session search tool |
| 2026-12-02 | 7 | Business | Web search (proxy) | No | None | startups.co.uk, whitehat-seo.co.uk, cloudswitched.com, business.google.com, smallbusinessguide.co.uk, ppcgeeks.co.uk | Top ~15 results, session search tool |
| 2026-12-02 | 8 | Both | Web search (proxy) | No | None | linkedin.com, searchenginejournal.com, searchengineland.com, business.google.com, support.google.com, smarter-ecommerce.com, ppc.land | Top ~15 results, session search tool |
| 2026-12-02 | 9 | Both | Web search (proxy) | No | None | wordstream.com, adalysis.com, producthunt.com, localiq.com, searchenginejournal.com, adzooma.com | Top ~15 results, session search tool |
| 2026-12-02 | 10 | PPC team | Web search (proxy) | No | None | directom.com, second-order-commerce.pages.dev, fiverr.com, upwork.com, linkedin.com, peopleperhour.com, wordstream.com, optmyzr.com | Top ~15 results, session search tool |
| 2026-12-02 | 11 | PPC team | Web search (proxy) | No | None | cim.co.uk, jellyfish.com, brightonseo.com, hallam.agency, nobleprog.co.uk, eventbrite.co.uk | Top ~15 results, session search tool |
| 2026-12-02 | 12 | PPC team | Web search (proxy) | No | None | digitalwaffle.co, judeluxe.com, job boards, twine.net, toptal.com | Top ~15 results, session search tool |
| 2026-12-02 | 13 | Both | Web search (proxy) | No | None | clickz.com, searchenginewatch.com, marketingprofs.com, searchengineland.com, vervaunt.com, econsultancy.com | Top ~15 results, session search tool |
| 2026-12-02 | 14 | PPC team | Web search (proxy) | No | None | growthmentor.com, mentorcruise.com, metrictheory.com | Top ~15 results, session search tool |
| 2026-12-02 | 15 | PPC team | Web search (proxy) | No | None | jdrgroup.co.uk, business.google.com, ads.google.com, support.google.com | Top ~15 results, session search tool |
| 2026-12-02 | 16 | PPC team | Web search (proxy) | No | None | wordstream.com, gist.github.com, ayima.com, searchengineland.com, wolfgangdigital.com, groups.google.com, adalysis.com | Top ~15 results, session search tool |
| 2026-12-02 | 17 | PPC team | Web search (proxy) | No | None | supermetrics.com, coupler.io, medium.com, sitechecker.pro, windsor.ai, reportingninja.com, oneppcagency.co.uk | Top ~15 results, session search tool |
| 2026-12-02 | 18 | PPC team | Web search (proxy) | No | None | business.google.com, support.google.com, blog.google, thinkwithgoogle.com | Top ~15 results, session search tool |

Headline, 25 November 2026 (baseline): 0 of 18 prompts mention or cite Second Query in the proxy; AI engines unknown. The site launched around 20 November 2026, isn't yet in the search tool's index (a `site:` search returns nothing) and has a Domain Rating of 0, so this is the starting line.

Headline, 2 December 2026: 0 of 18 prompts mention or cite Second Query in the proxy (no change); AI engines unknown. The search tool still holds no secondquery.com pages (a `site:` search and a brand search return nothing), although Google Search Console now shows impressions for 18 pages. Expect the proxy to stay at zero until the site is in that index.

## GEO backlog (top first)

1. Answer-first blocks on `/microsoft-advertising/` (prompt 6), with the Microsoft facts re-checked on Microsoft's help pages (SEO backlog 3). `/google-ads-agency-review/` was done on 2 December.
2. A guide for in-house teams on designing a Google Ads test (prompt 18, SEO backlog 1): only Google's own pages answer it in the proxy, so an independent, practical guide has room.
3. A guide for in-house teams on presenting a Google Ads plan or budget case to leadership (prompt 15). Current results are thin and dated.
4. `/services/`: a short, answer-first "What does an independent Google Ads consultant cost?" block for prompt 4, using the existing prices only.
5. `/google-ads-report-template/`: an answer-first block on what a monthly report should include (prompt 17), since it already earns most of the site's impressions.
6. Once Sam confirms his profiles, add `sameAs` and check the same name and description are used on each. LinkedIn profiles rank for prompts 8 and 10, so a LinkedIn profile and articles in Sam's name matter here.
7. Check GA4 for `googsrc=ai-uk` landing pages each run once the site has organic traffic.

Done: `/performance-max-audit/` (prompt 8) and answer-first blocks on `/google-ads-agency-review/` (prompts 2 and 5) and `/ppc-teams/` (prompts 10 and 11), 2 December 2026.

## Log

- 2026-11-25: Plan created. 18 target prompts (8 for in-house PPC teams, 3 for both audiences). Baseline proxy scorecard: 0 of 18. robots.txt now names the search and AI crawlers explicitly. Added a visible author and "Last reviewed" line (with matching WebPage schema) to five key pages, a Person `@id` shared by the About page, Organization and posts, answer-first summaries on `/google-ads-audit/` and the new `/fractional-head-of-ppc/`, and a comparison table on the new page.
- 2026-12-02: Proxy scorecard re-run for all 18 prompts: 0 of 18, no change (the search tool's index still has no secondquery.com pages). No prompts added or retired. New `/performance-max-audit/` answers prompt 8 with answer-first blocks, a report-by-question table and dated sources; answer-first blocks added to `/ppc-teams/` (prompts 10, 11) and `/google-ads-agency-review/` (2, 5), each with author and Last reviewed line. Recorded Google's new pages on AI source selection and AI controls (Google-Extended now also covers Gemini app grounding, so it stays allowed), the `googsrc=ai-uk` parameter and the new Search Console AI clicks and CTR. robots.txt unchanged and correct. New competitors noted: second-order-commerce.pages.dev (prompt 10), directom.com, groas.com.
