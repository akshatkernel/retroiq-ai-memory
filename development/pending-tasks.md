# Pending Tasks

## Phase 3 — Architecture and MQTT Contract Documentation
- [ ] Design & document standardized MQTT JSON payloads (`event_id`, `cart_id`, `timestamp`, `action`, `schema_version`) while preserving backwards compatibility with existing payloads.
- [ ] Define QoS levels, Last Will & Testament (`offline` status), duplicate-event deduplication window/storage, and configurable weight verification tolerance rules.
- [ ] Define target WebSocket `/ws` event contract and local vs testing vs production environment configuration strategy.
- [ ] Document safe SQLite -> PostgreSQL/Supabase migration path (schema normalization for booleans, UUIDs, timestamps, `rowid` removal).

## Phase 4 — Backend Improvements
- [ ] Create `.env.example` and separate local/test/prod config handling (do not copy production secrets).
- [ ] Guard Razorpay client initialization when Razorpay keys are absent in local/test mode.
- [ ] Fix `BUG-003` (`cart_items` & `alerts` `NULL` PKs and duplicate rows).
- [ ] Fix `BUG-004` (`unit_weight = None` crash).
- [ ] Fix `BUG-005` (`POST /receive-stock` `updated_at` SQL error).
- [ ] Fix `BUG-006` (`PUT /cart-items/{id}` verification bypass).
- [ ] Fix `BUG-007` (`GET /stock-orders` multi-item duplication).
- [ ] Implement/improve target cart endpoints (`GET /carts`, `GET /carts/{cart_id}`, `POST /carts/{cart_id}/scan`, `POST /carts/{cart_id}/weight`) reusing existing cart/product/alert logic.
- [ ] Sync `backend/database.py` schema safely with `ai_events`, `stock_orders.created_at`, `inventory_movements.notes` (via safe migration).
- [ ] Seed local `smart_retail.db` safely (only after user confirmation / safe local dev setup).

## Phase 5 — MQTT Integration
- [ ] Load `MQTT_BROKER` and `MQTT_PORT` from environment variables.
- [ ] Make FastAPI MQTT connection non-blocking/resilient at startup with automatic reconnect backoff and LWT handling.
- [ ] Implement `event_id` deduplication, QoS 1, product removal handling, unknown RFID handling, and cart online/offline status.

## Phase 6 — Hardware Simulator
- [ ] Build local Python simulator supporting: RFID scan, product removal, weight reading, weight mismatch, unknown RFID, online/offline, repeated `event_id`, network disconnect/reconnect.
- [ ] Document simple run instructions.

## Phase 7 — WebSocket Integration
- [ ] Implement FastAPI `WebSocket /ws` endpoint and connection manager broadcasting live cart, verification, alert, and trolley status updates.

## Phase 8 — Frontend Live Cart Integration
- [ ] Replace hardcoded production `API_BASE` in `src/main.jsx` with `import.meta.env.VITE_API_BASE` (local `.env.local` -> `http://localhost:8000`, keeping production safe).
- [ ] Integrate WebSocket `/ws` in React with automatic reconnect and polling fallback.
- [ ] Display live cart details, weight verification status, alerts, hardware online/offline status, and loading/error states without breaking existing UI.

## Phase 9 — Automated Testing and Bug Fixing
- [ ] Add `pytest` suite covering API endpoints, weight verification, duplicate `event_id`, checkout guards, and hardware simulator integration.
- [ ] Run frontend production build check (`npm run build`) and backend tests; fix all failures.

## Phase 10 — Final Documentation and Handover
- [ ] Update all `retroiq-ai-memory` documents, `testing/test-reports.md`, `hardware/esp8266-integration.md`, and `ai-handover/NEXT-SESSION.md`.
