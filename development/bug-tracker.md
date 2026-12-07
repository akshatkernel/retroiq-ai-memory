# Bug Tracker

All bugs listed below were directly verified in `C:\Users\Lenovo\retroiq-edge-ai-` during Phase 1 (commit `73d57f0`).

| ID | Severity | Component | Location | Description | Status |
|---|---|---|---|---|---|
| BUG-001 | Critical | Frontend | `src/main.jsx:11` | `API_BASE` is hardcoded to `"https://srv1374046.tail716452.ts.net"` (production backend). Local frontend dev hits production instead of local FastAPI. | Open |
| BUG-002 | Critical | Backend / MQTT | `backend/main.py:118-119, 794-798` | `start_mqtt()` calls `mqtt_client.connect("localhost", 1883, 60)` without `try/except` and ignores `MQTT_BROKER`/`MQTT_PORT` env vars. FastAPI crashes on startup if no MQTT broker is running. | Open |
| BUG-003 | Critical | Backend / DB | `backend/main.py:398-415, 452-469, 737-754, 2263-2332, 3321-3338` | `INSERT INTO cart_items` (MQTT `weight` + `/verify-cart-item`) and `INSERT INTO alerts` (MQTT `weight`, `unregistered_item`, `/verify-cart-item`, `/verify-existing-cart-item`) omit `id`, creating `NULL` PKs. MQTT `weight` also duplicates the `cart_items` row instead of updating the scanned row, and `/verify-cart-item` queries `WHERE id = lastrowid`. | Open |
| BUG-004 | High | Backend / MQTT | `backend/main.py:598, 652` | MQTT `scan` calls `float(product["unit_weight"])` without checking `None`, raising `TypeError` when `unit_weight` is null. | Open |
| BUG-005 | High | Backend / SQL | `backend/main.py:2163` | `POST /receive-stock` runs `UPDATE stock_orders SET status=?, updated_at=CURRENT_TIMESTAMP`, but `stock_orders` has no `updated_at` column (`OperationalError`). | Open |
| BUG-006 | High | Backend / Security | `backend/main.py:3072-3079` | `PUT /cart-items/{cart_item_id}` updates `quantity` without recalculating `expected_weight` or resetting `verified = 0`, allowing checkout without re-verifying weight. | Open |
| BUG-007 | Medium | Backend / API | `backend/main.py:2107-2131` | `GET /stock-orders` returns one duplicated order object per joined `stock_order_items` row instead of grouping items under a single order. | Open |
| BUG-008 | Medium | Backend / Config | `backend/main.py:40-42` | `razorpay.Client(auth=(RAZORPAY_KEY_ID, RAZORPAY_KEY_SECRET))` runs unconditionally at module import time; local/test setups without Razorpay keys will fail or misbehave. | Open |
| BUG-009 | Medium | Backend / DB | `backend/main.py:747-753` | `unregistered_item` alert insert stores RFID string `rfid` into `alerts.actual_value`, whose SQLite column type is `REAL`. | Open |
| BUG-010 | Medium | Backend / Env | `backend/venv` | `backend/venv` only has `pip 26.1.2` installed; dependencies live in global Python 3.14 instead of the project venv. | Open |
