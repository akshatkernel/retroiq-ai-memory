# WebSocket Protocol (`/ws`)

> **Status**: Proposed for **Phase 7** (backend) and **Phase 8** (frontend). No WebSocket endpoint exists in `retroiq-edge-ai-` as of commit `73d57f0`.

---

## 1. Endpoint & Connection

- **URL**: `ws://<API_HOST>/ws` (or `wss://<API_HOST>/ws` in TLS environments)
- **Optional Query Filter**: `?cart_id=01` (if provided, server only sends events matching `cart_id` or global `system_status` events; if omitted, receives all store events).
- **Direction**: Primarily server -> client broadcasts; client may send `{"type": "ping"}` keepalive and receive `{"type": "pong"}`.
- **Rule**: React communicates with FastAPI via REST + `/ws` only; React never connects directly to MQTT.

---

## 2. Standard Event Envelope

Every server-emitted message uses this JSON envelope:

```json
{
  "type": "weight_verified",
  "event_id": "550e8400-e29b-41d4-a716-446655440000",
  "timestamp": "2026-12-07T13:15:05Z",
  "cart_id": "01",
  "data": {}
}
```

| Field | Type | Description |
|---|---|---|
| `type` | `string` | Event type identifier (see below) |
| `event_id` | `string` | Unique UUID for the broadcast event |
| `timestamp` | `string` | ISO-8601 UTC timestamp |
| `cart_id` | `string \| null` | Short cart code (e.g., `"01"`) or `null` for store-wide events |
| `data` | `object` | Event-specific payload |

---

## 3. Event Types & Concrete Examples

### `scan_received`
Emitted when a registered RFID item is added or removed via MQTT or `/carts/{id}/scan`.
```json
{
  "type": "scan_received",
  "event_id": "evt-101",
  "timestamp": "2026-12-07T13:15:00Z",
  "cart_id": "01",
  "data": {
    "action": "add",
    "product_id": "p-001",
    "cart_item_id": "ci-001",
    "name": "Amul Milk",
    "price": 60.0,
    "quantity": 1,
    "expected_weight": 1.0,
    "verified": false
  }
}
```

### `weight_verified`
Emitted when physical weight passes tolerance check.
```json
{
  "type": "weight_verified",
  "event_id": "evt-102",
  "timestamp": "2026-12-07T13:15:04Z",
  "cart_id": "01",
  "data": {
    "cart_item_id": "ci-001",
    "product_id": "p-001",
    "product_name": "Amul Milk",
    "expected_weight": 1.0,
    "actual_weight": 1.01,
    "difference_percent": 1.0,
    "verified": true
  }
}
```

### `weight_mismatch` / `alert_created`
Emitted when weight fails tolerance or an unregistered RFID is scanned.
```json
{
  "type": "alert_created",
  "event_id": "evt-103",
  "timestamp": "2026-12-07T13:15:10Z",
  "cart_id": "01",
  "data": {
    "alert_id": "al-001",
    "alert_type": "weight_mismatch",
    "product_id": "p-001",
    "expected_value": 1.0,
    "actual_value": 1.35,
    "status": "active",
    "message": "Weight mismatch. Verification required."
  }
}
```

### `alert_resolved`
Emitted when `PUT /alerts/{alert_id}` sets status to `resolved` or `dismissed`.

### `cart_updated`
Emitted on any cart mutation (`POST /cart-items`, `PUT /cart-items/{id}`, `DELETE /cart-items/{id}`, scan, verify) so `Customer Trolley` and `Live Store` refresh totals immediately.

### `trolley_status_changed`
Emitted when trolley status changes (`available`, `shopping`, `alert`, `checkout`, `offline`), including MQTT LWT disconnects.

### `checkout_completed`
Emitted when `POST /checkout` or Razorpay payment finalization completes.

### `system_status`
Emitted when MQTT broker connection state changes (`connected` / `offline`).

---

## 4. Client Reconnect & Polling Fallback Strategy

- **Frontend Reconnect**: Exponential backoff (`1s`, `2s`, `4s`, `8s`, max `15s`) on `onclose` / `onerror`.
- **Fallback**: When WebSocket is disconnected, React continues low-frequency REST polling (`5s–10s`); when `/ws` is connected, live cart/guardian updates apply immediately without waiting for poll intervals.
