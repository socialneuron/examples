# Automate Comment Moderation

Monitor, classify, and respond to comments across all your platforms — flag spam, auto-reply to common questions, and surface high-value engagement.

> **Plan**: Starter | **Credits**: ~1-2 | **Requires**: 1+ connected platform | [Pricing](https://socialneuron.com/pricing)

## Example Output

```
Comment Moderation Report — Last 24 Hours
──────────────────────────────────────────
Total Comments: 47 | New: 12 | Replied: 8 | Flagged: 3

High-Value (respond first):
  1. @sarahdev on LinkedIn: "This is exactly what we need for our team.
     How does pricing work for 10+ users?"
     → Suggested reply: "Thanks Sarah! Our Team plan supports up to 25
        members — check out socialneuron.com/pricing for details."

  2. @techreviewer on YouTube: "Great demo. Can this integrate with
     our existing CMS?"
     → Suggested reply: "Yes! Social Neuron connects via MCP protocol..."

Spam/Low-Quality (auto-moderated):
  3. @bot_account: "Check my profile for free followers" → Hidden
  4. @spammer123: "DM me for collab" → Hidden

Questions (auto-replied):
  5. @newuser: "Is there a free trial?" → Auto-replied with trial link
  6. @creator_mike: "What platforms do you support?" → Auto-replied
```

## How It Works

```
List Comments ──→ Classify ──→ Auto-Reply ──→ Flag for Review
  (all platforms)   (spam,        (FAQ matches)   (high-value,
                     question,                      complex)
                     compliment)
```

| Step | What Happens | Tool |
|------|-------------|------|
| 1. List comments | Pulls recent comments across all connected platforms | `list_comments` |
| 2. Reply | Responds to comments with brand-appropriate messages | `reply_to_comment` |
| 3. Moderate | Hides spam and low-quality comments | `moderate_comment` |
| 4. Post | Proactively comment on relevant content | `post_comment` |

## Prompts Used

> **Prompt 1**: Check my recent comments and handle them — reply to questions, hide spam, and flag anything important

One prompt triggers the full moderation pipeline.

> **Prompt 2** (targeted): Reply to the top 3 most important unanswered comments

> **Prompt 3** (cleanup): Hide all spam comments from the last week

## What Happens Under the Hood

1. **`list_comments`** pulls comments from all connected platforms:
   - Filters by date range, platform, or post
   - Returns comment text, author, platform, and engagement metrics
   - Identifies which comments are already replied to

2. **`reply_to_comment`** generates and posts responses:
   - Uses your Brand Brain voice for consistent tone
   - Matches platform conventions (formal on LinkedIn, casual on TikTok)
   - Includes relevant links or CTAs when appropriate

3. **`moderate_comment`** handles low-quality comments:
   - Hides spam, self-promotion, and bot comments
   - Flags potentially harmful content for manual review
   - Preserves legitimate criticism and feedback

4. **`post_comment`** enables proactive engagement:
   - Comment on relevant industry posts
   - Thank users who share your content
   - Join conversations in your niche

## Try It Yourself

```bash
# In Claude Code with Social Neuron MCP server installed:
/social-neuron Check my recent comments and handle them — reply to questions, hide spam
```

**Variations:**
> Show me all unanswered comments from this week
>
> Auto-reply to FAQ comments on my latest YouTube video
>
> Find and hide all spam comments across my platforms

---

Built with [Social Neuron](https://socialneuron.com) and [Claude Code](https://claude.com/claude-code)
