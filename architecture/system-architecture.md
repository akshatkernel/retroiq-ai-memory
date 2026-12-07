# System Architecture

> **Legend**: Every section below distinguishes **Verified Current Implementation** (inspected in `C:\Users\Lenovo\retroiq-edge-ai-` at commit `73d57f0`) from **Proposed Target Design (Phases 4–8)** and **Hardware-Dependent Items** (`Not yet verified — requires inspection.`).

---

## 1. Verified Current Architecture (Commit `73d57f0`)

```
[Simulated / Future Hardware]
        |  (MQTT QoS 0, no event_id: cart/+/scan, cart/+/weight, cart/+/status)
        v
[MQTT Broker (hardcoded localhost:1883)]
        |
        v
[FastAPI Backend: backend/main.py]
   |-- paho-mqtt client (blocking connect on startup; crashes if broker offline)
   |-- REST APIs (Products, Trolleys, Cart Items, Verification,
   |              Checkout, Razorpay QR/Webhook, Stock Orders,
   |              Alerts, Transactions, AI Endpoints)
   |-- AI Engine (backend/ai_engine.py)
   |-- SQLite DB (backend/database.py -> smart_retail.db)
        ^
        |  (HTTP REST polling every 2s–10s; NO WebSockets)
        |  (Hardcoded in src/main.jsx:11 to https://srv1374046.tail716452.ts.net)
[React 19 + Vite 8 Frontend: src/main.jsx]
```

### Verified Frontend Structure (`src/main.jsx`, `src/styles.css`)
- Single-file React 19 application (`6,513` lines) with 12 pages: `Dashboard`, `Customer Trolley`, `Live Store`, `Products`, `Inventory`, `Stock Orders`, `Transactions`, `Retail Guardian`, `AI Insights`, `Shopper Analytics`, `Notifications`, `Settings`.
- Polls FastAPI via `fetch()` (`2s` payment status, `3s` Live Store & Guardian, `5s` Health/System Status/Dashboard/Transactions/Notifications, `10s` AI/Shopper Analytics).

### Verified Backend Structure (`backend/`)
- `main.py` (`3,362` lines): FastAPI app, CORS middleware, `ensure_ai_schema()`, `paho-mqtt` client (`smart-retail-edge`), REST endpoints, Razorpay UPI QR & webhook handler.
- `database.py` (`343` lines): SQLite connection (`PRAGMA foreign_keys = ON`, `sqlite3.Row`) and `create_tables()`.
- `ai_engine.py` (`436` lines): Offline-capable retail analytics (`inventory_intelligence`, `revenue_leak_radar`, `shopper_intelligence`, `queue_intelligence`, `control_room`).
- `seed_demo_data_safe.py` (`549` lines): Additive idempotent demo seeder with pre-seed backup.
- `migrate_supabase_to_sqlite.py` (`293` lines): One-way Supabase-to-SQLite migration utility.

---

## 2. Proposed Target Architecture (Phases 4–8)

```
ESP8266 / Python Hardware Simulator
        |
        | MQTT (QoS 1, event_id, LWT offline, non-retained events)
        v
Local Mosquitto Broker (localhost:1883) / Separate Prod Broker Config
        |
        v
FastAPI Backend (backend/main.py + clean service helpers)
        +---- Product Service (CRUD + RFID lookup)
        +---- Cart Service (/carts, /carts/{id}, /cart-items)
        +---- Weight Verification (configurable tolerance + idempotency)
        +---- Alert Service (Retail Guardian)
        +---- Database (SQLite local/test; PostgreSQL/Supabase migration path)
        +---- WebSocket Manager (/ws)
        |
        v  (REST APIs + WebSocket /ws with polling fallback; NO React->MQTT)
React Frontend (VITE_API_BASE + VITE_WS_BASE env-configured)
```

### Architectural Boundaries
1. **React <-> FastAPI only**: React never connects directly to MQTT.
2. **Non-blocking MQTT startup**: FastAPI must start cleanly even when Mosquitto is offline, reporting `mqtt: "offline"` on `/system-status` and reconnecting automatically in the background.
3. **Environment isolation**: Local, testing, and production configurations are strictly separated via environment variables.

---

## 3. Environment Configuration Matrix

| Setting | Local Development | Automated Testing (`pytest`) | Production (DO NOT MODIFY) |
|---|---|---|---|
| Frontend `VITE_API_BASE` | `http://localhost:8000` (`.env.local`) | N/A (backend tests) / mock | `https://retroiq-flame.vercel.app` -> Hostinger VPS |
| Frontend `VITE_WS_BASE` | `ws://localhost:8000` (`.env.local`) | N/A | `wss://<prod-host>` (future) |
| Backend `APP_ENV` | `development` | `testing` | `production` |
| Backend `DATABASE_PATH` | `smart_retail.db` | Temporary `pytest` `tmp_path` SQLite file | Production DB (untouched) |
| Backend `MQTT_BROKER` | `localhost` | `localhost` or disabled/mocked | Separate prod broker |
| Backend `MQTT_PORT` | `1883` | `1883` (or test port) | Separate prod port/TLS |
| Backend `MQTT_ENABLED` | `true` | `false` (unit) / `true` (integration) | `true` |
| `WEIGHT_TOLERANCE_PERCENT` | `5.0` (default) | `5.0` (configurable per test) | `5.0` |
| `WEIGHT_MIN_TOLERANCE_KG` | `0.02` (20g floor, proposed) | `0.02` | Configurable |
| Razorpay Keys | Local test keys or disabled guard | Optional / mocked | Prod keys on Hostinger only |

---

## 4. Identified Conflicts Between Current Code & Target Architecture

1. **Hardcoded Production URL (`BUG-001`)**: `src/main.jsx:11` hardcodes `API_BASE` to `https://srv1374046.tail716452.ts.net`, bypassing local FastAPI.
2. **Blocking MQTT Connect (`BUG-002`)**: `backend/main.py:797` blocks/crashes FastAPI startup if Mosquitto is not running and ignores `MQTT_BROKER`/`MQTT_PORT` from `.env`.
3. **Scan vs Weight State Mismatch (`BUG-003`)**: Currently `cart/{id}/scan` inserts/updates `cart_items` with `verified=0`, and `cart/{id}/weight` inserts a **second** `cart_items` row with `id=NULL` instead of updating the scanned item.
4. **Quantity Update Bypass (`BUG-006`)**: `PUT /cart-items/{id}` updates `quantity` without recalculating `expected_weight` or resetting `verified=0`.
5. **No `WebSocket /ws`**: All live views rely on `2s–10s` polling.
6. **Cart Identification**: Existing `trolleys` table stores `trolley_number = "Cart 01"` while MQTT topics use `cart/01/...` and target REST routes use `/carts/01`. Backend lookup must normalize `"01"` <-> `"Cart 01"` cleanly without breaking existing `trolleys.id` UUID routes.
