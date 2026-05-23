> **Language:** **English** | [Deutsch](Data-and-Security-de)

# Data & Security

## Data storage

All persistent data lives in `/data/` inside the add-on container — mapped to HA persistent storage, survives updates and restarts.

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
| `/api/sync` | POST | Trigger manual sync (rate-limited: max once per 30 s) |
| `/api/shots/:id/annotate` | POST | Save annotation for a shot |
| `/api/shots/:id/delete` | POST | Move shot to trash |
| `/api/live/data` | GET | Latest live data (fetch-polling, 1-second interval) |
| `/api/debug/machine` | GET | Raw response from controller `/api/system/status` |

## Security

- The add-on runs behind the **Home Assistant Ingress proxy**, which handles authentication. All API endpoints are only accessible through the HA dashboard — not exposed to the local network directly.
- HA API access is **read-only** via the Supervisor token (`SUPERVISOR_TOKEN`). The only write operation is toggling the configured `switch_entity` when using the smart plug feature.
- All user-supplied inputs (annotations, library entries) are validated server-side with field length limits.
- Shot IDs are validated as integers within the known range before any file operation.

## Sync behavior

The sync is **incremental and one-directional**: the add-on tracks the highest local shot ID and only fetches shots with a higher ID from the machine. Shots deleted locally (and added to the blocklist) are never re-downloaded.
