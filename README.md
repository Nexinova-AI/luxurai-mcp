# LuxurAI MCP Server

Connect **Cursor**, **Claude Code**, **VS Code**, **Windsurf**, and **Cline** directly to **LuxurAI** over remote **Streamable HTTP** (`https://www.luxurai.in/mcp`) — no local Node/Python runtime or package install required.

- **Live Parallel Web Research** (`luxurai_web_research`) — up to **4,300 free searches** on signup.
- **Zero-Setup Remote Server** — Streamable HTTP endpoint (`2025-03-26` & `2024-11-05` MCP spec).
- **Pay Only on Success** — failed or empty web searches cost **0.00 LC**.

---

## Pricing & Free Credits

| Item | Cost / Allocation |
|------|-------------------|
| Free signup credit | **45 LC** |
| API key creation (`lxr_v1_...`) | **2 LC** one-time (max 5 active keys) |
| Remaining free credit for searches | **43 LC** (**up to 4,300 free searches**) |
| `luxurai_web_research` | **0.01 LC** per successful search (**1 LC per 100 searches**) |
| Failed / empty web search | **0.00 LC** |

### API Key Rate Limits

| Tier | Burst / Minute | Daily Limit |
|------|----------------|-------------|
| Free | 10 req / 30s · 20 req / min | 4,000 req / day |
| After any top-up | 60 req / min | 10,000 req / day |

---

## Quick Start

### 1. Get Your API Key
1. Sign in at **[https://www.luxurai.in/dashboard](https://www.luxurai.in/dashboard)**.
2. Open the **API Keys** tab.
3. Click **`+ Generate New Key`** (costs 2 LC; key is shown once — copy it immediately).

---

### 2. Connect Your IDE / Agent

#### Claude Code (CLI)
```bash
claude mcp add --transport http luxurai https://www.luxurai.in/mcp --header "Authorization: Bearer lxr_v1_YOUR_KEY"
```

#### Cursor / Windsurf / Cline (`mcp.json`)
```json
{
  "mcpServers": {
    "luxurai": {
      "url": "https://www.luxurai.in/mcp",
      "headers": {
        "Authorization": "Bearer lxr_v1_YOUR_KEY"
      }
    }
  }
}
```

#### VS Code (`.vscode/mcp.json`)
```json
{
  "servers": {
    "luxurai": {
      "type": "http",
      "url": "https://www.luxurai.in/mcp",
      "headers": {
        "Authorization": "Bearer lxr_v1_YOUR_KEY"
      }
    }
  }
}
```

> **Note:** Always use **`https://www.luxurai.in/mcp`** (with `www.`). Both `Authorization: Bearer lxr_v1_...` and `x-api-key: lxr_v1_...` headers are supported.

---

## Available Tools

| Tool | Description | Parameters |
|------|-------------|------------|
| `luxurai_web_research` | Parallel live web search (official docs, Google, DuckDuckGo, URL reader) returning verified snippets & URLs. Uses free OpenRouter planning with raw snippet fallback. Costs **0.01 LC** per successful search (0 LC on empty/failed). | `query` *(required)*, `max_queries` *(1–6, default `4`)* |
| `luxurai_chat` | Ask LuxurAI a general question or coding task. | `prompt` *(required)*, `model` *(default `nova-mini`)*, `system_prompt` |
| `luxurai_code_review` | Review source code for concrete bugs and security issues with focused fix suggestions. | `code` *(required)*, `language`, `focus` *(default `bugs and security`)*, `model` *(default `nova-mini`)* |
| `luxurai_list_models` | List all available LuxurAI models supported by this MCP server. | *(none)* |

---

## Verify With `curl` / PowerShell

**macOS / Linux (`curl`):**
```bash
curl -X POST https://www.luxurai.in/mcp \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer lxr_v1_YOUR_KEY" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

**Windows PowerShell:**
```powershell
Invoke-RestMethod -Method Post -Uri "https://www.luxurai.in/mcp" `
  -Headers @{ "Authorization" = "Bearer lxr_v1_YOUR_KEY" } `
  -ContentType "application/json" `
  -Body '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | ConvertTo-Json -Depth 10
```

---

## Security & Support

- Unauthenticated or invalid requests fail closed with `HTTP 401`.
- API keys are stored strictly as SHA-256 hashes and can be revoked anytime from **[https://www.luxurai.in/dashboard](https://www.luxurai.in/dashboard)**.
- Website: [https://www.luxurai.in](https://www.luxurai.in)
- Issues & feedback: open an issue in this repository.

## License

MIT License — applies to this repository's documentation and MCP registry manifest (`server.json`). The hosted LuxurAI service is operated under LuxurAI's [Terms of Service](https://www.luxurai.in/terms).
