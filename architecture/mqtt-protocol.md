# MQTT Protocol Contract

## 1. Current Implemented MQTT Behavior (`backend/main.py` L114–L805)

- **Client**: `paho-mqtt` `CallbackAPIVersion.VERSION2`, `client_id="smart-retail-edge"`
- **Broker Config (Current)**: Hardcoded `MQTT_BROKER = "localhost"`, `MQTT_PORT = 1883` (ignores `.env` values)
- **Subscriptions (Hardware -> Backend)**:
  - `cart/+/scan`
  - `cart/+/weight`
  - `cart/+/status`
- **Publications (Backend -> Hardware)**:
  - `cart/{cart_id}/product`
  - `cart/{cart_id}/verification`
  - `cart/{cart_id}/alert`
  - `cart/{cart_id}/status_response`

### Current Payloads Observed in `backend/main.py` and Root Sample JSONs

1. **Scan (`cart/{cart_id}/scan`)**
   - Inbound: `{"rfid": "RFID-MILK-001"}`
   - Lookup: `trolleys.trolley_number == f"Cart {cart_id}"` and `products.rfid_tag == rfid`
   - Outbound (`cart/{cart_id}/product` on match):
     `{"status": "added", "rfid": ..., "product_id": ..., "cart_item_id": ..., "name": ..., "price": ..., "quantity": ..., "expected_weight": ..., "verified": false}`
   - Outbound (`cart/{cart_id}/alert` on unknown RFID):
     `{"type": "unregistered_item", "rfid": ..., "message": "Unregistered RFID detected", "status": "active"}`

2. **Weight (`cart/{cart_id}/weight`)**
   - Inbound: `{"product_id": "...", "actual_weight": 0.4, "quantity": 1}`
   - Tolerance: `abs(actual_weight - expected_weight) / expected_weight * 100 <= 5` (5%)
   - Outbound (`cart/{cart_id}/verification`):
     - Verified: `{"status": "verified", "verified": true, "product_id": ..., "product_name": ..., "price": ..., "expected_weight": ..., "actual_weight": ..., "difference_percent": ...}`
     - Mismatch: `{"status": "mismatch", "verified": false, "product_id": ..., "product_name": ..., "expected_weight": ..., "actual_weight": ..., "difference_percent": ..., "message": "Weight mismatch. Verification required."}`
   - Outbound (`cart/{cart_id}/alert` on mismatch):
     `{"type": "weight_mismatch", "product_id": ..., "expected_weight": ..., "actual_weight": ..., "difference_percent": ..., "message": "Weight mismatch. Verification required.", "status": "active"}`

3. **Status (`cart/{cart_id}/status`)**
   - Inbound: `{"status": "available|shopping|alert|checkout|offline"}`
   - Outbound (`cart/{cart_id}/status_response`):
     `{"cart_id": cart_id, "status": status, "message": "Cart status synchronized"}`

### Current Gaps & Bugs
- No `event_id` or duplicate-event protection.
- No QoS 1 or Last Will & Testament (`cart/{cart_id}/status` -> `offline`).
- No reconnect backoff / offline startup tolerance.
- Weight verification inserts a duplicate `cart_items` row with `id = NULL` instead of updating the scanned row.
- Alert inserts omit `id` (`NULL`).
- No product removal action over MQTT yet.

---

## 2. Target MQTT Contract (To Be Finalized in Phase 3 & Implemented in Phase 5)

Pending Phase 3 specification:
- Standardize `event_id`, `timestamp`, `cart_id`, and `schema_version` across all payloads.
- Support both `add` and `remove` actions (or dedicated removal handling) while remaining backwards-compatible with existing `{"rfid": "..."}` test payloads.
- Configure QoS=1 for scan/weight/alert messages, LWT for cart offline detection, and bounded-TTL / persistent `event_id` deduplication.
- Make weight tolerance configurable (default 5% or minimum absolute gram floor for very light items — to be designed in Phase 3).
