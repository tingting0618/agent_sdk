# Agent SDK

A multi-agent research assistant built with `claude-agent-sdk`. It orchestrates a main agent with three sub-agents (docs researcher, repo analyzer, web researcher) and can write results to Notion via MCP.

## Setup

1. **Install dependencies** (requires [uv](https://github.com/astral-sh/uv)):
   ```bash
   uv sync
   ```

2. **Configure environment** — create a `.env` file:
   ```
   NOTION_TOKEN=your_notion_token_here
   ```

## Run

```bash
uv run python agent.py
```

Type your question at the prompt. Type `exit` to quit.
