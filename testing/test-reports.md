# Test Reports

## 2026-12-22 — Phases 4–9 Full Verification

### 1. Backend Unit & Integration Tests (`backend/tests/test_retroiq.py`)
- **Command**: `python -m unittest discover -s "C:\Users\Lenovo\retroiq-edge-ai-\backend\tests" -v`
- **Environment**: Isolated temp SQLite DB (`DATABASE_PATH` override), `MQTT_ENABLED=false`, `APP_ENV=testing`
- **Result**: **8/8 tests passed** (`Ran 8 tests in ~2.4s, OK`):
  - `test_health_and_system_status`
  - `test_scan_weight_dedup_remove_and_checkout`
  - `test_unknown_rfid_and_zero_weight_guard`
  - `test_quantity_update_resets_verification_and_scan_remove`
  - `test_stock_orders_grouping_and_receive_stock`
  - `test_websocket_connection_and_broadcast`
  - `test_ai_endpoints`
  - `test_hardware_simulator_import`

### 2. Live End-to-End MQTT + FastAPI + Simulator Test
- **Broker**: Local Mosquitto (`C:\Program Files\mosquitto\mosquitto.exe -p 1884`)
- **Backend**: `uvicorn main:app --host 127.0.0.1 --port 8011` (temp SQLite DB)
- **Simulator**: `python backend/hardware_simulator.py --cart 01 --broker localhost --port 1884 --demo --rfid DEMO-RFID-001 --weight 1.0`
- **Result**: **Passed** — Verified status sync, RFID scan add, `event_id` duplicate ignore, valid weight verification, weight mismatch alert, unknown RFID alert, RFID product removal, and final cart empty state (`items_count == 0`).

### 3. Frontend Production Build Check
- **Command**: `npm --prefix "C:\Users\Lenovo\retroiq-edge-ai-" run build`
- **Result**: **Passed** (`vite build` succeeded cleanly in `792ms`).

### 4. Local Database State
- `smart_retail.db` restored from `smart_retail_before_demo_seed.db` per user request ("no seeded data") and migrated with `python backend/database.py` (clean schema, 0 rows).
