# Create a Video Storyboard

Go from a short brief to a scene-by-scene storyboard, then make the images, voiceover and video clips you want from it.

> **Plan**: Pro | **Credits**: 10 for the storyboard; images, voice and video cost extra (see below) | [Pricing](https://socialneuron.com/pricing)

## Example Output

This is an illustration, not a real result.

```
Storyboard: "30-Second Product Demo"

Scene 1 (0-3s):   Person looking at a blank screen
                  Voice: "Writer's block costs you hours."
Scene 2 (3-8s):   Clock ticking, cursor blinking
                  Voice: "What if you never started from scratch?"
Scene 3 (8-25s):  App screen with text appearing
                  Voice: "Describe what you need."
Scene 4 (25-30s): Logo and web address
                  Voice: "Try it free."
```

## How It Works

| Step | What Happens | Tool |
|------|-------------|------|
| 1. Create the storyboard | Plans the scenes, timings, captions, voiceover text and image prompts | `create_storyboard` |
| 2. Make the images | Creates an AI image for a scene | `generate_image` |
| 3. Add a voiceover | Turns the voiceover text into audio | `generate_voiceover` |
| 4. Make video clips | Creates an AI video clip for a scene | `generate_video` |
| 5. Wait for results | Checks each image or video until it is ready | `check_status` |

## Prompts Used

> **Prompt 1**: Create a 30-second vertical storyboard for a demo of our AI writing tool

> **Prompt 2** (change it): Make the hook more dramatic and set scene 3 on a phone screen

> **Prompt 3** (make media): Tell me what the images, voiceover and clips will cost, then make them once I agree

## Good to Know

- Images cost 15 to 50 credits each, a voiceover costs 15, and video starts at 30 credits a clip. Some video models cost several hundred.
- `generate_video` makes separate AI clips. It does not join your images, clips and voiceover into one finished video, so use a video editor for the final cut.
- To render a ready-made template instead, use `list_compositions` and `render_template_video`.

## Try It Yourself

```bash
# In Claude Code with the Social Neuron MCP server connected, paste:
Create a 30-second storyboard for [YOUR PRODUCT]
```

**Variations:**
> Create a 60-second explainer storyboard for our mobile app
>
> Make a 15-second Instagram ad storyboard for our summer sale
>
> Create a 10-second YouTube intro storyboard for my tech channel

---

Built with [Social Neuron](https://socialneuron.com) and [Claude Code](https://claude.com/claude-code)
