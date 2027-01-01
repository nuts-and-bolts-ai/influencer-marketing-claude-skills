---
name: influencer-rate-negotiation
description: "Negotiate influencer rates: what drives a creator's price, how to anchor and counter, when to offer product, commission or a flat fee, and how to say no and keep the relationship. Use when someone asks how much to pay an influencer, how to negotiate rates with influencers, or how to answer a creator's rate card."
license: MIT
metadata:
  author: Cheerful
  version: "1.0.0"
---

# Influencer rate negotiation

## What this skill does
This skill helps you answer a creator's rate with a clear reply: what drives the price, an anchor built on the deliverables, and a counter in the right offer type. It also helps you write a polite no when the numbers do not meet. It carries no rate figures; when someone wants numbers, it points them to the research page.

## Steps

1. **Ask for the facts that matter before you draft.** Ask only for what is missing:
   - the creator's quoted fee or rate card
   - platform and format (Reel, in-feed post, Story, TikTok video, YouTube video)
   - follower count and recent engagement
   - the usage rights and exclusivity the brand wants
   - the product's retail value, and whether the creator would take product alone
   - the brand's budget, as a figure the user gives you
   If a quote does not say which deliverables it covers, ask before you discuss price.
2. **Get the creator's rate card first.** Ask for their rate card or quote before you show any number. You learn their anchor and whether they price by deliverable.
3. **Scope the deliverable in writing.** "A post" cannot be negotiated. "One Reel, two Stories, product in the first three seconds, link in bio for a week" can.
4. **Find what moves the price.** Work through the factor table below and note which factors apply to this creator and this brand.
5. **Choose the offer type.** Use the decision table below. Pick one offer type for the first counter.
6. **Anchor on deliverables, not follower count.** Put the scope and the usage rights in the reply. Do not open with a price based on follower count. Treat the creator's first ask as an opening, not a price, since it usually comes down.
7. **Counter with data, not adjectives.** Use comparable-creator figures only if the user gives them to you or has found them. Never supply your own figure. "That seems high" does not move a rate.
8. **Trade scope before price.** If the fee will not move, offer scope instead: an extra Story, a longer usage window, or a discount code exclusive to the creator's audience.
9. **Show the user every figure before it goes out.** Do not write a money figure the user has not approved. Cheerful's blog describes this as a rule for its own product: every money term gets human approval before anything is committed.
10. **Close fast.** Send the reply without delay. Days of internal back-and-forth lose more deals than price does.
11. **Say no politely when the numbers do not meet.** Reply instead of going silent, because creators talk to each other and to managers. Thank them, give one honest reason in one clause that is about the brand (budget, timing, platform) and not about the creator, and ask whether you may write again for the next launch.

## Checklists and decision tables

### What moves a fair rate

| Factor | Moves the rate | Why |
|---|---|---|
| Engagement rate vs niche norm | Up or down sharply | Dead followers are worth less than an audience that buys |
| Audience match | Up if precise | A mismatch is worthless at any price |
| Deliverable type | Reels, then in-feed posts, then Stories | Effort and shelf life differ; a Story costs the creator least |
| Usage rights (whitelisting, paid ads) | Up significantly | Their face in paid ads is a separate license |
| Exclusivity | Up | Locking out competitor deals has an opportunity cost |
| Gifting instead of cash | Down to zero cash | Many micro-creators accept product alone |

### Offer type

| Situation | Offer type to use | Note |
|---|---|---|
| Micro creator (under about 100K followers) and a product with real retail value | Product only first (gifting) | Reserve paid negotiation for later |
| Creator says they accept product alone | Product only | Any post is a chance, not an obligation |
| Creator's content has already proved it converts, or you need content on a date | Paid deal at a fixed fee for the agreed scope | Source: reserve paid deals for these cases |
| Brand needs usage rights (paid ads, whitelisting) or exclusivity | Price the rights into the same offer | Say the rights are priced separately |
| Fee will not move | Trade scope: extra Story, longer usage window, discount code | Scope costs the creator less than a discount |
| Budget cannot meet a flat fee, and the creator's audience already buys in the category | Product plus commission, on a link or code that is the creator's own | Do not offer commission alone: it pays nothing until it works, so the free product gives the creator a reason to try it now. Expect to be the one who proposes this model. The user supplies the commission rate |
| Hybrid (product plus a fee) | No sourced guidance | Do not present it as a tested option |

### Phrases that do not work

| Phrase | Why | Say instead |
|---|---|---|
| "That seems high" | Does not move a rate | Comparable-creator data the user supplies |
| "A post" | Cannot be negotiated | The written list of deliverables |

### Reply checklist

- [ ] Creator's quote or rate card is in hand
- [ ] Deliverables are written as specific items
- [ ] Usage rights and exclusivity are stated, or marked not needed
- [ ] Every figure in the counter came from the user
- [ ] Each deliverable is named in the counter
- [ ] Scope trades are listed as options before any price move
- [ ] The user has approved every money figure
- [ ] The reply is ready to send without delay

## Example

**Input**

Brand: Lumen Coffee Co (invented). Product: a cold-brew kit with retail value [product retail value]. Creator: @jadebrews (invented), Instagram, about [follower count] followers. Their rate card quotes [their quoted fee] for one Reel. We want one Reel, two Stories, product in the first three seconds, link in bio for a week, and 30 days of usage in our paid ads. Our budget is [your budget]. The creator may also accept product alone.

**Output**

Plan: offer type is a fixed fee for the scope, with usage rights priced in. Product only is the fallback if the user prefers to start with gifting.

Draft reply, for the user to approve:

> Hi [creator first name], thank you for sending your rate card. We would like to work with you on this package:
>
> - One Reel, two Stories, product in the first three seconds, link in bio for a week
> - 30 days of usage in our paid ads, priced separately from the content
>
> Our budget for this package is [your budget], which is below your quoted fee of [their quoted fee]. If the fee cannot move, we can add a longer usage window or an extra Story in place of part of the fee. Another route is the kit plus [commission rate] commission on every sale through your own code. Would either of those work for you?
>
> If we cannot agree on this round, we understand. Thank you for your time, and we would like to stay in touch for future briefs.

Notes for the user: the money figures and the commission rate stay as placeholders until you supply them. Send nothing until you have approved the figures.

## With Cheerful connected

These steps apply only if the Cheerful tools are available. If they are not, skip this section. The setup guide is https://www.cheerful.ai/docs/mcp/clients?utm_campaign=claude_skills&utm_content=influencer-rate-negotiation

- No Cheerful tool negotiates a rate or sends a counter. Draft the reply yourself, as in the steps above.
- To read a creator's reply, call `inbox_read`. It is free and read-only. It defaults to `action` threads.
- Page by cursor. Pass the previous result's `next_cursor` back as `cursor`. Never page by offset, because once a cursor is in play the server ignores offset and you will re-read the same page.
- Do not send anything from this skill. The user sends their own replies.

## Limits

- This skill has no rate figures. If the user asks what to pay, say so, and point them to https://www.cheerful.ai/research/influencer-rates?utm_campaign=claude_skills&utm_content=influencer-rate-negotiation, where Cheerful publishes its rate tables. Do not quote figures from memory.
- The sources cover method only. They give no commission percentages and no guidance on hybrid deals (product plus a fee).
- You do not know the creator's real audience, the brand's budget or the creator's terms. Ask the user.
- Not legal advice. Usage rights and exclusivity change what a contract grants. Have a lawyer review any contract.
- This skill drafts replies. It does not send messages and does not approve money terms.

## Sources

- [cheerful.ai/blog/how-to-negotiate-rates-with-influencers](https://www.cheerful.ai/blog/how-to-negotiate-rates-with-influencers?utm_campaign=claude_skills&utm_content=influencer-rate-negotiation)
- [cheerful.ai/blog/influencer-outreach](https://www.cheerful.ai/blog/influencer-outreach?utm_campaign=claude_skills&utm_content=influencer-rate-negotiation)
- [cheerful.ai/docs/mcp/tools](https://www.cheerful.ai/docs/mcp/tools?utm_campaign=claude_skills&utm_content=influencer-rate-negotiation)
- [cheerful.ai/docs/mcp/clients](https://www.cheerful.ai/docs/mcp/clients?utm_campaign=claude_skills&utm_content=influencer-rate-negotiation)
