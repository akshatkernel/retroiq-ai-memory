# Database Schema

Verified against `C:\Users\Lenovo\retroiq-edge-ai-\backend\database.py`, `backend/main.py`, and read-only inspection of `smart_retail.db`.

## Engine & Location

- **Local Engine**: SQLite 3 (`PRAGMA foreign_keys = ON` in `backend/database.py`)
- **Path**: `C:\Users\Lenovo\retroiq-edge-ai-\smart_retail.db`
- **Current Row Counts** (all 9 existing tables): `0` rows (clean/empty database as of Phase 1 audit)

## Tables in `smart_retail.db`

### 1. `products`
- `id` (`TEXT PRIMARY KEY`)
- `name` (`TEXT NOT NULL`)
- `category` (`TEXT`)
- `rfid_tag` (`TEXT UNIQUE`) — indexed (`idx_products_rfid`)
- `price` (`REAL NOT NULL DEFAULT 0`)
- `purchase_price` (`REAL DEFAULT 0`)
- `unit_weight` (`REAL`) — expected unit weight in kg
- `current_stock` (`INTEGER NOT NULL DEFAULT 0`)
- `minimum_stock` (`INTEGER NOT NULL DEFAULT 0`)
- `supplier` (`TEXT`)
- `created_at` (`TEXT DEFAULT CURRENT_TIMESTAMP`)
- `updated_at` (`TEXT DEFAULT CURRENT_TIMESTAMP`)

### 2. `trolleys`
- `id` (`TEXT PRIMARY KEY`)
- `trolley_number` (`TEXT UNIQUE NOT NULL`) — e.g., `"Cart 01"`
- `status` (`TEXT NOT NULL DEFAULT 'available'`) — `CHECK (status IN ('available', 'shopping', 'alert', 'checkout', 'offline'))`
- `firmware_version` (`TEXT`)
- `created_at` (`TEXT DEFAULT CURRENT_TIMESTAMP`)
- `updated_at` (`TEXT DEFAULT CURRENT_TIMESTAMP`)

### 3. `cart_items`
- `id` (`TEXT PRIMARY KEY`)
- `trolley_id` (`TEXT NOT NULL`, FK -> `trolleys(id) ON DELETE CASCADE`) — indexed (`idx_cart_trolley`)
- `product_id` (`TEXT NOT NULL`, FK -> `products(id)`) — indexed (`idx_cart_product`)
- `quantity` (`INTEGER NOT NULL DEFAULT 1`)
- `expected_weight` (`REAL`)
- `actual_weight` (`REAL`)
- `verified` (`INTEGER NOT NULL DEFAULT 0`)
- `added_at` (`TEXT DEFAULT CURRENT_TIMESTAMP`)

### 4. `transactions`
- `id` (`TEXT PRIMARY KEY`)
- `trolley_id` (`TEXT NOT NULL`, FK -> `trolleys(id)`)
- `total_amount` (`REAL NOT NULL DEFAULT 0`)
- `payment_status` (`TEXT`)
- `created_at` (`TEXT DEFAULT CURRENT_TIMESTAMP`)

### 5. `transaction_items`
- `id` (`TEXT PRIMARY KEY`)
- `transaction_id` (`TEXT NOT NULL`, FK -> `transactions(id) ON DELETE CASCADE`)
- `product_id` (`TEXT NOT NULL`, FK -> `products(id)`)
- `quantity` (`INTEGER NOT NULL DEFAULT 1`)
- `unit_price` (`REAL NOT NULL DEFAULT 0`)
- `total_price` (`REAL NOT NULL DEFAULT 0`)

### 6. `stock_orders`
- `id` (`TEXT PRIMARY KEY`)
- `supplier` (`TEXT`)
- `order_date` (`TEXT`)
- `expected_date` (`TEXT`)
- `notes` (`TEXT`)
- `status` (`TEXT NOT NULL DEFAULT 'pending'`) — `CHECK (status IN ('pending', 'partially_received', 'received'))`
- `created_at` (`TEXT DEFAULT CURRENT_TIMESTAMP`) — **Present in `smart_retail.db`**, missing in `database.py` DDL.

### 7. `stock_order_items`
- `id` (`TEXT PRIMARY KEY`)
- `order_id` (`TEXT NOT NULL`, FK -> `stock_orders(id) ON DELETE CASCADE`)
- `product_id` (`TEXT NOT NULL`, FK -> `products(id)`)
- `quantity_ordered` (`INTEGER NOT NULL DEFAULT 0`)
- `quantity_received` (`INTEGER NOT NULL DEFAULT 0`)
- `purchase_price` (`REAL DEFAULT 0`)

### 8. `inventory_movements`
- `id` (`TEXT PRIMARY KEY`)
- `product_id` (`TEXT NOT NULL`, FK -> `products(id)`) — indexed (`idx_inventory_product`)
- `type` (`TEXT NOT NULL`) — `CHECK (type IN ('SALE', 'PURCHASE', 'ADJUSTMENT', 'DISCREPANCY'))`
- `quantity` (`INTEGER NOT NULL`)
- `reference_id` (`TEXT`)
- `created_at` (`TEXT DEFAULT CURRENT_TIMESTAMP`)
- `notes` (`TEXT`) — **Present in `smart_retail.db`**, missing in `database.py` DDL.

### 9. `alerts`
- `id` (`TEXT PRIMARY KEY`)
- `trolley_id` (`TEXT`, FK -> `trolleys(id)`) — indexed (`idx_alerts_trolley`)
- `product_id` (`TEXT`, FK -> `products(id)`)
- `type` (`TEXT`)
- `expected_value` (`REAL`)
- `actual_value` (`REAL`)
- `status` (`TEXT NOT NULL DEFAULT 'active'`) — indexed (`idx_alerts_status`)
- `created_at` (`TEXT DEFAULT CURRENT_TIMESTAMP`)
- `resolved_at` (`TEXT`)

### 10. `ai_events` (Created at startup by `ensure_ai_schema()` in `backend/main.py`)
Note: Not yet present in `smart_retail.db` until `backend/main.py` is started against it, and missing from `database.py`.
- `id` (`TEXT PRIMARY KEY`)
- `event_type` (`TEXT NOT NULL`)
- `session_id` (`TEXT`) — indexed (`idx_ai_events_session`)
- `trolley_id` (`TEXT`)
- `zone_id` (`TEXT`)
- `value` (`REAL`)
- `metadata_json` (`TEXT`)
- `created_at` (`TEXT DEFAULT CURRENT_TIMESTAMP`) — indexed (`idx_ai_events_type_time`)

## Schema Drift & Integrity Issues Found

1. `database.py` does not include `stock_orders.created_at`, `inventory_movements.notes`, or `ai_events`.
2. `backend/main.py` `POST /receive-stock` attempts `UPDATE stock_orders SET status=?, updated_at=CURRENT_TIMESTAMP`, which fails because `stock_orders` has no `updated_at` column.
3. Several `INSERT` statements into `cart_items` and `alerts` omit `id`, creating `NULL` primary key rows in SQLite.
4. `unregistered_item` alert insert passes RFID string into `alerts.actual_value` (`REAL` column).
5. **Future PostgreSQL / Supabase Migration Note**: `INTEGER` booleans (`verified`), `TEXT` timestamps, and SQLite-specific `rowid` queries (used in `/verify-cart-item` and `/cart-items`) will need explicit migration/standardization before moving to PostgreSQL.
