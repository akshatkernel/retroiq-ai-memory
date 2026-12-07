# PROJECT_CONTEXT.md — RetroIQ Edge AI (Smart Trolley)

## Project Overview

**RetroIQ Edge AI — Smart Trolley** is a camera-free smart retail platform combining RFID item identification, load-cell weight verification, MQTT edge messaging, FastAPI backend processing, local SQLite storage, Razorpay UPI QR checkout, and local AI retail analytics, paired with a React + Vite store dashboard and customer trolley interface.

## Repositories & Environments

| Component | Location / URL | Notes |
|---|---|---|
| Local source repo | `C:\Users\Lenovo\retroiq-edge-ai-` | Git branch `main`, audited at commit `73d57f0` |
| Remote source repo | `https://github.com/akshatkernel/retroiq-edge-ai-.git` | Do not push without user approval |
| AI memory repo | `C:\Users\Lenovo\retroiq-ai-memory` | Separate documentation & handover repo |
| Production frontend | `https://retroiq-flame.vercel.app` | **DO NOT TOUCH** |
| Production backend | Hostinger VPS (currently referenced in `src/main.jsx` via `https://srv1374046.tail716452.ts.net`) | **DO NOT TOUCH** |
| Local MQTT broker | `C:\Program Files\mosquitto\mosquitto.exe` | Installed locally; port `1883` expected |

## Architecture & Contract References

- System Architecture & Env Matrix: [architecture/system-architecture.md](./architecture/system-architecture.md)
- Database Schema & PostgreSQL Migration Plan: [architecture/database-schema.md](./architecture/database-schema.md)
- MQTT Protocol Contract: [architecture/mqtt-protocol.md](./architecture/mqtt-protocol.md)
- REST API Documentation: [architecture/api-documentation.md](./architecture/api-documentation.md)
- WebSocket `/ws` Protocol: [architecture/websocket-protocol.md](./architecture/websocket-protocol.md)
- Architecture Decision Records: [architecture/architecture-decisions.md](./architecture/architecture-decisions.md)

## Verified Technology Stack

- **Frontend**: React `19.2.8`, React DOM `19.2.8`, Vite `8.2.2`, `lucide-react` (verified from `package-lock.json` and `package.json`)
- **Backend**: Python 3.14 (global environment), FastAPI `0.141.1`, Uvicorn `0.53.0`, Pydantic `2.13.4`
- **MQTT**: `paho-mqtt 2.1.0` (backend client), Mosquitto (local broker)
- **Database**: SQLite (`smart_retail.db` at repo root; backup copy `smart_retail_before_demo_seed.db`)
- **Payments**: Razorpay (`razorpay 2.0.1` + direct HTTP calls to Razorpay QR APIs via `requests 2.34.2`)
- **Cloud Migration Utility (not active runtime)**: `supabase 2.31.0` in `backend/migrate_supabase_to_sqlite.py`
- **AI Analytics**: Local rule-based & statistical intelligence in `backend/ai_engine.py`

## Environment Variables Verified (Names Only)

In `C:\Users\Lenovo\retroiq-edge-ai-\backend\.env` (gitignored):
- `RAZORPAY_KEY_ID`
- `RAZORPAY_KEY_SECRET`
- `MQTT_BROKER`
- `MQTT_PORT`

Note: `backend/main.py` also reads `RAZORPAY_WEBHOOK_SECRET`, which is currently not defined in `backend/.env`.
Note: `backend/migrate_supabase_to_sqlite.py` expects `SUPABASE_URL` and `SUPABASE_SECRET_KEY` (not present in `backend/.env`).
Note: `backend/venv` exists but currently only contains `pip 26.1.2`; backend packages are installed in system Python 3.14.

## Known Hardware Target (Future Integration)

Physical hardware will be integrated later by another person; current development uses a local simulator:
- NodeMCU ESP8266
- PN532 RFID/NFC reader
- 5kg load cell + HX711 amplifier
- TFT display (`Not yet verified — requires inspection.` for exact model/interface)
- Buzzer
- RFID/NFC tags

## Critical Current State Summary (As of Phase 3 Completion)

- Architecture, MQTT, WebSocket `/ws`, API, environment isolation, and SQLite->PostgreSQL migration contracts are finalized in `retroiq-ai-memory/architecture/*`.
- Application code (`C:\Users\Lenovo\retroiq-edge-ai-`) is still untouched at `73d57f0`; `smart_retail.db` has 0 rows across 9 tables; `BUG-001` through `BUG-010` are queued for Phase 4+.
