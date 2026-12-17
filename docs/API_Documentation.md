# SENTINEL REST JSON API Documentation

All endpoints are hosted locally on the ESP32-S3 SoftAP (`SENTINEL_WiFi`) at `http://192.168.4.1`.

| Endpoint | Purpose | Verification Result |
|---|---|---|
| `/api/status` | Returns lock, alarm, time sync & active mode state | TC-01: Sync < 800 ms — PASS |
| `/api/log` | Returns timestamped 25-entry RAM event log | TC-02: Logged — PASS |
| `/api/time` | Syncs ESP32 clock with browser timestamp | Verified |
| `/api/unlock` | Triggers remote web unlock with 5.0 s auto re-lock | TC-03: Opens & re-locks — PASS |
| `/api/mode?v=...` | Sets alarm mode (`PHYSICAL`, `SILENT`, or `BOTH`) | TC-04: Switches cleanly — PASS |
| `/api/silence` | Clears active intrusion alarm | TC-05: Silenced — PASS |
| `/api/testalarm` | Triggers a test intrusion alert | TC-06: Alert verified — PASS |
| `/api/order` | Creates a new Meezan Bank QR order | TC-07: PASS |
| `/api/orderstatus` | Polls payment confirmation status | Verified |
| `/api/orders` | Lists pending and paid owner orders | TC-08: PASS |
| `/api/confirm` | Confirms pending QR payment using Admin PIN | TC-09: Confirmed — PASS |
| `/api/book` | Creates an installation slot booking | TC-10: PASS |
| `/api/bookings` | Lists confirmed installation bookings | TC-11: PASS |
