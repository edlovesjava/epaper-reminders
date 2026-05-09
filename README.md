# epaper-reminders

A pocket-glance reminder display: a battery-friendly ESP32 (CrowPanel) e-paper that pulls reminders from a small self-hosted server.

## Architecture

Three actors, four channels (full diagram in [architecture.html](.superpowers/brainstorm/2271-1778121886/content/architecture.html)):

- **iPhone** — Safari web UI to add/edit reminders; generic BLE app to provision WiFi creds + bearer token; optional Personal Hotspot fallback.
- **ESP32 (CrowPanel)** — deep sleep, wakes on button or RTC; pulls expanded reminder instances over HTTPS; queues Done/Snooze actions in NVS.
- **Server (Pi/laptop)** — FastAPI + SQLite; stores RRULE-based reminders, expands recurrences into instances, serves the web UI and JSON API.

Channels:

1. **BLE GATT** — iPhone ↔ ESP32, provisioning only (SSID, password, server URL, token).
2. **HTTPS/JSON** — ESP32 ↔ Server: `GET /api/v1/reminders?since=<etag>`, `POST /api/v1/actions`, `Authorization: Bearer …`.
3. **HTTP(S)** — iPhone Safari ↔ Server, web UI for human-friendly reminder editing.
4. **Hotspot fallback** — when away from home WiFi, ESP32 falls back to iPhone Personal Hotspot.

## Display layout

Real screen: 250 × 122 px landscape, B/W. Mockup options A–D in [layout.html](.superpowers/brainstorm/2271-1778121886/content/layout.html); current direction is **C — Hybrid**: emphasized "Next" item plus 3 smaller follow-ups.

## Status

Design phase. Brainstorm artifacts live under [.superpowers/brainstorm/](.superpowers/brainstorm/). No implementation yet.
