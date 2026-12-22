# Create an Instagram Carousel

Turn a topic into a multi-slide Instagram carousel, with the words and an AI image for each slide.

> **Plan**: Pro | **Credits**: about 130 for 7 slides at the lowest image price; text only is 24 | **Requires**: Instagram connected to publish | [Pricing](https://socialneuron.com/pricing)

## Example Output

This is an illustration, not a real result.

```
Instagram Carousel: "5 AI Tools for Content Creators"

Slide 1 (Cover): "5 AI Tools Worth Your Time"
Slide 2:         "Edit video by editing the transcript"
Slide 3:         "Plan a week of posts in one sitting"
... (3 more slides)
Slide 7 (CTA):   "Save this for later"
```

## How It Works

| Step | What Happens | Tool |
|------|-------------|------|
| 1. Create the carousel | Writes 3 to 10 slides and starts an AI image for each one | `create_carousel` |
| 2. Wait for the images | Checks each image until it is ready | `check_status` |
| 3. Check the caption | Scores the caption out of 35. The default pass mark is 26 | `quality_check` |
| 4. Schedule | Posts the finished slides to Instagram at a time you choose | `schedule_post` |

## Prompts Used

> **Prompt 1**: Create a 7-slide Instagram carousel about 5 AI tools every content creator needs. Show me the slides before you schedule anything

> **Prompt 2** (schedule): Looks good. Schedule it for Thursday at 9am

## Good to Know

- Text costs 10 credits plus 2 per slide. Images cost 15 to 50 credits each, depending on the model.
- Want the words only? Ask for slide text without images, which uses `generate_carousel`.
- If your brand is saved, its colours and tone are used in the image prompts. The model does not draw your logo, so add that yourself.
- The same tools do not publish multi-slide carousels to LinkedIn.

## Try It Yourself

```bash
# In Claude Code with the Social Neuron MCP server connected, paste:
Create an Instagram carousel about [YOUR TOPIC]
```

**Variations:**
> Create a carousel breaking down our pricing tiers
>
> Make an educational carousel about SEO basics for beginners
>
> Create a "myths vs reality" carousel about remote work

---

Built with [Social Neuron](https://socialneuron.com) and [Claude Code](https://claude.com/claude-code)
