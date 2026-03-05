# YouTube Channel Health Check

Pull your YouTube analytics, identify what's working, and get data-driven recommendations for your next videos.

> **Plan**: Starter | **Credits**: ~2 | **Requires**: YouTube connected | [Pricing](https://socialneuron.com/pricing)

## Example Output

```
YouTube Channel Health — Last 30 Days
─────────────────────────────────────
Subscribers: 12,400 (+340 this month)
Total Views: 89,200 | Watch Hours: 4,120
Avg View Duration: 4:32 / 8:15 (55%)

Top Performers:
  1. "5 AI Tools That Actually Save Time" — 18,200 views, 62% retention
  2. "I Built a Content Calendar in 60s" — 12,100 views, 58% retention
  3. "The SEO Trick Nobody Talks About" — 9,800 views, 51% retention

Patterns:
  ✓ How-to videos get 2.8x more views than vlogs
  ✓ Videos under 10 min have 40% better retention
  ✓ Thumbnails with text overlays get 1.6x more CTR
  ✓ Publishing Tuesday/Thursday at 10 AM drives peak engagement

Recommendations:
  1. Double down on how-to format (your highest performer)
  2. Keep videos 6-10 minutes (sweet spot for your audience)
  3. Next video idea: "3 Free AI Tools to Replace Your Entire Marketing Stack"
     (combines your top topic + winning format)
```

## How It Works

```
Fetch Analytics ──→ Extract Patterns ──→ Get Best Times ──→ Recommendations
  (views, retention,   (what formats,      (when to           (data-driven
   subscribers)         topics work)        publish)            video ideas)
```

| Step | What Happens | Tool |
|------|-------------|------|
| 1. Fetch analytics | Pulls YouTube channel metrics — views, retention, subscribers | `fetch_youtube_analytics` |
| 2. Get insights | Extracts performance patterns across your videos | `get_performance_insights` |
| 3. Best times | Identifies optimal publishing schedule | `get_best_posting_times` |
| 4. Generate ideas | Creates video ideas informed by what's working | `generate_content` |

## Prompts Used

> **Prompt 1**: Give me a health check on my YouTube channel and tell me what to create next

One prompt runs the full analysis pipeline.

> **Prompt 2** (deep dive): Why is my retention dropping after the 2-minute mark?

> **Prompt 3** (action): Create 5 video ideas based on my best-performing content

## What Happens Under the Hood

1. **`fetch_youtube_analytics`** pulls comprehensive channel data:
   - Video-level metrics (views, likes, comments, shares)
   - Audience retention curves
   - Subscriber growth trends
   - Traffic sources (search, suggested, browse)
   - Click-through rates on thumbnails

2. **`get_performance_insights`** analyzes patterns across your videos:
   - Which content formats perform best (tutorial, review, vlog)
   - Optimal video length for your audience
   - Topic clusters that drive engagement
   - Thumbnail and title patterns that increase CTR

3. **`get_best_posting_times`** crunches your historical data:
   - Peak viewing hours for your subscriber base
   - Best days of the week for your niche
   - Seasonal trends in your content category

4. **`generate_content`** uses all insights to produce video ideas:
   - Weighted toward your best formats and topics
   - Timed for your peak engagement windows
   - Includes title suggestions optimized for search and CTR

## Try It Yourself

```bash
# In Claude Code with Social Neuron MCP server installed:
/social-neuron Give me a health check on my YouTube channel and tell me what to create next
```

**Variations:**
> Compare my last 10 videos — which format should I focus on?
>
> What topics should I cover this month based on my analytics?
>
> Plan my next 4 YouTube videos based on what's performing best

---

Built with [Social Neuron](https://socialneuron.com) and [Claude Code](https://claude.com/claude-code)
