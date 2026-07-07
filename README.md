# cloudflare-code-agent — COMMANDER Agent

> Cloudflare Workers · TypeScript · Agents SDK · AIChatAgent

**COMMANDER AGENT** — `AIChatAgent` subclass that orchestrates Coder, Artist, and Thinker
sub-agents. Dispatches tasks via KV task queue with local POG CLI bridge support.

## Agent Protocols

| Channel | Protocol |
|---|---|
| IMAGE | Rewrite prompt → `generate_image` tool → no `[IMAGE:]` in output |
| CODE | `list_files` → `read_file` → plan → `write_file`/`terminal_exec` |
| THINK | Containerized reasoning → DIRECTIVE only |
| REFRESH | After workspace changes → `[REFRESH]` tag |
| OMNI | 5-turn completion loop |

## Architecture

```
src/
├── index.ts          # Worker entry + RateLimiter DO + 85+ model registry
├── agent.ts          # CodeAgent (AIChatAgent subclass)
├── modelRouter.ts    # Task classification + model selection
├── api.ts            # REST handlers
├── agent/            # Sub-agent implementations
├── memory/           # KV memory layer
├── models/           # Model definitions
├── services/
└── session/
```

## Task Queue

KV-backed async dispatch (`CACHE` namespace). 30s polling, 300s TTL per task.
Local bridge: `http://127.0.0.1:3040` (POG CLI coder integration).

```bash
wrangler deploy
```
