# CHANGELOG

All notable project milestones, audits, documentation updates, and software changes are recorded here.

## [2026-12-07] — Phase 3: Architecture & MQTT Contract Documentation
- Finalized `architecture/system-architecture.md` (environment matrix, code-vs-target conflicts).
- Finalized `architecture/mqtt-protocol.md` (QoS 1, LWT, `retain` rules, `event_id` deduplication, scan add/remove, weight, heartbeat/status JSON schemas, configurable tolerance).
- Updated `architecture/api-documentation.md` (target `/carts`, `/carts/{cart_id}`, `/carts/{cart_id}/scan`, `/carts/{cart_id}/weight`).
- Created `architecture/websocket-protocol.md` (`/ws` event envelope, event types, reconnect/polling fallback).
- Updated `architecture/database-schema.md` (additive migrations + SQLite-to-PostgreSQL strategy).
- Created `architecture/architecture-decisions.md` (`ADR-001` through `ADR-008`).
- Updated `hardware/esp8266-integration.md`, `AGENTS.md`, `PROJECT_CONTEXT.md`, `development/decisions.md`, `development/completed-tasks.md`, `development/pending-tasks.md`, and `ai-handover/NEXT-SESSION.md`.
- Application repository (`C:\Users\Lenovo\retroiq-edge-ai-`) remains completely untouched (`73d57f0`).

## [2026-12-07] — Phase 2: AI Memory Repository Setup
- Created separate local AI memory repository at `C:\Users\Lenovo\retroiq-ai-memory` (initial commit `2cc3606`).
- Added universal agent rules (`AGENTS.md`), project context (`PROJECT_CONTEXT.md`), initial architecture/schema/MQTT/API documentation, development trackers, testing logs, hardware docs, and multi-agent handover docs (`ai-handover/*`).

## [2026-12-07] — Phase 1: Complete Local Project Audit
- Audited `C:\Users\Lenovo\retroiq-edge-ai-` at commit `73d57f0` (`main` branch).
- Verified actual stack: React `19.2.8` + Vite `8.2.2`, FastAPI `0.141.1` + Python 3.14, SQLite (`smart_retail.db` with 0 rows), `paho-mqtt 2.1.0`, Mosquitto installed locally, Razorpay QR/webhook flow, and local AI engine (`backend/ai_engine.py`).
- Identified `BUG-001` through `BUG-010`.
