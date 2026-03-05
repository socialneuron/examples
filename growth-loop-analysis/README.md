# Analyze Performance and Get Smarter Ideas

See how your content performs, then generate new ideas informed by what actually works — the Growth Loop in action.

> **Plan**: Starter | **Credits**: ~2 | **Requires**: 1+ connected platform | [Pricing](https://socialneuron.com/pricing)

## Example Output

```
Performance Summary (Last 30 Days)
───────────────────────────────────
Total Posts: 24 | Avg Engagement: 4.2% | Best Day: Tuesday

Top Performers:
  1. "3 AI Tools You're Overpaying For" (LinkedIn) — 12.1% engagement
  2. "30-Second Demo: Comment Analyzer" (TikTok) — 8.7% engagement
  3. "Behind the Scenes: Building v2" (Instagram) — 6.3% engagement

Patterns Detected:
  ✓ How-to content gets 3.2x more engagement than announcements
  ✓ Posts with numbers in titles perform 2.1x better
  ✓ Tuesday 9-10 AM is your best window (LinkedIn)
  ✓ Short-form video outperforms static images 4:1

Growth Loop Recommendation:
  Based on these patterns, here are 5 ideas optimized for your audience:
  1. "5 Things Your AI Marketing Stack Is Missing" (How-to, LinkedIn, Tue 9AM)
  2. "I Built a Content Calendar in 60 Seconds" (Demo, TikTok)
  ...
```

## How It Works

```
Pull Analytics ──→ Extract Insights ──→ Loop Summary ──→ Smarter Ideas
  (all platforms)    (patterns,           (what the        (ideas informed
                      best times)          loop learned)     by data)
```

| Step | What Happens | Tool |
|------|-------------|------|
| 1. List accounts | Shows your connected platforms | `list_connected_accounts` |
| 2. Fetch analytics | Pulls engagement data from all connected platforms | `fetch_analytics` |
| 3. Get insights | Extracts patterns — what content types, times, formats work | `get_performance_insights` |
| 4. Best times | Identifies optimal posting windows per platform | `get_best_posting_times` |
| 5. Loop summary | Shows what the Growth Loop has learned about your audience | `get_loop_summary` |
| 6. Generate ideas | Creates new ideas informed by all of the above | `generate_content` |

## Prompts Used

> **Prompt 1**: Show me how my content is performing and what I should create next

One prompt triggers the full analysis-to-ideation pipeline.

> **Prompt 2** (deeper dive): Why are my LinkedIn posts outperforming Instagram?

> **Prompt 3** (action): Generate 5 content ideas based on these insights

## What Happens Under the Hood

1. **`list_connected_accounts`** identifies your active platform connections
2. **`fetch_analytics`** pulls engagement metrics (likes, comments, shares, reach) across all platforms
3. **`get_performance_insights`** runs pattern detection:
   - Content type analysis (which formats perform best)
   - Temporal patterns (best days/times)
   - Topic analysis (which themes resonate)
   - Audience behavior (when they engage, how they share)
4. **`get_best_posting_times`** crunches your historical data to find peak engagement windows
5. **`get_loop_summary`** shows the Growth Loop's accumulated intelligence — what the Thompson Sampling bandit engine has learned across all your content cycles
6. **`generate_content`** uses all of this context to produce ideas that are:
   - Weighted toward your best-performing content types
   - Scheduled for your peak engagement windows
   - Aligned with topics your audience responds to

This is the **closed loop**: Publish → Measure → Learn → Create smarter → Publish. Each cycle improves the next.

## Try It Yourself

```bash
# In Claude Code with Social Neuron MCP server installed:
/content-analyze Show me how my content is performing and what I should create next
```

**Follow-ups to try:**
> What's my best-performing content type this month?
>
> Which platform is driving the most engagement per post?
>
> Create a content plan optimized for what's working

---

Built with [Social Neuron](https://socialneuron.com) and [Claude Code](https://claude.com/claude-code)
