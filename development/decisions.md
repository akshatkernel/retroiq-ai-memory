# Architectural & Technical Decisions

## DEC-001: Separate AI Memory Repository (`retroiq-ai-memory`)
- **Date**: 2026-12-07 (Phase 2)
- **Context**: `gh` CLI is not installed on the local machine (`gh` command not recognized), preventing automated private GitHub repo creation directly from the agent terminal.
- **Decision**: Created `C:\Users\Lenovo\retroiq-ai-memory` locally beside `C:\Users\Lenovo\retroiq-edge-ai-`, initialized Git locally, and documented exact user commands to create the private GitHub repository and push.
- **Consequences**: Application code (`retroiq-edge-ai-`) and AI project memory (`retroiq-ai-memory`) stay cleanly decoupled without pushing unapproved remotes or duplicating source code.

## DEC-002: Preserve Existing Architecture & Endpoints
- **Date**: 2026-12-07 (Phase 1)
- **Context**: `backend/main.py` already powers the live prototype and `src/main.jsx` relies on `/products`, `/trolleys`, `/cart-items`, `/verify-*`, `/checkout`, `/payment/*`, `/alerts`, `/stock-orders`, `/transactions`, and `/ai/*`.
- **Decision**: Adapt and fix existing implementations in place and add missing target capabilities (`/carts`, `/carts/{id}`, `/carts/{id}/scan`, `/carts/{id}/weight`, `/ws`) cleanly rather than rewriting or breaking existing frontend contracts.

## DEC-003: Strict Local/Production Isolation
- **Date**: 2026-12-07 (Phase 1)
- **Context**: `src/main.jsx` currently hardcodes `API_BASE` to the live production Tailscale URL, while `backend/.env` holds existing keys.
- **Decision**: Never modify production deployments or production databases; isolate local dev via environment variables (`VITE_API_BASE`, backend `.env` / `.env.example`, and test DB isolation) starting in Phase 4.
