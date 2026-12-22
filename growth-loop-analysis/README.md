# Analyze Performance and Get Better Ideas

See how your posts did, then draft new ideas based on what worked.

> **Plan**: Pro | **Credits**: 1-3 per draft | **Requires**: 1+ connected platform with published posts | [Pricing](https://socialneuron.com/pricing)

## Example Output

This is an illustration, not a real result.

```
Your posts, last 30 days
------------------------
Posts with results: 24

Best performers:
  1. "3 AI Tools You're Overpaying For" (X)
  2. "30-Second Demo" (TikTok)
  3. "Behind the Scenes" (Instagram)

Best times: Tuesday 09:00, Thursday 12:00

Ideas to try next:
  1. "5 Things Missing From Your Marketing Tools" (X)
  2. "I Planned a Week in 60 Seconds" (TikTok)
```

## How It Works

| Step | What Happens | Tool |
|------|-------------|------|
| 1. List accounts | Shows which platforms are connected | `list_connected_accounts` |
| 2. Read results | Reads the latest stored numbers for each post | `fetch_analytics` |
| 3. Get insights | Reads patterns such as top hooks and timing | `get_performance_insights` |
| 4. Best times | Ranks your top 5 posting times by average engagement | `get_best_posting_times` |
| 5. Loop summary | Shows your brand status, recent content, insights and suggested next step | `get_loop_summary` |
| 6. New ideas | Drafts ideas using all of the above | `generate_content` |

## Prompts Used

> **Prompt 1**: Show me how my content is performing and what I should create next

> **Prompt 2** (go deeper): Which posts did best on X, and what do they have in common?

> **Prompt 3** (action): Write 5 content ideas based on these insights

## Good to Know

- You can post to LinkedIn, but its results are not available here yet.
- The numbers are totals so far for each post, not growth during the period.
- Patterns need enough published posts to mean anything. Treat early ones as hints.

## Try It Yourself

```bash
# In Claude Code with the Social Neuron MCP server connected, paste:
Show me how my content is performing and what I should create next
```

**Variations:**
> What is my best-performing post this month?
>
> Plan next week based on what is working

---

Built with [Social Neuron](https://socialneuron.com) and [Claude Code](https://claude.com/claude-code)
