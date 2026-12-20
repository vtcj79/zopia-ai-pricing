# Zopia AI Pricing: What 50 Free Credits Cover, What Pro/Team/Enterprise Cost, and How Credits Are Actually Charged (Full Plan Table)

Zopia AI pricing starts free: the site advertises **50 credits on signup, no credit card, instant access**. Past that, the numbers get harder to find. Zopia's Terms of Service list four tiers — Free, Pro, Team and Enterprise — but state no dollar amounts, and as of mid-November 2026 the public `/pricing` address returned a 404 while the Pricing link on the homepage was an anchor that displayed no prices.

So this page does two things. It lays out everything Zopia does publish about billing — the tier names, the payment terms, the refund rule, the 30-day deletion clause — and it explains how credits actually get spent, using a third-party test from 28 November 2026 that recorded real charges across five generation jobs. Where a number is not published, it says so instead of guessing.

## Quick answer before you read the rest

> **Test the product first.** The 50 sign-up credits cost nothing and need no card, which is enough to run a handful of short generations and see whether the canvas and model list suit you.
> **Pay only after that.** Paid tiers exist (Pro, Team, Enterprise), billed monthly or annually in advance, taxes extra, and **all fees are non-refundable except as required by law**. Current plan prices are shown inside the product, not in the public terms.
> **Budget from usage history, not the Generate button.** The estimate on the button can disagree with what the usage log records.

👉 [Start with the 50 free credits and check the live plan prices](https://zopia.ai/affiliate?aff=r6ZsoyWB)

## Zopia's plans: what each tier is listed as, and what it costs

The table below reproduces the only plan information Zopia publishes in its terms. The "Price" column is deliberately empty of figures because none are published; anyone quoting you a Zopia Pro or Team price from a blog post is making it up.

| Plan | What Zopia's terms say it includes | Listed price | Billing cycle | Entry point |
| --- | --- | --- | --- | --- |
| **Free** | Limited AI generations per month, basic templates and features, standard-resolution exports, community support; plus 50 credits on signup, no credit card | No paid price; 50 credits granted at signup | Monthly allowance | [Create a free account](https://zopia.ai/affiliate?aff=r6ZsoyWB) |
| **Pro** | Enhanced AI generations, premium templates, high-resolution exports | Not published in the public terms | Monthly or annual, paid in advance | [Check the current Pro price in-app](https://zopia.ai/affiliate?aff=r6ZsoyWB) |
| **Team** | Collaboration features, team management, priority support | Not published in the public terms | Monthly or annual, paid in advance | [Check the current Team price in-app](https://zopia.ai/affiliate?aff=r6ZsoyWB) |
| **Enterprise** | Custom solutions, dedicated support, advanced integrations | Custom quote | Negotiated | [Ask about Enterprise terms](https://zopia.ai/affiliate?aff=r6ZsoyWB) |

Three billing rules from the same document apply to every paid tier:

- Subscriptions are billed **monthly or annually, in advance**.
- Zopia may **change pricing with 30 days' notice**.
- **Taxes are additional** and are the customer's responsibility.

If you are comparing Zopia against a per-second API, the advance-billing model matters more than the headline number. A monthly plan charges you at the start of the period regardless of how many generations you actually run that month. There is no published mechanism for rolling unused credits into the next period, because Zopia does not state a credit validity period at all.

## How credits are really charged: two pools, and an estimate that can be wrong

This is the part almost no Zopia write-up covers, and it is the part that determines your actual monthly cost.

A review published on 28 November 2026 ran five generation jobs on one original robot scene and recorded the charges. Two findings stand out.

**Credits are not one pool.** Those five jobs consumed **16.19 general credits and 21.33 Vidu credits**. The existence of a separate Vidu balance means a plan's headline credit allowance does not tell you how many Vidu generations you get — Vidu runs draw on a dedicated pool, and general model runs draw on the other. If your workflow leans on Vidu Q3 or Q4, the number that matters is the Vidu pool, and Zopia does not publish how the two pools are funded per tier.

**The button estimate and the usage log can disagree.** The review states plainly that the estimate shown on the Generate button can differ from what the usage history records. For budgeting, that means the usage history is the source of truth. Check it after your first few paid runs rather than trusting the pre-flight figure, and if you are running client work where you quote a cost per video, build in a margin.

The same review notes two limits on its own comparison, worth repeating because they are easy to misread: the Vidu Q3 Turbo and Q4 Preview runs used the same image, prompt and settings, but the MiniMax H3 Turbo run used a **higher resolution and a longer clip**. That makes it three examples, not an equal-settings leaderboard. The model names are the labels Zopia displays, not independent confirmation of each vendor's version naming.

👉 [Run your own test with the free credits before committing to a plan](https://zopia.ai/affiliate?aff=r6ZsoyWB)

## Three clauses that affect whether Zopia is the right buy

**No refunds.** "All fees are non-refundable except as required by law." There is no trial window in the terms, no 7-day or 30-day money-back provision. The free tier and the 50 sign-up credits are the only risk-free way to evaluate the product.

**Your account and content can be deleted 30 days after termination.** Whether you cancel or Zopia closes the account, the terms say the company may delete your account and content after 30 days. Export finished work locally — the studio supports native downloads — rather than treating it as permanent cloud storage.

**Liability is capped at what you paid in the last 12 months.** If a generation fails, an export corrupts, or the service goes down mid-project, the maximum Zopia owes is the amount you paid in the 12 months before the claim, and the terms disclaim indirect and consequential damages including lost profits.

On ownership: paid-plan output is yours to use commercially. The site states it directly — "Content generated on paid plans is yours to use commercially" — and Section 6 of the terms says that, to the maximum extent permitted by law, you own the Output Content you generate. **Content made with free credits is a different question.** Neither the marketing page nor the terms spell out commercial rights for free-tier output, so if you plan to publish or sell something made during the free trial, get that confirmed in writing before you rely on it.

## Four things Zopia does not state about billing

These are gaps, not hidden gotchas. Zopia simply does not address them on its public pages, and you should ask support before your spend depends on the answer:

1. **Whether a failed generation is charged.** No statement in the terms or on the site.
2. **Whether credits expire.** No validity period is published for either the sign-up credits or plan credits.
3. **How cancellation works mid-cycle.** The terms cover termination and the 30-day deletion window but not whether a cancelled subscription is prorated or runs to period end.
4. **How overage is billed.** If you exhaust a plan's credits before the period ends, the terms do not describe what happens next.

One related point where older write-ups are now out of date. Reviews from 11 November 2026 reported finding no public API on zopia.ai. By 28 November, Zopia's own documentation links included an MCP documentation page, and the company's site describes OpenClaw as a way to trigger its Director Agent, image generation and video generation programmatically. So the accurate position is: an MCP path and programmatic pipeline access are documented; whether a conventional REST API is generally available is not something the public pages clarify. If integration is your reason for buying, verify the current state of that documentation directly rather than trusting a review from November.

## Zopia versus the alternatives: how the billing models differ

All figures below were checked on 11 November 2026, except Makernice's list, which is dated 15 December 2026. None of these are links — they are here so you can see what a published billing model looks like next to Zopia's unpublished one.

| Platform | Model | How it bills | Free allowance | Notable rule |
| --- | --- | --- | --- | --- |
| **Zopia** | Agent studio for marketing video and images | Credits, split into general and model-specific pools; plans monthly or annual, paid upfront | 50 credits, no card | Non-refundable; no published credit expiry |
| **Pixo** | Chat-driven studio, one conversation to a finished video | Credit plans or one-time packs | 200 credits, no card | Packs never expire; purchased credits non-refundable |
| **Faceless Video Maker** | Agent builds faceless explainer and slideshow video | One-time credit packs; agent work billed per million tokens | 50 credits, expiring in 30 days | A failed script costs nothing; failed image or voice line refunded |
| **TapNow** | Agentic canvas for visual campaign planning | Tapies per second of video, settled in USD | New-user grant valid 30 days | Subscription Tapies valid 60 days; top-ups 3 years |
| **Makernice** | REST API and MCP server for individual model calls | Prepaid USD, per output second or per image | None | Every run quoted before it starts, quote locked 12 minutes; balance never expires; no minimum beyond a $15 top-up |

The pattern worth noticing: Pixo, Faceless Video Maker, TapNow and Makernice all publish both a billing unit and a rule for what happens when a generation fails. Zopia publishes neither a per-model rate nor a failure rule. That does not make it a worse product, but it does mean your cost per finished video is something you discover from usage history rather than calculate in advance.

## Who should not buy Zopia yet

**Developers who need to call models from their own code.** The MCP documentation exists, but if your pipeline depends on a documented REST contract with per-call pricing, an agent studio built for browser workflows is the wrong layer. A pay-per-second API is the better fit for that job.

**Anyone procuring against a fixed budget.** With no published unit price and an on-screen estimate that can diverge from the recorded charge, you cannot lock a per-video cost before you start. Teams that need a signed-off number per asset should look at platforms that quote before running.

**People making one video.** If you need a single clip, 50 free credits and a one-off credit pack elsewhere will cost less than a monthly subscription that bills in advance and does not refund.

**Anyone whose commercial use depends on free-tier output.** Until Zopia states that free-credit content is licensed for commercial use, plan to pay for the tier whose commercial rights are actually written down.

## Which tier fits, and what to confirm before you pay

The decision rule is short because Zopia's published information is short.

- **Evaluating the tool, or making a handful of clips for yourself** → stay on the free tier with the 50 sign-up credits. No card, no commitment, and you will learn more about the credit burn rate in an afternoon than from any review.
- **Producing marketing assets regularly, and you need commercial rights and high-resolution exports** → a paid plan is the point where Zopia's terms actually grant you the commercial licence. That is the real dividing line, not the credit count.
- **Two or more people working on the same projects** → Team, for the collaboration and team-management features rather than generation volume.
- **Custom integrations, procurement, or a dedicated support arrangement** → Enterprise is a negotiated quote; there is no published starting figure to anchor against.

Two things to confirm on the page before you enter payment details: the **current price of the tier you want**, since Zopia gives 30 days' notice of changes and does not publish amounts in its terms, and **whether a failed generation consumes credits**, because that answer decides whether a bad prompt costs you money. Ask about credit expiry in the same message — it is the third gap that most affects a monthly plan.

👉 [Open Zopia and check the current plan prices before you subscribe](https://zopia.ai/affiliate?aff=r6ZsoyWB)
