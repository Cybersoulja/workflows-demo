# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install          # Install dependencies
npm run dev          # Run with tsx (no compile step, for local iteration)
npm run build        # Compile TypeScript → dist/
npm start            # Run compiled output (dist/main.js)
```

No test suite is configured.

## Environment

Copy `.env.example` to `.env` and set:
- `OPENAI_API_KEY` — required for all LLM calls
- `RENDER_API_KEY` — required if deploying or triggering via Render API

## Architecture

This is a **Render Workflows** demo: a single TypeScript file (`src/main.ts`) that defines an agentic customer support pipeline using OpenAI's chat completions API.

Every function is wrapped in `task()` from `@renderinc/sdk/workflows`. Render executes tasks as durable, resumable workflow steps — if a task fails mid-run, the workflow restarts from the last successful step rather than from scratch.

### Task hierarchy

```
multiTurnConversation   ← root task, entry point, accepts N user messages
  └── agentTurn         ← one LLM turn per message; manages message history
        ├── callLlmWithTools   ← calls OpenAI with tool definitions
        └── executeTool        ← dispatches to one of three tool functions
              ├── getOrderStatus
              ├── processRefund
              └── searchKnowledgeBase
```

### Key design decisions

- **Retry config** (`maxRetries: 3, waitDurationMs: 2000, backoffScaling: 2.0`) is shared across most tasks and applied at the `task()` wrapper level, not inside the function body.
- **`processRefund` has no retry** — explicitly omitted because it's non-idempotent.
- **Tool definitions** (`tools: ChatCompletionTool[]`) are defined inline and passed to both LLM calls inside `agentTurn` (first call to get tool selections, second call after tool results are appended to messages).
- The `multiTurnConversation` task accepts variadic `...messages: string[]` — Render invokes it with a list of user turns, and the function iterates them sequentially, threading `conversationHistory` between turns.

### Deploy to Render

Build: `npm install && npm run build`  
Start: `npm start`  
Set `OPENAI_API_KEY` as a Render environment variable.
