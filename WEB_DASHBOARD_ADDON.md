# SwiftCore Web Dashboard Addon

The Web Dashboard addon is a standalone jar that runs beside SwiftCore and opens a realtime admin panel in a browser.

## Install

1. Build the addon:
   ```bash
   cd addons/swiftcore-web-dashboard
   mvn package
   ```
2. Copy `target/SwiftCoreWebDashboard-1.0.0.jar` to your server `plugins` folder.
3. Start the server once so `plugins/SwiftCoreWebDashboard/config.yml` is created.
4. Change `auth.admin-token` from `change-me` to a private token.
5. Restart or run `/webdashboard reload`.
6. Open the URL from `server.public-url`, by default `http://localhost:8086`.

## Main Config

```yaml
server:
  enabled: true
  host: "0.0.0.0"
  port: 8086
  public-url: "http://localhost:8086"
  realtime-interval-ticks: 20

auth:
  enabled: true
  admin-token: "change-me"
  session-timeout-minutes: 720

cors:
  allowed-origins:
    - "*"

security:
  ip-allowlist: []
  audit-log: true
```

## Dashboard Pages

- **Overview**: online players, TPS, memory chart, match count, queue health, FFA count, party count, and recent joins/quits.
- **Players**: online player list with ping, world, queue/match state, message action, and queue removal action.
- **Queues**: unranked, ranked, and fighting counts by kit.
- **Matches**: active duel/party match summary when SwiftCore exposes enough data.
- **FFA, Parties, Tournaments, Events**: live section summaries.
- **Kits and Arenas**: read-only lists.
- **Console/Tools**: broadcast, console command, and `/swiftcore reload` controls.

## Security Notes

- Always change `auth.admin-token` before using the panel.
- Use a firewall, reverse proxy auth, or `security.ip-allowlist` when exposing the panel outside localhost.
- Admin actions are written to `plugins/SwiftCoreWebDashboard/logs/audit.log`.
- Control actions are dispatched on the Bukkit main thread.

## Commands

- `/webdashboard status` shows server and SwiftCore connection status.
- `/webdashboard url` shows the configured dashboard URL.
- `/webdashboard token` shows the configured admin token.
- `/webdashboard reload` reloads config and restarts the embedded web server.
