# Grok-Google-Ai-Studio-Mcp

Grok MCP Bridge: a Model Context Protocol (MCP) server for xAI Grok with persistent session memory and Bearer token authentication (from `metadata.json`). It is a React and Express app scaffolded in Google AI Studio.

## Stack

- TypeScript, React 19, Vite, Tailwind CSS
- Express server (`server.ts`)
- `@modelcontextprotocol/sdk` for the MCP transports
- Drizzle ORM with Postgres (`src/db/`) for sessions and request logs
- Firebase and Firebase Admin (`src/lib/`)

## Setup

1. Install dependencies: `bun install` (a `bun.lock` is committed).
2. Copy `.env.example` to `.env` and set the variables it lists: `GEMINI_API_KEY`, `APP_URL`, `XAI_API_KEY` and `MCP_AUTH_KEY`. Keep real values out of git.
3. Run the dev server: `bun run dev` (runs `tsx server.ts`). The server listens on `PORT`, or 3000 if `PORT` is not set.

Other scripts in `package.json`: `build` (`vite build`), `start`, `preview`, `lint` (`tsc --noEmit`).

## Endpoints

- MCP: `ALL /mcp` (Streamable HTTP), `GET /mcp/sse` and `POST /mcp/messages` (SSE). MCP requests need the Bearer token from `MCP_AUTH_KEY`.
- App API: `GET /api/health`, `GET /api/status`, `GET /api/catalog`, `GET|POST /api/sessions`, `GET /api/sessions/:id/messages`, `DELETE /api/sessions/:id/messages`, `DELETE /api/sessions/:id`, `GET /api/logs`, `POST /api/inspector/rpc`, `GET /api/download/stdio-server`.

## MCP tools

`grok_chat`, `grok_reason`, `grok_live_search`, `grok_code_review`, `grok_structured_extract`, `grok_session_history`, `grok_session_clear`, `grok_list_models` (from `src/server/grokMcp.ts`).

## Status

Prototype.

## Credit

Designed and owned by Conor Gomes.
