# IdeaAize Official MCP Server

[![IdeaAize Official MCP Server Glama Connector](https://glama.ai/mcp/connectors/com.ideaaize.app/idea-aize-official-mcp-server/badges/score.svg)](https://glama.ai/mcp/connectors/com.ideaaize.app/idea-aize-official-mcp-server)

> **One Remote MCP Server. 17 Native AI Tools, 5 Slash Prompts, 5 Live Resources.**  
> Give **Antigravity, Cursor, Claude Desktop, Claude Code, Codex, and n8n** instant access to 22 Frontier LLMs, 10 Audio-First Cinema Video Studios, Studio Image Generation, 30 Multilingual Voices, 1-Click WordPress SEO Publishing, Live Web Search, and Autonomous Multi-Step AI Agents — all under **one unified credit wallet**.

- **Remote MCP Endpoint (Streamable HTTP / JSON-RPC 2.0):** `https://app.ideaaize.com/mcp`
- **Protocol Version:** `2025-03-26` (Server `v1.1.0`)
- **OpenAPI 3.0.3 Spec (REST API v3):** `https://app.ideaaize.com/api/v3/openapi.json`
- **Free Trial:** Every free IdeaAize account includes **50 free credits** to test MCP tools immediately — no credit card required: [Get Your Free MCP Token](https://app.ideaaize.com/app/user/mcp-server)

---

## Why IdeaAize MCP?

Instead of managing 6 separate API keys, billing dashboards, and rate limits for LLMs, image generators, video studios, voiceovers, web search, and WordPress publishing, connect **one** remote MCP endpoint and pay only for what your agents use from a single credit pool.

---

## Quick Connect (Zero Local Install Required)

Grab your personal MCP Bearer Token from **IdeaAize Dashboard → MCP Server Hub** (`https://app.ideaaize.com/app/user/mcp-server`), then drop this config into your client:

### Antigravity / Cursor / Windsurf (`mcp.json`)
```json
{
  "mcpServers": {
    "ideaaize": {
      "url": "https://app.ideaaize.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_IDEAAIZE_MCP_TOKEN"
      }
    }
  }
}
```

### Claude Code (CLI)
```bash
claude mcp add --transport http ideaaize https://app.ideaaize.com/mcp \
  --header "Authorization: Bearer YOUR_IDEAAIZE_MCP_TOKEN"
```

### Claude Desktop (via `mcp-remote`)
```json
{
  "mcpServers": {
    "ideaaize": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://app.ideaaize.com/mcp",
        "--header",
        "Authorization: Bearer YOUR_IDEAAIZE_MCP_TOKEN"
      ]
    }
  }
}
```

---

## Included Tools (17 Native Tools)

| Category | Tool Name | What It Does |
|---|---|---|
| **Account & Discovery** | `ideaaize_account_status` | Live credit balance, plan tier, and unlocked capabilities |
| | `ideaaize_list_models` | List live LLM, Image, Video, and Voice models with exact credit costs |
| | `ideaaize_list_custom_agents` | List your saved reusable custom AI Agents |
| | `ideaaize_list_wordpress_sites` | List your connected WordPress sites (zero-plugin REST API) |
| | `ideaaize_list_recent_assets` | Fetch URLs of your recently generated images, videos & voiceovers |
| **Multi-Model LLMs** | `ideaaize_chat` | Run prompts across 22 frontier LLMs (GPT-6.2/6.3, Claude 5.5/5.6, Gemini 4, DeepSeek V4.1, Kimi K3.2, Qwen 4, Grok, GLM) |
| | `ideaaize_model_arena` | Compare responses side-by-side across multiple frontier LLMs |
| **Web & Research** | `ideaaize_web_search` | Live web search grounding (1 credit) |
| | `ideaaize_scrape_url` | SSRF-safe live webpage / competitor article extractor (1 credit) |
| **Studio Images** | `ideaaize_generate_image` | Generate studio visuals with FLUX.1, SDXL, PixelForge 3.0, Muse Image 2, Nano Banana 3 & GPT Image 2.6 |
| **Cinema Audio Video** | `ideaaize_generate_video` | Generate audio-first cinema videos with Kling 4.5, Kling 4.0 4K HDR, Seedance 2.6 Pro/Flash, Magi 2, Muse Video 2, Wan 4.0, Gemini Omni 1.2 Flash & LTX 2.3 |
| | `ideaaize_check_video_status` | Poll async video renders and fetch final MP4 URLs |
| **30-Voice Audio** | `ideaaize_generate_voiceover` | Generate multilingual studio narration across 30 female & male voices |
| **SEO & Publishing** | `ideaaize_generate_seo_article` | Generate full 1,500–5,000 word SEO articles with visuals & tables |
| | `ideaaize_publish_wordpress` | Publish or auto-draft HTML articles directly to connected WordPress sites |
| **Autonomous Agents** | `ideaaize_run_agent` | Chain URL reading, web research, LLM strategy, visuals, voiceover, audio video, outgoing webhooks & WordPress publishing in one call |
| | `ideaaize_run_custom_agent` | Trigger any saved Custom AI Agent with a fresh topic brief |

---

## Built-in Slash Prompts (5)
- `viral-video-ad` — Full ad hook, storyboard, studio keyframe & audio-first cinema video brief
- `seo-to-wordpress` — Research, write, illustrate & publish an SEO article straight to WordPress
- `youtube-launch-pack` — Title, thumbnail visual, full script & 30-voice narration
- `competitor-teardown` — Scrape a competitor URL and synthesize positioning gaps & counter-strategy
- `multi-model-duel` — Pit top LLMs head-to-head on any coding, strategy, or copy task

## Live MCP Resources (5)
- `ideaaize://account`
- `ideaaize://models`
- `ideaaize://custom-agents`
- `ideaaize://wordpress-sites`
- `ideaaize://recent-assets`

---

## Glama MCP Connector & Online Inspector

View our verified connector listing on [Glama MCP Connectors](https://glama.ai/mcp/connectors/com.ideaaize.app/idea-aize-official-mcp-server) to:
- Browse all 17 tool schemas and check our live quality score & endpoint health
- Test the server online using [Glama MCP Inspector](https://glama.ai/mcp/inspector)

---

## Support & Links
- **Website:** https://ideaaize.com
- **App & MCP Hub:** https://app.ideaaize.com/app/user/mcp-server
- **API Docs:** https://app.ideaaize.com/app/user/profile/api/docs
- **Support:** support@ideaaize.com
