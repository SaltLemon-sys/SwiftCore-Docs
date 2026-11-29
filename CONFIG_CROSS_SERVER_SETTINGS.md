# Cross-Server Settings (`config.yml` → `cross_server`)

This page documents the **`cross_server`** section of `plugins/SwiftCore/config.yml` (lines 1097–1151). These settings enable **multi-server mode** (Limbo): global queue, transfers, shared MySQL data, and Redis pub/sub sync.

**File:** `plugins/SwiftCore/config.yml`

**Full setup guide:** [Cross-Server Setup Guide](../CROSS_SERVER_SETUP.md) (Velocity, Redis, MySQL install, per-server examples)

**Reload:** All `cross_server.*` keys are read **once at plugin enable**. Changing them requires a **full server restart** on every backend.

---

## Beta notice

The shipped config includes a warning that cross-server is **beta** and may not be production-ready. Test thoroughly before relying on it for a live network.

---

## Quick reference

| Key | Type | Default | Purpose |
| --- | --- | --- | --- |
| `enabled` | boolean | `false` | `true` = Redis + MySQL + Limbo; `false` = local H2 |
| `server-name` | string | `lobby-1` | **Must match** Velocity `[servers]` key |
| `server-type` | enum | `LOBBY` | `LOBBY`, `ARENA`, `TOURNAMENT`, `EVENT` |
| `redis.*` | section | localhost | Pub/sub, cache, heartbeats |
| `mysql.*` | section | localhost | Shared persistent database |
| `heartbeat.interval` | int (sec) | `5` | Heartbeat publish interval |
| `heartbeat.timeout` | int (sec) | `15` | Server considered offline after this |
| `transfer.*` | section | — | Velocity connect retries + match-arrival timeout |
| `fallback.enabled` | boolean | `true` | Evacuate to lobby on failures |
| `fallback.lobby-priority` | string list | `[]` | Preferred lobby order |
| `global-tab.enabled` | boolean | `true` | Refresh global player cache from Redis |
| `global-tab.update-interval` | int (sec) | `3` | Cache refresh interval |
| `friends.cross-server-messaging` | boolean | `true` | Friend DM across servers |
| `friends.join-notifications` | boolean | `true` | Friend join/leave broadcasts |
| `friends.switch-notifications` | boolean | `true` | Friend server-switch broadcasts |
| `monitoring.enabled` | boolean | `true` | **Cached but unused** — see unwired notes |
| `monitoring.permission` | string | `swiftcore.monitor` | `/swiftcore monitor` permission |

---

## Local vs cross-server mode

```text
cross_server.enabled: false (default)
        │
        └─ H2 database (plugins/SwiftCore/data/)
           Local queue, duels, stats — no Redis

cross_server.enabled: true
        │
        ├─ MySQL replaces H2 for persistence
        ├─ Redis pub/sub + heartbeats
        ├─ Global queue / party / friends / duel requests
        └─ Velocity plugin messaging transfers (bungeecord:main Connect)
```

Every backend in the network needs SwiftCore with **`enabled: true`**, the **same Redis/MySQL**, and the **same `channel-prefix`**.

---

## Default config

```yaml
cross_server:
  enabled: false
  server-name: "lobby-1"
  server-type: LOBBY
  redis:
    host: "localhost"
    port: 6379
    password: ""
    timeout: 3000
    max-pool-size: 16
    channel-prefix: "swiftcore"
  mysql:
    host: "localhost"
    port: 3306
    database: "swiftcore"
    username: "root"
    password: ""
    max-pool-size: 15
    min-idle: 3
  heartbeat:
    interval: 5
    timeout: 15
  transfer:
    host: ""
    port: 25565
    retry-on-failure: true
    retry-delay: 2
    max-retries: 3
    timeout: 10
  match-transfer:
    # Large groups receive additional time for sequential proxy connections.
    arrival-base-timeout-seconds: 10
    arrival-per-player-seconds: 2
    arrival-max-timeout-seconds: 120
  fallback:
    enabled: true
    lobby-priority: []
  global-tab:
    enabled: true
    update-interval: 3
  friends:
    cross-server-messaging: true
    join-notifications: true
    switch-notifications: true
  monitoring:
    enabled: true
    permission: "swiftcore.monitor"
```

---

## `enabled`

**Type:** boolean · **Default:** `false`

Master switch. When `true`:

- `DatabaseManager` initializes **MySQL** using `cross_server.mysql.*`
- `LimboManager` connects Redis, starts heartbeats, global queue, transfers, sync handlers

When `false`, plugin logs `[Limbo] Running in LOCAL mode` and uses embedded **H2**.

---

## `server-name` and `server-type`

### `server-name`

**Must exactly match** the server key in `velocity.toml` `[servers]`. Used for:

- Velocity `Connect` plugin message target
- Redis heartbeat registration
- Match routing and monitoring

### `server-type`

| Type | Role |
| --- | --- |
| `LOBBY` | Hub — queue join, parties, return destination |
| `ARENA` | Duels, FFA, party matches; publishes FFA arena ownership |
| `TOURNAMENT` | Tournament-only backend (`/tournament join` transfer from lobby) |
| `EVENT` | Event-only backend (`/event join` transfer from lobby) |

**Match-only servers** (`ARENA`, `TOURNAMENT`, `EVENT`) skip lobby join logic — players arrive via transfer only.

Each physical backend needs a **unique** `server-name`.

---

## `redis`

| Key | Default | Purpose |
| --- | --- | --- |
| `host` | `localhost` | Redis host |
| `port` | `6379` | Redis port |
| `password` | `""` | Auth password (empty = none) |
| `timeout` | `3000` | Connection timeout (ms) |
| `max-pool-size` | `16` | Jedis pool size |
| `channel-prefix` | `swiftcore` | **Must match on all servers** — namespaces Redis keys/channels |

Channels include: queue matches, party, friends, kit sync, cosmetics, settings, tournament, event, server status, player cache.

Wrong or mismatched `channel-prefix` between servers = **silent desync**.

---

## `mysql`

Shared database for stats, ranked ELO, match history, friends, clans, etc.

| Key | Default | Purpose |
| --- | --- | --- |
| `host` / `port` | `localhost` / `3306` | MySQL server |
| `database` | `swiftcore` | Database name |
| `username` / `password` | `root` / `""` | Credentials |
| `max-pool-size` | `15` | HikariCP max connections |
| `min-idle` | `3` | Minimum idle connections |

Tables are created/migrated automatically on first startup with cross-server enabled.

---

## `heartbeat`

| Key | Default | Purpose |
| --- | --- | --- |
| `interval` | `5` | Seconds between publishing this server's status to Redis |
| `timeout` | `15` | Seconds without heartbeat before a server is **timed out** (offline) |

Used by lobby routing, transfer validation, FFA arena ownership refresh (ARENA servers), and `/swiftcore monitor`.

---

## `transfer`

Transfers use **Velocity backend plugin messaging** (`bungeecord:main` → `Connect` + server name). Requires `bungee-plugin-message-channel = true` in `velocity.toml`.

| Key | Default | Purpose |
| --- | --- | --- |
| `host` | `""` | Published in heartbeats for **monitoring only** — not used for Connect |
| `port` | `25565` | Same — monitoring/debug in Redis |
| `retry-on-failure` | `true` | Retry failed Connect attempts |
| `retry-delay` | `2` | Seconds between retries |
| `max-retries` | `3` | Max attempts before fallback to lobby |
| `timeout` | `10` | Seconds to wait for **all players** to arrive on arena for a cross-server match intent |

Does **not** use Paper's native `/transfer` packet.

---

## `fallback`

| Key | Default | Purpose |
| --- | --- | --- |
| `enabled` | `true` | Allow evacuation to lobby when transfers fail |
| `lobby-priority` | `[]` | Ordered lobby names tried first |

**Lobby selection:**

1. Walk `lobby-priority` — first online, not full, not timed out
2. Else lowest player-count `LOBBY` server in registry

`LobbyFallback.evacuateAllPlayersToLobby()` moves everyone on failed arena shutdowns.

---

## `global-tab`

| Key | Default | Purpose |
| --- | --- | --- |
| `enabled` | `true` | Periodically refresh `GlobalPlayerCache` from Redis |
| `update-interval` | `3` | Seconds between refreshes |

Powers cross-server **tab completion** and global player lookups — not the same as `tab.yml` layout (still per-server).

When `enabled: false`, cache only updates on local join/quit events.

---

## `friends`

| Key | Default | Purpose |
| --- | --- | --- |
| `cross-server-messaging` | `true` | Route `/friend` messages via Redis when target is on another server |
| `join-notifications` | `true` | Notify friends when someone joins **any** network server |
| `switch-notifications` | `true` | Notify when a friend moves between servers |

Disable individually to reduce chat noise on large networks.

---

## `monitoring`

| Key | Default | Purpose |
| --- | --- | --- |
| `enabled` | `true` | **Loaded but not checked** — monitor command always available when cross-server is on |
| `permission` | `swiftcore.monitor` | Permission for `/swiftcore monitor` |

**Command:** `/swiftcore monitor` — shows all registered servers, types, player counts, online/offline status.

---

## What syncs over cross-server

When enabled, Redis/MySQL backs (non-exhaustive):

| System | Mechanism |
| --- | --- |
| Global queue + ranked queue | `GlobalQueueManager` → arena transfer |
| Duel requests | `GlobalDuelRequestManager` |
| Parties | `GlobalPartyManager` + broadcast |
| Friends | MySQL + Redis notifications/messages |
| Tournaments / events | `GlobalTournamentSync`, `GlobalEventSync` |
| Kit / cosmetics / settings | Pub/sub cache invalidation |
| Match history cache | `MatchHistorySync` invalidation |
| FFA arena routing | ARENA servers publish owned FFA arenas |
| Spectate cross-server | `SpectateTransferHandler`, `ActiveMatchRegistry` |

See [Cross-Server Setup Guide](../CROSS_SERVER_SETUP.md) for flow diagrams and Velocity setup.

---

## Per-server checklist

On **each** backend `config.yml`:

1. `cross_server.enabled: true`
2. Unique `server-name` matching Velocity
3. Correct `server-type` for that machine's role
4. Same `redis.host`, `mysql.*`, `channel-prefix` as all other nodes
5. Velocity `bungee-plugin-message-channel = true`
6. Players connect through proxy only

---

## Example: two lobbies + one arena

**lobby-1:**

```yaml
cross_server:
  enabled: true
  server-name: "lobby-1"
  server-type: LOBBY
  fallback:
    lobby-priority:
      - "lobby-1"
      - "lobby-2"
```

**arena-1:**

```yaml
cross_server:
  enabled: true
  server-name: "arena-1"
  server-type: ARENA
```

Redis/MySQL blocks identical on both; only `server-name` and `server-type` differ.

---

## Reload behavior

| Change | Effect |
| --- | --- |
| Any `cross_server.*` | **Restart required** — `LimboConfigLoader.load()` runs at enable only |
| `/swiftcore reload config` | Does **not** reconnect Redis or re-read Limbo config |

Toggling `enabled` also switches database backend (H2 ↔ MySQL) — plan migrations carefully.

---

## Unwired / misleading items

| Item | Status |
| --- | --- |
| `monitoring.enabled` | Cached, never checked — permission gate only |
| `transfer.host` / `port` | Heartbeat metadata only; Connect uses `server-name` |
| Config comment "DONT USE… BETA" | Honest warning in shipped `config.yml` |

---

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| Stuck in LOCAL mode | `enabled: false` or Redis connect failed on startup |
| Transfer does nothing | `server-name` ≠ Velocity key; plugin message channel disabled |
| Queue never matches | Mismatched `channel-prefix`; no ARENA online |
| All lobbies "offline" | Redis down; heartbeat `timeout` too low |
| Friend messages don't cross | `cross-server-messaging: false`; target offline everywhere |
| MySQL errors on enable | Wrong credentials; database not created |
| Monitor shows OFFLINE | Heartbeat interval/timeout; clock skew; Redis issue |
| Match cancelled "not all players arrived" | Increase `transfer.timeout` |

---

## See also

- [Cross-Server Setup Guide](../CROSS_SERVER_SETUP.md) — full install, Velocity, examples, troubleshooting
- [REST API Settings](CONFIG_API_SETTINGS.md) — HTTP API (separate from Limbo; same MySQL when cross-server)
- [Match History Settings](CONFIG_MATCH_HISTORY.md) — cross-server cache invalidation
- [Ranked Settings](CONFIG_RANKED_SETTINGS.md) — global ranked queue
- [Tournament Settings](CONFIG_TOURNAMENT_SETTINGS.md) — `TOURNAMENT` server type
- [Event Settings](CONFIG_EVENT_SETTINGS.md) — `EVENT` server type
- [Core Config Settings](CONFIG_CORE_SETTINGS.md)
