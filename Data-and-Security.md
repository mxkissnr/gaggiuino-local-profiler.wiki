> **Language:** **English** | [Deutsch](Data-and-Security-de)

# Data & Security

## Data storage

All persistent data lives in `/data/` inside the app container — mapped to HA persistent storage, survives updates and restarts.

| File | Contents |
|---|---|
| `/data/shots.json` | Machine data for all synced shots |
| `/data/annotations.json` | Notes and ratings (separate file, sync-safe) |
| `/data/coffee_library.json` | Bean and grinder library |
| `/data/trash.json` | Trashed shots (auto-purged after 30 days) |
| `/data/blocklist.json` | Shot IDs that should never be re-synced |

## API endpoints (internal)

| Endpoint | Method | Description |
|---|---|---|
| `/shots.json` | GET | All shots with annotations |
| `/api/status` | GET | Sync status, shot count, HA connection, GLP version |
| `/api/token` | GET | Returns the API token (rate-limited, see below) |
| `/api/sync` | POST | Trigger manual sync (rate-limited: max once per 30 s) |
| `/api/shots/:id/annotate` | POST | Save annotation for a shot |
| `/api/shots/:id/delete` | POST | Move shot to trash |
| `/api/live/data` | GET | Latest live data (fetch-polling, 1-second interval) |
| `/api/debug/machine` | GET | Raw response from controller `/api/system/status` |

## Security

### API token

Port 8099 is protected by an automatically generated API token:

- On first start the app generates a random 64-character token using Go's `crypto/rand` (OS-level CSPRNG) and stores it in `/data/api_token.txt`.
- `GET /api/token` returns the token to **any caller that can reach port 8099**, rate-limited to 10 requests/minute per source address.
- All other `/api/*` and `/shots.json` requests must include the `X-GLP-Token: <token>` header.
- Requests via **HA Ingress** bypass the token check — they are already authenticated by HA.
- The browser UI, HA integration, installable PWA, and Order Card (direct-URL mode) pick up the token automatically on load; the token is never cached in browser storage — each load fetches a fresh one.
- To rotate the token: delete `/data/api_token.txt` and restart the app.

**Trust model:** the API token grants full API access, including `/api/restore`, which wipes and replaces the entire database. Since v2.19.2, `/api/token` serves that token to anyone who can reach port 8099 — reachability of the port is therefore the actual security boundary, not the token check itself, within your LAN. This is a deliberate trade-off for a home network: the installable PWA and the Order Card's direct-URL mode have no other way to obtain a token (no token input field, and no client-side cache since v2.19.1), so restricting the endpoint to HA-Supervisor-internal callers (as an earlier version did) broke both of them outright once the cached token was removed. Treat exposure of port 8099 the way you'd treat exposure of the database itself, and never forward it beyond your local network.

### Other

- **Host-name check (since v3.4.0):** the app refuses requests for unknown host names (DNS-rebinding protection). IP addresses, `localhost`, the Home Assistant hostname and local names (`.local`, `.lan`, `.home.arpa`, `.fritz.box`) are always accepted; add your own domain to the `allowed_hosts` option, see [Installation & Configuration](Configuration).
- The MQTT broker password is never sent to the browser.
- HA API access is **read-only** via the Supervisor token (`SUPERVISOR_TOKEN`). The only write operation is toggling the configured `switch_entity` when using the smart plug feature.
- All user-supplied inputs (annotations, library entries) are validated server-side with field length limits.
- Shot IDs are validated as integers within the known range before any file operation.

## Sync behavior

The sync is **incremental and one-directional**: the app tracks the highest local shot ID and only fetches shots with a higher ID from the machine. Shots deleted locally (and added to the blocklist) are never re-downloaded.
