# Architectural & Technical Decisions

See [architecture/architecture-decisions.md](../architecture/architecture-decisions.md) for full Architecture Decision Records (`ADR-001` through `ADR-008`).

## DEC-001: Separate AI Memory Repository (`retroiq-ai-memory`)
- **Date**: 2026-12-07 (Phase 2)
- **Decision**: Created `C:\Users\Lenovo\retroiq-ai-memory` locally beside `C:\Users\Lenovo\retroiq-edge-ai-`, initialized Git locally, and provided manual private GitHub push instructions (since `gh` CLI is not installed).

## DEC-002: Preserve Existing Architecture & Endpoints (`ADR-002`)
- **Date**: 2026-12-07 (Phase 1 / Phase 3)
- **Decision**: Fix existing endpoints in place and add `/carts/*` + `/ws` incrementally without breaking existing frontend/payment flows.

## DEC-003: Strict Local / Testing / Production Isolation (`ADR-003`)
- **Date**: 2026-12-07 (Phase 1 / Phase 3)
- **Decision**: Isolate local dev and `pytest` via `VITE_API_BASE`, `VITE_WS_BASE`, `APP_ENV`, `DATABASE_PATH`, `MQTT_BROKER`, `MQTT_PORT`, and `MQTT_ENABLED`.

## DEC-004: MQTT Contract (`ADR-004`, `ADR-005`, `ADR-007`)
- **Date**: 2026-12-07 (Phase 3)
- **Decision**: Standardize QoS 1, non-retained transient events, retained LWT `status`, `event_id` deduplication (`mqtt_processed_events`), unified scan-then-verify `cart_items` updates, configurable weight tolerance (`5%` + `0.02 kg` floor), and non-blocking MQTT startup.

## DEC-005: WebSocket `/ws` + SQLite-to-PostgreSQL Path (`ADR-006`, `ADR-008`)
- **Date**: 2026-12-07 (Phase 3)
- **Decision**: FastAPI owns MQTT and broadcasts `/ws` events to React (with polling fallback); remove SQLite `rowid` dependencies and use additive migrations locally to keep PostgreSQL/Supabase migration clean.
