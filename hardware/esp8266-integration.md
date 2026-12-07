# ESP8266 Integration Guide

> **Status**: Hardware integration is deferred until the local software platform and simulator (Phases 4–9) are verified. No firmware files exist in `C:\Users\Lenovo\retroiq-edge-ai-` yet.

## 1. Firmware Responsibilities (Aligned with Phase 3 MQTT Contract)

1. **Wi-Fi & MQTT Connection**:
   - Connect to local Wi-Fi and MQTT broker (`<EDGE_HOST>:1883`) using unique `client_id` per trolley (e.g., `retroiq-cart-01`).
   - Use exponential reconnect backoff (`1s` -> `30s` max).
2. **Last Will & Testament (LWT)**:
   - Configure LWT before connecting: topic `cart/{cart_id}/status`, `QoS=1`, `retain=true`, payload `{"cart_id": "{cart_id}", "status": "offline", "reason": "lwt_disconnect"}`.
3. **Startup & Periodic Heartbeat**:
   - On connect, publish `{"event_id": "...", "cart_id": "{cart_id}", "status": "available", "firmware_version": "...", "heartbeat": true}` to `cart/{cart_id}/status` (`QoS=1`, `retain=true`).
   - Send periodic heartbeat updates on `cart/{cart_id}/status`.
4. **RFID Scan (PN532)**:
   - Generate unique `event_id` (`"{cart_id}-{boot_id}-{seq}"`), publish `{"event_id": "...", "cart_id": "{cart_id}", "action": "add"|"remove", "rfid": "..."}` to `cart/{cart_id}/scan` (`QoS=1`, `retain=false`).
5. **Load Cell Weight (5kg + HX711)**:
   - Wait for weight stabilization, convert raw ADC reading to **kg**, and publish `{"event_id": "...", "cart_id": "{cart_id}", "product_id": "...", "actual_weight": <kg>, "quantity": <n>}` to `cart/{cart_id}/weight` (`QoS=1`, `retain=false`).
6. **Inbound Backend Subscriptions (`QoS=1`)**:
   - `cart/{cart_id}/product` -> display product name, price, quantity, and expected weight on TFT.
   - `cart/{cart_id}/verification` -> show verified/mismatch state.
   - `cart/{cart_id}/alert` -> activate buzzer and alert banner on TFT.
   - `cart/{cart_id}/status_response` -> confirm status sync.

## 2. Unverified Hardware-Dependent Details

- Exact ESP8266 GPIO pinout (PN532 I2C/SPI, HX711 DT/SCK, TFT SPI/I2C, Buzzer GPIO): `Not yet verified — requires inspection.`
- Exact TFT display model, resolution, and driver library: `Not yet verified — requires inspection.`
- HX711 tare & calibration factor for 5kg load cell: `Not yet verified — requires inspection.`
- RFID/NFC tag UID encoding vs `products.rfid_tag` string mapping: `Not yet verified — requires inspection.`
