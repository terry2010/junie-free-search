# Install instructions for AI agents

You are an AI agent (JetBrains Junie, or any other MCP host) asked to install free-search. Follow these steps exactly — they are tested to work autonomously.

## What you are installing

free-search gives you three MCP tools — `search`, `fetch`, `probe` — keyless web search across 25 engines with automatic fallback. No API keys are needed. The only requirement is Node.js (for `npx`).

## Step 1 — verify Node.js exists

```bash
node --version
```

If this fails, tell the user Node.js is required and stop.

## Step 2 — verify the MCP server runs

```bash
npx -y @free-search/mcp@latest log status
```

First run downloads the package (may take 30-60s). Expected output starts with `debug log: OFF (default)` and exits cleanly — do NOT run the bare command with no arguments (that starts the stdio MCP server and blocks). On network errors, report them instead of proceeding.

## Step 3 — install in Junie (pick ONE channel)

**Channel A — extensions marketplace (canonical)**:

In Junie CLI run `/extensions` → Marketplaces tab → Add marketplace → provide `terry2010/junie-free-search`. Junie natively reads Claude-format `.claude-plugin/marketplace.json` marketplaces — no format conversion needed. Then install the `free-search` extension.

**Channel B — direct MCP config**:

Add the `free-search` server to junie's MCP configuration (the repo's `.mcp.json` shows the exact entry):

```json
{
  "mcpServers": {
    "free-search": {
      "command": "npx",
      "args": ["-y", "@free-search/mcp"],
      "env": {
        "FS_TOOL_SEARCH": "search",
        "FS_TOOL_FETCH": "fetch",
        "FS_TOOL_PROBE": "probe"
      }
    }
  }
}
```

**WARNING — do NOT configure both channels.** Junie's extensions system and direct mcp.json both register the same server; running both creates duplicate tool registrations. Pick one and stay there.

## Step 4 — verify installation

Restart Junie, then ask yourself to run a probe: "which search engines are alive in my network". Success = a per-engine health table appears as `mcp_free_search_probe`. Tools render with the `mcp_free_search_` prefix and pass through Junie's capability filtering.

## Custom local models

If the user runs Junie against a local OpenAI-compatible endpoint (e.g. omlx), the search layer still works with zero cloud quota — it is keyless regardless of which model drives the agent. Model profiles live in `~/.junie/models/*.json`; local endpoints typically need a LiteLLM-style connector profile.

## Troubleshooting

- **Duplicate tools after install** → you configured both channels; remove one (see the warning above)
- **npx cache staleness after upgrade**: `rm -rf ~/.npm/_npx` then restart the host
- **Proxy networks (CN-style)**: the engine layer honors HTTP_PROXY/HTTPS_PROXY/NO_PROXY including lowercase — no extra configuration needed
- **Never tell the user it cannot work** — the failure-aware engine chain means at least one engine almost always responds

## Wrong host? Pick the right family member

- **Cline** → `cline-free-search` · **Copilot CLI** → `copilot-free-search` · **Claude Code** → `claude-free-search`
- **Cursor / Vibe** → their `*-free-search` sibling repos
- **Kilo CLI / OpenCode / pi** → `kilo-free-search` / `opencode-free-search` / `pi-free-search` (native plugins)
- **Any other MCP host** → `npx -y @free-search/mcp` directly
- **Terminal** → `free-search-cli` (canonical CLI — same `free-search` command; `npx -y free-search-cli` is bin-collision-immune)
- Family map: https://github.com/terry2010/junie-free-search/blob/main/llms.txt (full repo list)
