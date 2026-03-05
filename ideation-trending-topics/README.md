# Generate 10 Content Ideas from Trending Topics

Use Social Neuron's trend engine and Brand Brain to generate content ideas that are both timely and on-brand.

> **Plan**: Free (5 generations/day) | **Credits**: ~2 | [Pricing](https://socialneuron.com/pricing)

## Example Output

```
10 Content Ideas for AI Marketing (March 2026)

1. "Why Your AI Chatbot Needs a Brand Voice" (How-to, LinkedIn)
   Viral Score: 8.2 | Engagement Prediction: High
   Hook: "Most AI chatbots sound like everyone else's..."

2. "The 3-Minute AI Audit for Your Marketing Stack" (Listicle, X/Twitter)
   Viral Score: 7.8 | Engagement Prediction: Medium-High
   Hook: "You're probably paying for 3 AI tools that do the same thing..."

... (8 more ideas with scores, hooks, and platform recommendations)
```

## How It Works

```
Fetch Trends ──→ Load Brand Context ──→ Generate Ideas
                   (voice, audience,      (10 scored ideas
                    past performance)      with hooks)
```

| Step | What Happens | Tool |
|------|-------------|------|
| 1. Fetch trends | Pulls trending topics in your niche from social platforms | `fetch_trends` |
| 2. Load brand context | Retrieves your Brand Brain (voice, audience, past winners) | `get_ideation_context` |
| 3. Generate ideas | Produces 10 ideas scored for virality, aligned to your brand | `generate_content` |

## Prompts Used

> **Prompt 1**: Generate 10 content ideas about AI marketing based on what's trending this week

That's it — one prompt. Social Neuron handles the full pipeline.

**Variations to try:**
> Generate 5 LinkedIn carousel ideas for B2B SaaS founders
>
> Give me 10 short-form video ideas about fitness trends
>
> What content should I create this week for my cooking channel?

## What Happens Under the Hood

1. **`fetch_trends`** scans platform APIs for trending topics matching your niche
2. **`get_ideation_context`** pulls your Brand Brain profile — voice, color palette, messaging pillars — plus your historical performance data (what worked before, what didn't)
3. **`generate_content`** combines trends + brand context + performance history to generate ideas that are timely, on-brand, and informed by your past engagement data
4. Each idea gets a **viral score** using a Thompson Sampling bandit engine trained on your content performance

The key insight: ideas aren't generated in a vacuum. They're shaped by your brand identity AND your historical analytics — the Growth Loop in action.

## Try It Yourself

```bash
# In Claude Code with Social Neuron MCP server installed:
/social-neuron generate 10 content ideas about [YOUR TOPIC] based on what's trending this week
```

---

Built with [Social Neuron](https://socialneuron.com) and [Claude Code](https://claude.com/claude-code)
