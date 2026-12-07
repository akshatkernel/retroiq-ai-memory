# System Architecture

## 1. Current Verified Architecture (As Audited at Commit `73d57f0`)

```
[Simulated / Future Hardware]
        |  (MQTT: cart/+/scan, cart/+/weight, cart/+/status)
        v
[MQTT Broker (localhost:1883)]
        |
        v
[FastAPI Backend: backend/main.py]
   |-- paho-mqtt client (on_connect, on_message)
   |-- REST APIs (Products, Trolleys, Cart Items, Verification,
   |              Checkout, Razorpay QR/Webhook, Stock Orders,
   |              Alerts, Transactions, AI Endpoints)
   |-- AI Engine (backend/ai_engine.py)
   |-- SQLite DB (backend/database.py -> smart_retail.db)
        ^
        |  (HTTP REST polling every 2s–10s; NO WebSockets yet)
        |  (Currently hardcoded in src/main.jsx to production Tailscale URL)
[React 19 + Vite Frontend: src/main.jsx]
```

### Verified Frontend Structure (`src/main.jsx`, `src/styles.css`)
- Single-file React application with 12 pages:
  1. `Dashboard` — Store KPIs, sales comparison, trolley summary, active alerts (5s polling)
  2. `Customer Trolley` — Product catalog, trolley selector, cart add/qty/remove, Razorpay UPI QR checkout (2s payment polling)
  3. `Live Store` — Live trolley list, cart contents, verification banner, alert resolve, checkout trigger (3s polling)
  4. `Products` — Product catalog table, search, add/edit/delete modals
  5. `Inventory` — Stock levels, low/out-of-stock attention, inventory movements history
  6. `Stock Orders` — Purchase orders, create order, receive stock modal
  7. `Transactions` — Paid/completed transactions table (5s polling)
  8. `Retail Guardian` — Active/resolved verification alerts and resolve actions (3s polling)
  9. `AI Insights` — Control room KPIs, Action Engine, Queue Intelligence, Inventory AI, Revenue Leak Radar, Shopper Intelligence, Ask Local AI (10s polling)
  10. `Shopper Analytics` — Basket analytics, co-purchase pairs, zone/queue metrics (10s polling)
  11. `Notifications` — Combined alerts, low stock, and movements feed (5s polling)
  12. `Settings` — `localStorage`-persisted store/trolley preferences (`smart-retail-*` keys)

### Verified Backend Structure (`backend/`)
- `main.py` (3,362 lines): FastAPI app, CORS middleware, `ensure_ai_schema()`, `paho-mqtt` client (`smart-retail-edge`), all REST endpoints, Razorpay QR & webhook handling.
- `database.py` (343 lines): SQLite connection helper (`PRAGMA foreign_keys = ON`, `sqlite3.Row`) and `create_tables()` DDL.
- `ai_engine.py` (436 lines): Offline-capable analytics (`inventory_intelligence`, `revenue_leak_radar`, `shopper_intelligence`, `queue_intelligence`, `control_room`).
- `seed_demo_data_safe.py` (549 lines): Additive, idempotent demo data seeder with automatic pre-seed DB backup.
- `migrate_supabase_to_sqlite.py` (293 lines): One-way Supabase-to-SQLite migration script.

---

## 2. Target Architecture (Planned for Phases 3–9)

```
ESP8266 / Python Hardware Simulator
        |
        | MQTT (QoS 1, event_id, LWT)
        v
Local MQTT Broker (Mosquitto 1883) / Separate Prod Config
        |
        v
FastAPI Backend (backend/main.py + modular services where safe)
        +---- Product & Cart Services
        +---- Weight Verification (configurable tolerance + idempotency)
        +---- Alert Service (Retail Guardian)
        +---- SQLite (local) / PostgreSQL-Supabase migration path
        +---- WebSocket (/ws)
        |
        v  (REST + WebSocket; NO direct React->MQTT connection)
React Frontend (VITE_API_BASE env-configured)
```

### Target Architectural Rules
- React communicates with FastAPI **only** via REST APIs and WebSockets (`/ws`), never directly with MQTT.
- Local development uses local FastAPI (`http://localhost:8000`), local Mosquitto (`localhost:1883`), and local `smart_retail.db`.
- Production Vercel / Hostinger / Supabase resources remain strictly untouched.
