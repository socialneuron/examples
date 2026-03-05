# Turn One Idea Into 5 Platform-Native Posts

Write one prompt. Get five posts — each adapted for a different platform's format, audience, and best practices.

> **Plan**: Free (5 generations/day) | **Credits**: ~3-5 | [Pricing](https://socialneuron.com/pricing)

## Example Output

```
Idea: "Our new AI feature can analyze 10,000 comments in 30 seconds"

LinkedIn (1,300 chars):
  Hook: "We just shipped something that changes how brands listen."
  Body: Professional narrative with data points, customer impact...
  CTA: "Try it free → link"
  Hashtags: #AI #SocialListening #MarTech

X/Twitter (280 chars):
  "10,000 comments. 30 seconds. Our new AI doesn't just read
   your comments — it understands them. 🧵👇"

Instagram Caption (2,200 chars):
  Storytelling hook, behind-the-scenes angle, emoji-rich...
  30 hashtags optimized for reach

TikTok Script (60s):
  Hook (0-3s): "What if you could read every comment on your post?"
  Problem (3-10s): Setup...
  Solution (10-40s): Demo walkthrough...
  CTA (40-60s): "Link in bio"

YouTube Description (5,000 chars):
  SEO-optimized title, timestamps, keywords, cards placement...
```

## How It Works

```
Generate Script ──→ Adapt × 5 Platforms ──→ Quality Check ──→ Present All
  (core message)     (format, length,         (brand voice,
                      hashtags, hooks)          safety, score)
```

| Step | What Happens | Tool |
|------|-------------|------|
| 1. Generate core script | Creates the core message from your prompt | `generate_content` |
| 2. Adapt per platform | Tailors format, length, hashtags, and hooks for each platform | `adapt_content` |
| 3. Quality check | Verifies brand alignment, safety, and engagement score | `quality_check` |

## Prompts Used

> **Prompt 1**: Create a post about our new AI feature that analyzes comments in real-time

That single prompt triggers the full pipeline. Claude calls `generate_content` once, then `adapt_content` for each platform.

**Variations:**
> Create a product launch announcement for our mobile app
>
> Write a thought leadership post about the future of remote work
>
> Announce our Series A funding across all platforms

## What Happens Under the Hood

1. **`generate_content`** creates a platform-agnostic script using your Brand Brain voice and messaging pillars
2. **`adapt_content`** runs once per platform, applying:
   - **Character limits**: 280 for X, 2,200 for Instagram, etc.
   - **Hashtag strategy**: Platform-specific hashtag counts and relevance
   - **Hook placement**: TikTok hooks in first 3 seconds, LinkedIn hooks in first line
   - **CTA style**: "Link in bio" for Instagram, direct URLs for LinkedIn
   - **Formatting**: Threads for X, line breaks for LinkedIn, emoji density per platform
3. **`quality_check`** scores each adapted post for brand voice consistency, content safety, and predicted engagement

The adaptation isn't just reformatting — each platform gets a genuinely different creative approach while maintaining a consistent core message.

## Try It Yourself

```bash
# In Claude Code with Social Neuron MCP server installed:
/post Create a post about [YOUR TOPIC]
```

**Pro tip:** After generating, you can ask Claude to schedule all posts with optimal timing:
> Schedule these posts at the best times this week

---

Built with [Social Neuron](https://socialneuron.com) and [Claude Code](https://claude.com/claude-code)
