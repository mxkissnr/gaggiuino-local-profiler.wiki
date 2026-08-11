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

1. Open Home Assistant → **Settings → Add-ons → Add-on Store**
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

### Example

```yaml
sync_interval: 5
preheat_time: 20
enable_orders: false
```

### ⚠ Configuration change (since v2.32.0) — `machine_host` / `switch_entity` removed

The add-on's Configuration page used to also carry `machine_host` (the default machine's controller URL) and `switch_entity` (its HA power switch). **Both fields are gone from the Configuration tab as of v2.32.0.** If you're upgrading from an older version, your existing values carry over automatically — no action needed, no data loss. But if you (or an automation/script) used to manage those fields directly via Home Assistant's add-on Configuration tab, that no longer has any effect: the default machine's host and switch entity are now configured entirely under **Settings → Machines** inside the app, exactly like every additional machine already was. A one-time in-app banner points existing installs at Settings → Machines if there's an unconfirmed legacy value.

### Multi-machine (v2.0.0+)

Every machine — including the default one — is added and configured from **Settings → Machines** inside the app itself, not the add-on's own Configuration tab. See [Features](Features#multi-machine-v200) and [Compatibility](Compatibility#multi-machine-v200).

## Smart Plug (optional)

When a switch entity is configured for a machine under **Settings → Machines**, a **⏻ power button** appears in the sidebar footer:

- **Green** → machine is on
- **Grey** → machine is off
- Click to toggle the switch via the HA API

The **Live tab** is automatically disabled when the machine is off — no pointless connection attempts.

## Auto-Sync

The add-on checks `sensor.gaggiuino_latest_shot_id` every 30 seconds in the background. When the sensor value rises, a sync is triggered automatically. This requires the [Gaggiuino HA integration](https://github.com/mxkissnr/glp-integration).

Without the integration, shots can still be synced manually via the **↻ Sync** button or on the configured interval.
