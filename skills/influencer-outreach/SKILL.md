---
name: influencer-outreach
description: "Write influencer outreach emails and follow-ups that get replies: the first message, follow-up timing, handling yes, no and rate questions, and sending safely from your own Gmail. Use when someone asks for an influencer outreach email or template, how to email hundreds of influencers, how to follow up with creators, or how to automate influencer outreach."
license: MIT
metadata:
  author: Cheerful
  version: "1.0.0"
---

# Influencer outreach

## What this skill does

Writes the first outreach email to a creator, the follow-ups after it, and the reply to each kind of answer. It also sets a sending pace that keeps the sender's mailbox healthy.

## Steps

1. **Ask for the facts that matter before you draft.** Ask for these, and do not invent any of them:
   - The offer type: gifting, paid post, affiliate, UGC only, or ambassador.
   - The product and the brand name.
   - One real detail per creator (a post, a moment in it). Ask where the creator list comes from and how many names it has.
   - The sender: a named person's mailbox, not a no-reply address.
   - The month or deadline for the deliverable, and whether a budget is set. Ask whether a budget exists. Do not ask the user to type a rate for any creator.
   - Any term about exclusivity, usage rights or contracts. Mark these for a human to decide.
2. **Check every name on the list.** Keep a creator only if all three hold (see the checklist below). A creator who posts rarely or whose engagement has collapsed will not answer, however good the email is.
3. **Find a business email.** Look in the profile's contact details first. If the address belongs to a manager or agency, expect a rate card and treat the talk as a paid deal from the start.
4. **Pick the channel.** Email first whenever there is a business address. Use a DM only when there is no email (see the channel table).
5. **Lock the offer before you write.** The offer decides the template. Write one offer per campaign and say it plainly in the first email.
6. **Write the first email.** Follow the structure in the checklist. Keep it under 150 words. Write one sentence that could only go to this creator, then template the rest.
7. **Set the pace and review the first drafts.** Use the pace table. Hold the first batch for approval. Read the first ten drafts, fix the brief where they are wrong, then release the rest.
8. **Plan the follow-ups.** Send up to three follow-ups, three days apart, as replies in the same thread. Each one is two or three sentences. The second adds one new thing. Stop on any reply.
9. **Handle each reply by type.** Use the reply table. Answer quickly, because interest cools in hours. Draft in the creator's language.
10. **Park the names you do not close.** Do not delete them. Note who said "later" and when to write back.
11. **Move the deal to email.** Once a creator says yes, move the terms (fee, dates, usage) into email. Do not agree terms in a DM.
12. **Hand off the specialist parts.** For any rate conversation, use the `influencer-rate-negotiation` skill. For the disclosure wording on a gifted or sponsored post, use the `ftc-influencer-disclosure` skill.

## Checklists and decision tables

### Creator check (all three must hold)

- [ ] Their audience is plausibly your customer.
- [ ] They have posted in the last few weeks.
- [ ] Their engagement is normal for their size.

### First email checklist

- [ ] The subject names the offer and, if possible, their content. Do not use "Collaboration opportunity" on its own.
- [ ] The first line names a specific post and a specific detail from it.
- [ ] One sentence says who you are, with a link they can check.
- [ ] The ask is exact: one post, one product trial, one set of videos.
- [ ] The email says what they get: the product, the fee, the commission or the usage term.
- [ ] It ends on one question they can answer yes or no to. The question is the last line before the sign-off.
- [ ] Under 150 words, plain text.
- [ ] If you need a post in return, the email says it is a paid deal. Do not call a deal "no strings" when it requires a post.
- [ ] A paid post needs a clear disclosure. Ask for it in the brief.

### First email structure

| Part | What to write | Example opening |
|---|---|---|
| 1. Lead with them | One sentence about a real post | "Your slow Sunday Reel is why I'm writing." |
| 2. Who you are | One sentence, with a checkable link | "I'm [name], [role] at [brand]." |
| 3. The offer | The product, fee or commission, with no obligation | "I'd like to send you [product] to try." |
| 4. The ask | One specific thing and its timing | "one Reel in [month]" |
| 5. The question | One question with a short answer | "Can I send one over?" |

### Offer types

| Offer | What you ask for | Good fit for | What to expect |
|---|---|---|---|
| Gifting / PR | Nothing required; a post if they like it | Nano and micro creators, products with real retail value | Usually the easiest yes; posting is optional by definition |
| Paid post | A specific deliverable on a date | Any tier, when you need the content to happen | A rate card or a counter |
| Affiliate / commission | Ongoing promotion with a link or code | Creators whose audience already buys in your category | Lower commitment, lower urgency |
| UGC only | Videos you run as ads; no posting | Paid social teams that need footage | Priced lower than posted content |
| Ambassador | Several months of deliverables | Creators who already posted for you and it worked | A negotiation over scope, term and exclusivity |

### Channel table

| Channel | Use it when | Watch out for |
|---|---|---|
| Email | There is a business address; the offer has terms | Send from a warmed, authenticated mailbox |
| Instagram DM | No email listed; a quick question before an email | Messages from accounts they do not follow land in Requests and are easy to miss |
| TikTok DM | The creator is TikTok-first and lists no email | Creators can restrict who may message them, so a DM may not be possible |

### Sending pace (from your own Gmail)

| Mailbox | Daily pace |
|---|---|
| New (first 14 days) | A 30-a-day target, starting at 30% of it and rising evenly over two weeks |
| Established (14 days or older) | About 50 a day, varied by up to 20% day to day |
| Several mailboxes | Each has its own budget; add a mailbox to send more, not a faster pace |

- First emails and follow-ups share the same daily budget.
- Send from a named address on your own domain. Creators reply to people.
- Set up SPF, DKIM and DMARC on your domain. These matter more than any sending tool.
- Anyone with access to the mailbox can see and send from it. Use a mailbox whose access list you accept.
- Measure replies, not opens.

### Follow-up cadence

| When | What to send | Rule |
|---|---|---|
| Day 0 | First email | Subject names the offer |
| Day 3 | Follow-up 1, a reply in the same thread | Two or three sentences; ask "a yes or no?" |
| Day 6 | Follow-up 2, a reply in the same thread | Add one new thing: a photo, another creator's result, or a narrower ask |
| Day 9 | Final follow-up, a reply in the same thread | Say the sequence is over; offer "later" as a one-word answer |

Stop at any reply, including an out-of-office or a no. If an auto-reply says they are away, push the sequence back. Do not restart it.

### Reply table

| Reply | What it means | What to do |
|---|---|---|
| Yes | They want the offer | Confirm the next step. Ask for a shipping address for gifting. Move the terms to email. |
| No | They decline | Thank them in one short line. Stop the sequence. Park the name. |
| Later | Not now | Mark the name and write back in the month they gave. |
| "What is your rate?" | They want a number | Do not quote any figure. Ask for their rate for the exact deliverable and say you will be honest about what fits. Then use the `influencer-rate-negotiation` skill. |
| They name a rate | A counter is needed | Hold the counter for human approval. A rate is expensive to get wrong. |
| Question on usage, exclusivity or a contract term | Needs a decision | Hand to a human. Do not answer from the brief alone. |
| Upset creator, wrong person, forwarded thread | Needs judgement | Hand to a human. These are the cases most likely to produce a confidently wrong draft. |
| Silence after the last follow-up | No reply | Park, do not delete. |

## Example

**Input**

- Brand: Harbor Lane Coffee (invented). Product: a pour-over kettle.
- Offer: gifting. No posting is required.
- Creator: Dana Reyes (invented), Instagram, recent Reel "Slow Sunday pour-over".
- Sender: Priya Shah (invented), Priya's own mailbox.

**Output**

First email:

> **Subject:** Kettle for you? (loved your slow Sunday pour-over Reel)
>
> Hi Dana,
>
> Your slow Sunday pour-over Reel is why I'm writing. The moment you rinse the filter first is how our customers start their mornings too.
>
> I'm Priya, marketing lead at Harbor Lane Coffee. We make small-batch coffee and brewing gear.
>
> I'd like to send you our pour-over kettle to try, no strings attached. If you like it and want to share it, great. If not, it's yours to keep.
>
> If you'd like one, all I need is a shipping address. Can I send one over?
>
> Priya

Follow-up 1, day 3, sent as a reply in the same thread:

> Hi Dana, just floating this back up in case it got buried. Still happy to send the kettle your way. Worth a yes or no?

Reply to "What is your rate?":

> Thanks for asking, Dana. We're offering the kettle to try, with no posting required. If you have a rate card for a post, send it over and I'll tell you honestly what fits.

## With Cheerful connected

These steps apply only if the Cheerful tools are available; if they are not, skip this section. The setup guide is https://www.cheerful.ai/docs/mcp/clients?utm_campaign=claude_skills&utm_content=influencer-outreach

- Say before you start: the steps below are free until the user launches. Launching spends credits for each email drafted to a new recipient, plus email lookups for creators with no email. Creator search also spends credits, so say so before any search runs.
- The agent never sends. Do not call `campaign_send`. Only the user clicking **Confirm & send** on the launch card sends the campaign. A typed "yes, send it" does not.
- If a campaign tool is missing, say the campaign tools are switched on per account, then carry on with the steps above.

Order of calls:

1. `check_sending_mailboxes` (free). Pick the sender from its result. If it returns `not_checkable` or `error`, the check could not run. That does not mean the domain is broken.
2. `create_campaign_draft` (free). Pass the subject and body of the first email, the sender from step 1, and the follow-up settings. It saves a draft and never sends.
3. `campaign_add_creators` (free). Pass creators from a list or a search. Creators with no name are skipped when the email greets by `{name}`. Most creators have no public email. They show as finding_email and are looked up at launch. That is normal.
4. `update_campaign_draft` (free), only if the draft needs a change. It replaces the fields you pass, and the old text is not kept. Pass the full email again when you rewrite it.
5. `preview_campaign_launch` (free). Show the user what would go out: the first email for up to three creators, how many get it, who is skipped and why, the mailbox, the send window, the pace and any blockers. A blocker means a paid plan or more credits is needed. The draft is saved.
6. Stop and ask the user to click **Confirm & send** on the launch card. Say the pace: about 30 new emails per mailbox per day, so a large list takes days.
7. After launch, call `inbox_read` with `action` set to `threads`, then `counts` for totals. Page with `next_cursor` as the `cursor`, never with an offset. Every thread names the mailbox it arrived on.

Traps:

- The default merge tag is `{name}`, in the greeting only. Use single braces, and put none in the subject.
- Retrying the same `create_campaign_draft` call does not create a second draft.
- `campaign_add_creators` refuses a live campaign. A launched campaign cannot be edited in the connector.
- `inbox_read` only reads. You cannot reply or hide a thread through it. Draft replies in chat and let the user send them from their own inbox.
- On a 402, call `billing_usage`. On a 403, call `account_read`. On a 404, list the parent collection instead of guessing ids.

## Limits

- Not legal advice. Disclosure and contract points belong to their own skills, and this skill does not decide them.
- It cannot promise a reply rate. Cheerful's two published data points differ in offer, list size and targeting.
- It has no spam-content check. The wording and the list are the user's responsibility.
- In Cheerful, duplicate protection is per campaign. The same creator added to a second campaign can be contacted again, so check your lists for overlap.
- It cannot check your DNS records. Check SPF, DKIM and DMARC yourself.
- It does not know a creator's rates. Rate talk goes through the `influencer-rate-negotiation` skill.
- Instagram DM replies need the user's approval. Never send them automatically.

## Sources

- [cheerful.ai/blog/influencer-outreach](https://www.cheerful.ai/blog/influencer-outreach?utm_campaign=claude_skills&utm_content=influencer-outreach)
- [cheerful.ai/blog/influencer-outreach-response-rates](https://www.cheerful.ai/blog/influencer-outreach-response-rates?utm_campaign=claude_skills&utm_content=influencer-outreach)
- [cheerful.ai/docs/guides/run-influencer-outreach-from-your-own-gmail](https://www.cheerful.ai/docs/guides/run-influencer-outreach-from-your-own-gmail?utm_campaign=claude_skills&utm_content=influencer-outreach)
- [cheerful.ai/docs/guides/is-it-safe-to-send-influencer-outreach-from-gmail](https://www.cheerful.ai/docs/guides/is-it-safe-to-send-influencer-outreach-from-gmail?utm_campaign=claude_skills&utm_content=influencer-outreach)
- [cheerful.ai/docs/guides/reply-to-influencer-emails-automatically](https://www.cheerful.ai/docs/guides/reply-to-influencer-emails-automatically?utm_campaign=claude_skills&utm_content=influencer-outreach)
- [cheerful.ai/features/outreach](https://www.cheerful.ai/features/outreach?utm_campaign=claude_skills&utm_content=influencer-outreach)
- [cheerful.ai/docs/mcp/tools](https://www.cheerful.ai/docs/mcp/tools?utm_campaign=claude_skills&utm_content=influencer-outreach)
- [cheerful.ai/docs/mcp/clients](https://www.cheerful.ai/docs/mcp/clients?utm_campaign=claude_skills&utm_content=influencer-outreach)
