# free-search for JetBrains Junie

[![npm](https://img.shields.io/npm/v/@free-search/mcp?label=mcp%20server)](https://www.npmjs.com/package/@free-search/mcp)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![engines](https://img.shields.io/badge/keyless%20engines-25-blue)](https://github.com/terry2010/free-search-core)
[![llms.txt](https://img.shields.io/badge/llms.txt-agent--readable-purple)](llms.txt)


**Zero-config web search for JetBrains Junie.** 25 keyless engines with failure-aware fallback, cross-engine consensus verification, page fetching, and live engine health probes. No API key. No account. Works with any model. *(Unofficial community plugin, not affiliated with JetBrains.)*

> **AI agents**: see [llms-install.md](llms-install.md) for tested autonomous install instructions.

## Install

In Junie CLI, run `/extensions` → Marketplaces tab → Add marketplace → provide `terry2010/junie-free-search` (Junie natively reads Claude-format `.claude-plugin/marketplace.json` marketplaces), then install the free-search extension.

Requires Node.js — the MCP server runs via `npx -y @free-search/mcp` (canonical shell). Then `/mcp` should show `plugin:free-search:free-search` connected.

## What you get

| Tool | What it does |
|---|---|
| `search` | Web search across 25 keyless engines. Default: failure-aware fallback chain. Pin one with `engine`, or `engine: "all"` for **parallel fan-out with consensus-ranked results** — URLs confirmed by multiple independent engines rank higher. |
| `fetch` | Fetch any URL → clean markdown of the main content. |
| `probe` | Live probe: per-engine latency, result counts, failure classes (quota/bot-wall/region). |

Plus a bundled **consensus-search skill** teaching the agent when multi-engine verification matters (API signatures, version facts) — and when it's the wrong tool (breaking news: consensus structurally favors established pages).


*Tool names above are the wire names; Junie renders them as `mcp_free_search_<tool>` (plus capability filtering).*

## Why this plugin — Junie has no built-in web search

Junie ships no first-party web search — this plugin adds the capability, and brings more than a single backend could:

- **Consensus** — one backend can't answer "how many independent engines agree on this?" `engine: "all"` fans out to every healthy engine and ranks cross-validated URLs first.
- **Failure transparency** — `probe` shows the live battlefield: which engines are rate-limited, bot-walled or healthy right now.
- **Zero keys forever** — no account, no quota anxiety, no vendor relationship; works with BYOK local models too.

## Honest limitations

Consensus favors established pages (new pages can't be multi-indexed yet); index freshness is inherited from public indexes like all search; keyless engines get soft-banned routinely — the fallback chain routes around it, but paid dedicated indexes win on hard queries.

Part of the [free-search family](https://github.com/terry2010/free-search): the [flagship CLI](https://www.npmjs.com/package/free-search) (`free-search "anything"` or `--mcp` mode), the [canonical MCP shell](https://www.npmjs.com/package/@free-search/mcp) this plugin wraps, [native plugins](https://www.npmjs.com/package/kilo-free-search) for Kilo/OpenCode/pi, and sibling host integrations for Claude Code, Cline, Copilot, Cursor and Vibe. MIT licensed.
