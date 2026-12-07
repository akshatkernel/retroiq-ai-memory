# API Documentation

Verified against `C:\Users\Lenovo\retroiq-edge-ai-\backend\main.py` (commit `73d57f0`).

## System & Diagnostics

| Method | Path | Purpose | Notes |
|---|---|---|---|
| `GET` | `/` | Root status banner | Returns `{"system": "Smart Retail Intelligence", "status": "Edge Server Online"}` |
| `GET` | `/health` | Basic liveness check | Returns `{"status": "healthy"}` |
| `GET` | `/system-status` | Component health | Reports `fastapi`, `mqtt`, `database` (`"connected"` / `"offline"`) |
| `GET` | `/test-sqlite` | SQLite connectivity check | Returns `products_count` |

## Products

| Method | Path | Purpose | Notes |
|---|---|---|---|
| `GET` | `/products` | List all products | Returns `{"count": N, "products": [...]}` |
| `POST` | `/products` | Create product | Generates UUID `id` |
| `PUT` | `/products/{product_id}` | Update product | 404 if missing |
| `DELETE` | `/products/{product_id}` | Delete product | 404 if missing |
| `GET` | `/products/rfid/{rfid_tag}` | Lookup product by RFID | Returns `{"status": "found"|"not_found", ...}` |

## Trolleys & Carts

| Method | Path | Purpose | Notes |
|---|---|---|---|
| `GET` | `/trolleys` | List trolleys | Returns `{"count": N, "trolleys": [...]}` |
| `POST` | `/trolleys` | Create trolley | Generates UUID `id` |
| `PUT` | `/trolleys/{trolley_id}` | Update trolley status | Allowed: `available`, `shopping`, `alert`, `checkout`, `offline` |
| `GET` | `/cart-items` | List all cart items | Joined with product `name`, `price`; ordered by `rowid DESC` |
| `POST` | `/cart-items` | Add cart item | Used by frontend `CustomerTrolley` |
| `PUT` | `/cart-items/{cart_item_id}` | Update cart item quantity | **Bug**: does not update `expected_weight` or reset `verified = 0` |
| `DELETE` | `/cart-items/{cart_item_id}` | Remove cart item | Resets trolley to `available` if cart becomes empty |
| `POST` | `/verify-cart-item` | Verify weight & insert cart item | **Bug**: omits `id` on `cart_items` & `alerts` inserts |
| `POST` | `/verify-existing-cart-item` | Verify weight of existing `cart_items` row | **Bug**: omits `id` on `alerts` mismatch insert |

## Checkout & Razorpay Payments

| Method | Path | Purpose | Notes |
|---|---|---|---|
| `POST` | `/checkout` | Finalize verified paid cart | Creates `transactions`, `transaction_items`, `SALE` `inventory_movements`, deducts stock, clears cart, resets trolley |
| `POST` | `/payment/create-qr` | Create Razorpay UPI QR | Requires non-empty, 100% verified cart |
| `GET` | `/payment/status/{qr_id}` | Poll Razorpay QR payment status | Calls `finalize_captured_payment()` under `threading.Lock` |
| `POST` | `/webhook/razorpay` | Razorpay webhook receiver | Verifies `X-Razorpay-Signature` via `RAZORPAY_WEBHOOK_SECRET` |

## Stock Orders, Movements & Alerts

| Method | Path | Purpose | Notes |
|---|---|---|---|
| `GET` | `/stock-orders` | List stock orders | **Bug**: duplicates orders with multiple items |
| `POST` | `/stock-orders` | Create stock order | Status defaults to `pending` |
| `POST` | `/stock-order-items` | Add item to stock order | Links order & product |
| `POST` | `/receive-stock` | Receive stock quantity | **Bug**: queries non-existent `stock_orders.updated_at` |
| `GET` | `/inventory-movements` | List inventory movements | Optional `?type=` filter |
| `GET` | `/alerts` | List alerts | Optional `?include_resolved=true|false` |
| `PUT` | `/alerts/{alert_id}` | Update alert status | Allowed: `active`, `resolved`, `dismissed` |
| `GET` | `/transactions` | List transactions | Joined with trolley number & item count |

## AI Analytics (`backend/ai_engine.py`)

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/ai/events` | Ingest anonymous edge/zone/queue event into `ai_events` |
| `GET` | `/ai/control-room` | Unified KPIs, top inventory risks, leaks, shopper, queue, and actions |
| `GET` | `/ai/inventory` | 30-day lookback / 7-day forecast inventory intelligence |
| `GET` | `/ai/revenue-leaks` | Stockout lost sales + tied-up slow-moving capital + active alert count |
| `GET` | `/ai/shopper` | Avg basket value/items, top co-purchase pairs, zone dwell |
| `GET` | `/ai/queue` | 2-hour queue load & 15-minute congestion prediction |
| `GET` | `/ai/ask?q=...` | Keyword-routed natural-language Q&A over local store state |
| `GET` | `/ai/what-if/inventory` | Simulate extra stock impact on days-to-stockout |
| `GET` | `/ai/what-if/queue` | Simulate additional checkout counter load |

## Missing Target Endpoints (Planned in Phases 4 & 7)

- `GET /carts`
- `GET /carts/{cart_id}` (e.g., `/carts/01`)
- `POST /carts/{cart_id}/scan` (e.g., `/carts/01/scan`)
- `POST /carts/{cart_id}/weight` (e.g., `/carts/01/weight`)
- `WebSocket /ws`
