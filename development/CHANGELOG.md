# CHANGELOG

All notable project milestones, audits, documentation updates, and software changes are recorded here.

## [2026-12-07] — Phase 2: AI Memory Repository Setup
- Created separate local AI memory repository at `C:\Users\Lenovo\retroiq-ai-memory`.
- Added universal agent rules (`AGENTS.md`), project context (`PROJECT_CONTEXT.md`), initial architecture/schema/MQTT/API documentation, development trackers, testing logs, hardware docs, and multi-agent handover docs (`ai-handover/*`).
- Left `C:\Users\Lenovo\retroiq-edge-ai-` completely unmodified.

## [2026-12-07] — Phase 1: Complete Local Project Audit
- Audited `C:\Users\Lenovo\retroiq-edge-ai-` at commit `73d57f0` (`main` branch).
- Verified actual stack: React `19.2.8` + Vite `8.2.2`, FastAPI `0.141.1` + Python 3.14, SQLite (`smart_retail.db` with 0 rows), `paho-mqtt 2.1.0`, Mosquitto installed locally, Razorpay QR/webhook flow, and local AI engine (`backend/ai_engine.py`).
- Identified critical bugs and gaps (hardcoded production `API_BASE`, MQTT startup crash when broker offline, `NULL` PKs on `cart_items`/`alerts`, `receive-stock` SQL `updated_at` error, cart quantity verification bypass, missing WebSockets/simulator/tests).
- Verified `gh` CLI is not installed locally; prepared local `retroiq-ai-memory` workflow instead.
