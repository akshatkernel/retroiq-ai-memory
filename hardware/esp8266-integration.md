# ESP8266 Integration Guide

> Status: Hardware integration is deferred until the local software platform and simulator (Phases 3–9) are verified. No firmware files exist in `C:\Users\Lenovo\retroiq-edge-ai-` yet.

## Expected Firmware Responsibilities (Based on Target Architecture)

1. Connect to store Wi-Fi and local MQTT broker (`<EDGE_HOST>:1883`) with a unique `client_id` per cart (e.g., `retroiq-cart-01`).
2. Configure MQTT Last Will & Testament (LWT) on `cart/{cart_id}/status` with payload `{"status": "offline", ...}` so unexpected disconnects mark the trolley offline.
3. On connect, publish online status (`available` / `shopping`) to `cart/{cart_id}/status`.
4. Read PN532 RFID/NFC tag -> generate unique `event_id` -> publish to `cart/{cart_id}/scan` (QoS 1).
5. Sample HX711 + 5kg load cell after item placement/stabilization -> publish reading with `event_id` to `cart/{cart_id}/weight` (QoS 1).
6. Subscribe to backend responses:
   - `cart/{cart_id}/product` -> render product name, price, and cart total on TFT display.
   - `cart/{cart_id}/verification` -> display verified/mismatch state.
   - `cart/{cart_id}/alert` -> trigger buzzer and alert UI on TFT display.
   - `cart/{cart_id}/status_response` -> confirm status synchronization.

## Firmware Pinout & Calibration Constants

`Not yet verified — requires inspection.`
