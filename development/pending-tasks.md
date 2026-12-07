# Pending Tasks

## Phase 4 — Backend Improvements
- [ ] Create `backend/.env.example` and separate local/test/prod config handling (do not copy production secrets).
- [ ] Guard Razorpay client initialization when Razorpay keys are absent in local/test mode (`BUG-008`).
- [ ] Fix `BUG-003` (`cart_items` & `alerts` `NULL` PKs and duplicate rows).
- [ ] Fix `BUG-004` (`unit_weight = None` crash).
- [ ] Fix `BUG-005` (`POST /receive-stock` `updated_at` SQL error).
- [ ] Fix `BUG-006` (`PUT /cart-items/{id}` verification bypass).
- [ ] Fix `BUG-007` (`GET /stock-orders` multi-item duplication).
- [ ] Fix `BUG-009` (`unregistered_item` alert storing string `rfid` into `REAL` `actual_value`).
- [ ] Implement target cart endpoints (`GET /carts`, `GET /carts/{cart_id}`, `POST /carts/{cart_id}/scan`, `POST /carts/{cart_id}/weight`) reusing existing cart/product/alert logic.
- [ ] Sync `backend/database.py` schema safely with `ai_events`, `stock_orders.created_at`, `inventory_movements.notes`, `mqtt_processed_events`, and `alerts.details` (via safe migration).
- [ ] Seed local `smart_retail.db` safely for local testing (with user confirmation if needed).

## Phase 5 — MQTT Integration
- [ ] Load `MQTT_BROKER`, `MQTT_PORT`, `MQTT_ENABLED`, `WEIGHT_TOLERANCE_PERCENT`, `WEIGHT_MIN_TOLERANCE_KG` from environment variables.
- [ ] Make FastAPI MQTT connection non-blocking/resilient at startup (`BUG-002`) with automatic reconnect backoff.
- [ ] Implement `event_id` deduplication (`mqtt_processed_events`), QoS 1, `action: "add"|"remove"`, unknown RFID handling, LWT `offline`, and heartbeat updates.

## Phase 6 — Hardware Simulator
- [ ] Build local Python simulator supporting: RFID scan, product removal, weight reading, weight mismatch, unknown RFID, online/offline (LWT), repeated `event_id`, network disconnect/reconnect.
- [ ] Document simple run instructions.

## Phase 7 — WebSocket Integration
- [ ] Implement FastAPI `WebSocket /ws` endpoint and connection manager broadcasting live cart, verification, alert, and trolley status updates per `architecture/websocket-protocol.md`.

## Phase 8 — Frontend Live Cart Integration
- [ ] Replace hardcoded production `API_BASE` in `src/main.jsx` with `import.meta.env.VITE_API_BASE` (`BUG-001`) and `.env.local` -> `http://localhost:8000`.
- [ ] Integrate WebSocket `/ws` in React with automatic reconnect and polling fallback.
- [ ] Display live cart details, weight verification status, alerts, hardware online/offline status, and loading/error states without breaking existing UI.

## Phase 9 — Automated Testing and Bug Fixing
- [ ] Add `pytest` suite covering API endpoints, weight verification, duplicate `event_id`, checkout guards, and hardware simulator integration.
- [ ] Run frontend production build check (`npm run build`) and backend tests; fix all failures.

## Phase 10 — Final Documentation and Handover
- [ ] Update all `retroiq-ai-memory` documents, `testing/test-reports.md`, `hardware/esp8266-integration.md`, and `ai-handover/NEXT-SESSION.md`.
