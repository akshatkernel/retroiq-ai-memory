# retroiq-ai-memory

Centralized AI-readable project memory, architecture documentation, development history, decisions, testing reports, and cross-agent handover system for **RetroIQ Edge AI — Smart Trolley**.

## Purpose

This repository is intentionally separate from the application source repository (`retroiq-edge-ai-`). It stores verified system knowledge, contracts, decisions, bugs, test results, and handover instructions so any AI agent (Antigravity, ChatGPT, Claude, Gemini, etc.) or human developer can resume work without losing context.

## Rules

1. **No secrets**: Never store `.env` values, API keys, passwords, tokens, or credentials here.
2. **No source code duplication**: Document architecture, contracts, and file references here; keep application code in `retroiq-edge-ai-`.
3. **Verified facts only**: Only record facts directly verified in the codebase or tool output. Mark unverified details as `Not yet verified — requires inspection.`
4. **Update on every meaningful task**: Keep `development/CHANGELOG.md`, `development/completed-tasks.md`, `development/pending-tasks.md`, `development/bug-tracker.md`, `development/decisions.md`, `testing/test-reports.md`, and `ai-handover/NEXT-SESSION.md` current.

## Repository Map

- [AGENTS.md](./AGENTS.md) — Universal rules and workflow for all AI agents working on RetroIQ.
- [PROJECT_CONTEXT.md](./PROJECT_CONTEXT.md) — High-level system context, tech stack, environments, and safety boundaries.
- `architecture/` — System architecture, database schema, MQTT protocol, and REST/WebSocket API docs.
- `development/` — Changelog, completed/pending tasks, bug tracker, and architectural decisions.
- `ai-handover/` — Agent-specific guidance and live `NEXT-SESSION.md` state.
- `testing/` — Verified test reports and known issues.
- `hardware/` — Known ESP8266/sensor specs, integration notes, and hardware testing status.
