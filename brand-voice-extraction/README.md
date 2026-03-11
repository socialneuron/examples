# Extract Your Brand Voice and Apply It Everywhere

Turn your website into a structured brand identity — voice, tone, messaging pillars, audience personas — that enriches every piece of content Social Neuron creates.

> **Plan**: Free (5 generations/day) | **Credits**: ~1 | [Pricing](https://socialneuron.com/pricing)

## Example Output

```
Brand Profile: Acme AI

Voice: Confident, technical but accessible, direct
Tone: Professional with warmth — like a senior engineer explaining to a smart friend
Messaging Pillars:
  1. "AI should amplify humans, not replace them"
  2. "Enterprise-grade doesn't mean enterprise-complicated"
  3. "Ship fast, measure everything"

Audience: Technical founders, product managers, developer advocates
Industry: B2B SaaS / AI Infrastructure
Content Style: Data-backed, example-heavy, avoid jargon without sacrificing precision
```

## How It Works

```
Crawl Website ──→ Extract Brand ──→ Store Profile ──→ Enrich Everything
  (homepage,        (voice, tone,     (Brand Brain)     (ideation, posts,
   about, blog)      audience)                           plans use it)
```

| Step | What Happens | Tool |
|------|-------------|------|
| 1. Extract brand | Crawls your website to identify voice, tone, audience, and messaging | `extract_brand` |
| 2. Review & refine | Presents the profile for your approval and adjustments | (conversation) |
| 3. Store profile | Saves to Brand Brain for all future content generation | `save_brand_profile` |
| 4. Verify | Retrieve the stored profile to confirm it's saved | `get_brand_profile` |

## Prompts Used

> **Prompt 1**: Extract brand voice from https://mycompany.com

> **Prompt 2** (optional refinement): Make the tone slightly more casual, and add "developer education" as a messaging pillar

> **Prompt 3** (verify): Show me my current brand profile

## What Happens Under the Hood

1. **`extract_brand`** crawls your website — homepage, about page, blog posts — and uses AI to identify:
   - **Voice attributes**: how you sound (confident, playful, authoritative)
   - **Tone**: the emotional register (warm, formal, casual)
   - **Messaging pillars**: your core narrative themes
   - **Audience personas**: who you're writing for
   - **Content style**: length preferences, formatting, vocabulary level

2. **`save_brand_profile`** persists this as your Brand Brain — a structured profile stored in your account

3. From this point forward, **every tool** that generates content pulls your Brand Brain automatically:
   - `generate_content` uses your voice and pillars to shape ideas
   - `adapt_content` matches platform tone while staying on-brand
   - `plan_content_week` ensures weekly plans align with messaging pillars
   - `quality_check` verifies content matches your brand voice

This is the **Brand Brain pervasive pipeline** — extract once, apply everywhere.

## Try It Yourself

```bash
# In Claude Code with Social Neuron MCP server installed:
/socialneuron extract brand voice from https://yourwebsite.com
```

**Follow-up ideas:**
- Extract a competitor's brand voice to understand differentiation
- Update your brand voice after a rebrand or pivot
- Create platform-specific voice variations (LinkedIn vs TikTok)

---

Built with [Social Neuron](https://socialneuron.com) and [Claude Code](https://claude.com/claude-code)
