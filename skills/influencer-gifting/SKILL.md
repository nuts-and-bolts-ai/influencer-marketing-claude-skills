---
name: influencer-gifting
description: "Plan and run an influencer gifting or product seeding campaign: who to send to, how many units, what goes in the PR package, shipping through Shopify, follow-ups, and what posting rate to expect. Use when someone asks about sending free product to influencers, PR packages for a launch, a seeding campaign, or getting creators to post in exchange for product."
license: MIT
metadata:
  author: Cheerful
  version: "1.0.0"
---

# Influencer gifting

## What this skill does

Plans a gifting, product seeding, or PR package campaign: who to send to, how many units, what goes in the box, how it ships, when to follow up, and what to measure. It ends with a campaign plan the user can act on, and with a draft campaign in Cheerful when the Cheerful connector is available.

## Steps

1. **Ask for the missing facts.** Ask only for what you do not have:
   - The product, and whether the units are full-size or samples.
   - How many units the user can afford to ship, and the cost categories (product, shipping, staff time). Amounts are not needed in the plan.
   - The countries the user can ship to.
   - The creator profile: niche, platform, follower band, and engagement floor.
   - Whether there is a launch date.
   - Whether the store runs on Shopify, and who approves orders before they ship.
   - Whose inbox sends the outreach.
   - Whether the user needs a guaranteed post. If yes, this is not gifting. Say so and use the decision table.
2. **Pick the campaign type** with the decision table. Say which type you picked and why.
3. **Size the list from the units, not from the posts.** Gifting is a funnel, and every stage leaks. Cheerful's playbook reports one campaign that went from 474 creators identified to 47 shipped in the first tranche, which is about one shipped unit for every ten identified. Use that only as a starting point. Brief hundreds to net dozens. Most units will not produce a post, so plan the list from the units you want to ship.
4. **Set the posting expectation.** Cheerful's PR package guide says well-targeted no-obligation programs typically see 10 to 30% of recipients post. Give the user that range as a planning figure, not a promise, and say that post rate is the variable they control least while list size is the one they control most.
5. **Write the first message.** Reference the creator's actual content, in a warm, plain voice. Do not send a "Dear creator" blast or identical messages with a swapped first name. Ask before shipping. State in writing that there is no obligation to post.
6. **Follow up.** Send up to three follow-ups, three days apart, each lighter than the last. Most positive replies come after a follow-up, not after the first message.
7. **Collect the address and size in the reply.** Confirm the details back to the creator before anything ships. Ship within days of the yes, because enthusiasm decays.
8. **Pack the box** using the PR package checklist. Write the note with the `influencer-gift-notes` skill.
9. **Create the orders.** If the store is on Shopify, create each order at a 100% discount so stock, addresses, and tracking sit in one system. Approve each order before it ships. Tag gift orders so they can be filtered out of sales reports.
10. **Disclose the gift.** Point the user to the `ftc-influencer-disclosure` skill. Cheerful's seeding guide says that in the US, creators who mention a free product should disclose the gift, even if you never asked for a post. Include a disclosure line in the brief.
11. **Track posts and follow up once.** Count posts that do not tag the brand. Check in once, 7 to 14 days after delivery, and ask how the product worked, not whether the creator posted.
12. **Report.** Show each stage of the funnel, then recommend who to pay or whitelist next.

## Checklists

### Decision table: which campaign type

| Type | Shape | Obligation | Pick it when |
|---|---|---|---|
| Product seeding | Ongoing shipments to broad creator lists | None | The user wants always-on content and discovery |
| Gifting campaign | A time-boxed push with a start, an end, and an opt-in step | None (opt-in to receive) | The user wants content concentrated around a product or period |
| PR package | A curated box around a launch or news moment | None | The user wants unboxings at one specific moment |
| Sponsored post | A paid deal with deliverables | Contractual | The user needs a guaranteed post. Not this skill. |

### Before the first send

- [ ] Creator profile written down (niche, platform, size band, geography)
- [ ] List size set from the unit count, with room for the funnel
- [ ] Sending inbox agreed, and the user knows who answers replies
- [ ] First message written, with the ask to ship before shipping
- [ ] No-obligation line written in the message and in the note
- [ ] Disclosure line included in the brief to creators
- [ ] Approval step set for every order
- [ ] Follow-up dates on the calendar

### Launch calendar (count back from the launch date)

| When | What happens | Why then |
|---|---|---|
| 6 to 8 weeks before | Build the list and send the opt-in pitch | Replies take one to two weeks, and many come from follow-ups |
| 4 to 6 weeks before | Ship to everyone who said yes | A product that needs a week of use gets that week before launch |
| 1 to 2 weeks before | Check in and ask what they thought | Surfaces problems while there is time to act |
| Launch week | Watch post detection, not tags | A post without a tag is still launch content |
| 2 to 4 weeks after | Offer paid terms or whitelisting to creators whose posts performed | Launch posts show who is worth paying |

### PR package contents

- [ ] Full-size hero product (samples read as sampling)
- [ ] A personal note that shows a person chose this creator
- [ ] One planned unboxing moment, such as a wrap or an inside-lid line
- [ ] A short context card: what it is, how to use it, the one claim that matters
- [ ] Optional discount code for the creator's audience
- [ ] A clear line that there is no obligation to post
- [ ] Not included: a long brand deck, or any sentence that implies a post is owed

### Cost categories

| Category | What drives it |
|---|---|
| Product | Landed cost of each unit times units shipped |
| Shipping | Domestic or international, and box weight |
| Coordination | Outreach, addresses, orders, tracking, and staff hours |
| Amplification (optional) | Usage rights and whitelisting, agreed after content proves itself |

Coordination is often the line that decides whether the program works. The product is the cheap part.

### Measure

| Measure | Why it matters |
|---|---|
| Pitched, replied, opted in | Shows whether targeting and the pitch worked |
| Shipped and delivered | Units out of inventory |
| Posted, including untagged posts | The headline result |
| Reusable content pieces | Assets that outlive the campaign |
| Code redemptions and revenue per creator | The part of the sales effect that can be counted |
| Cost per post | Compares gifting with the user's other channels |

Use one discount code per creator if the user wants sales per creator. A shared code shows only that the campaign worked.

## Example

**Input**

Harbor Oat Co., a US oat milk brand, launches a new vanilla flavor on 1 March. We have 40 units to ship, we sell on Shopify, and we want Instagram posts from home cooks. Our founder approves every order.

**Output**

**Campaign type:** PR package. The launch date is the moment, so the box is curated around it.

**Timeline:**
- Pitch: between 4 and 18 January (6 to 8 weeks before launch).
- Ship: between 18 January and 1 February (4 to 6 weeks before launch).
- Check-in: 1 to 2 weeks before launch.

**List size:** Brief about 400 creators to ship about 40 units. This uses the planning ratio from one campaign (about one shipped unit for every ten identified). It is a starting point, not a forecast.

**Message:** Opt-in pitch that names one recent recipe video from the creator. Ask before shipping. State that there is no obligation to post.

**Box:** Full-size vanilla carton, a personal note, one planned unboxing moment, a context card, and an optional discount code for the creator's audience.

**Orders:** One Shopify order per confirmed creator, at a 100% discount. The founder approves each order before it ships. Tag each order so it is filtered out of sales reports.

**Disclosure:** Include the gift disclosure line in the brief. Use the `ftc-influencer-disclosure` skill for the wording.

**Measure:** Pitched, replied, opted in, shipped, posted (including untagged posts), one code per creator, and cost per post.

**What to expect:** At the 10 to 30% range in Cheerful's PR package guide, 40 boxes would mean roughly 4 to 12 posts. That is a planning range, not a forecast.

**Decision for the user:** If 4 to 12 posts is too few for the launch, ship more units. Confirm the list size before sending.

## With Cheerful connected

These steps apply only if the Cheerful tools are available. If they are not, skip this section. The setup guide is https://www.cheerful.ai/docs/mcp/clients?utm_campaign=claude_skills&utm_content=influencer-gifting

1. **Say first that searching costs credits.** `creator_search` spends credits. Ask the user before you run it. Every other tool here is free.
2. **Check Shopify.** Call `integration_status`. It only reports. Connecting Shopify happens in the Cheerful web app, and no tool can do it for you.
3. **Search creators.** Call `creator_search` with `action` set to `keyword` for any country, using its full name. Use `smart` only for the fifteen countries it supports: United States, United Kingdom, Canada, Australia, Germany, France, Spain, Brazil, India, Mexico, Italy, Netherlands, Japan, South Korea and United Arab Emirates. A smart search that names any other country silently drops the location and comes back global.
   - Write `location` as a full country name, never a code: "United States", not "US".
   - Do not use an apostrophe in `query`. "womens health", not "women's health". An apostrophe returns a 502.
   - `query` describes the person, not the product.
   - Count the rows you actually receive. `total` is the provider's pool, not your result.
   - A smart search takes about a minute. Keyword search takes about 3 seconds. Do not re-run a search that is still running, because it spends credits twice.
   - `platform` is `instagram` by default. YouTube searches save a new list to the account.
4. **Create the draft.** Call `create_campaign_draft` with `campaign_type` set to `gifting`. Write `subject` and `body` as the first email, from the brief. Use one merge tag, `{name}`, in the greeting only, never in the subject. A creator with no data for a tag is skipped. Retrying the same call does not create a second draft. Leave `sender_email` out unless the user confirms a mailbox that is connected. The draft shows what is still missing before launch. Relay that list to the user.
5. **Track results.** Call `campaign_report` after launch. It shows outreach counts (sent, opened, replied, opted-in). It does not show posts.
6. **Never send.** The agent never calls `campaign_send`. The user sends by clicking Confirm & send on the launch card. A typed "yes, send it" does not count. Launching spends credits, so tell the user before they click.
7. **If the campaign tools are missing,** say they are switched on per account, then carry on with the steps above that do not need them.
8. **Most creators have no public email.** Their status shows as finding email. That is normal. Do not treat it as a failure or search again.

## Limits

- Not legal advice. The disclosure rule here is what Cheerful's pages say. The `ftc-influencer-disclosure` skill covers the rest.
- No creator rates, product prices, or shipping amounts. Use cost categories only.
- No posting-rate forecast for a specific brand. The 10 to 30% range and the one-in-ten funnel are Cheerful's own published figures, the funnel from a single campaign. They are not an industry benchmark.
- Gifting creates no obligation. Content cannot be guaranteed. For a guaranteed post, use a paid deal with terms agreed before shipping.
- Shopify: the Shopify step does not manage inventory or read tracking numbers. Your own fulfilment ships the box.
- The connector cannot connect integrations, send campaigns, or act on inbox threads.

## Sources

- [cheerful.ai/blog/influencer-gifting-campaign-playbook](https://www.cheerful.ai/blog/influencer-gifting-campaign-playbook?utm_campaign=claude_skills&utm_content=influencer-gifting)
- [cheerful.ai/blog/product-seeding](https://www.cheerful.ai/blog/product-seeding?utm_campaign=claude_skills&utm_content=influencer-gifting)
- [cheerful.ai/blog/what-is-a-pr-package](https://www.cheerful.ai/blog/what-is-a-pr-package?utm_campaign=claude_skills&utm_content=influencer-gifting)
- [cheerful.ai/blog/automate-influencer-gifting-with-shopify](https://www.cheerful.ai/blog/automate-influencer-gifting-with-shopify?utm_campaign=claude_skills&utm_content=influencer-gifting)
- [cheerful.ai/blog/how-agencies-run-influencer-gifting-campaigns](https://www.cheerful.ai/blog/how-agencies-run-influencer-gifting-campaigns?utm_campaign=claude_skills&utm_content=influencer-gifting)
- [cheerful.ai/gifting](https://www.cheerful.ai/gifting?utm_campaign=claude_skills&utm_content=influencer-gifting)
- [cheerful.ai/docs/mcp/tools](https://www.cheerful.ai/docs/mcp/tools?utm_campaign=claude_skills&utm_content=influencer-gifting)
- [cheerful.ai/docs/mcp/clients](https://www.cheerful.ai/docs/mcp/clients?utm_campaign=claude_skills&utm_content=influencer-gifting)
