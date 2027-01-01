# Claude Skills for Influencer Marketing

Open-source agent skills for influencer discovery, outreach, gifting and post tracking. By [Cheerful](https://www.cheerful.ai/?utm_campaign=claude_skills&utm_content=readme).

<!-- 30-second demo film or GIF goes here -->

These are Claude skills for influencer marketing: ten agent skills that teach Claude Code, Codex, Cursor and other AI agents how to find influencers, write outreach, run gifting and product seeding campaigns, check FTC disclosure and track posts. They are open source and work on their own. Connect the Cheerful MCP server and the same skills can search creators and read your campaigns, replies and tracked posts.

## Install

```bash
npx skills add nuts-and-bolts-ai/influencer-marketing-claude-skills
```

Claude Code plugin (the skills plus the Cheerful connector):

```bash
claude plugin install cheerful --marketplace nuts-and-bolts-ai/influencer-marketing-claude-skills
```

Works with any agent that supports the open [Agent Skills](https://agentskills.io) format.

## The skills

| Skill | Best for | Example prompt |
|---|---|---|
| [influencer-discovery](skills/influencer-discovery/SKILL.md) | Finding and vetting creators for a brand | "Find 30 micro influencers in the US who post about vegan meal prep" |
| [influencer-outreach](skills/influencer-outreach/SKILL.md) | First emails, follow-ups and replies | "Write an outreach email and two follow-ups for a skincare gifting campaign" |
| [influencer-gifting](skills/influencer-gifting/SKILL.md) | Gifting and product seeding campaigns | "Plan a product seeding campaign for our launch with 100 units" |
| [influencer-gift-notes](skills/influencer-gift-notes/SKILL.md) | The note inside the PR package | "Write three gift note options for a candle brand, warm and short" |
| [influencer-brief-and-contract](skills/influencer-brief-and-contract/SKILL.md) | Creator briefs and contract checklists | "Draft a brief for two Reels and a Story, with usage rights" |
| [ftc-influencer-disclosure](skills/ftc-influencer-disclosure/SKILL.md) | Disclosure checks on gifted and sponsored posts | "Does this caption need a disclosure? The product was a gift" |
| [influencer-post-tracking](skills/influencer-post-tracking/SKILL.md) | Knowing who posted and what it returned | "How do I check which creators actually posted this month?" |
| [influencer-rate-negotiation](skills/influencer-rate-negotiation/SKILL.md) | Answering a creator's rate | "A creator asked for a flat fee. Help me counter with product plus commission" |
| [engagement-rate-calculator](skills/engagement-rate-calculator/SKILL.md) | Engagement rate on Instagram, TikTok and YouTube | "Calculate engagement rate: 48,200 followers, 1,930 likes, 85 comments" |
| [cheerful](skills/cheerful/SKILL.md) | Using the Cheerful connector safely | "Who replied to my campaigns yesterday?" |

### influencer-discovery

- **Best for:** brands and agencies building a creator shortlist from a brief.
- **Key features:** turns a brief into a search by niche, platform, follower band, location and engagement; gives a search plan you can run by hand; vets the shortlist for fit and red flags and returns it as a table with a verdict per creator.
- **Example prompt:** "Find 30 micro influencers in the US who post about vegan meal prep."
- **Read it on the web:** [cheerful.ai/claude/influencer-discovery](https://www.cheerful.ai/claude/influencer-discovery?utm_campaign=claude_skills&utm_content=readme)

### influencer-outreach

- **Best for:** anyone emailing creators from their own mailbox.
- **Key features:** a first email under 150 words built around one real detail of the creator's work; a follow-up schedule that stops on any reply; a reply for each kind of answer; a safe daily sending pace for Gmail.
- **Example prompt:** "Write an outreach email and two follow-ups for a skincare gifting campaign."
- **Read it on the web:** [cheerful.ai/claude/influencer-outreach](https://www.cheerful.ai/claude/influencer-outreach?utm_campaign=claude_skills&utm_content=readme)

### influencer-gifting

- **Best for:** planning a gifting, product seeding or PR package campaign from a unit count.
- **Key features:** picks the campaign type; sizes the creator list from the units you can ship; a launch calendar counted back from the launch date; a PR package checklist; Shopify order steps; what to measure.
- **Example prompt:** "Plan a product seeding campaign for our launch with 100 units."
- **Read it on the web:** [cheerful.ai/claude/influencer-gifting](https://www.cheerful.ai/claude/influencer-gifting?utm_campaign=claude_skills&utm_content=readme)

### influencer-gift-notes

- **Best for:** the card that travels with a gifted product, and the thank-you after a post.
- **Key features:** two or three options of 40 to 80 words; names one real thing the creator made; says plainly that nothing is expected in return; checks each note against a short rule list.
- **Example prompt:** "Write three gift note options for a candle brand, warm and short."
- **Read it on the web:** [cheerful.ai/claude/influencer-gift-notes](https://www.cheerful.ai/claude/influencer-gift-notes?utm_campaign=claude_skills&utm_content=readme)

### influencer-brief-and-contract

- **Best for:** paid collaborations that need a brief and an agreement.
- **Key features:** a one-page creator brief in seven parts; the decisions to settle on usage rights, exclusivity, approvals, payment and disclosure; a nine-point contract checklist. Not legal advice.
- **Example prompt:** "Draft a brief for two Reels and a Story, with usage rights."
- **Read it on the web:** [cheerful.ai/claude/influencer-brief-and-contract](https://www.cheerful.ai/claude/influencer-brief-and-contract?utm_campaign=claude_skills&utm_content=readme)

### ftc-influencer-disclosure

- **Best for:** checking a caption or post before it goes live.
- **Key features:** decides whether the relationship needs a disclosure; checks placement for feed posts, Reels, Stories and live video; checks the wording; returns a verdict and a corrected caption. US rules only. Not legal advice.
- **Example prompt:** "Does this caption need a disclosure? The product was a gift."
- **Read it on the web:** [cheerful.ai/claude/ftc-influencer-disclosure](https://www.cheerful.ai/claude/ftc-influencer-disclosure?utm_campaign=claude_skills&utm_content=readme)

### influencer-post-tracking

- **Best for:** finding out who posted and whether a gifting campaign paid off.
- **Key features:** a tracking setup to put in place before the first box ships; what can be checked on each platform; a daily plan for Stories, which expire after 24 hours; a gifting ROI formula with its inputs; a who-posted report.
- **Example prompt:** "How do I check which creators actually posted this month?"
- **Read it on the web:** [cheerful.ai/claude/influencer-post-tracking](https://www.cheerful.ai/claude/influencer-post-tracking?utm_campaign=claude_skills&utm_content=readme)

### influencer-rate-negotiation

- **Best for:** replying to a creator's rate card or quote.
- **Key features:** what moves a fair rate; which offer type to use (product, product plus commission, or a flat fee); trading scope before price; a polite no that keeps the relationship. Method only: it carries no rate figures.
- **Example prompt:** "A creator asked for a flat fee. Help me counter with product plus commission."
- **Read it on the web:** [cheerful.ai/claude/influencer-rate-negotiation](https://www.cheerful.ai/claude/influencer-rate-negotiation?utm_campaign=claude_skills&utm_content=readme)

### engagement-rate-calculator

- **Best for:** screening creators or judging your own posts.
- **Key features:** the right formula for Instagram, TikTok and YouTube, by followers, reach or views; shows the working; uses the median over recent posts; reads Instagram results against a published benchmark for the follower band.
- **Example prompt:** "Calculate engagement rate: 48,200 followers, 1,930 likes, 85 comments."
- **Read it on the web:** [cheerful.ai/claude/engagement-rate-calculator](https://www.cheerful.ai/claude/engagement-rate-calculator?utm_campaign=claude_skills&utm_content=readme)

### cheerful

- **Best for:** anyone using the Cheerful MCP server from an agent.
- **Key features:** which tool answers which question; what spends credits and what changes data; the search traps (full country names, no apostrophes, the smart search country list); the order of calls for a campaign draft and launch preview.
- **Example prompt:** "Who replied to my campaigns yesterday?"
- **Read it on the web:** [cheerful.ai/claude/cheerful](https://www.cheerful.ai/claude/cheerful?utm_campaign=claude_skills&utm_content=readme)

More prompts to paste: [claude-prompts-for-influencer-marketing.md](claude-prompts-for-influencer-marketing.md).

## Skills advise. Connected to Cheerful, they act

A skill is a set of instructions. On its own it cannot look up a creator or read a reply. The Cheerful MCP server adds that.

- Server URL: `https://mcp.cheerful.ai/mcp`
- You sign in to your own Cheerful account in the browser. No API key.
- Your assistant can access the same work you can. Connecting does not give it extra permissions.
- Creator search uses Cheerful credits. Everything else in the first table is free.

| Tool | Answers | Read-only | Cost |
|---|---|---|---|
| `creator_search` | Find or discover creators | No | Credits |
| `creator_search_status` | Is my YouTube search finished? | Yes | Free |
| `creator_profile` | Tell me about @handle | Yes | Free |
| `list_read` | What have I saved | Yes | Free |
| `campaign_read` | What campaigns do I have, and who is sending them | Yes | Free |
| `campaign_report` | How is it performing | Yes | Free |
| `campaign_content` | Who posted, and which posts did best | Yes | Free |
| `inbox_read` | What came back, and who replied | Yes | Free |
| `integration_status` | Am I connected to Shopify, Google Sheets and the rest | Yes | Free |
| `account_read` | Who am I, and what may I do | Yes | Free |
| `billing_usage` | Credits, and why something was blocked | Yes | Free |
| `get_profile` | Which Cheerful profile is this connection? | Yes | Free |
| `save_creators_to_list` | Save these creators to a list | No | Free |

Switched on per account:

| Tool | Answers | Read-only | Cost |
|---|---|---|---|
| `create_campaign_draft` | Set up a new outreach campaign from a brief | No | Free |
| `update_campaign_draft` | Change a draft's email, product, sender or send window | No | Free |
| `get_campaign_draft` | What is in my draft, and what is still missing? | Yes | Free |
| `campaign_add_creators` | Add these creators to my campaign | No | Free |
| `check_sending_mailboxes` | Which inbox does my outreach send from, and is my domain set up? | Yes | Free |
| `preview_campaign_launch` | What exactly would go out if I launched? | Yes | Free |
| `campaign_send` | The Confirm & send button | No | Credits |

Nothing sends from the conversation. The agent drafts the campaign and calls `preview_campaign_launch`. The campaign goes out only when you click Confirm & send on the launch card. The agent cannot call `campaign_send` itself, and a typed "yes, send it" does not send.

Setup guides for Claude, ChatGPT, Cursor, VS Code, Windsurf and Claude Code: [cheerful.ai/docs/mcp/clients](https://www.cheerful.ai/docs/mcp/clients?utm_campaign=claude_skills&utm_content=readme). Full tool reference: [cheerful.ai/docs/mcp/tools](https://www.cheerful.ai/docs/mcp/tools?utm_campaign=claude_skills&utm_content=readme).

## Does it help?

We ran ten tasks, one per skill, with and without the skills installed. Each task ran three times each way with `claude plugin eval` (Claude Code 2.1.354, Claude Opus 5.6 as the agent). The Cheerful connector was not connected in either case. The score is the share of 48 written checks an answer passed. Run on 25 December 2026.

| Task | Skill | Without the skills | With the skills |
|---|---|---|---|
| Turn a one-line brief into a creator search and a vetting method | `influencer-discovery` | 100% | 100% |
| Write a first email and two follow-ups for a gifting campaign | `influencer-outreach` | 100% | 100% |
| Plan a product seeding campaign from 100 units | `influencer-gifting` | 100% | 100% |
| Write three gift notes for a PR package | `influencer-gift-notes` | 40% | 100% |
| Draft a creator brief with usage rights and an agreement checklist | `influencer-brief-and-contract` | 100% | 100% |
| Check a gifted post's caption for disclosure | `ftc-influencer-disclosure` | 83% | 100% |
| Work out who posted and whether the campaign paid off | `influencer-post-tracking` | 80% | 100% |
| Counter a creator's flat fee with product plus commission | `influencer-rate-negotiation` | 92% | 100% |
| Calculate an engagement rate and say whether it is good | `engagement-rate-calculator` | 58% | 100% |
| Plan a Cheerful creator search and catch the traps first | `cheerful` | 0% | 100% |
| **Average of the ten** | | **75%** | **100%** |

How to read this:

- **On four of the ten tasks the skills made no measurable difference.** A capable model already writes a sound outreach email, gifting plan, brief and search plan.
- **The gain is largest where the model lacks the facts or the method.** Without the `cheerful` skill the agent knew none of the connector's traps. Without the gift note skill it wrote notes that pressed for a post. Without the engagement skill it judged every account against one threshold, whatever its size.
- **We wrote the checks, and they test what the skills teach.** Treat the numbers as a regression test, not an independent benchmark. A score of 100% means the answers passed our checks, not that they were perfect.
- **Earlier runs scored lower.** The run before this one scored 96% with the skills and exposed two gaps, which we fixed before this run. The first run used the tool's default small judge model, which failed several correct answers, so later runs use Claude Sonnet as the judge (three votes per check).

The tasks and checks are plain files, for example [evals/cheerful/prompt.md](evals/cheerful/prompt.md). To run them yourself, see [evals/README.md](evals/README.md).

## FAQ

### What Claude skills are there for influencer marketing?

This repo has ten: influencer discovery, outreach, gifting, gift notes, briefs and contracts, FTC disclosure, post tracking, rate negotiation, an engagement rate calculator, and one for the Cheerful connector. Install them all with `npx skills add nuts-and-bolts-ai/influencer-marketing-claude-skills`.

### Can Claude send influencer outreach emails?

The outreach skill writes the emails. With the Cheerful connector, on accounts where campaign tools are switched on, the agent can draft the campaign and show you a preview. The emails go out only when you click Confirm & send.

### Is there an MCP server for influencer marketing?

Yes. Cheerful runs a hosted MCP server at `https://mcp.cheerful.ai/mcp`, with tools for creator search on Instagram, TikTok and YouTube, creator profiles, lists, campaigns, replies and tracked posts.

### Do the skills work without a Cheerful account?

Yes. Each skill works on its own. The connector is optional and adds live data and actions.

### Do they work in Codex and Cursor?

Yes. They use the open Agent Skills format, so any agent that supports it can load them.

### Are there Claude prompts for influencer marketing here?

Yes. See [claude-prompts-for-influencer-marketing.md](claude-prompts-for-influencer-marketing.md) for prompts you can paste, grouped by job.

## Sources

Every skill lists the cheerful.ai pages and primary sources (such as ftc.gov) it was written from. Found something wrong? Open an issue.

## Contributing

Issues and pull requests are welcome. Keep skills factual, sourced, and useful without an account.

## License

MIT. Built and maintained by [Cheerful](https://www.cheerful.ai/?utm_campaign=claude_skills&utm_content=readme), the AI operating system for influencer marketing.
