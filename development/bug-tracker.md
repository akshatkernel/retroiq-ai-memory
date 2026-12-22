# Bug Tracker

All bugs listed below were directly verified in `C:\Users\Lenovo\retroiq-edge-ai-`.

| ID | Severity | Component | Location | Description | Status |
|---|---|---|---|---|---|
| BUG-001 | Critical | Frontend | `src/main.jsx:11-14`, `.env.local` | `API_BASE` was hardcoded to production Tailscale URL. Updated to `import.meta.env.VITE_API_BASE` with `.env.local` pointing to `http://localhost:8000` and `ws://localhost:8000`. | Fixed locally |
| BUG-002 | Critical | Backend / MQTT | `backend/main.py` | `start_mqtt()` crashed if broker was offline and ignored `.env`. Now uses `MQTT_ENABLED`, `MQTT_BROKER`, `MQTT_PORT`, `connect_async()`, and `reconnect_delay_set()`. | Fixed locally |
| BUG-003 | Critical | Backend / DB | `backend/main.py`, `backend/cart_service.py` | `cart_items` & `alerts` inserts now always generate UUID `id`s, weight verification updates the scanned `cart_items` row instead of duplicating it, and `rowid` lookup was removed. | Fixed locally |
| BUG-004 | High | Backend / MQTT | `backend/cart_service.py` | `unit_weight` is guarded against `None` / `<= 0` before float conversion. | Fixed locally |
| BUG-005 | High | Backend / SQL | `backend/database.py` | Additive column migration adds `stock_orders.updated_at` and `stock_orders.created_at` without touching existing records. | Fixed locally |
| BUG-006 | High | Backend / Security | `backend/main.py` | `PUT /cart-items/{cart_item_id}` now recalculates `expected_weight` and resets `verified = 0`. | Fixed locally |
| BUG-007 | Medium | Backend / API | `backend/main.py` | `GET /stock-orders` now groups multiple `stock_order_items` under a single order object. | Fixed locally |
| BUG-008 | Medium | Backend / Config | `backend/main.py` | `razorpay_client` initialization is guarded when Razorpay keys are absent; payment endpoints return HTTP 503 cleanly. | Fixed locally |
| BUG-009 | Medium | Backend / DB | `backend/database.py`, `backend/cart_service.py` | Added `alerts.details TEXT` column; `unregistered_item` stores RFID context in `details` instead of `REAL` `actual_value`. | Fixed locally |
| BUG-010 | Medium | Backend / Env | `backend/venv` | `backend/venv` only has `pip 26.1.2` installed; dependencies live in global Python 3.14. | Open (env note) |
