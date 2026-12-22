# CHANGELOG

## [2026-12-22] — Phases 4–10: Full Local Smart Trolley Platform
- Added `backend/cart_service.py`, `backend/ws_manager.py`, `backend/hardware_simulator.py`, `backend/tests/test_retroiq.py`, `backend/.env.example`, `.env.example`, and `.env.local`.
- Fixed `BUG-001` through `BUG-009` across `backend/main.py`, `backend/database.py`, and `src/main.jsx`.
- Added `/carts`, `/carts/{cart_id}`, `/carts/{cart_id}/scan`, `/carts/{cart_id}/weight`, and `WebSocket /ws`.
- Integrated live WebSocket `/ws` updates + polling fallback + weight verification badges in `src/main.jsx`.
- Verified `8/8` backend `unittest` cases, live Mosquitto + FastAPI + Simulator E2E flow, and `vite build`.
- Restored `smart_retail.db` to clean 0-row migrated schema per user request.

## [2026-12-07] — Phase 3: Architecture & MQTT Contract Documentation
- Finalized architecture, MQTT, WebSocket `/ws`, API, and SQLite->PostgreSQL docs (`b5e30fb`).

## [2026-12-07] — Phase 2: AI Memory Repository Setup
- Created `C:\Users\Lenovo\retroiq-ai-memory` (`2cc3606`).

## [2026-12-07] — Phase 1: Complete Local Project Audit
- Audited `C:\Users\Lenovo\retroiq-edge-ai-` at `73d57f0`.
