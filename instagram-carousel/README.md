# Create an Instagram Carousel

Turn a topic into a multi-slide Instagram carousel — complete with slide copy, visual direction, and captions.

> **Plan**: Pro | **Credits**: ~3-5 | [Pricing](https://socialneuron.com/pricing)

## Example Output

```
Instagram Carousel: "5 AI Tools Every Content Creator Needs in 2026"

Slide 1 (Cover):
  Headline: "5 AI Tools Every Creator Needs"
  Subtext: "Stop wasting time on tools that don't work"
  Visual: Bold typography on brand gradient background

Slide 2:
  Tool: "Social Neuron — Content Autopilot"
  Key Point: "Plans, creates, and schedules a full week in 10 minutes"
  Visual: App screenshot with calendar view

Slide 3:
  Tool: "Descript — Video Editing"
  Key Point: "Edit video by editing text"
  Visual: Split screen before/after

... (2 more slides)

Slide 6 (CTA):
  Headline: "Save this for later"
  CTA: "Follow @yourbrand for more creator tools"
  Visual: Brand logo + handle

Caption: 2,200 chars with storytelling hook, 30 optimized hashtags
```

## How It Works

```
Generate Script ──→ Create Carousel ──→ Quality Check ──→ Schedule
  (slide copy,        (structured          (brand voice,
   visual notes)       slide data)          engagement score)
```

| Step | What Happens | Tool |
|------|-------------|------|
| 1. Generate script | Creates slide-by-slide copy with visual direction | `generate_content` |
| 2. Create carousel | Structures content into carousel format with design specs | `generate_carousel` |
| 3. Quality check | Verifies brand alignment and predicted engagement | `quality_check` |
| 4. Schedule | Posts at your optimal Instagram engagement window | `schedule_post` |

## Prompts Used

> **Prompt 1**: Create an Instagram carousel about 5 AI tools every content creator needs

One prompt handles the full pipeline.

**Variations:**
> Create a carousel breaking down our pricing tiers
>
> Make an educational carousel about SEO basics for beginners
>
> Create a "myths vs reality" carousel about remote work

## What Happens Under the Hood

1. **`generate_content`** produces slide copy using your Brand Brain voice:
   - Cover slide with attention-grabbing headline
   - 4-8 content slides with one key point each
   - CTA slide with clear next action
   - Visual direction notes for each slide

2. **`generate_carousel`** transforms the copy into structured carousel data:
   - Slide dimensions (1080x1350 recommended)
   - Typography hierarchy (headline, body, caption)
   - Brand color application from Brand Brain
   - Consistent design system across all slides

3. **`quality_check`** evaluates the carousel for:
   - Brand voice consistency across slides
   - Information density per slide (not too much, not too little)
   - CTA clarity and placement
   - Predicted engagement score

4. **`schedule_post`** publishes at your best Instagram time based on historical engagement data

## Try It Yourself

```bash
# In Claude Code with the Social Neuron MCP server connected, paste:
Create an Instagram carousel about [YOUR TOPIC]
```

**Pro tip:** Carousels get 3x more engagement than single images on Instagram. Use them for educational content, listicles, and step-by-step guides.

---

Built with [Social Neuron](https://socialneuron.com) and [Claude Code](https://claude.com/claude-code)
