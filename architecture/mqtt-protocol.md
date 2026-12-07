# MQTT Protocol Contract

> **Status**: Section 1 documents **Verified Current Behavior** (`backend/main.py:114-805`). Section 2 defines the **Proposed Phase 5 Contract** (backward-compatible with existing payloads). Hardware-specific sensor details are marked `Not yet verified — requires inspection.`

---

## 1. Verified Current Implementation (Commit `73d57f0`)

- **Client**: `paho-mqtt` `CallbackAPIVersion.VERSION2`, `client_id="smart-retail-edge"`
- **Broker**: Hardcoded `MQTT_BROKER = "localhost"`, `MQTT_PORT = 1883` (ignores `.env`)
- **Subscriptions**: `cart/+/scan`, `cart/+/weight`, `cart/+/status` (default QoS 0)
- **Publications**: `cart/{cart_id}/product`, `cart/{cart_id}/verification`, `cart/{cart_id}/alert`, `cart/{cart_id}/status_response`
- **Trolley Mapping**: `f"Cart {cart_id}"` -> `trolleys.trolley_number`
- **Known Bugs**: Crash on startup if broker offline (`BUG-002`); `NULL` PKs and duplicate `cart_items` rows on `weight` (`BUG-003`); `unit_weight=None` crash on `scan` (`BUG-004`); no `event_id` deduplication; no product removal; no LWT.

---

## 2. Proposed Target MQTT Contract (Phase 5)

### 2.1 Topic Naming Conventions

`{cart_id}` is the zero-padded trolley identifier (e.g., `01`, `02`), mapped to `trolleys.trolley_number = "Cart 01"` (also accepting `"01"` or UUID in REST helpers).

| Direction | Topic | QoS | Retained | Purpose |
|---|---|---|---|---|
| Hardware -> Backend | `cart/{cart_id}/scan` | `1` | `false` | RFID tag scan (`add` or `remove`) |
| Hardware -> Backend | `cart/{cart_id}/weight` | `1` | `false` | Load-cell weight reading for verification |
| Hardware -> Backend | `cart/{cart_id}/status` | `1` | `true` | Online/shopping/checkout/offline status & periodic heartbeat (and LWT target) |
| Backend -> Hardware | `cart/{cart_id}/product` | `1` | `false` | Product lookup result & updated cart item state |
| Backend -> Hardware | `cart/{cart_id}/verification` | `1` | `false` | Weight verification pass/fail result |
| Backend -> Hardware | `cart/{cart_id}/alert` | `1` | `false` | Retail Guardian alert (weight mismatch, unknown RFID) |
| Backend -> Hardware | `cart/{cart_id}/status_response` | `1` | `false` | Acknowledgement of cart status/heartbeat |

**Retained Message Rule**: Only `cart/{cart_id}/status` may use `retain=true` so a restarting backend immediately sees the last known online/offline state. Transient events (`scan`, `weight`, `product`, `verification`, `alert`) **must** use `retain=false` to prevent replaying old scans on reconnect.

---

### 2.2 `event_id` Generation & Duplicate-Event Handling

- **Format**: Every inbound hardware message should include `event_id` (string, max 64 chars).
  - Simulator / Python clients: UUIDv4 string (e.g., `"550e8400-e29b-41d4-a716-446655440000"`).
  - ESP8266 (no guaranteed RTC): `"{cart_id}-{boot_id}-{seq}"` (e.g., `"01-a9f3-00042"`), where `boot_id` is random hex generated on ESP8266 boot and `seq` is a monotonic counter.
- **Backward Compatibility**: If an existing test payload (e.g., `rfid-test.json`: `{"rfid":"RFID-BREAD-001"}`) omits `event_id`, the backend processes it normally without deduplication (and logs a warning) so legacy test payloads continue to work.
- **Deduplication Storage**: Backend records processed `event_id` values in SQLite table `mqtt_processed_events (event_id TEXT PRIMARY KEY, topic TEXT, cart_id TEXT, processed_at TEXT)` (plus optional in-memory LRU cache). If an `event_id` already exists, the backend logs `duplicate_event_ignored` and skips DB mutation, optionally re-publishing the cached/idempotent ack if needed.

---

### 2.3 JSON Payload Schemas & Examples

#### A. RFID Scan — Add Item (`cart/{cart_id}/scan`)
```json
{
  "event_id": "01-b4c2-00001",
  "cart_id": "01",
  "action": "add",
  "rfid": "RFID-MILK-001",
  "timestamp": "2026-12-07T13:15:00Z"
}
```
- `rfid` (`string`, required): Tag ID matching `products.rfid_tag`.
- `action` (`string`, optional, default `"add"`): `"add"` or `"remove"`.
- `event_id` (`string`, recommended): Unique per physical scan event.
- `timestamp` (`string`, optional): ISO-8601 UTC timestamp.

#### B. RFID Scan — Remove Item (`cart/{cart_id}/scan`)
```json
{
  "event_id": "01-b4c2-00002",
  "cart_id": "01",
  "action": "remove",
  "rfid": "RFID-MILK-001",
  "timestamp": "2026-12-07T13:16:10Z"
}
```
- Decrements `cart_items.quantity` by 1 (or deletes row if quantity reaches 0), recalculates `expected_weight`, sets `verified = 0` (if items remain) so remaining weight can be re-verified, and resets trolley status to `"available"` if cart becomes empty.
- Publishes `{"status": "removed", ...}` to `cart/{cart_id}/product`.

#### C. Weight Reading (`cart/{cart_id}/weight`)
```json
{
  "event_id": "01-b4c2-00003",
  "cart_id": "01",
  "product_id": "f8ccbf62-02aa-4d44-acd5-ba683c13d28a",
  "actual_weight": 0.405,
  "quantity": 1,
  "timestamp": "2026-12-07T13:15:04Z"
}
```
- `actual_weight` (`float`, required, >= 0): Measured weight in **kg** (`unit_weight` in `products` is in kg).
- `product_id` (`string`, optional if `cart_item_id` or `rfid` is provided; required in current schema). If `product_id` is omitted in future total-scale mode, backend can verify against the latest unverified item or total cart expected weight (to be supported cleanly in Phase 5).
- `quantity` (`int`, optional, default `1` or existing `cart_items.quantity`).

#### D. Device Status & Heartbeat (`cart/{cart_id}/status`)
```json
{
  "event_id": "01-b4c2-00004",
  "cart_id": "01",
  "status": "shopping",
  "heartbeat": true,
  "firmware_version": "esp8266-1.0.0",
  "rssi": -58,
  "uptime_sec": 420,
  "timestamp": "2026-12-07T13:15:30Z"
}
```
- `status` (`string`, required): One of `available`, `shopping`, `alert`, `checkout`, `offline`.
- `heartbeat` (`bool`, optional): Marks periodic keepalive; updates `trolleys.updated_at` (and `last_seen_at`).
- `firmware_version`, `rssi`, `uptime_sec` (optional diagnostics).

#### E. Last Will and Testament (LWT) on `cart/{cart_id}/status`
Configured on hardware/simulator MQTT `will_set(...)` before `connect()`:
- Topic: `cart/{cart_id}/status`
- QoS: `1`, Retain: `true`
- Payload:
```json
{
  "cart_id": "01",
  "status": "offline",
  "reason": "lwt_disconnect",
  "timestamp": "2026-12-07T13:20:00Z"
}
```

#### F. Backend Responses
- **`cart/{cart_id}/product`**:
  - Added/Removed: `{"status": "added"|"removed", "cart_id": "01", "rfid": "...", "product_id": "...", "cart_item_id": "...", "name": "...", "price": 60.0, "quantity": 1, "expected_weight": 0.4, "verified": false}`
  - Invalid product weight: `{"status": "invalid", "cart_id": "01", "product_id": "...", "message": "Product unit weight must be greater than 0"}`
- **`cart/{cart_id}/verification`**:
  - `{"status": "verified"|"mismatch"|"not_found"|"invalid", "verified": true|false, "cart_id": "01", "product_id": "...", "cart_item_id": "...", "product_name": "...", "expected_weight": 0.4, "actual_weight": 0.405, "difference_percent": 1.25, "tolerance_percent": 5.0, "message": "..."}`
- **`cart/{cart_id}/alert`**:
  - Weight mismatch: `{"alert_id": "<uuid>", "type": "weight_mismatch", "cart_id": "01", "product_id": "...", "expected_weight": 0.4, "actual_weight": 0.6, "difference_percent": 50.0, "message": "Weight mismatch. Verification required.", "status": "active"}`
  - Unknown RFID: `{"alert_id": "<uuid>", "type": "unregistered_item", "cart_id": "01", "rfid": "RFID-UNKNOWN-999", "message": "Unregistered RFID detected", "status": "active"}`
- **`cart/{cart_id}/status_response`**:
  - `{"cart_id": "01", "status": "shopping", "message": "Cart status synchronized"}`

---

### 2.4 Scan-to-Weight Verification Workflow & Tolerance Rules

1. **Scan (`add`)**: Lookup product by `rfid_tag`. If unknown -> create `alerts` row with UUID `id`, publish `unregistered_item` to `cart/{id}/alert`, and broadcast `/ws` `alert_created`. If found and `unit_weight > 0` -> upsert `cart_items` (create with UUID `id` or increment `quantity`), recalculate `expected_weight = unit_weight * quantity`, set `verified = 0`, set trolley `status = 'shopping'`, publish `cart/{id}/product`, broadcast `/ws`.
2. **Weight Reading**: Lookup existing `cart_items` row for `(trolley_id, product_id)`.
   - Compute `expected_weight = unit_weight * quantity`.
   - **Configurable Tolerance Rule**:
     - `tolerance_percent = float(os.getenv("WEIGHT_TOLERANCE_PERCENT", "5.0"))`
     - `min_tolerance_kg = float(os.getenv("WEIGHT_MIN_TOLERANCE_KG", "0.02"))` (20g floor so light items like 50g–100g snacks aren't falsely flagged by HX711 sensor noise)
     - `allowed_diff = max(expected_weight * (tolerance_percent / 100.0), min_tolerance_kg)`
     - `verified = abs(actual_weight - expected_weight) <= allowed_diff`
   - **If `verified` is True**: Update existing `cart_items` row (`actual_weight`, `verified = 1`) — do **not** insert a duplicate row! Publish `verified` to `cart/{id}/verification` and broadcast `/ws`.
   - **If `verified` is False**: Update `cart_items` (`actual_weight`, `verified = 0`), insert `alerts` row with UUID `id` (`type = "weight_mismatch"`), optionally set trolley `status = 'alert'`, publish to `cart/{id}/alert` & `cart/{id}/verification`, and broadcast `/ws`.

---

### 2.5 Reconnect Strategy (Backend & Hardware/Simulator)

- **Backend (`paho-mqtt`)**: Use `connect_async()` + `loop_start()` + `reconnect_delay_set(min_delay=1, max_delay=30)` wrapped in `try/except` on FastAPI startup so FastAPI never crashes if Mosquitto is down.
- **Hardware / Simulator**: Use exponential backoff (`1s -> 2s -> 4s ... -> 30s` max), re-publish `cart/{id}/status` (`"available"` or `"shopping"`) on `on_connect`, and set LWT before connecting.
