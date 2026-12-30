# Bambuddy for umbrelOS

An Umbrel community app store with one app: [Bambuddy](https://github.com/maziggy/bambuddy), a self-hosted control center for Bambu Lab printers. The Bambu Studio and OrcaSlicer add-ons are included.

Requires an x86-64 Umbrel. Upstream does not publish the slicers for ARM; on a Raspberry Pi, fork this repo and remove the `bambu-studio` and `orca` services.

## Install

1. In umbrelOS, open **App Store → ⋯ → Community App Stores** and add `https://github.com/dz0ny/umbrel-bambuddy`.
2. Install **Bambuddy** and open it (`http://umbrel.local:8427`).
3. Turn on authentication during setup. See [Security](#security).
4. On the printer, enable **LAN Only Mode**, then **Developer Mode**, and note the access code. This turns off Bambu's cloud features.
5. Add the printer in Bambuddy.

## Slice in the browser

Turn on **Use Slicer API** in **Settings → Slicer** and pick Bambu Studio or OrcaSlicer. Leave the sidecar URL empty.

## Security

Bambuddy uses host networking for printer discovery, so it is not behind the Umbrel login. Until you turn on its own authentication, anyone on your network can control your printers. Do not port-forward it.

The slicers have no login and only listen on `127.0.0.1`.

## Ports

| Port | Use |
| --- | --- |
| 8427 | Web app |
| 38427, 38428 | Bambu Studio and OrcaSlicer, local only |
| 322, 990, 2024-2026, 3000, 3002, 6000, 8883, 50000-50100 | Virtual printers, only if you enable them. They can clash with other apps. |

## Data

Everything is in the app's `data/` folder and is included in Umbrel backups, except logs.

## Update

Change the three image tags and digests in `docker-compose.yml` and `version` in `umbrel-app.yml`, then push.
