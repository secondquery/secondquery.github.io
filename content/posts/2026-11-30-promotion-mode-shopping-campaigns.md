---
title: Promotion Mode now covers Shopping campaigns. Plan the sale before you switch it on
description: Google's help page now lists standard Shopping as eligible for Promotion Mode, which lowers target ROAS for a 3 to 14 day sale. What to agree before you use it.
date: 2026-11-30
tags: Shopping, Smart Bidding, Budgets
query: google ads promotion mode shopping campaigns
sources:
  - [About Promotion Mode (Google Ads Help, read 30 November 2026)](https://support.google.com/google-ads/answer/18111661?hl=en)
  - [Google adds Shopping campaigns to Promotion Mode eligibility (Search Engine Journal, 27 November 2026)](https://www.searchenginejournal.com/google-adds-shopping-campaigns-to-promotion-mode-eligibility/599279/)
  - [Promotion mode is here: Google's Ginny Marvin explains what actually changed (PPC Land, June 2026)](https://ppc.land/promotion-mode-is-here-googles-ginny-marvin-explains-what-actually-changed/)
seo_title: Google Ads Promotion Mode Now Covers Shopping | Second Query
---
Google's help page for Promotion Mode now says it supports standard Search, Shopping and Performance Max campaigns. When the beta launched in June, it covered Search and Performance Max only. Search Engine Journal reported the change on 27 November. The page doesn't say when Shopping was added.

If you still run standard Shopping and have a Boxing Day or January sale coming, the timing is handy: that's exactly the kind of short window this was built for.

## What it does

Promotion Mode is for sales lasting 3 to 14 days. You set the dates, choose how far to relax your target ROAS (anywhere from 5% to 90%) and can add an extra daily budget for the window. Google's example: a 500% target with a 20% tolerance bids towards 400% during the sale. Afterwards, the target and budget revert on their own, so nobody has to remember to undo them in January.

It's still an open beta, and it only works on campaigns using target ROAS as a campaign-level strategy. Google's page doesn't list any country restrictions, but with a beta the simplest check is whether the panel appears in your campaign settings.

## How it differs from a seasonality adjustment

This is the first question I'd expect. Google's FAQ draws the line clearly: with a seasonality adjustment, Smart Bidding keeps aiming for your original target. With Promotion Mode, it aims for the lowered one. Google's Ads Liaison, Ginny Marvin, has said seasonality adjustments deal with conversion rate expectations and that the two can run at the same time. PPC Land points out that Google's documentation doesn't explain how they interact when both are on.

So Promotion Mode is a commercial decision, not just a technical one. You're deliberately accepting a lower return for more volume. Google says it isn't recommended where ROAS targets are strict and can't be lowered temporarily. Someone has to agree how much margin the business will give up to shift stock, and that conversation goes better now than on Christmas Eve.

## The small print that catches teams out

The rules on Google's page are tighter than the name suggests:

1. **Campaign-level target ROAS only.** Portfolio bid strategies and shared budgets aren't supported at the moment. If your Shopping campaigns share a portfolio, getting them eligible is a structural change, not a tick box.
2. **No campaigns that have run experiments.** Google says it isn't supported on campaigns that have run prior experiments. Check before planning around last quarter's test campaign.
3. **Lead time.** Build new campaigns at least 48 hours before the promotion. Existing campaigns should run at least one full conversion cycle on a daily budget first.
4. **Exploration comes with it.** Campaigns in a promotion always use Smart Bidding Exploration, and the tolerances stack: 20% from the promotion plus 20% from exploration makes 40% in total.
5. **Hands off during the window.** You can't change the baseline target or daily budget outside Promotion Mode while it's running, and switching bid strategy type turns it off. The start date is fixed once the sale begins, though you can move the end date within the 14 days.
6. **Budget headroom.** If a campaign becomes limited by budget, exploration may stop working. Google also says you won't be billed more than twice your daily budget in a single day.
7. **Settling time.** After a substantial change, Google suggests allowing one to two conversion cycles for bidding to stabilise. I covered why conversion cycles matter more than days in my note on [Smart Bidding learning](/insights/smart-bidding-learning-seven-days/).

## How I'd plan it

Before touching any settings, put the sale on one page: which campaigns are eligible, the tolerance and extra budget for each, the dates, who signs off the lower return and what you'll compare against afterwards. Google suggests using the missed opportunity report to size the extra budget.

Note the ROAS and conversion volume for the four weeks before the sale, so the review afterwards is about the promotion and not a guess. And if the plan only works by pulling campaigns out of a portfolio or rebuilding them, ask whether that's worth it for a fortnight. Sometimes a seasonality adjustment on the structure you already have is the calmer choice.

## The bottom line

Promotion Mode makes a temporary lower target actually temporary, which is more than most manual sale changes manage. The question to settle with leadership this week: how much return are we prepared to give up during the sale, and for how many days?

If you'd like a second opinion on the plan before it goes to the boss, that's what my [sessions for in-house PPC teams](/ppc-teams/) are for.
