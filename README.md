# Askadia skill

[![Askadia MCP connector](https://glama.ai/mcp/connectors/ai.askadia/askadia/badges/score.svg)](https://glama.ai/mcp/connectors/ai.askadia/askadia)

[Askadia](https://askadia.ai) shows whether AI assistants recommend your product when buyers ask what to buy (ChatGPT, Google AI Overviews, and Google AI Mode): the questions, the answers word for word, who they recommend instead, and the pages they cite. This skill lets your agent (Claude Code, Codex, Cursor, and others) read how you're doing, find where you lose and why, review the questions you track, and make changes when you say so.

## Install

Any agent that reads skills:

```bash
npx skills add getaskadia/skills
```

Claude Code, as a plugin:

```
/plugin marketplace add getaskadia/skills
/plugin install askadia@askadia
```

Then ask your agent how your product is doing in AI search. The first time, it shows you a link to approve its access to your Askadia account.

## Remote MCP server

Askadia also hosts a remote MCP server (Streamable HTTP, OAuth or API key) at `https://askadia.ai/mcp`, listed on [Glama](https://glama.ai/mcp/connectors/ai.askadia/askadia) and the Official MCP Registry (`ai.askadia/askadia`).

## How it works

The skill is a pointer: each time it's used, it reads the current instructions at [askadia.ai/docs/api.md](https://askadia.ai/docs/api.md), so it doesn't go stale as Askadia gains features.
