# Architecture Decision Records (ADRs)

## ADR-001: Separate AI Memory Repository (`retroiq-ai-memory`)
- **Status**: Accepted (Phase 2)
- **Context**: Cross-agent continuity requires persistent architecture, bug, test, and handover docs without polluting application source or duplicating code.
- **Decision**: Maintain `C:\Users\Lenovo\retroiq-ai-memory` as a dedicated private documentation repository beside `C:\Users\Lenovo\retroiq-edge-ai-`.

## ADR-002: Backward-Compatible Incremental Evolution
- **Status**: Accepted (Phase 1 / Phase 3)
- **Context**: Existing REST endpoints (`/products`, `/trolleys`, `/cart-items`, `/verify-*`, `/checkout`, `/payment/*`, `/ai/*`) already power the UI and Razorpay flow.
- **Decision**: Fix bugs in place and add new `/carts/*` and `/ws` endpoints cleanly without breaking existing routes or payload shapes.

## ADR-003: Strict Local, Testing, and Production Isolation
- **Status**: Accepted (Phase 3)
- **Context**: `src/main.jsx:11` hardcodes the production Tailscale URL, risking accidental writes to production during local dev.
- **Decision**: Configure frontend URLs via `VITE_API_BASE` / `VITE_WS_BASE` (`.env.local` for local dev) and backend resources via environment variables (`APP_ENV`, `DATABASE_PATH`, `MQTT_BROKER`, `MQTT_PORT`, `MQTT_ENABLED`). Never copy production secrets into repo files.

## ADR-004: MQTT QoS 1, Non-Retained Events, LWT, and Persistent `event_id` Deduplication
- **Status**: Proposed (Phase 3 -> Implement Phase 5)
- **Context**: Physical ESP8266 nodes over store Wi-Fi can drop connections or retransmit QoS 1 packets; retained scan messages would replay stale items on restart.
- **Decision**: Use QoS 1 for all operational topics, `retain=false` for transient events (`scan`, `weight`, `product`, `verification`, `alert`), `retain=true` only for `cart/{id}/status` + LWT `offline`, and persist `event_id` in SQLite `mqtt_processed_events` while keeping legacy payloads without `event_id` working.

## ADR-005: Unified Scan-Then-Verify State & Configurable Weight Tolerance
- **Status**: Proposed (Phase 3 -> Implement Phases 4–5)
- **Context**: Currently MQTT `weight` inserts a duplicate `cart_items` row with `id=NULL`, and `5%` tolerance is hardcoded.
- **Decision**: `scan` creates/updates the `cart_items` row (`verified=0`); `weight` updates that same row (`verified=1` or `0`) and uses `max(expected_weight * WEIGHT_TOLERANCE_PERCENT / 100, WEIGHT_MIN_TOLERANCE_KG)`.

## ADR-006: FastAPI WebSocket `/ws` with Polling Fallback (No Direct React -> MQTT)
- **Status**: Proposed (Phase 3 -> Implement Phases 7–8)
- **Context**: React currently polls every 2s–10s and should not expose/manage MQTT broker connections directly in the browser.
- **Decision**: FastAPI owns the MQTT connection and broadcasts state changes over `WebSocket /ws`; React connects to `/ws` with automatic reconnect and falls back to REST polling if `/ws` disconnects.

## ADR-007: Resilient Non-Blocking MQTT Startup
- **Status**: Proposed (Phase 3 -> Implement Phase 5)
- **Context**: FastAPI currently crashes on startup if Mosquitto is not running (`BUG-002`).
- **Decision**: Use non-blocking `connect_async()` / guarded startup with automatic reconnect backoff so REST/AI/UI endpoints remain available even when MQTT is offline.

## ADR-008: Additive SQLite Migrations & Future PostgreSQL Path
- **Status**: Proposed (Phase 3 -> Implement Phase 4)
- **Context**: `smart_retail.db` must preserve existing records and eventually migrate to PostgreSQL/Supabase.
- **Decision**: Use idempotent `CREATE TABLE IF NOT EXISTS` / column-check `ALTER TABLE` migrations locally and eliminate SQLite-specific `rowid` queries so future PostgreSQL migration is straightforward.
