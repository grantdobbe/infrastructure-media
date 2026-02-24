# Plex Media Server

Primary media streaming and library management.

## Hardware & Environment
- **Host:** HPE ProLiant ML110 (TrueNAS SCALE)
- **Configuration Root:** `/mnt/warehouse/app-configs/plex/`

## Deployment & Management
- **Komodo/Periphery:** Deployed via Komodo to the TrueNAS periphery agent.

## Service Catalog
- **[Plex](plex.yml):** Media server with library management.
- **[Jellyfin](jellyfin.yml):** FOSS media server alternative.
- **[Watchstate](watchstate.yml):** Syncing watch history between media servers.
