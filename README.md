# Askadia AI Visibility MCP Server & Agent Skill

[![Askadia MCP connector](https://glama.ai/mcp/connectors/ai.askadia/askadia/badges/score.svg)](https://glama.ai/mcp/connectors/ai.askadia/askadia)

[Askadia](https://askadia.ai) tracks whether AI assistants recommend your software product when buyers ask what to buy (real ChatGPT, Google AI Overviews, and Google AI Mode): the buying prompts, the full word-for-word answers, who wins instead, and the exact pages AI cites.

Connect Claude Code, Cursor, Codex, Claude.ai, or ChatGPT to read raw answers, find citation gaps, audit prompts, manage schedules, work through third-party roundup Todos, and log before-and-after Experiments.

- **Free forever plan ($0/mo, no credit card):** 50 answers/month (10 buyer prompts tracked weekly in real ChatGPT), 1 public product report, and **full read/write REST API + hosted MCP server** with uncounted calls.
- **Private paid plans:** Starter ($29/mo, 2,000 answers), Pro ($59/mo, 6,000 answers), and Scale ($119/mo, 15,000 answers) across ChatGPT, Google AI Overviews, and Google AI Mode with unlimited products, prompts, competitors, and teammates.
- Learn more: [AI visibility MCP server & API](https://askadia.ai/ai-visibility-mcp) · [Pricing](https://askadia.ai/pricing) · [Full API & MCP docs](https://askadia.ai/docs/api.md)

## Connect the hosted MCP server

Endpoint: `https://askadia.ai/mcp` (Streamable HTTP, OAuth or API key). Listed on [Glama](https://glama.ai/mcp/connectors/ai.askadia/askadia) and the Official MCP Registry (`ai.askadia/askadia`).

**Claude Code:**

```bash
claude mcp add --transport http askadia https://askadia.ai/mcp \
  --header "Authorization: Bearer $ASKADIA_API_KEY"
```

**Claude.ai & ChatGPT (OAuth):** add a custom MCP connector with `https://askadia.ai/mcp` and sign in through OAuth (no API key to copy).

**Cursor, Codex, VS Code:** add `https://askadia.ai/mcp` as a remote HTTP MCP server with `Authorization: Bearer $ASKADIA_API_KEY`.

## Install the agent skill

Any agent that reads skills:

```bash
npx skills add getaskadia/skills
```

Claude Code, as a plugin:

```
/plugin marketplace add getaskadia/skills
/plugin install askadia@askadia
```

Then ask your agent how your product is doing in ChatGPT and Google AI. You can also run a 2-minute checkup with zero auth (`POST https://askadia.ai/api/v1/checkups -d domain=yourproduct.com`).

## How it works

The skill is a pointer: each time it's used, it reads the current instructions at [askadia.ai/docs/api.md](https://askadia.ai/docs/api.md), so it stays up to date automatically as Askadia ships new features.
