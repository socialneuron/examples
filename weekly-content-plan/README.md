# Plan and Schedule a Week of Content

Go from an empty calendar to a week of drafts that you review, approve and schedule.

> **Plan**: Pro | **Credits**: about 15 for the plan; images and video cost extra | **Requires**: 1+ connected platform | [Pricing](https://socialneuron.com/pricing)

## Example Output

This is an illustration, not a real result.

```
Weekly plan: product launch

Monday     09:00 LinkedIn   "Why we built this" (text)
Tuesday    10:00 YouTube    Product demo video
Wednesday  08:30 Instagram  Customer story
Thursday   09:00 X          One feature, explained
Friday     11:00 TikTok     "Watch me plan a week of posts"

Scores: 5 of 5 posts at 26/35 or higher
```

## How It Works

| Step | What Happens | Tool |
|------|-------------|------|
| 1. Load context | Gets your brand details, past results and best posting times | `get_ideation_context`, `get_best_posting_times` |
| 2. Plan the week | Drafts up to 7 days of posts for the platforms you name | `plan_content_week` |
| 3. Check it | Scores every post in the plan | `quality_check_plan` |
| 4. Save it | Keeps the plan so you can edit it | `save_content_plan` |
| 5. Ask for approval | Marks the plan for review and creates an approval for each post | `submit_content_plan_for_approval` |
| 6. Approve | Records your yes or no for each post | `respond_plan_approval` |
| 7. Schedule | Schedules the approved posts | `schedule_content_plan` |

## Prompts Used

> **Prompt 1**: Plan next week's content for our product launch on LinkedIn, X, Instagram, TikTok and YouTube

> **Prompt 2** (review): Move the YouTube video to Thursday and make the LinkedIn post shorter

> **Prompt 3** (approve): I approve all five. Schedule them

## Good to Know

- The plan contains words, not finished media. Instagram, TikTok and YouTube posts need an image or video before they can be published.
- LinkedIn posts go to your personal profile. Company Pages and multi-slide carousels are not supported.
- One plan covers up to 7 days, with up to 5 posts a day per platform.

## Try It Yourself

```bash
# In Claude Code with the Social Neuron MCP server connected, paste:
Plan next week's content for [YOUR BUSINESS]
```

**Variations:**
> Plan a launch week with a daily post on LinkedIn and X
>
> Plan this week's content around customer education

---

Built with [Social Neuron](https://socialneuron.com) and [Claude Code](https://claude.com/claude-code)
