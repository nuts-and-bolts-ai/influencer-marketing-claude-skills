---
name: engagement-rate-calculator
description: "Calculate influencer engagement rate for Instagram, TikTok and YouTube by followers, reach or views, and read the result against the account's size. Use when someone asks for an engagement rate calculator, how to calculate engagement rate, what a good engagement rate is, or whether a creator's engagement looks real."
license: MIT
metadata:
  author: Cheerful
  version: "1.0.0"
---

# Engagement rate calculator

## What this skill does
This skill works out an engagement rate for a post or a creator, using the formula that fits each platform, and shows the working. It then reads the result against the comparison the sources support, and says what public numbers cannot show.

## Steps

1. **Ask for what is missing.** Ask for the platform, the handle or post links, and the format (Instagram post or Reel, TikTok video, YouTube Short or long-form). Ask whether the user is screening a creator or judging their own posts. Ask for the follower, subscriber or reach figures, and for the recent like, comment, share, save or view counts.
2. **Check who can see the numbers.** Reach and saves on Instagram are visible only to the account owner. Use the reach formula only for the user's own posts.
3. **Pick the formula by platform and question.** Use the formula table below. Never put two denominators in the same column.
4. **Collect enough recent posts.** Instagram: nine to twelve recent posts, skipping pinned ones. TikTok: ten to fifteen recent videos. YouTube: ten or more recent uploads of one format. If the user asks about one post, say that one post tells very little, and ask for the recent set as well.
5. **Compute each post and show the working.** Write the formula with the real numbers, then the result to two decimal places.
6. **Take the median, not the mean.** Report the median as the typical post. Show the mean beside it only to show how far one post moves it.
7. **Read the result against the right comparison.** On Instagram, compare within a follower band against Cheerful's benchmark. On TikTok and YouTube, there is no published benchmark, so compare each creator's median with the others on the same shortlist.
8. **Run the checks in the "looks real" table.** Report only the checks the sources describe, and say which ones passed or failed.
9. **Report in a fixed shape.** State the formula, the number of posts, the median and the mean, the comparison, the checks, and what the public numbers leave out.

## Checklists and decision tables

### Formula by platform

| Platform | Formula | Denominator | Use when |
|---|---|---|---|
| Instagram | (likes + comments) ÷ followers × 100 | Followers | Comparing creators before a deal. Every input is public. |
| Instagram | (likes + comments + saves + shares) ÷ reach × 100 | Reach | Judging the user's own posts in Instagram Insights |
| TikTok | (likes + comments + shares) ÷ views × 100 | Views | Any public TikTok, the default |
| TikTok | the same interactions ÷ followers | Followers | Only to match a published figure that used it |
| YouTube | (likes + comments) ÷ views × 100 | Views | Any public video, the default |
| YouTube | (likes + comments) ÷ subscribers × 100 | Subscribers | Only to match a published figure that used it |

### Worked formulas (invented numbers, arithmetic checked)

- **Instagram by followers.** 900 likes, 60 comments, 30,000 followers. (900 + 60) ÷ 30,000 × 100 = 960 ÷ 30,000 × 100 = **3.20%**.
- **Instagram by reach (owner only).** 900 likes, 60 comments, 150 saves, 40 shares, 12,500 reach. (900 + 60 + 150 + 40) ÷ 12,500 × 100 = 1,150 ÷ 12,500 × 100 = **9.20%**. Do not put this next to the 3.20% above.
- **TikTok by views.** 6,000 likes, 120 comments, 300 shares, 150,000 views. (6,000 + 120 + 300) ÷ 150,000 × 100 = 6,420 ÷ 150,000 × 100 = **4.28%**. The same video against 8,000 followers gives 6,420 ÷ 8,000 × 100 = 80.25%, which is why the two never share a column.
- **YouTube by views.** 2,400 likes, 160 comments, 64,000 views. (2,400 + 160) ÷ 64,000 × 100 = 2,560 ÷ 64,000 × 100 = **4.00%**. Against 40,000 subscribers: 2,560 ÷ 40,000 × 100 = 6.40%, a separate measure.

### Instagram benchmark: what it is and where it comes from

Cheerful's benchmark page is the only engagement benchmark Cheerful publishes. Its own method section states the data source:

- Population: Instagram accounts in Cheerful's creator index that Cheerful has measured, with an engagement rate on record and at least 1,000 followers. n = 5,924, drawn from an index of 1,269,277 accounts.
- Window: every observation was captured between Aug 17, 2026 and Sep 6, 2026. It is a snapshot.
- Definition: (average likes + average comments) on recent posts, divided by follower count, as a percentage.
- Accounts that hide their like count are excluded.

Quote these figures only with that attribution. Cheerful's benchmark page reports, from its own sample of 5,924 Instagram accounts measured Aug 17 to Sep 6, 2026:

| Follower band | Median | Middle half (p25 to p75) |
|---|---|---|
| 1K to 10K followers | 2.60% | 1.12% to 5.60% |
| 10K to 50K followers | 1.61% | 0.65% to 3.95% |

The pattern: medians fall as accounts get bigger. Inside one band the spread is wider than the gap between bands, so compare a creator with the quartiles of their own band, not with one headline rate.

### "Looks real" checks

| Check | What to look for | What it means |
|---|---|---|
| Median over a set | One viral post in the set | The median ignores it; the mean does not |
| Hidden-likes artifact (Instagram) | Average comments at or above average likes, or under ten average likes on an account above 10,000 followers | The like count is a placeholder; do not report a rate for it |
| Pinned posts (Instagram) | Pinned posts in the set | Remove them; they are not representative |
| Educational content (Instagram) | Carousels, recipes, checklists | Public rate is a floor; ask for an Insights screenshot |
| Share mix (TikTok) | Rate made almost entirely of likes | Reached people who scrolled past; shares show distribution |
| Shorts vs long-form (YouTube) | One blended channel average | Compute and compare each format separately |
| Views against subscribers (YouTube) | Typical video gets a small share of subscribers | Smaller live audience than the headline subscriber count |
| Retention (YouTube) | Only likes and comments public | Ask for a Studio screenshot of retention around the sponsor segment |

## Example

**Input**

The user asks: screen @ember.kitchen (invented), Instagram, 30,000 followers. The last nine posts (likes, comments): 900, 60; 700, 45; 1,100, 80; 650, 30; 820, 55; 5,400, 310; 760, 50; 990, 70; 880, 40. None is pinned. The user wants a typical-post figure for a shortlist.

**Output**

**Formula:** (likes + comments) ÷ followers × 100, with 30,000 followers. Nine posts.

**Per-post rates:** 3.20%, 2.48%, 3.93%, 2.27%, 2.92%, 19.03%, 2.70%, 3.53%, 3.07%.

**Median:** **3.07%**, the typical post. **Mean:** 4.79%, pulled up by the 19.03% post.

**Comparison:** 30,000 followers falls in the 10K to 50K band. Cheerful's benchmark puts that band at a median of 1.61% and a middle half from 0.65% to 3.95%. At 3.07%, this creator is above the band median and inside the middle half.

**Checks:**
- Hidden-likes artifact: average likes 1,355.6, average comments 82.2. Comments are below likes, and the account is above 10,000 followers with more than ten average likes. Passed.
- Pinned posts: none, as stated by the user. Passed.
- One post at 19.03%: the median ignores it. Do not treat it as a habit.
- Content type: not stated. Ask before you conclude anything if the content is educational.

**Not shown:** saves, shares and reach. The public rate is a floor.

## With Cheerful connected

These steps apply only if the Cheerful tools are available. If they are not, skip this section. The setup guide is https://www.cheerful.ai/docs/mcp/clients?utm_campaign=claude_skills&utm_content=engagement-rate-calculator

- No connector tool computes an engagement rate. `creator_profile` is the one to use: it is free and read-only, and returns followers, engagement, bio, recent posts and a public email if one exists.
- Set `platform` to the platform where the handle was found. The default is instagram. A TikTok handle left on the default returns a different person's profile, with no error.
- A TikTok or YouTube handle Cheerful has not seen before returns `is_enriched: false` with no profile detail. That means "not enriched yet", not "no followers". A cold profile takes roughly 60 seconds.
- The tools page does not say which formula the returned engagement uses. Check before you put it next to a rate from this skill.

## Limits

- Public numbers only. Instagram does not publish saves, shares, profile visits or reach. TikTok does not publish watch time or saves. YouTube does not publish shares, watch time or retention. Only the account owner sees these.
- Cheerful's benchmark covers Instagram only. Cheerful says it has not measured TikTok or YouTube, so do not invent a benchmark for them.
- The benchmark is Cheerful's own sample, not the whole platform. It uses averages over recent posts, while the calculator advice uses medians. Say which one you used before you compare.
- The benchmark's own table shows the 1M+ band (0.27%) above the 500K to 1M band (0.23%), so do not claim engagement falls at every step up in size.
- The sources describe no check for fake followers, bought engagement or bot activity. This skill does not run those checks.
- This skill carries no creator rate figures and does not state what creators charge.

## Sources

- [cheerful.ai/tools/instagram-engagement-rate-calculator](https://www.cheerful.ai/tools/instagram-engagement-rate-calculator?utm_campaign=claude_skills&utm_content=engagement-rate-calculator)
- [cheerful.ai/tools/tiktok-engagement-rate-calculator](https://www.cheerful.ai/tools/tiktok-engagement-rate-calculator?utm_campaign=claude_skills&utm_content=engagement-rate-calculator)
- [cheerful.ai/tools/youtube-engagement-rate-calculator](https://www.cheerful.ai/tools/youtube-engagement-rate-calculator?utm_campaign=claude_skills&utm_content=engagement-rate-calculator)
- [cheerful.ai/research/instagram-engagement-benchmarks](https://www.cheerful.ai/research/instagram-engagement-benchmarks?utm_campaign=claude_skills&utm_content=engagement-rate-calculator)
- [cheerful.ai/docs/mcp/tools](https://www.cheerful.ai/docs/mcp/tools?utm_campaign=claude_skills&utm_content=engagement-rate-calculator)
- [cheerful.ai/docs/mcp/clients](https://www.cheerful.ai/docs/mcp/clients?utm_campaign=claude_skills&utm_content=engagement-rate-calculator)
