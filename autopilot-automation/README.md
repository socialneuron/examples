# Set Up Hands-Free Content Autopilot

Configure Social Neuron to automatically generate, quality-check, and queue content on a schedule — a content engine that runs while you sleep.

> **Plan**: Pro | **Credits**: ~5/run | **Requires**: 1+ connected platform | [Pricing](https://socialneuron.com/pricing)

## Example Output

```
Autopilot Configuration
────────────────────────
Schedule: 3x per week (Mon, Wed, Fri)
Platforms: YouTube, TikTok
Content Types: How-to videos, product tips, trend commentary
Quality Threshold: 7.0/10 minimum
Approval Mode: Auto-approve above 8.0, manual review below

Status: Active
Next Run: Monday, March 10 at 08:00 AM
Last Run: Friday, March 7 — 3 posts generated, 3 passed quality, 2 auto-approved

Queue:
  Mon 09:00 YouTube  — "5 AI Shortcuts for Content Creators" (Score: 8.4, auto-approved)
  Mon 12:00 TikTok   — "POV: Your AI writes better hooks than you" (Score: 8.1, auto-approved)
  Wed 10:00 YouTube   — "Why Your Captions Need AI" (Score: 7.2, pending review)
```

## How It Works

```
Configure ──→ Autopilot Runs ──→ Quality Gate ──→ Auto-Schedule
  (schedule,    (generates          (score each     (approved posts
   platforms,    content per          post, flag      go to queue)
   rules)        run)                 low scores)
```

| Step | What Happens | Tool |
|------|-------------|------|
| 1. Configure | Set schedule, platforms, content types, and quality thresholds | `update_autopilot_config` |
| 2. Verify | Review the configuration before activating | `list_autopilot_configs` |
| 3. Check status | Monitor what autopilot has generated and scheduled | `get_autopilot_status` |

## Prompts Used

> **Prompt 1**: Configure autopilot to create and post 3 times per week on YouTube and TikTok

> **Prompt 2** (check): What's the current autopilot status?

> **Prompt 3** (adjust): Change to 5 posts per week and add LinkedIn

## What Happens Under the Hood

1. **`update_autopilot_config`** saves your automation rules:
   - **Schedule**: How often to run (daily, 3x/week, weekly)
   - **Platforms**: Which connected accounts to post to
   - **Content types**: What kind of content to generate (how-to, listicles, trends)
   - **Quality threshold**: Minimum score for auto-approval
   - **Approval mode**: Auto-approve high-scoring content, flag the rest for review

2. When autopilot runs (on schedule), it executes a full pipeline:
   - Pulls your Brand Brain for voice/tone
   - Checks trending topics for timeliness
   - Generates content using `generate_content`
   - Adapts for each target platform using `adapt_content`
   - Runs `quality_check` on every post
   - Posts scoring above your threshold → auto-scheduled
   - Posts below threshold → queued for manual review

3. **`get_autopilot_status`** shows you:
   - What's been generated and scheduled
   - What's pending your review
   - Success/failure rates
   - Credit usage

The autopilot respects all safety rails — content goes through the same quality checks, brand alignment scoring, and platform-specific validation as manually created posts.

## Try It Yourself

```bash
# In Claude Code with Social Neuron MCP server installed:
/social-neuron Configure autopilot to create and post 3 times per week on YouTube and TikTok
```

**Variations:**
> Set up daily LinkedIn posts about B2B marketing
>
> Configure autopilot for 5 Instagram reels per week
>
> Pause autopilot for the holiday week

---

Built with [Social Neuron](https://socialneuron.com) and [Claude Code](https://claude.com/claude-code)
