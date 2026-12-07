# API Documentation

Verified against `C:\Users\Lenovo\retroiq-edge-ai-\backend\main.py` (commit `73d57f0`).

---

## 1. Verified Existing REST Endpoints (Preserve Backward Compatibility)

### System & Diagnostics
| Method | Path | Purpose | Notes |
|---|---|---|---|
| `GET` | `/` | Root status banner | `{"system": "Smart Retail Intelligence", "status": "Edge Server Online"}` |
| `GET` | `/health` | Basic liveness check | `{"status": "healthy"}` |
| `GET` | `/system-status` | Component health | Reports `fastapi`, `mqtt`, `database` (`"connected"` / `"offline"`) |
| `GET` | `/test-sqlite` | SQLite connectivity check | Returns `products_count` |

### Products
| Method | Path | Purpose | Notes |
|---|---|---|---|
| `GET` | `/products` | List all products | Returns `{"count": N, "products": [...]}` |
| `POST` | `/products` | Create product | Generates UUID `id` |
| `PUT` | `/products/{product_id}` | Update product | 404 if missing |
| `DELETE` | `/products/{product_id}` | Delete product | 404 if missing |
| `GET` | `/products/rfid/{rfid_tag}` | Lookup product by RFID | Returns `{"status": "found"|"not_found", ...}` |

### Trolleys & Cart Items
| Method | Path | Purpose | Notes |
|---|---|---|---|
| `GET` | `/trolleys` | List trolleys | Returns `{"count": N, "trolleys": [...]}` |
| `POST` | `/trolleys` | Create trolley | Generates UUID `id` |
| `PUT` | `/trolleys/{trolley_id}` | Update trolley status | Allowed: `available`, `shopping`, `alert`, `checkout`, `offline` |
| `GET` | `/cart-items` | List all cart items | Joined with product `name`, `price`; ordered by `rowid DESC` |
| `POST` | `/cart-items` | Add cart item | Used by frontend `CustomerTrolley` |
| `PUT` | `/cart-items/{cart_item_id}` | Update quantity | **BUG-006**: must recalculate `expected_weight` and reset `verified=0` |
| `DELETE` | `/cart-items/{cart_item_id}` | Remove cart item | Resets trolley to `available` if cart becomes empty |
| `POST` | `/verify-cart-item` | Verify weight & insert cart item | **BUG-003**: omits `id` on `cart_items` & `alerts` |
| `POST` | `/verify-existing-cart-item` | Verify existing `cart_items` row | **BUG-003**: omits `id` on `alerts` mismatch |

### Checkout & Razorpay Payments
| Method | Path | Purpose | Notes |
|---|---|---|---|
| `POST` | `/checkout` | Finalize verified paid cart | Creates `transactions`, `transaction_items`, `SALE` movements, deducts stock, clears cart, resets trolley |
| `POST` | `/payment/create-qr` | Create Razorpay UPI QR | Requires non-empty, 100% verified cart |
| `GET` | `/payment/status/{qr_id}` | Poll Razorpay QR payment status | Calls `finalize_captured_payment()` under `threading.Lock` |
| `POST` | `/webhook/razorpay` | Razorpay webhook receiver | Verifies `X-Razorpay-Signature` via `RAZORPAY_WEBHOOK_SECRET` |

### Stock Orders, Movements, Alerts & Transactions
| Method | Path | Purpose | Notes |
|---|---|---|---|
| `GET` | `/stock-orders` | List stock orders | **BUG-007**: duplicates orders with multiple items |
| `POST` | `/stock-orders` | Create stock order | Status defaults to `pending` |
| `POST` | `/stock-order-items` | Add item to stock order | Links order & product |
| `POST` | `/receive-stock` | Receive stock quantity | **BUG-005**: references non-existent `stock_orders.updated_at` |
| `GET` | `/inventory-movements` | List inventory movements | Optional `?type=` filter |
| `GET` | `/alerts` | List alerts | Optional `?include_resolved=true|false` |
| `PUT` | `/alerts/{alert_id}` | Update alert status | Allowed: `active`, `resolved`, `dismissed` |
| `GET` | `/transactions` | List transactions | Joined with trolley number & item count |

### AI Analytics (`backend/ai_engine.py`)
`POST /ai/events`, `GET /ai/control-room`, `GET /ai/inventory`, `GET /ai/revenue-leaks`, `GET /ai/shopper`, `GET /ai/queue`, `GET /ai/ask?q=...`, `GET /ai/what-if/inventory`, `GET /ai/what-if/queue`.

---

## 2. Proposed Target Cart Endpoints (Phase 4)

All `/carts*` endpoints reuse the existing `trolleys`, `cart_items`, `products`, and `alerts` tables and share the same core service logic as MQTT handlers. `{cart_id}` accepts either a short code (`"01"` -> `"Cart 01"`), a `trolley_number` (`"Cart 01"`), or a trolley UUID `id`.

### `GET /carts`
Returns all trolleys enriched with item count, total amount, unverified count, and active alert count.
```json
{
  "count": 1,
  "carts": [
    {
      "id": "uuid-trolley-01",
      "cart_id": "01",
      "trolley_number": "Cart 01",
      "status": "shopping",
      "items_count": 2,
      "total_amount": 165.0,
      "all_verified": true,
      "active_alerts": 0
    }
  ]
}
```

### `GET /carts/{cart_id}`
Returns detailed state for one cart (e.g. `GET /carts/01`): trolley metadata, line items, total, verification summary, and active alerts. Returns HTTP `404` if not found.

### `POST /carts/{cart_id}/scan`
HTTP equivalent of `cart/{cart_id}/scan` for testing/fallback without MQTT.
- **Request**:
```json
{
  "rfid": "RFID-MILK-001",
  "action": "add",
  "event_id": "optional-uuid"
}
```
- **Response (`200`)**: `{"status": "added"|"removed"|"unregistered", "cart_id": "01", "cart_item": {...}, "total_amount": 60.0}` (or `404` if trolley not found).

### `POST /carts/{cart_id}/weight`
HTTP equivalent of `cart/{cart_id}/weight`.
- **Request**:
```json
{
  "product_id": "uuid-product",
  "actual_weight": 0.405,
  "quantity": 1,
  "event_id": "optional-uuid"
}
```
- **Response (`200`)**: `{"status": "verified"|"mismatch"|"invalid", "verified": true|false, "expected_weight": 0.4, "actual_weight": 0.405, "difference_percent": 1.25, "tolerance_percent": 5.0}`.

---

## 3. Real-Time WebSocket Endpoint

- `WebSocket /ws` — See [websocket-protocol.md](./websocket-protocol.md) for full event schemas and client behavior.
