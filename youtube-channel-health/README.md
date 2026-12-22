# YouTube Channel Health Check

Pull your YouTube numbers, see which videos did best, and get ideas for the next ones.

> **Plan**: Pro | **Credits**: 1-3 per idea draft | **Requires**: YouTube connected | [Pricing](https://socialneuron.com/pricing)

## Example Output

This is an illustration, not a real result.

```
YouTube Channel: 1 to 30 November
---------------------------------
Views: 8,920 | Watch time: 24,700 minutes
Subscribers: +34 gained, 6 lost
Likes: 310 | Comments: 42 | Shares: 18

Top videos:
  1. "5 AI Tools That Save Time"      1,820 views
  2. "I Planned a Month in an Hour"   1,210 views
  3. "Three SEO Mistakes"               980 views

Next video idea:
  "3 Free AI Tools for Small Shops" (follows your top video)
```

## How It Works

| Step | What Happens | Tool |
|------|-------------|------|
| 1. Channel numbers | Views, watch time, subscribers, likes, comments and shares for the dates you choose | `fetch_youtube_analytics` |
| 2. Top videos | Lists your best videos with views, watch time, likes and comments | `fetch_youtube_analytics` |
| 3. Insights | Reads what Social Neuron has learned from your stored results | `get_performance_insights` |
| 4. Best times | Ranks your top 5 posting times by average engagement | `get_best_posting_times` |
| 5. Ideas | Drafts hooks or scripts based on the above | `generate_content` |

## Prompts Used

> **Prompt 1**: Give me a health check on my YouTube channel for the last 30 days and suggest what to make next

> **Prompt 2** (one video): Show me the numbers for this video: [video ID]

> **Prompt 3** (action): Write 5 video hooks based on my best videos

## Good to Know

- The tool does not return audience retention curves, click-through rates or traffic sources. Use YouTube Studio for those.
- Insights and posting times need some published posts with results. A new account will have little to show.

## Try It Yourself

```bash
# In Claude Code with the Social Neuron MCP server connected, paste:
Give me a health check on my YouTube channel and suggest what to make next
```

**Variations:**
> Compare my top 10 videos. What do they have in common?
>
> Show my daily views for last month

---

Built with [Social Neuron](https://socialneuron.com) and [Claude Code](https://claude.com/claude-code)
