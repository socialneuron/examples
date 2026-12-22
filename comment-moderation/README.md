# Moderate YouTube Comments

Read, sort and answer the comments on your YouTube videos: hide spam, reply to common questions, and pick out the ones that need you. Through an assistant, YouTube is the only platform supported today. The Social Neuron app also handles Instagram comments.

> **Plan**: Team | **Requires**: YouTube connected | [Pricing](https://socialneuron.com/pricing)

## Example Output

```
Comment Moderation Report — Last 24 Hours
──────────────────────────────────────────
Total Comments: 47 | New: 12 | Replied: 8 | Flagged: 3

High-Value (respond first):
  1. @sarahdev: "This is exactly what we need for our team.
     How does pricing work for 3 users?"
     → Suggested reply: "Thanks Sarah! Our Team plan supports up to 3
        members — check out socialneuron.com/pricing for details."

  2. @techreviewer: "Great demo. Can this integrate with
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
  (YouTube)         (spam,        (FAQ matches)   (high-value,
                     question,                      complex)
                     compliment)
```

| Step | What Happens | Tool |
|------|-------------|------|
| 1. List comments | Pulls recent comments from your YouTube channel or one video | `list_comments` |
| 2. Reply | Responds to comments with brand-appropriate messages | `reply_to_comment` |
| 3. Moderate | Hides spam and low-quality comments | `moderate_comment` |
| 4. Post | Adds a new comment to a video | `post_comment` |

## Prompts Used

> **Prompt 1**: Check my recent comments and handle them — reply to questions, hide spam, and flag anything important

One prompt triggers the full moderation pipeline.

> **Prompt 2** (targeted): Reply to the top 3 most important unanswered comments

> **Prompt 3** (cleanup): Hide all spam comments from the last week

## What Happens Under the Hood

1. **`list_comments`** pulls comments from your channel:
   - Returns recent comments across the channel, or for one video ID
   - Includes the text, author, like count and reply count

2. **`reply_to_comment`** posts the reply Claude has written. Ask to see replies before they go out if you want to approve them first

3. **`moderate_comment`** changes a comment's moderation status. Claude decides which comments look like spam, so tell it what you want kept

4. **`post_comment`** adds a new top-level comment to a video

## Try It Yourself

```bash
# In Claude Code with the Social Neuron MCP server connected, paste:
Check my recent comments and handle them: reply to questions and hide spam
```

**Variations:**
> Show me all unanswered comments from this week
>
> Auto-reply to FAQ comments on my latest YouTube video
>
> Find and hide all spam comments on my channel

---

Built with [Social Neuron](https://socialneuron.com) and [Claude Code](https://claude.com/claude-code)
