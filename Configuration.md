> **Language:** **English** | [Deutsch](Configuration-de)

# Installation & Configuration

## Prerequisites

- Gaggiuino controller reachable via HTTP from the Home Assistant host
- Gaggiuino HA integration installed (optional — required for auto-sync via `latest_shot_id`)

Verify connectivity from the HA terminal:
```bash
curl http://<gaggiuino-ip>/api/shots/latest
```

## Installation

1. Open Home Assistant → **Settings → Apps → App Store**
2. Click **⋮ → Repositories** and add: `https://github.com/mxkissnr/gaggiuino-local-profiler`
3. Find **Gaggiuino Local Profiler** and click **Install**
4. Configure the options (see below)
5. Click **Start** → **Open Web UI**

## Options

| Option | Description | Default |
|---|---|---|
| `sync_interval` | Auto-sync interval in minutes (1–60) | `5` |
| `preheat_time` | Warmup time in minutes for the preheat timer | `20` |
| `enable_orders` | Enable the Order Management tab | `false` |
| `debug_logging` | Verbose diagnostic logging | `false` |
| `allowed_hosts` | Extra host names the app answers for, separated by commas. Since v3.4.0 the app refuses requests for unknown host names; it always answers for IP addresses, `localhost`, its Home Assistant hostname and local network names such as `.local`, `.lan`, `.home.arpa` or `.fritz.box`. Add your own domain here when you reach the app through a reverse proxy, for example `glp.example.com`. | empty |

> **Before you update to v3.4.0:** if you open GLP under your own domain, for example through a reverse proxy, add that domain to `allowed_hosts` right after updating, otherwise that address stops working. The Home Assistant sidebar, IP addresses and local names keep working without any change.

### Example

```yaml
sync_interval: 5
preheat_time: 20
enable_orders: false
```

### ⚠ Configuration change (since v2.32.0) — `machine_host` / `switch_entity` removed

The app's Configuration page used to also carry `machine_host` (the default machine's controller URL) and `switch_entity` (its HA power switch). **Both fields are gone from the Configuration tab as of v2.32.0.** If you're upgrading from an older version, your existing values carry over automatically — no action needed, no data loss. But if you (or an automation/script) used to manage those fields directly via Home Assistant's app Configuration tab, that no longer has any effect: the default machine's host and switch entity are now configured entirely under **Settings → Machines** inside the app, exactly like every additional machine already was. A one-time in-app banner points existing installs at Settings → Machines if there's an unconfirmed legacy value.

### Multi-machine (v2.0.0+)

Every machine — including the default one — is added and configured from **Settings → Machines** inside the app itself, not the app's own Configuration tab. See [Features](Features#multi-machine-v200) and [Compatibility](Compatibility#multi-machine-v200).

## Smart Plug (optional)

When a switch entity is configured for a machine under **Settings → Machines**, a **⏻ power button** appears in the sidebar footer:

- **Green** → machine is on
- **Grey** → machine is off
- Click to toggle the switch via the HA API

The **Live tab** is automatically disabled when the machine is off — no pointless connection attempts.

## Auto-Sync

The app checks `sensor.gaggiuino_latest_shot_id` every 30 seconds in the background. When the sensor value rises, a sync is triggered automatically. This requires the [Gaggiuino HA integration](https://github.com/mxkissnr/glp-integration).

Without the integration, shots can still be synced manually via the **↻ Sync** button or on the configured interval.
