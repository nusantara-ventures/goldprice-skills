# goldprice.dev — Agent Skills

Drop-in [Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills) that teach a coding agent (Claude Code, Cursor, Continue, or any assistant) to integrate the **[goldprice.dev](https://goldprice.dev)** commodity-price API correctly — live **gold, silver, and copper** prices over REST + [MCP](https://github.com/nusantara-ventures/goldprice-mcp).

Each skill is one self-contained `SKILL.md`. Most work **with no API key** or on the **free tier** (no credit card), so an agent can build and demo before anyone signs up.

## Skills

| Skill | Job it does | Key needed? |
|---|---|---|
| [`gold-integration-basics`](gold-integration-basics/SKILL.md) | Connect correctly — base URL, free key, `BASE-QUOTE-CONTRACT` symbol grammar, tiers, the 9 MCP tools, error codes | free |
| [`gold-retail-conversion`](gold-retail-conversion/SKILL.md) | Per-gram price by karat (24k…10k) + weight↔currency conversion for jewelry/retail | **none** |
| [`gold-price-alerts`](gold-price-alerts/SKILL.md) | A threshold alert / monitor bot that stays inside the free rate limit + quota | free |
| [`gold-historical-charting`](gold-historical-charting/SKILL.md) | Pull daily OHLC and build a chart or backtest, respecting the per-tier history window | free |

## Use

**Claude Code / Cursor:** copy a skill directory into your project's skills path (e.g. `.claude/skills/`), or point your agent's docs at this repo. **Any agent:** paste the relevant `SKILL.md` into context.

For raw API calls without a skill, the machine-readable manual lives at [`goldprice.dev/llms-full.txt`](https://goldprice.dev/llms-full.txt) and the OpenAPI spec at [`api.goldprice.dev/openapi.json`](https://api.goldprice.dev/openapi.json). The MCP server (`npx -y @goldprice/mcp`) exposes seven tools to Claude Desktop, Cursor, and Continue.

## About goldprice.dev

A commodity pricing API for developers: live oracle + continuous spot reference + futures settlement, with **every source exposed in a pass-through `sources[]` array** (its own license, timestamp, and staleness flag). Gold spot in 31 currencies is free; silver, copper, futures, full history, commercial use, and a real-time WebSocket tick stream are paid tiers. See [goldprice.dev/pricing](https://goldprice.dev/pricing).

## License

Apache-2.0.
