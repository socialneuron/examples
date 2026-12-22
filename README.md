# Social Neuron Examples

Prompt-driven workflows that show what [Social Neuron](https://socialneuron.com) can do with [Claude Code](https://claude.com/claude-code). Each example is a self-contained recipe you can copy-paste and run.

No code required — the prompts ARE the interface.

## Prerequisites

1. A [Social Neuron](https://socialneuron.com) account on a plan with MCP access ([pricing](https://socialneuron.com/pricing))
2. [Claude Code](https://claude.com/claude-code) installed
3. The Social Neuron MCP server, signed in and added to Claude Code:

```bash
npx -y @socialneuron/mcp-server login --device
claude mcp add socialneuron -- npx -y @socialneuron/mcp-server
```

Using another assistant? Add the hosted server `https://mcp.socialneuron.com/mcp` as a custom connector and sign in in your browser.

These examples use plain Claude Code prompts so Claude can call the MCP tools. Slash commands such as `/post` and `/plan-week` require a separate Claude Code skill and are not installed by the npm MCP package.

## Examples

The sample outputs are illustrations, not real results. Credit figures are estimates; ask Claude for `get_generation_options` or your credit balance before a large run.

| # | Example | What It Does | Min Plan | Est. Credits |
|---|---------|-------------|----------|-------------|
| 1 | [Ideation: Trending Topics](./ideation-trending-topics/) | Generate 10 content ideas from what's trending | Pro | 1-3 per draft |
| 2 | [Brand Voice Extraction](./brand-voice-extraction/) | Extract and store your brand identity from a website | Pro | None |
| 3 | [Single Idea to Multi-Platform](./single-idea-to-multi-platform/) | Turn one idea into 5 platform-native posts | Pro | ~6-18 |
| 4 | [Weekly Content Plan](./weekly-content-plan/) | Plan and schedule a full week of content | Pro | ~15, plus media |
| 5 | [Storyboard from Script](./storyboard-from-script/) | Plan scenes, then make images, voice and clips | Pro | 10, plus media |
| 6 | [Growth Loop Analysis](./growth-loop-analysis/) | Analyze performance and get smarter content ideas | Pro | 1-3 per draft |
| 7 | [Autopilot Automation](./autopilot-automation/) | Create content on a schedule, with your approval | Team | You set the limit |
| 8 | [YouTube to TikTok Repurpose](./youtube-to-tiktok-repurpose/) | Turn a video transcript into short TikTok scripts | Pro | 1-3 per draft |
| 9 | [Instagram Carousel](./instagram-carousel/) | Create a multi-slide Instagram carousel from a topic | Pro | ~130 with images |
| 10 | [Comment Moderation](./comment-moderation/) | Sort, answer and moderate YouTube comments | Team | None |
| 11 | [YouTube Channel Health](./youtube-channel-health/) | Analyze your YouTube performance and plan next videos | Pro | 1-3 per draft |

## The Closed Loop

Social Neuron connects every stage of the content lifecycle into a learning system:

```
  Ideate ──→ Create ──→ Distribute
    ↑                       │
    │                       ▼
    └──── Analyze ◄──── Publish
```

Results from your published posts feed into the next round of ideas.

Through an assistant you can post to YouTube, TikTok, Instagram, X and LinkedIn (personal profiles). LinkedIn results, and LinkedIn in Autopilot, are not available yet.

## How It Works

Social Neuron gives Claude Code a set of tools to call on your behalf. The [server card](https://mcp.socialneuron.com/.well-known/mcp/server-card.json) lists the tools on the hosted server. When you type a prompt, Claude orchestrates a pipeline of tools — fetching trends, applying your brand voice, generating content, checking quality, and scheduling posts — all in one conversation.

### Main tools

| Category | Tools | What They Do |
|----------|-------|-------------|
| **Ideation** | `generate_content`, `fetch_trends`, `adapt_content`, `get_ideation_context` | Generate ideas, fetch trends, adapt for platforms, get context for smarter ideation |
| **Brand** | `extract_brand`, `get_brand_profile`, `save_brand_profile`, `update_platform_voice` | Extract, store, apply brand identity, and tune voice per platform |
| **Content** | `generate_video`, `generate_image`, `generate_voiceover`, `create_carousel`, `generate_carousel`, `create_storyboard`, `check_status` | Create videos, images, voiceovers, carousels, storyboards, and check async job status |
| **Planning** | `plan_content_week`, `save_content_plan`, `get_content_plan`, `update_content_plan`, `schedule_content_plan`, `submit_content_plan_for_approval` | Plan, save, retrieve, update, schedule, and submit content plans |
| **Plan Approvals** | `create_plan_approvals`, `list_plan_approvals`, `respond_plan_approval` | Create, list, and approve/reject/edit plan items |
| **Distribution** | `schedule_post`, `list_connected_accounts`, `list_recent_posts`, `find_next_slots` | Publish, schedule, list accounts, view recent posts, find optimal time slots |
| **Analytics** | `fetch_analytics`, `refresh_platform_analytics` | Pull performance data and refresh platform metrics |
| **Insights** | `get_performance_insights`, `get_best_posting_times` | Extract insights from analytics and find optimal posting times |
| **Quality** | `quality_check`, `quality_check_plan` | Score content and plans before publishing |
| **Comments** | `list_comments`, `reply_to_comment`, `post_comment`, `moderate_comment`, `delete_comment` | Read, answer and moderate YouTube comments |
| **Autopilot** | `create_autopilot_config`, `list_autopilot_configs`, `update_autopilot_config`, `get_autopilot_status` | Configure and monitor automated content pipelines |
| **YouTube** | `fetch_youtube_analytics` | Pull YouTube channel analytics and video metrics |
| **Extraction** | `extract_url_content` | Pull content from article and product pages (npm package only; YouTube links are not supported) |
| **Video templates** | `list_compositions`, `render_template_video` | List video templates and render one in the cloud |
| **Screenshot** | `capture_screenshot`, `capture_app_page` | Capture screenshots of URLs and app pages (npm package only) |
| **Growth Loop** | `get_loop_summary` | See how analytics feed back into ideation |
| **Credits** | `get_credit_balance`, `get_budget_status` | Check credit balance and budget usage |
| **Usage** | `get_mcp_usage` | View MCP server usage statistics |

## More Examples

For code-based examples (REST API, CLI scripts, MCP prompts), see the [mcp-server/examples](https://github.com/socialneuron/mcp-server/tree/main/examples) directory:

- **REST API** — 8 curl examples for content generation, video, scheduling, analytics, comments, brand extraction
- **CLI** — 4 shell scripts for terminal workflows and CI/CD pipelines
- **MCP Prompts** — Structured prompt templates for AI agents

## Version Compatibility

These examples are written for `@socialneuron/mcp-server` 3.x, which needs a current Node.js 22, 24 or 26 release. To run the newest version:

```bash
npx -y @socialneuron/mcp-server@latest --version
```

## Links

- [Social Neuron](https://socialneuron.com) — The platform
- [MCP Server](https://www.npmjs.com/package/@socialneuron/mcp-server) — npm package
- [Code Examples](https://github.com/socialneuron/mcp-server/tree/main/examples) — REST, CLI, and MCP prompt examples
- [Pricing](https://socialneuron.com/pricing) — Plans and credits
- [Claude Code](https://claude.com/claude-code) — The AI coding assistant

---

Built with [Social Neuron](https://socialneuron.com) and [Claude Code](https://claude.com/claude-code)
