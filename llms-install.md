# Installing IdeaAize Official MCP Server in Cline

IdeaAize is a hosted **Streamable HTTP (JSON-RPC 2.0)** remote MCP server — no local Node/Python build or server process is required.

## Step 1: Get an IdeaAize API Key (50 Free Credits Included)
1. Sign in or create a free account at https://app.ideaaize.com/app/user/mcp-server (or https://app.ideaaize.com/app/user/profile/api/tokens).
2. Click **Generate API Key** and copy your key (`ia_...` or `ida_...`).
3. Every active account (Free 50 credits, Lifetime, and Monthly/Yearly) works immediately with zero extra setup.

## Step 2: Add to Cline MCP Settings (`cline_mcp_settings.json`)
Add the following entry inside `mcpServers` in Cline's MCP configuration file:

```json
{
  "mcpServers": {
    "ideaaize": {
      "url": "https://app.ideaaize.com/mcp",
      "transportType": "streamableHttp",
      "headers": {
        "Authorization": "Bearer YOUR_IDEAAIZE_API_KEY"
      },
      "disabled": false,
      "autoApprove": [
        "ideaaize_account_status",
        "ideaaize_list_models",
        "ideaaize_list_custom_agents",
        "ideaaize_list_wordpress_sites",
        "ideaaize_list_recent_assets",
        "ideaaize_video_status"
      ]
    }
  }
}
```

## Step 3: Verify Connection
Ask Cline:
> "Check my IdeaAize account status and list available models."

It will invoke `ideaaize_account_status` and `ideaaize_list_models` (0 credits) and confirm all 17 tools, 5 prompts, and 5 live resources are connected.
