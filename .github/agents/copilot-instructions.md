# council Development Guidelines

Auto-generated from all feature plans. Last updated: 2026-01-21

## Active Technologies
- TypeScript 5.9.3, Node.js 22 LTS + Docker Desktop MCP Toolkit (beta), MCP Protocol, node:22-bookworm-slim base image, Docker Compose (002-docker-desktop-mcp)
- Docker volumes (.council workspace, persona.overrides.json), ephemeral container logs (002-docker-desktop-mcp)
- TypeScript/JavaScript (Node.js 18+) - aligns with existing server codebase + VS Code Chat API (existing), council personas framework (existing), LLM inference (existing council.consult) (001-interactive-chat-council)
- Session-based in-memory; no persistent data layer required (chat history managed by VS Code) (001-interactive-chat-council)
- TypeScript 5.9.3, Node.js 22 LTS, PowerShell 7+, Bash 5+ + `@modelcontextprotocol/sdk` 1.26.0, Zod 4.3.6, Ajv 8.17.1, Pino 10.3.1, Chokidar 3.6.0, Docker Desktop MCP Toolkit, existing repo shell and PowerShell automation (001-tool-skill-availability)
- File-based catalog and generated artifacts (`servers/clarity-council/tools.json`, agent setup outputs, verification report JSON under `specs/001-tool-skill-availability/`), existing workspace persona override files under `.council/` (001-tool-skill-availability)
- TypeScript 5.9 on Node.js 20+ + `zod`, `ajv`, `vitest` (retain only where required for schema/validation and tests) (001-rewrite-skill-suite)
- File-based artifacts and manifests; no server session store in minimal rewrite (001-rewrite-skill-suite)

- Node.js 20+, TypeScript 5.x + MCP SDK (Node), `ajv` for JSON Schema validation, `pino` for structured logs (001-clarity-council-mcp)

## Project Structure

```text
src/
tests/
```

## Commands

npm test && npm run lint

## Code Style

Node.js 20+, TypeScript 5.x: Follow standard conventions

## Recent Changes
- 001-rewrite-skill-suite: Added TypeScript 5.9 on Node.js 20+ + `zod`, `ajv`, `vitest` (retain only where required for schema/validation and tests)
- 001-tool-skill-availability: Added TypeScript 5.9.3, Node.js 22 LTS, PowerShell 7+, Bash 5+ + `@modelcontextprotocol/sdk` 1.26.0, Zod 4.3.6, Ajv 8.17.1, Pino 10.3.1, Chokidar 3.6.0, Docker Desktop MCP Toolkit, existing repo shell and PowerShell automation
- 001-interactive-chat-council: Added TypeScript/JavaScript (Node.js 18+) - aligns with existing server codebase + VS Code Chat API (existing), council personas framework (existing), LLM inference (existing council.consult)


<!-- MANUAL ADDITIONS START -->
<!-- MANUAL ADDITIONS END -->
