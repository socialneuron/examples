# Social Neuron Examples

Prompt-driven workflows that show what [Social Neuron](https://socialneuron.com) can do with [Claude Code](https://claude.com/claude-code). Each example is a self-contained recipe you can copy-paste and run.

No code required — the prompts ARE the interface.

## Prerequisites

1. A [Social Neuron](https://socialneuron.com) account
2. [Claude Code](https://claude.com/claude-code) installed
3. The Social Neuron MCP server:

```bash
npx @socialneuron/mcp-server setup
```

## Examples

| # | Example | What It Does | Min Plan | Est. Credits |
|---|---------|-------------|----------|-------------|
| 1 | [Ideation: Trending Topics](./ideation-trending-topics/) | Generate 10 content ideas from what's trending | Free | ~2 |
| 2 | [Brand Voice Extraction](./brand-voice-extraction/) | Extract and store your brand identity from a website | Free | ~1 |
| 3 | [Single Idea to Multi-Platform](./single-idea-to-multi-platform/) | Turn one idea into 5 platform-native posts | Free | ~3-5 |
| 4 | [Weekly Content Plan](./weekly-content-plan/) | Plan and schedule a full week of content | Starter | ~10-15 |
| 5 | [Storyboard from Script](./storyboard-from-script/) | Script to visual storyboard to video | Pro | ~15-30 |
| 6 | [Growth Loop Analysis](./growth-loop-analysis/) | Analyze performance and get smarter content ideas | Starter | ~2 |
| 7 | [Autopilot Automation](./autopilot-automation/) | Set up a hands-free content engine | Pro | ~5/run |
| 8 | [YouTube to TikTok Repurpose](./youtube-to-tiktok-repurpose/) | Repurpose long-form video into short-form clips | Starter | ~5-8 |
| 9 | [Instagram Carousel](./instagram-carousel/) | Create a multi-slide Instagram carousel from a topic | Starter | ~3-5 |
| 10 | [Comment Moderation](./comment-moderation/) | Monitor, classify, and auto-respond to comments | Starter | ~1-2 |
| 11 | [YouTube Channel Health](./youtube-channel-health/) | Analyze your YouTube performance and plan next videos | Starter | ~2 |

## The Closed Loop

Social Neuron connects every stage of the content lifecycle into a learning system:

```
  Ideate ──→ Create ──→ Distribute
    ↑                       │
    │                       ▼
    └──── Analyze ◄──── Publish
```

Performance data feeds back into ideation — so every cycle produces smarter content than the last.

## How It Works

Social Neuron exposes 50+ MCP tools that Claude Code calls on your behalf. When you type a prompt, Claude orchestrates a pipeline of tools — fetching trends, applying your brand voice, generating content, checking quality, and scheduling posts — all in one conversation.

### Tool Categories

| Category | Tools | What They Do |
|----------|-------|-------------|
| **Ideation** | `generate_content`, `fetch_trends`, `adapt_content` | Generate ideas, fetch trends, adapt for platforms |
| **Brand** | `extract_brand`, `get_brand_profile`, `save_brand_profile` | Extract, store, and apply brand identity |
| **Planning** | `plan_content_week`, `save_content_plan`, `schedule_content_plan` | Plan, save, approve, and schedule content |
| **Distribution** | `schedule_post`, `list_connected_accounts`, `find_next_slots` | Publish and schedule across platforms |
| **Analytics** | `fetch_analytics`, `get_performance_insights`, `get_best_posting_times` | Pull performance data and extract insights |
| **Quality** | `quality_check`, `quality_check_plan` | Score content before publishing |
| **Content** | `generate_video`, `generate_image`, `create_storyboard` | Create visual assets |
| **Autopilot** | `list_autopilot_configs`, `update_autopilot_config`, `get_autopilot_status` | Configure automated content pipelines |
| **Comments** | `list_comments`, `reply_to_comment`, `moderate_comment`, `post_comment`, `delete_comment` | Monitor, respond to, and moderate comments |
| **Carousels** | `generate_carousel` | Create multi-slide Instagram/LinkedIn carousels |
| **YouTube** | `fetch_youtube_analytics` | Pull YouTube channel analytics and video metrics |
| **Extraction** | `extract_url_content` | Pull content from URLs for repurposing |
| **Growth Loop** | `get_loop_summary`, `get_ideation_context` | See how analytics improve ideation |
| **Credits** | `get_credit_balance`, `get_budget_status` | Check credits and budget usage |

## Links

- [Social Neuron](https://socialneuron.com) — The platform
- [MCP Server](https://www.npmjs.com/package/@socialneuron/mcp-server) — npm package
- [Pricing](https://socialneuron.com/pricing) — Plans and credits
- [Claude Code](https://claude.com/claude-code) — The AI coding assistant

---

Built with [Social Neuron](https://socialneuron.com) and [Claude Code](https://claude.com/claude-code)
