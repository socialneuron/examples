# Create a Product Launch Storyboard

Go from a text prompt to a visual storyboard with AI-generated frames — ready to export as video.

> **Plan**: Pro | **Credits**: ~15-30 | [Pricing](https://socialneuron.com/pricing)

## Example Output

```
Storyboard: "30-Second Product Demo — AI Writing Tool"

Frame 1 (0-3s): Hook
  [Image: Person frustrated at blank screen]
  Narration: "Writer's block costs you 2 hours a day."

Frame 2 (3-8s): Problem
  [Image: Clock ticking, cursor blinking on empty doc]
  Narration: "What if you never had to start from scratch again?"

Frame 3 (8-18s): Solution
  [Image: App UI with text appearing, brand colors]
  Narration: "Meet Acme Writer. Describe what you need..."

Frame 4 (18-25s): Proof
  [Image: Before/after split screen]
  Narration: "From blank page to polished draft in 30 seconds."

Frame 5 (25-30s): CTA
  [Image: Logo + URL on brand background]
  Narration: "Try it free at acme.ai"

Export: MP4 (1080x1920) | Duration: 30s | Frames: 5
```

## How It Works

```
Generate Script ──→ Create Storyboard ──→ Generate Frames ──→ Export Video
  (scenes, timing,    (structured         (AI images per       (MP4 with
   narration)           scene data)          scene)              transitions)
```

| Step | What Happens | Tool |
|------|-------------|------|
| 1. Generate script | Creates a scene-by-scene script with timing and narration | `generate_content` |
| 2. Create storyboard | Structures the script into a storyboard with scene metadata | `create_storyboard` |
| 3. Generate frames | Creates an AI image for each scene using your brand colors | `generate_image` |
| 4. Add voiceover | Generates narration audio from the script | `generate_voiceover` |
| 5. Render video | Assembles frames + audio into a final video | `generate_video` |

## Prompts Used

> **Prompt 1**: Create a 30-second product demo storyboard for our AI writing tool

> **Prompt 2** (optional): Make the hook more dramatic and change Frame 3 to show a mobile screen

> **Prompt 3** (export): Render this as a vertical video for TikTok

## What Happens Under the Hood

1. **`generate_content`** produces a screenplay-style script, broken into scenes with:
   - Timing markers (start/end seconds)
   - Visual descriptions for each frame
   - Narration/voiceover text
   - On-screen text overlays

2. **`create_storyboard`** transforms the script into structured storyboard data:
   - Scene ordering and transitions
   - Frame dimensions (16:9, 9:16, 1:1)
   - Brand color application (from Brand Brain)
   - Typography settings

3. **`generate_image`** creates an AI-generated image for each scene using the visual description, constrained to your brand palette and style

4. **`generate_voiceover`** synthesizes narration audio from the script text

5. **`generate_video`** uses Remotion to assemble everything into a final video:
   - Frames with smooth transitions
   - Voiceover audio track
   - On-screen text with brand typography
   - Background music (optional)

## Try It Yourself

```bash
# In Claude Code with Social Neuron MCP server installed:
/social-neuron Create a 30-second product demo storyboard for [YOUR PRODUCT]
```

**Variations:**
> Create a 60-second explainer video storyboard for our mobile app
>
> Make a 15-second Instagram ad storyboard for our summer sale
>
> Create a YouTube intro storyboard (10 seconds) for my tech channel

---

Built with [Social Neuron](https://socialneuron.com) and [Claude Code](https://claude.com/claude-code)
