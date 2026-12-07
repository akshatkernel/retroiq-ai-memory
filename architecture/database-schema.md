# Database Schema

Verified against `C:\Users\Lenovo\retroiq-edge-ai-\backend\database.py`, `backend/main.py`, and read-only inspection of `smart_retail.db` (commit `73d57f0`).

## 1. Engine & Location

- **Local Engine**: SQLite 3 (`PRAGMA foreign_keys = ON` in `backend/database.py`)
- **Path**: `C:\Users\Lenovo\retroiq-edge-ai-\smart_retail.db`
- **Current Row Counts** (all 9 existing tables): `0` rows (clean/empty database as of Phase 1 audit)

## 2. Verified Tables in `smart_retail.db`

1. **`products`**: `id` (TEXT PK), `name`, `category`, `rfid_tag` (UNIQUE, indexed `idx_products_rfid`), `price`, `purchase_price`, `unit_weight` (kg), `current_stock`, `minimum_stock`, `supplier`, `created_at`, `updated_at`.
2. **`trolleys`**: `id` (TEXT PK), `trolley_number` (UNIQUE, e.g. `"Cart 01"`), `status` (`available|shopping|alert|checkout|offline`), `firmware_version`, `created_at`, `updated_at`.
3. **`cart_items`**: `id` (TEXT PK), `trolley_id` (FK -> `trolleys.id` CASCADE, indexed), `product_id` (FK -> `products.id`, indexed), `quantity`, `expected_weight`, `actual_weight`, `verified` (INTEGER 0/1), `added_at`.
4. **`transactions`**: `id` (TEXT PK), `trolley_id` (FK -> `trolleys.id`), `total_amount`, `payment_status`, `created_at`.
5. **`transaction_items`**: `id` (TEXT PK), `transaction_id` (FK -> `transactions.id` CASCADE), `product_id` (FK -> `products.id`), `quantity`, `unit_price`, `total_price`.
6. **`stock_orders`**: `id` (TEXT PK), `supplier`, `order_date`, `expected_date`, `notes`, `status` (`pending|partially_received|received`), `created_at` *(present in `smart_retail.db`, missing in `database.py`)*.
7. **`stock_order_items`**: `id` (TEXT PK), `order_id` (FK -> `stock_orders.id` CASCADE), `product_id` (FK -> `products.id`), `quantity_ordered`, `quantity_received`, `purchase_price`.
8. **`inventory_movements`**: `id` (TEXT PK), `product_id` (FK -> `products.id`, indexed), `type` (`SALE|PURCHASE|ADJUSTMENT|DISCREPANCY`), `quantity`, `reference_id`, `created_at`, `notes` *(present in `smart_retail.db`, missing in `database.py`)*.
9. **`alerts`**: `id` (TEXT PK), `trolley_id` (FK -> `trolleys.id`, indexed), `product_id` (FK -> `products.id`), `type`, `expected_value` (REAL), `actual_value` (REAL), `status` (indexed, default `'active'`), `created_at`, `resolved_at`.
10. **`ai_events`** *(created at startup by `ensure_ai_schema()` in `backend/main.py`)*: `id` (TEXT PK), `event_type`, `session_id` (indexed), `trolley_id`, `zone_id`, `value`, `metadata_json`, `created_at` (indexed).

## 3. Verified Schema Drift & Bugs

1. `database.py` lacks `stock_orders.created_at`, `inventory_movements.notes`, and `ai_events`.
2. `POST /receive-stock` updates `stock_orders.updated_at`, which does not exist in `smart_retail.db` (`BUG-005`).
3. MQTT `weight` / `unregistered_item` and `/verify-cart-item` / `/verify-existing-cart-item` omit `id` on `cart_items` and `alerts` inserts (`BUG-003`).
4. `unregistered_item` alert insert stores string `rfid` in `alerts.actual_value` (`REAL` column) (`BUG-009`).

## 4. Proposed Additive Local Migrations (Phase 4–5)

Without deleting or resetting existing records:
- Add `mqtt_processed_events (event_id TEXT PRIMARY KEY, topic TEXT, cart_id TEXT, processed_at TEXT DEFAULT CURRENT_TIMESTAMP)` for durable duplicate-event protection.
- Safely add `alerts.details TEXT` (or `metadata_json TEXT`) via `PRAGMA table_info(alerts)` check so non-numeric context (like unregistered RFID tags) is stored cleanly without violating `REAL` typing.
- Safely add `trolleys.last_seen_at TEXT` if needed for heartbeat staleness detection.

## 5. Future SQLite -> PostgreSQL / Supabase Migration Strategy (Do Not Execute Now)

1. **Schema Normalization**:
   - Convert `cart_items.verified` (`INTEGER` 0/1) -> `BOOLEAN`.
   - Convert `TEXT` UUIDs -> `UUID` (or keep `TEXT`/`VARCHAR(36)` if preserving existing string IDs).
   - Convert `TEXT` timestamps -> `TIMESTAMPTZ DEFAULT NOW()`.
   - Ensure `alerts.actual_value` is strictly numeric (`DOUBLE PRECISION`) and move RFID strings to `details`/`metadata_json`.
2. **Code Portability**:
   - Remove SQLite-only `rowid` queries in `backend/main.py` (`/verify-cart-item` and `/cart-items` `ORDER BY ci.rowid DESC` -> `ORDER BY ci.added_at DESC`).
   - Abstract DB access behind a connection/driver layer (`sqlite3` vs `psycopg` / SQLAlchemy) controlled by `DATABASE_URL`.
3. **Data Transfer & Verification**:
   - Export SQLite tables in FK order (`products`, `trolleys`, `stock_orders`, `stock_order_items`, `cart_items`, `transactions`, `transaction_items`, `inventory_movements`, `alerts`, `ai_events`).
   - Run row-count and checksum verification before switching `DATABASE_URL`.
