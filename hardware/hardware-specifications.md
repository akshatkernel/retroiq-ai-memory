# Hardware Specifications

Hardware will be physically wired and integrated later by another engineer. Current software development targets a local hardware simulator matching these known specifications.

## Known Hardware Components

| Component | Specification / Model | Integration Role | Status |
|---|---|---|---|
| Microcontroller | NodeMCU ESP8266 | Wi-Fi + MQTT edge node on smart trolley | Not yet connected |
| RFID / NFC Reader | PN532 | Reads product RFID/NFC tags (`cart/{id}/scan`) | Not yet connected |
| Load Cell | 5kg load cell | Measures physical weight placed in trolley | Not yet connected |
| Load Cell Amplifier | HX711 | Reads 5kg load cell ADC values for ESP8266 | Not yet connected |
| Display | TFT display | Shows scanned item, total, verification & alert state | Exact model/interface: `Not yet verified — requires inspection.` |
| Audible Alert | Buzzer | Sounds alert on weight mismatch or unknown RFID | Exact pin/driver circuit: `Not yet verified — requires inspection.` |
| Tags | RFID / NFC tags | Mapped to `products.rfid_tag` in database | Tag UID format: `Not yet verified — requires inspection.` |

## Power, Enclosure & Pinout

`Not yet verified — requires inspection.`
