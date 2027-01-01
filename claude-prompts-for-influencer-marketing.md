# Claude Prompts for Influencer Marketing

Twenty prompts you can paste into Claude, Claude Code, Codex or Cursor, grouped by job. Each one works with the skills in this repo and no account. Swap the words in [brackets] for your own.

Install the skills first so the agent follows a proper method instead of improvising:

```bash
npx skills add nuts-and-bolts-ai/influencer-marketing-claude-skills
```

The last group needs the [Cheerful MCP server](https://www.cheerful.ai/docs/mcp?utm_campaign=claude_skills&utm_content=prompts) connected, because those prompts read live data.

## Find creators

Skill: [influencer-discovery](skills/influencer-discovery/SKILL.md)

1. **Turn a brief into a search**

   ```text
   We sell [product] to [audience]. Turn this into search criteria for finding creators: the kind of person to look for, platform, follower range, location and a minimum engagement rate. Then tell me how to run the search by hand.
   ```

2. **Find micro influencers for a small business**

   ```text
   I run a small [type of business] in [country]. I can send [number] free products this month. What kind of micro influencers should I look for, and how do I vet each one before I send anything?
   ```

3. **Vet a shortlist**

   ```text
   Here are [number] creators I am considering, with followers, average likes and comments, and what they post about: [paste list]. Score each one for fit and flag anything that looks off. Give me a table and a keep, maybe or drop call for each.
   ```

## Write outreach

Skill: [influencer-outreach](skills/influencer-outreach/SKILL.md)

4. **First email and follow-ups**

   ```text
   Write a first outreach email and two follow-ups for a [gifting / paid] campaign for [product]. The creators post about [niche]. Keep the first email short, make the ask clear, and tell me when to send each follow-up.
   ```

5. **Reply to a creator**

   ```text
   A creator replied to my outreach with this: [paste reply]. Tell me which kind of reply it is and draft my answer.
   ```

6. **Send from my own Gmail without hurting it**

   ```text
   I want to email [number] creators from my own Gmail account. How many should I send per day, how should I pace it, and what should I check before I start?
   ```

## Run gifting and product seeding

Skill: [influencer-gifting](skills/influencer-gifting/SKILL.md)

7. **Plan a seeding campaign**

   ```text
   Plan a product seeding campaign for the launch of [product]. I have [number] units. Cover who to send to, how many creators to contact, what goes in the package, shipping, follow-ups and what to measure.
   ```

8. **Build the PR package**

   ```text
   What should go in a PR package for [product], sent to [type of creator]? Give me a packing checklist and tell me what to leave out.
   ```

9. **Gifting through Shopify**

   ```text
   We run our store on Shopify. Walk me through sending gifted orders to creators and keeping track of who received what.
   ```

## Write the gift note

Skill: [influencer-gift-notes](skills/influencer-gift-notes/SKILL.md)

10. **Three note options**

    ```text
    Write three gift note options for a [brand type] brand sending [product] to a creator who posts about [niche]. Warm, short, and no pressure to post.
    ```

11. **A thank-you note after a post**

    ```text
    A creator posted about our [product] after we sent it as a gift. Write a short thank-you note I can send with their next package.
    ```

## Briefs and contracts

Skill: [influencer-brief-and-contract](skills/influencer-brief-and-contract/SKILL.md)

12. **Creator brief**

    ```text
    Draft a creator brief for [number] [Reels / TikToks / YouTube videos] about [product]. Include deliverables, timeline, key messages, what to avoid, usage rights, disclosure and the approval steps.
    ```

13. **Contract checklist**

    ```text
    I am about to send a creator an agreement for a paid campaign. Give me a checklist of what the agreement should cover and the questions I need to settle first. I know this is not legal advice.
    ```

## Check disclosure

Skill: [ftc-influencer-disclosure](skills/ftc-influencer-disclosure/SKILL.md)

14. **Check a caption before it goes live**

    ```text
    Does this caption need a disclosure, and is the one it has good enough? The creator got the product as a gift and was not paid. Caption: [paste caption]
    ```

15. **Disclosure line for a brief**

    ```text
    Write the disclosure requirement for my creator brief. The campaign is [gifted / paid / affiliate] and the posts are [Reels / Stories / TikToks / YouTube videos]. Say what wording I accept and where it has to go for each format.
    ```

## Track posts and results

Skill: [influencer-post-tracking](skills/influencer-post-tracking/SKILL.md)

16. **Know who posted**

    ```text
    I sent product to [number] creators three weeks ago. How do I find out who actually posted, on Instagram, TikTok and YouTube, and what will I miss if I only check by hand?
    ```

17. **Work out gifting ROI**

    ```text
    Help me work out the return on my gifting campaign. I sent [number] packages, [number] creators posted, and I can share my product cost, shipping cost and the sales I can trace. Ask me for the numbers you need and show the working.
    ```

## Rates and engagement

Skills: [influencer-rate-negotiation](skills/influencer-rate-negotiation/SKILL.md), [engagement-rate-calculator](skills/engagement-rate-calculator/SKILL.md)

18. **Answer a rate**

    ```text
    A creator sent me their rate for [deliverables]. It is more than I planned to spend. Help me reply: what should I ask first, how do I counter with product plus commission, and how do I say no politely if we cannot agree?
    ```

19. **Calculate engagement rate**

    ```text
    Calculate the engagement rate for this account and tell me how to read it for an account of this size. Platform: [Instagram / TikTok / YouTube]. Followers: [number]. Average likes: [number]. Average comments: [number]. Show the formula you used.
    ```

## With Cheerful connected

Skill: [cheerful](skills/cheerful/SKILL.md)

20. **Ask about your own campaigns**

    ```text
    Who am I in Cheerful? Then tell me who replied to my campaigns yesterday and which creators have posted for my campaigns this month.
    ```

More prompts that need the connector:

- "Find [number] [platform] creators in [full country name] who post about [niche], with [range] followers. Tell me what it will cost in credits before you search."
- "Save these creators to a new list called [name]."
- "Set up a gifting campaign draft for [product] and show me the launch preview. Do not send anything."
