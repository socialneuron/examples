# Set Up Content Autopilot

Tell Social Neuron which days to create content, how much it may spend, and who approves the posts. Autopilot then runs on that schedule.

> **Plan**: Team | **Credits**: depends on what each run makes, so set a limit | **Requires**: 1+ connected platform | [Pricing](https://socialneuron.com/pricing)

## Example Output

```
Autopilot: Weekly product tips
──────────────────────────────
Days: Mon, Wed, Fri at 09:00 (Europe/London)
Limits: 30 credits per run, 90 per week
Approval: every post waits for you
Status: Active
```

## How It Works

| Step | What Happens | Tool |
|------|-------------|------|
| 1. Create | Sets the days, time, credit limits and approval mode | `create_autopilot_config` |
| 2. Check | Shows what is set up | `list_autopilot_configs` |
| 3. Monitor | Shows recent runs and what is waiting for you | `get_autopilot_status` |
| 4. Change | Pauses it, or changes the days, time or credit limits | `update_autopilot_config` |

## Prompts Used

> **Prompt 1**: Set up autopilot for my project on Monday, Wednesday and Friday at 9am London time. Spend no more than 30 credits a run, and let me approve every post

> **Prompt 2** (check): What's the current autopilot status?

> **Prompt 3** (adjust): Move it to Tuesdays and Thursdays

## Good to Know

- Start with every post waiting for your approval, and only loosen that once you trust the results.
- Set both credit limits. They stop a run from spending more than you expect.

## Try It Yourself

```bash
# In Claude Code with the Social Neuron MCP server connected, paste:
Set up autopilot on Monday, Wednesday and Friday at 9am. Limit each run to 30 credits and let me approve every post
```

**Variations:**
> Lower the autopilot limit to 60 credits a week
>
> Pause autopilot for the holiday week

---

Built with [Social Neuron](https://socialneuron.com) and [Claude Code](https://claude.com/claude-code)
