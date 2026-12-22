# Extract Your Brand Voice

Turn your website into a draft brand profile, correct it, and save it so later content can use it.

> **Plan**: Pro | **Credits**: none for the website check; later drafts cost 1-3 each | [Pricing](https://socialneuron.com/pricing)

## Example Output

This is an illustration, not a real result.

```
Suggested brand profile: Acme

Voice:    Confident, direct, technical but easy to follow
Audience: Technical founders and product managers
Pillars:  1. AI should support people, not replace them
          2. Ship quickly and measure the result

Please check this before I save it.
```

## How It Works

| Step | What Happens | Tool |
|------|-------------|------|
| 1. Extract | Suggests brand details from the website or social profile link you give | `extract_brand` |
| 2. Review | You correct anything wrong or missing | (conversation) |
| 3. Save | Saves the profile to your account | `save_brand_profile` |
| 4. Confirm | Reads the saved profile back | `get_brand_profile` |

## Prompts Used

> **Prompt 1**: Suggest a brand profile from https://mycompany.com and show it to me before saving

> **Prompt 2** (correct it): Make the tone more casual and add "developer education" as a pillar, then save it

> **Prompt 3** (check): Show me my current brand profile

## Good to Know

- The result is a suggestion. It can be thin, or filled in with guesses, so always review it before saving.
- It takes a link, not pasted text.
- Once saved, tools such as `generate_content`, `adapt_content` and `plan_content_week` load the profile for that project.
- Use `update_platform_voice` to set a different tone for one platform.

## Try It Yourself

```bash
# In Claude Code with the Social Neuron MCP server connected, paste:
Suggest a brand profile from https://yourwebsite.com and show it to me before saving
```

**Variations:**
> Update my brand voice: we are now more playful
>
> Set a more formal voice for LinkedIn than for TikTok

---

Built with [Social Neuron](https://socialneuron.com) and [Claude Code](https://claude.com/claude-code)
