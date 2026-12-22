# Hardware Testing Status

| Area | Status | Notes |
|---|---|---|
| NodeMCU ESP8266 physical board | Not yet tested | Hardware integration deferred to physical stage |
| PN532 RFID/NFC reader | Simulated & Verified | Tested end-to-end via `backend/hardware_simulator.py` over Mosquitto |
| 5kg Load Cell + HX711 | Simulated & Verified | Weight verification & mismatch alerts verified via `hardware_simulator.py` |
| TFT Display | Not yet tested | Model/interface not yet confirmed |
| Buzzer | Not yet tested | Deferred to physical hardware stage |
| Local Mosquitto MQTT Broker | Verified | Tested live with FastAPI backend + `hardware_simulator.py` |
