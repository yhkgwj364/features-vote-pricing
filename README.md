# features.vote free trial: How long is it, do you need a credit card, and is the $9 Lite plan enough after day 14?

features.vote gives you a 14-day free trial on both of its plans, and it doesn't ask for a credit card to start. There is no free plan. On day 15 you're down to two choices, Lite at **$9/month** or Growth at **$29/month**, both in USD, or you walk away and keep the 14 days for what they were worth. Those terms appear in the same wording on the pricing page and in two independent write-ups checked in September and October 2026, so there's no ambiguity to untangle.

What's worth untangling is everything around that answer: where the $9 tier actually stops, what a year costs on each plan, and a trap that catches people searching this exact term. At least four unrelated products are called some version of Featurevote, and one of them sells $9 and $29 plans *with* a real free tier. Land on the wrong one and you'll spend a week believing features.vote has a free plan. It doesn't.

> **Pick in ten seconds**
> - One project, a public board and a roadmap, no changelog: **Lite, $9/mo or $90/yr**
> - You need a changelog, private boards, a custom domain, or the "Powered by" badge gone: **Growth, $29/mo or $290/yr**. Lite can't do any of these at any volume.
> - Either way: 14 days free, no card, unlimited votes and voters.
>
> 👉 [Start the 14-day trial and choose Lite or Growth](https://features.vote?via=productvotes)

## All features.vote plans: what $9 and $29 buy

| Plan | Price (USD) | Projects | What it includes | Start |
| --- | --- | --- | --- | --- |
| **Lite** | $9/mo, or $90/yr (two months free) | 1 | Public voting board, public roadmap, email notifications, moderation tools, basic customization, no interaction limit | [Start Lite at $9/mo](https://features.vote?via=productvotes) |
| **Growth** | $29/mo, or $290/yr (two months free) | Unlimited | Everything in Lite plus: public changelog, private boards, custom domain, analytics, unlimited comments, user segmentation, hide "Powered by", team management, priority support | [Start Growth at $29/mo](https://features.vote?via=productvotes) |

The trial is a trial, not a plan: 14 days on either tier, no credit card, and when it's over the price is $9 or $29 depending on which one you were on.

Two things in that table tend to get misread. "No interaction limit" on Lite means votes, voters and tracked users don't move the bill, which the pricing FAQ states outright. What Lite limits is projects: one. And Lite does list email notifications, so the automatic "your request shipped" email isn't locked behind Growth. The public changelog *page* is.

## Where the line between $9 and $29 actually sits

Lite is a board and a roadmap. Growth is a board, a roadmap, a changelog, private boards, a custom domain, analytics, unlimited comments, segmentation, team management and no vendor badge. Four of those cause almost all of the upgrades:

**The changelog.** A board collects requests and a roadmap shows what's planned. A changelog shows what shipped, with the ability to announce it. features.vote treats that as a Growth feature, so if "close the loop with users" is the reason you're buying a voting tool, the $9 tier doesn't finish the job.

**Private boards.** Public boards are the default and the point. A private board is for feedback you don't want indexed or visible to everyone, and it's Growth only.

**A custom domain.** On Lite your board lives on a features.vote address. If it's going to sit at feedback.yourdomain.com, that's $29.

**The "Powered by" badge.** Hiding it is Growth only. For a side project this doesn't matter; for a product page with your own branding on it, it usually does.

The pattern is consistent: Lite is for collecting demand, Growth is for running the whole feedback loop in public with your own name on it. If your plan is a single "what should we build next" page, Lite covers it and the one-project cap is the only wall you'll hit. If you already know you want the changelog and a branded domain, don't spend 14 days on Lite and migrate afterwards.

👉 [Open a Growth trial if the changelog or custom domain is on your list](https://features.vote?via=productvotes)

## What the first year and the second year cost

Monthly billing adds up faster than the sticker suggests. Lite at $9/month is $108 over a year; paying yearly is $90, which saves $18. Growth at $29/month is $348 over a year; yearly is $290, which saves $58. That's the "two months free" claim in practice.

The pricing page lists one rate per plan rather than a discounted first year, so $90 or $290 is what you budget for year two as well, not a teaser that resets. And because votes, voters and tracked users don't affect pricing, growth on the board side doesn't change the number. The only step up is Lite to Growth.

Two extra costs to know about before you decide the total. features.vote sells a one-time setup service starting at $99 for people who don't want to touch the embed themselves, arranged by email with their support team. It's optional, and the embed itself is a snippet you paste into your site. There's no lifetime option and no per-seat math on either plan.

👉 [Take Lite on yearly billing at $90 instead of $108](https://features.vote?via=productvotes)

## What you're getting for the money

The differentiator is how little friction sits between a user and a vote. Voters click once, with no signup, no email and no SSO. If you've run a feedback board where voting required an account, you know the drop-off that removes.

Delivery is broader than a web page. The board embeds on websites, mobile apps, Shopify stores and other surfaces. For Apple apps there's a native SwiftUI SDK covering iOS 16+, iPadOS and macOS, with zero dependencies and no WebView; the setup is three lines (`import FeaturesVote`, `FeaturesVote.configure(apiKey)`, `VotingBoardView()`). There's also a first-party MCP server with 32 tools, so Claude or Cursor can sort feedback, draft changelog entries and update the roadmap from a prompt. None of that changes the price.

## The lookalike problem: four products, near-identical names

This is where searches for "features.vote free trial" go wrong most often. Several unrelated products sit under the Featurevote name, and their pricing overlaps just enough to confuse anyone skimming. Here's how to tell which one you're on, by what each one sells:

| Product | Free plan? | Paid entry point | How to tell it apart |
| --- | --- | --- | --- |
| **features.vote** (this article) | No. 14-day trial, no card | Lite $9/mo or $90/yr; Growth $29/mo or $290/yr | Native SwiftUI SDK for iOS/iPadOS/macOS, MCP server with 32 tools, changelog only on the $29 tier |
| A different "Featurevote" | Yes, a real free plan: unlimited requests, votes and voters, email to 50 people, badge shown | Growth $9/mo billed yearly ($108) or $12 monthly; Pro $29/mo yearly ($348) or $35 monthly; lifetime $239 once | Its free tier is permanent, not a trial; custom domain only on the $29-equivalent Pro plan |
| Another "FeatureVote" | Yes: one board, simple upvotes only, voter emails behind the paywall | Pro $15/month | Flat $15 Pro with unlimited boards, custom branding, embeddable widget, 30-day money-back guarantee |
| A third "FeatureVote" | Yes: one public portal, unlimited feedback and voters, roadmap | Starter $39/mo; Growth $99/mo; Team on request | Paid tiers start at $39, and prices exclude VAT added at checkout |

The dangerous pair is rows one and two. Both quote $9 and $29. Only one has a free plan. If a page quoting $9 and $29 offers you a permanent free tier, you're not on features.vote. Check the domain in the address bar character by character before you enter anything, and if the checkout mentions a lifetime option or a $15 Pro plan, you've drifted.

There's a second order of confusion worth flagging: the free-tier claims floating around some software directories (one lists a free plan with a 15 active-request cap) don't belong to features.vote at all, and the official pricing page contradicts them. features.vote has two paid plans and a 14-day trial.

## Who shouldn't start the trial

**You need to spend $0 while the product finds its footing.** Then features.vote is the wrong tool today, because 14 days is all it gives you. WishKit is the most direct alternative with an actual free plan: one project, no credit card. Its Premium tier is a flat $15/month, or $12.50/month billed yearly, with two projects and a native SwiftUI SDK across iOS, macOS, visionOS, watchOS and tvOS. Different product, different trade-off, but it's a real $0 starting point.

**You want to pay once.** features.vote is subscription-only, monthly or yearly. The Featurevote with the lifetime option charges $239 one time, though its custom domain sits on the higher tier.

**You need a changelog at the entry price.** At $9 you get a board and a roadmap, not a changelog. If a public "what shipped" feed is non-negotiable and $9 is your ceiling, features.vote won't fit; if you can stretch to $29, Growth covers it along with everything else.

## Before you start the 14 days

Use the trial to answer one question: does zero-signup voting actually get votes out of *your* users? That's the whole premise of the product, and 14 days with a link in front of real traffic gives you a rate you can compare against whatever you're using now. Test on the tier you expect to buy, not the cheapest one, so the changelog and domain are covered while it's free.

Two things to confirm with support rather than assume: what happens to your board and its votes if you don't subscribe after day 14, and how cancellation works. The pricing page and FAQ cover the trial length and the no-card policy but don't spell out either point, and there's no refund term published on the page. If board data continuity matters to you, ask before you put a real audience on it, not on day 13.

If the board fits and you only need collection and a roadmap, Lite at $9 is the cheapest legitimate way in and yearly billing drops it to $90. If you want the full loop with your own domain and no vendor badge, budget $290 a year for Growth and skip the intermediate step.

👉 [Start your 14-day features.vote trial, no credit card required](https://features.vote?via=productvotes)
