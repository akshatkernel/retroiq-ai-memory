# Completed Tasks

## Phase 1 — Local Project Audit (Completed 2026-12-07)
- Audited `retroiq-edge-ai-` (`73d57f0`) and documented stack, endpoints, schema, and `BUG-001`..`BUG-010`.

## Phase 2 — AI Memory Repository Setup (Completed 2026-12-07)
- Created `C:\Users\Lenovo\retroiq-ai-memory` (`2cc3606`).

## Phase 3 — Architecture & MQTT Contract Documentation (Completed 2026-12-07)
- Finalized architecture, MQTT, WebSocket `/ws`, API, and SQLite->PostgreSQL docs (`b5e30fb`).

## Phases 4–10 — Full Local Implementation, Simulator, WebSocket, Tests & Handover (Completed 2026-12-22)
- **Phase 4 (Backend)**: Fixed `BUG-003`..`BUG-009`, added `backend/.env.example`, created `backend/cart_service.py`, added additive migrations in `backend/database.py`, implemented `GET /carts`, `GET /carts/{cart_id}`, `POST /carts/{cart_id}/scan`, `POST /carts/{cart_id}/weight`.
- **Phase 5 (MQTT)**: Made MQTT startup non-blocking (`connect_async`), added env config (`MQTT_ENABLED`, `MQTT_BROKER`, `MQTT_PORT`), QoS 1, `event_id` deduplication (`mqtt_processed_events`), `add`/`remove` scan handling, and configurable weight tolerance.
- **Phase 6 (Hardware Simulator)**: Created `backend/hardware_simulator.py` supporting interactive + `--demo` modes (scan, remove, weight, mismatch, unknown RFID, duplicate `event_id`, LWT, reconnect).
- **Phase 7 (WebSocket)**: Created `backend/ws_manager.py` and `WebSocket /ws` broadcasting live scan, weight, alert, cart, trolley, checkout, and MQTT status events.
- **Phase 8 (Frontend)**: Isolated `API_BASE` / `WS_BASE` via `VITE_API_BASE` / `VITE_WS_BASE` (`.env.local` -> `http://localhost:8000`), wired live `/ws` updates + polling fallback across `App`, `CustomerTrolley`, `LiveStore`, `Dashboard`, and `Guardian`, and added per-item weight verification status badges.
- **Phase 9 (Testing)**: Created `backend/tests/test_retroiq.py` (`8/8` passing), verified live Mosquitto + FastAPI + Simulator E2E flow, and verified `npm run build`.
- **Phase 10 (Handover)**: Updated all `retroiq-ai-memory` docs and kept `smart_retail.db` clean (0 rows) per user preference.
