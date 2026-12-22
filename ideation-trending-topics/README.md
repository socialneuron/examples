# Generate Content Ideas from Trending Topics

Use current trends and your brand profile to get content ideas that are timely and on-brand.

> **Plan**: Pro | **Credits**: 1-3 per draft | [Pricing](https://socialneuron.com/pricing)

## Example Output

This is an illustration, not a real result.

```
Content ideas: AI for small shops

1. "Why your chatbot needs a brand voice" (how-to, LinkedIn)
   Hook: "Most chatbots sound like everyone else's."

2. "A 3-minute check of your marketing tools" (list, X)
   Hook: "You may be paying three times for the same thing."

... (8 more ideas)
```

## How It Works

| Step | What Happens | Tool |
|------|-------------|------|
| 1. Fetch trends | Gets trending YouTube videos or rising Google searches. It can also read a feed or web page | `fetch_trends` |
| 2. Load your context | Gets your brand details and what has worked before | `get_ideation_context` |
| 3. Write ideas | Drafts ideas and hooks from both | `generate_content` |

## Prompts Used

> **Prompt 1**: Generate 10 content ideas about AI marketing based on what is trending this week

## Good to Know

- Trends come from YouTube and Google searches, not from every social platform.
- Trend results are kept for an hour. Ask for a fresh pull if you need the latest.
- Past results only help once you have published posts with numbers behind them.

## Try It Yourself

```bash
# In Claude Code with the Social Neuron MCP server connected, paste:
Generate 10 content ideas about [YOUR TOPIC] based on what is trending this week
```

**Variations:**
> Generate 5 LinkedIn post ideas for B2B founders
>
> Give me 10 short video ideas about fitness trends
>
> What should I create this week for my cooking channel?

---

Built with [Social Neuron](https://socialneuron.com) and [Claude Code](https://claude.com/claude-code)
