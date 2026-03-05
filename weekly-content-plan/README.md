# Plan and Schedule a Full Week of Content

Go from blank calendar to a complete, quality-checked, scheduled content week — with optimal posting times and approval workflows.

> **Plan**: Starter | **Credits**: ~10-15 | **Requires**: 1+ connected platform | [Pricing](https://socialneuron.com/pricing)

## Example Output

```
Weekly Content Plan: March 10-16, 2026
Product Launch Week — SaaS AI Writing Tool

Monday:
  09:00 LinkedIn  — "Why we built this" founder story (carousel)
  12:30 X/Twitter — Teaser thread (5 tweets)

Tuesday:
  10:00 YouTube   — Product demo video (3 min)
  14:00 Instagram — Behind-the-scenes reel (30s)

Wednesday:
  08:30 LinkedIn  — Customer testimonial post
  11:00 TikTok    — "Watch me write a blog post in 30 seconds" (45s)

Thursday:
  09:00 X/Twitter — Feature deep-dive thread
  15:00 Instagram — Tips carousel (10 slides)

Friday:
  10:00 LinkedIn  — Week recap + metrics post
  13:00 YouTube   — FAQ/response video (5 min)

Quality Score: 8.4/10 | Brand Alignment: 96% | Estimated Reach: 12K-18K
```

## How It Works

```
Brand Context ──→ Plan Week ──→ Quality Gate ──→ Review ──→ Schedule All
  + Best Times      (10-14        (score each      (you        (batch
  + Past Data        posts)        post)            approve)     publish)
```

| Step | What Happens | Tool |
|------|-------------|------|
| 1. Load context | Pulls Brand Brain, past performance, and optimal posting times | `get_ideation_context`, `get_best_posting_times` |
| 2. Plan the week | Generates a full week of content across your platforms | `plan_content_week` |
| 3. Quality check | Scores the entire plan for brand alignment and balance | `quality_check_plan` |
| 4. Save plan | Persists the plan for review and editing | `save_content_plan` |
| 5. Submit for approval | Sends the plan through your approval workflow | `submit_content_plan_for_approval` |
| 6. Schedule | Batch-schedules all approved posts at optimal times | `schedule_content_plan` |

## Prompts Used

> **Prompt 1**: Plan next week's content for our SaaS product launch

> **Prompt 2** (review): Move the YouTube video to Thursday and add a LinkedIn poll on Wednesday

> **Prompt 3** (approve): Looks good — schedule everything

## What Happens Under the Hood

1. **`get_ideation_context`** loads your Brand Brain profile and recent performance data — what content types performed best, which platforms drove the most engagement
2. **`get_best_posting_times`** analyzes your historical engagement data to find optimal posting windows per platform (e.g., "LinkedIn posts at 9 AM Tuesday get 2.3x more engagement")
3. **`plan_content_week`** generates a balanced content calendar:
   - Mixes content types (educational, promotional, community)
   - Distributes across platforms based on audience activity
   - Slots each post at the optimal time
   - Applies your Brand Brain voice to all copy
4. **`quality_check_plan`** evaluates the entire plan holistically:
   - Content mix diversity
   - Platform balance
   - Brand voice consistency
   - Posting frequency (avoiding audience fatigue)
5. **`save_content_plan`** persists the plan so you can edit and refine
6. **`schedule_content_plan`** batch-schedules every post through connected platform accounts

## Try It Yourself

```bash
# In Claude Code with Social Neuron MCP server installed:
/plan-week Plan next week's content for [YOUR BUSINESS/PRODUCT]
```

**Variations:**
> Plan a launch week with daily content across LinkedIn, X, and Instagram
>
> Create a month-long content calendar for my fitness coaching brand
>
> Plan this week's content focused on customer education

---

Built with [Social Neuron](https://socialneuron.com) and [Claude Code](https://claude.com/claude-code)
