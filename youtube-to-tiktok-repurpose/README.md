# Turn a YouTube Transcript into TikTok Scripts

Paste the transcript of a long YouTube video and get short TikTok scripts from its best moments, each written for TikTok's audience. You cut or film the clips; Social Neuron writes the scripts and captions and schedules the finished videos.

> **Plan**: Pro | **Credits**: 1-3 per draft | **Requires**: TikTok connected | [Pricing](https://socialneuron.com/pricing)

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
Paste Transcript ─→ Identify Moments ──→ Create Scripts ──→ Adapt & Schedule
  (with timestamps)  (key timestamps,     (3 short-form     (TikTok format,
                      quotable segments)    scripts)          optimal times)
```

| Step | What Happens | Tool |
|------|-------------|------|
| 1. Paste the transcript | Copy it from YouTube's "Show transcript" panel. YouTube links can't be read directly | None |
| 2. Generate clips | Identifies the most engaging segments and creates short-form scripts | `generate_content` |
| 3. Adapt for TikTok | Reformats with hooks, captions, hashtags for TikTok | `adapt_content` |
| 4. Schedule | Posts each finished clip at a time you choose | `schedule_post` |

## Prompts Used

> **Prompt 1**: Here is the transcript of my latest YouTube video. Write 3 TikTok scripts from its best moments, with captions: [paste transcript]

> **Prompt 2** (optional): Make Clip 2 shorter and add a stronger hook

> **Prompt 3** (schedule): Here are the 3 finished videos. Schedule them across this week

## What Happens Under the Hood

1. You paste the transcript. Keep the timestamps so each script can point back to the moment it came from.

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

4. **`schedule_post`** queues each finished video you supply, spread across the week

## Try It Yourself

```bash
# In Claude Code with the Social Neuron MCP server connected, paste:
Write 3 TikTok scripts with captions from the best moments in this transcript: [PASTE TRANSCRIPT]
```

**Variations:**
> Turn this podcast transcript into 5 Instagram Reels scripts
>
> Turn this tutorial transcript into an Instagram carousel
>
> Extract the best quotes from this transcript for X/Twitter posts

---

Built with [Social Neuron](https://socialneuron.com) and [Claude Code](https://claude.com/claude-code)
