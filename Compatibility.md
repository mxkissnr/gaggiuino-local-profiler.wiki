> **Language:** **English** | [Deutsch](Compatibility-de)

# Compatibility

## Multi-machine (v2.0.0+)

GLP can manage more than one machine from a single add-on instance — **Settings → Machines**. Each machine has a **type**: `gaggiuino` (full support, see below) or `gaggimate` (**experimental**, see below). The first machine (seeded from the add-on's legacy `machine_host` option) is always Gaggiuino and always the default machine — existing single-machine installs upgrade automatically, no manual steps.

> **Since v2.14.0, documented explicitly:** `type` selects the **firmware adapter** GLP talks to, not the physical machine brand. There is no Gaggia-specific (or any other brand-specific) logic anywhere in GLP — any single-boiler machine running a Gaggiuino or GaggiMate controller board (Gaggia Classic, Rancilio Silvia, Lelit, and others) works identically once you pick the matching `type`.

| | Gaggiuino | GaggiMate |
|---|---|---|
| Live status | ✅ | ✅ |
| Shot history sync | ✅ | ✅ |
| Profile read | ✅ | ✅ |
| Profile create/edit | ✅ | ✅ (since v3.0.0 — Standard + Pro profiles, saved straight to the machine) |
| Start/stop brew from GLP | ✅ (physical switch detection only — GLP never sends a start command) | ❌ (GaggiMate's own API has no brew start/stop at all, for any client) |
| Verified against real hardware | ✅ | ❌ **not yet** — built from GaggiMate's published protocol spec only |
| Settings/control API proxy (v2.24.0+, backend only, no GLP UI yet) | ✅ | ❌ (501) |
| MQTT live-data transport (v2.27.0, alternative to WebSocket, default machine only) | ✅ | ❌ |

*Shot history sync for non-default machines only actually worked starting in v2.2.0 — earlier v2.0.0/v2.1.0 installs could add and test-connect a second machine, but its shots were never actually pulled in.*

## Software (Gaggiuino firmware)

GLP requires the **Gaggiuino web interface firmware** (GCP — Gaggiuino Control Panel) which exposes an HTTP REST API. The legacy serial/USB-only firmware is not supported.

### Required API endpoints

| Endpoint | Purpose |
|---|---|
| `GET /api/shots` / `GET /api/shots/latest` | Shot archive sync |
| `GET /api/system/status` | Live mode (brew state, pressure, temp, weight) |
| `GET /api/system/info` | Firmware version display (optional, silently ignored if absent) |

### Brew state detection

The add-on supports multiple field names across firmware versions:

| Field | Firmware variant |
|---|---|
| `brewSwitchState` | Current GCP builds |
| `brewActive` | Some older builds |
| `isBrewing` | Alternative naming |

If none of these fields are present in `/api/system/status`, live mode brew detection will not work.

> **Tested with:** Gaggiuino GCP firmware (ESP32-based). Older builds that expose the same API surface should work. If an endpoint is missing, GLP degrades gracefully — live mode or version display may be unavailable.

## Software (GaggiMate firmware) — experimental

GLP's [GaggiMate](https://github.com/jniebuhr/gaggimate) adapter is a from-scratch client written against GaggiMate's own published JSON WebSocket protocol (`ws://<host>/ws`) and its `.slog`/`index.bin` shot-history file formats — no code or assets from the GaggiMate repository are vendored into GLP. **No GaggiMate hardware was available during development**, so treat this as experimental until you've confirmed it against your own device (or GaggiMate's own official desktop simulator — see `sim/README.md` in the [jniebuhr/gaggimate](https://github.com/jniebuhr/gaggimate) repository for how to build and run it). Anywhere GLP shows a GaggiMate machine in the UI, it's labeled "experimental" for this reason.

## Hardware (espresso machine)

GLP communicates only with the Gaggiuino or GaggiMate controller — not with the machine hardware directly. It works with any Gaggiuino- or GaggiMate-modded machine.

**Tested and confirmed working (Gaggiuino):**
- Gaggia Classic (pre-2015)
- Gaggia Classic Pro / Evo

Other Gaggia models with a Gaggiuino installation should work but have not been explicitly tested. GaggiMate-modded machines have not been tested against real hardware at all yet (see above). Community reports welcome — open an [issue](https://github.com/mxkissnr/gaggiuino-local-profiler/issues) if you have confirmed compatibility with another model or a working GaggiMate setup.
