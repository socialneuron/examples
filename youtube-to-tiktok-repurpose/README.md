# Repurpose a YouTube Video into TikTok Clips

Take a long-form YouTube video and automatically extract the best moments as short-form TikTok clips — each adapted for vertical format and TikTok's audience.

> **Plan**: Starter | **Credits**: ~5-8 | **Requires**: TikTok connected | [Pricing](https://socialneuron.com/pricing)

## Example Output

```
Source: "How to Build an AI Content Strategy" (YouTube, 12 min)

Clip 1: "The 3-Second Rule for Hooks" (0:42-1:15, 33s)
  Hook: "Most people lose their audience in the first 3 seconds..."
  TikTok Caption: "Stop losing viewers before you even start 🎯 #ContentStrategy #AIMarketing"
  Scheduled: Tuesday 6:00 PM

Clip 2: "AI Tools That Actually Save Time" (4:20-5:05, 45s)
  Hook: "I tested 15 AI tools so you don't have to..."
  TikTok Caption: "The only 3 AI tools worth paying for 💰 #AITools #MarketingHacks"
  Scheduled: Thursday 12:00 PM

Clip 3: "The Content Loop Nobody Talks About" (8:30-9:15, 45s)
  Hook: "Your analytics are trying to tell you something..."
  TikTok Caption: "Use your data to create better content (it's not that hard) 📊 #GrowthHacking"
  Scheduled: Saturday 10:00 AM
```

## How It Works

```
Extract Content ──→ Identify Moments ──→ Create Scripts ──→ Adapt & Schedule
  (YouTube URL)      (key timestamps,     (3 short-form     (TikTok format,
                      quotable segments)    scripts)          optimal times)
```

| Step | What Happens | Tool |
|------|-------------|------|
| 1. Extract content | Pulls transcript and metadata from the YouTube URL | `extract_url_content` |
| 2. Generate clips | Identifies the most engaging segments and creates short-form scripts | `generate_content` |
| 3. Adapt for TikTok | Reformats with hooks, captions, hashtags for TikTok | `adapt_content` |
| 4. Schedule | Posts each clip at optimal times for TikTok engagement | `schedule_post` |

## Prompts Used

> **Prompt 1**: Take my latest YouTube video and create 3 TikTok clips from it — here's the URL: https://youtube.com/watch?v=abc123

One prompt handles the full pipeline.

> **Prompt 2** (optional): Make Clip 2 shorter and add a stronger hook

> **Prompt 3** (schedule): Schedule all 3 clips spread across this week

## What Happens Under the Hood

1. **`extract_url_content`** processes the YouTube URL:
   - Pulls the full transcript with timestamps
   - Extracts video metadata (title, description, tags)
   - Identifies chapter markers if available

2. **`generate_content`** analyzes the transcript to find the best clip-worthy moments:
   - **Hook-worthy openers**: Statements that grab attention in 3 seconds
   - **Self-contained segments**: Ideas that work without context
   - **Quotable moments**: Strong opinions, surprising stats, actionable tips
   - Each clip gets a new hook written specifically for short-form

3. **`adapt_content`** transforms each clip for TikTok:
   - Vertical format framing notes
   - TikTok-native captions (shorter, punchier)
   - Hashtag strategy (mix of trending + niche)
   - Hook placement in first 1-3 seconds
   - CTA style ("Follow for more" vs "Link in bio")

4. **`schedule_post`** queues each clip at times optimized for TikTok engagement, spread across the week to avoid audience fatigue

## Try It Yourself

```bash
# In Claude Code with Social Neuron MCP server installed:
/social-neuron Take my latest YouTube video and create 3 TikTok clips from it — URL: [YOUR_VIDEO_URL]
```

**Variations:**
> Repurpose this podcast episode into 5 Instagram Reels
>
> Turn my YouTube tutorial into a LinkedIn carousel
>
> Extract the best quotes from this video for X/Twitter posts

---

Built with [Social Neuron](https://socialneuron.com) and [Claude Code](https://claude.com/claude-code)
