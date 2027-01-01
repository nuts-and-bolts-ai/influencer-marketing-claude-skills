---
name: influencer-gift-notes
description: "Write the gift note that goes in an influencer PR package: short, personal, no pressure to post, by tone and product type. Use when someone asks for influencer gifting note examples, a gift note template, a PR package note, a handwritten note for creators, or a thank-you note to an influencer."
license: MIT
metadata:
  author: Cheerful
  version: "1.0.0"
---

# Influencer gift notes

## What this skill does

Writes the short note that travels with a gifted product, or the thank-you note sent after a creator posts. It produces two or three options of 40 to 80 words that the user can print or handwrite.
Each option is checked against a short rule list: specific, no strings, at most one soft ask, signed by a person.

## Steps

1. Ask for the facts you are missing before you write:
   - the creator's first name, and the one specific post, series or recurring take that put them on the list;
   - the product in one line, and the one thing worth knowing about it;
   - the sender's first name, role and brand;
   - the moment: first send, launch preview, repeat send, season, re-engagement, or a thank-you after a post;
   - whether the creator has already said yes to receiving the product.
2. If the user cannot name anything the creator made, stop and say so. The creator is not ready for a box yet. Suggest the user read the creator's recent posts first.
3. If the creator has not said yes, do not write a box note. Tell the user the note comes after a yes, and that the yes is asked for by email or DM before anything ships.
4. If money or a required post is part of the deal, stop the gift-note route. Once that enters the exchange, disclosure rules apply to the content. Use the `influencer-brief-and-contract` skill for the deal and the `ftc-influencer-disclosure` skill for wording.
5. Pick the moment from the table in Checklists and follow its pattern.
6. Draft two or three options. Build each one from four slots, in this order, and stop when they are full:
   - **Why them:** "Hi {first name}, your {specific post or series} is the reason you are on our list."
   - **What it is:** one line, with the one thing worth knowing about it.
   - **No strings:** "Nothing expected in return."
   - **A person:** the sender's first name and role, with at most one soft ask such as "tag us if it earns it".
7. Run every option through the check list. Fix any failure, then count the words again.
8. Recommend a format. Handwritten suits batches under about 50 boxes. Past that, a printed card with the personal line merged in. The strongest pattern is a personal outreach message first, then a short card that refers to the same conversation.
9. For a thank-you note, send it within a day or two of the post. Name one specific detail and attach no new ask. Mention sales only if the user can see them.
10. Return the options with their word counts and the check result for each. Note that a PR package note is the same object as a gift note, with a launch or news moment attached.

## Checklists

### Moments

| Moment | Use when | Pattern to copy |
|---|---|---|
| First send (seeding) | The creator said yes to receiving product | Their specific post, the product in one line, no strings |
| Launch or exclusive preview | The product is not on sale yet | Say the creator sees it first, and when it can be shared, if the user has a date |
| Repeat or ambassador | The creator has sent content before | Name their past content, a restock, no new ask |
| Season or holiday | Gifting season or a new year | Short, one line of thanks, no deadline |
| Re-engagement | The creator went quiet after a box | One plain question and an easy way out |
| Honest ask | Only in a paid deal | Not a gift note. Use `influencer-brief-and-contract` |

### Check before any note goes out

| Check | Pass when |
|---|---|
| Length | 40 to 80 words |
| Specific | Names a real post, series or take of this creator |
| No strings | Says nothing is expected in return, in plain words |
| One soft ask at most | Zero or one. Never two, never a list |
| Signed by a person | First name and role, not only a brand sign-off |
| No obligation | No "we can't wait to see your post", no posting instructions, no talking points |
| No urgency | No deadline, no "post within 48 hours" |
| No essay | No brand story. The product stays the focus |
| Glance test | Readable in the two seconds the card is on screen in an unboxing video |
| Sales claim | Only if the user can see the sales themselves |
| No money or required post | If either is in the deal, this is not a gift note |

### Format

| Format | Use when | Watch for |
|---|---|---|
| Handwritten card | Batches under about 50 boxes | Slow, and legibility counts |
| Printed card with merged personal line | Past about 50 boxes | One un-personalized template reads as mass mail |
| Email or DM before shipping | Always, to get the yes | Complements the card, does not replace it |

### If a draft runs long

- Cut the product to the one thing worth knowing about it.
- Cut any sentence that does not name the creator, the product or the no-strings line.
- If a second paragraph seems needed, move it to the email conversation. It does not go in the box.
- Keep the sign-off. A first name and role always stay.

## Example

**Input**

- Brand: Harrow and Oak, a small home-fragrance brand (invented).
- Product: Cedar Dusk candle, with a wooden wick.
- Creator: Jules Amani, Instagram, known for a "one room, one hour" tidy-up Reel series (invented).
- Moment: first send. Jules said yes to receiving product.
- Sender: Priya Shah, founder.

**Output**

**Option A, first send (52 words)**
"Hi Jules, your one room, one hour Reels are why you are on our list. This is our Cedar Dusk candle, with a wooden wick that crackles softly while it burns. Nothing expected in return. Keep it, light it on a tidy-up day, pass it on. Priya, founder at Harrow and Oak."

**Option B, repeat send (50 words)**
"Second box, same reason as the first: your one room, one hour Reels make tidying feel possible. This is our Fern and Salt scent, new this season. Nothing expected in return, and no ask this time, just thanks for being part of the series. Priya, founder at Harrow and Oak."

**Option C, thank-you after a post (45 words)**
"Just saw your Reel with the Cedar Dusk candle. The bit where the wick crackles in the quiet part made our whole team stop and listen. Thank you for giving it a real try. No ask attached, just thanks. Priya, founder at Harrow and Oak."

**Check:** A, B and C each pass every row of the check list. Each names one specific thing, has no ask or one soft ask at most, and is signed by a person. Format: A and B suit a handwritten card, since this is a small batch.

## With Cheerful connected

These steps apply only if the Cheerful tools are available. If they are not, skip this section. You can connect Cheerful to Claude, ChatGPT or a compatible editor using your own account; the setup guide is https://www.cheerful.ai/docs/mcp/clients?utm_campaign=claude_skills&utm_content=influencer-gift-notes

No connector tool writes or prints gift notes. Write the note yourself using the steps above.

- `creator_profile` is free and read-only. It returns followers, engagement, bio, recent posts and a public email if one exists. Use the recent posts to find the specific thing to name, and ask the user to confirm it.
- For a TikTok or YouTube handle that Cheerful has not seen, `creator_profile` can return no detail. Then fall back to asking the user.

## Limits

- Not legal advice. This skill points to the disclosure rules and does not explain them. Use `ftc-influencer-disclosure` for that.
- It knows only the creator facts the user gives, or what `creator_profile` returns. It cannot check that a post exists or that the creator said yes.
- It groups notes by moment, not by tone. Pick the moment first, then match the wording to the creator.
- It does not write the brief or the contract, and it does not write posting instructions. Those are for paid deals.

## Sources

- [cheerful.ai/blog/influencer-gifting-note-examples](https://www.cheerful.ai/blog/influencer-gifting-note-examples?utm_campaign=claude_skills&utm_content=influencer-gift-notes)
- [cheerful.ai/docs/mcp/clients](https://www.cheerful.ai/docs/mcp/clients?utm_campaign=claude_skills&utm_content=influencer-gift-notes)
- [cheerful.ai/docs/mcp/tools](https://www.cheerful.ai/docs/mcp/tools?utm_campaign=claude_skills&utm_content=influencer-gift-notes)
