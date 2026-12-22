# Turn One Idea Into 5 Platform-Native Posts

Write one prompt and get five drafts, each shaped for a different platform.

> **Plan**: Pro | **Credits**: 1-3 per draft, so about 6-18 in total | [Pricing](https://socialneuron.com/pricing)

## Example Output

This is an illustration, not a real result.

```
Idea: "Our new feature sorts customer comments"

LinkedIn:  A short story about the problem, then what changed
X:         One post under 280 characters
Instagram: A caption with a strong first line
TikTok:    A 45-second script with a hook in the first 3 seconds
YouTube:   A title and description
```

## How It Works

| Step | What Happens | Tool |
|------|-------------|------|
| 1. Write the core draft | Creates the main message from your prompt | `generate_content` |
| 2. Adapt it | Rewrites it once per platform: length, hashtags, tone and call to action | `adapt_content` |
| 3. Check each one | Scores each post out of 35. The default pass mark is 26 | `quality_check` |

## Prompts Used

> **Prompt 1**: Create a post about our new feature that sorts customer comments, then adapt it for LinkedIn, X, Instagram, TikTok and YouTube

> **Prompt 2** (schedule): Schedule the LinkedIn and X posts for Tuesday at 9am

## Good to Know

- The drafts are text. Instagram, TikTok and YouTube also need an image or video before you can publish.
- LinkedIn posts go to your personal profile. Company Pages, multi-slide carousels and link-preview posts are not supported, so put any link in the text.
- On X, each scheduled post is a single post, not a thread.

## Try It Yourself

```bash
# In Claude Code with the Social Neuron MCP server connected, paste:
Create a post about [YOUR TOPIC] and adapt it for LinkedIn, X, Instagram, TikTok and YouTube
```

**Variations:**
> Create a launch announcement for our mobile app
>
> Write an opinion post about the future of remote work

---

Built with [Social Neuron](https://socialneuron.com) and [Claude Code](https://claude.com/claude-code)
