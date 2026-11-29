# REST API Settings (`config.yml` → `api`)

This page documents the **`api`** section of `plugins/SwiftCore/config.yml` (lines 1061–1066) and the **HTTP REST API** it enables — player lookup, leaderboards, match history, ELO history, and server info.

**File:** `plugins/SwiftCore/config.yml`

**Base URL:** `http://<server-host>:<port>/api/...` (default port `8080`)

**Auth header:** `X-API-Key: <your-key>`

**Methods:** `GET` only (+ `OPTIONS` for CORS preflight)

**Reload:** API settings are read **once at plugin enable**. Changing `api.*` requires a **server restart** (no hot reload).

---

## Quick reference

| Key | Type | Default | Purpose |
| --- | --- | --- | --- |
| `enabled` | boolean | `false` | Start embedded HTTP server on enable |
| `port` | int | `8080` | Listen port |
| `api-key` | string | `change-me-to-a-secure-key` | Required header value; default blocks startup |
| `rate-limit` | int | `60` | Max requests **per IP per 60 seconds** |
| `cors-origin` | string | `"*"` | `Access-Control-Allow-Origin` header |

---

## Default config

```yaml
api:
  enabled: false
  port: 8080
  api-key: "change-me-to-a-secure-key"
  rate-limit: 60
  cors-origin: "*"
```

**Example — enable for a local stats website:**

```yaml
api:
  enabled: true
  port: 8080
  api-key: "a-long-random-secret-here"
  rate-limit: 120
  cors-origin: "https://stats.myserver.net"
```

---

## Startup requirements

```text
api.enabled: true
        │
        ├─ api-key empty OR still "change-me-to-a-secure-key" → API refuses to start (warning in console)
        │
        └─ Valid key → HttpServer binds to api.port, logs "[API] REST API started on port ..."
```

Bind address is **all interfaces** (`InetSocketAddress(port)` with no host = `0.0.0.0`). Restrict access with firewall or reverse proxy.

---

## Authentication and limits

### `X-API-Key`

Every `GET` request must include:

```http
X-API-Key: your-secret-key
```

Missing or wrong key → `401` JSON:

```json
{ "error": true, "code": 401, "message": "Unauthorized" }
```

### `rate-limit`

Per **client IP**, rolling **60-second** window. Exceeding the limit → `429`:

```json
{ "error": true, "code": 429, "message": "Rate limit exceeded" }
```

### `cors-origin`

Sent on all responses. Browser apps on another origin need this (and preflight `OPTIONS` is supported).

---

## Error format

Failed routes return JSON with:

| Field | Meaning |
| --- | --- |
| `error` | `true` |
| `code` | HTTP status (400, 401, 404, 429, 500, …) |
| `message` | Human-readable reason |

Successful responses omit `error` (plain JSON objects/arrays).

---

## Player identifier

Endpoints under `/api/player/{identifier}/...` accept:

- **UUID** string (`550e8400-e29b-41d4-a716-446655440000`)
- **Username** (online, Bukkit cache, database name lookup, or scan of `player_stats`)

Unknown player → `404 Player not found`.

---

## Endpoints

### `GET /api/server/info`

No query parameters.

**Returns:**

| Field | Type | Description |
| --- | --- | --- |
| `online_players` | int | Current online count |
| `max_players` | int | Server max players |
| `kits` | string[] | All registered kit names |

---

### `GET /api/player/{identifier}`

Full player profile snapshot.

**Returns (when data exists):**

| Section | Fields |
| --- | --- |
| Root | `uuid`, `name` |
| `stats` | `kills`, `deaths`, `kd_ratio`, `duel_wins`, `duel_losses`, `win_rate`, `win_streak`, `kill_streak`, `ffa_kills`, `ffa_deaths`, `ffa_kd_ratio` |
| `ranked` | `elo`, `tier`, `wins`, `losses`, `matches_played`, `peak_elo` |
| `kits` | Map of kit name → `{ wins, losses, win_streak, elo, tier }` |

Per-kit `elo`/`tier` use **per-kit tier** config (`per-kits-tier`), not global ladder. Global `ranked.elo` uses `RankedManager` stored ELO.

---

### `GET /api/player/{identifier}/matches`

Paginated match history from `match_history` table (see [Match History Settings](CONFIG_MATCH_HISTORY.md)).

| Query | Default | Max | Description |
| --- | --- | --- | --- |
| `limit` | `30` | `100` | Page size |
| `offset` | `0` | — | Skip rows |
| `kit` | — | — | Filter by kit name (case-insensitive) |
| `ranked` | — | — | `true`/`false`/`1`/`0`/`yes`/`no` |

**Each match object:** `match_id`, `winner_uuid`, `winner_name`, `loser_uuid`, `loser_name`, `kit`, `arena`, `ranked`, `match_date`, `result` (`win`/`loss` for queried player).

**Note:** `duration_seconds` is always `null` (not tracked).

---

### `GET /api/player/{identifier}/elo/history`

Ranked ELO change log from `elo_rating_events`.

| Query | Default | Max | Description |
| --- | --- | --- | --- |
| `days` | `30` | `365` | Lookback window |
| `limit` | `100` | `250` | Page size |
| `offset` | `0` | — | Skip rows |
| `kit` | — | — | Filter by kit |
| `scope` | — | — | Filter by scope (e.g. global vs kit-specific events) |

**Each event:** `id`, `player_uuid`, `opponent_uuid`, `opponent_name`, `kit`, `scope`, `old_points`, `new_points`, `delta_points`, `match_date`, `match_id`.

---

### `GET /api/player/{identifier}/elo/summary`

Aggregated ELO delta over a time window.

| Query | Default | Max |
| --- | --- | --- |
| `days` | `30` | `365` |

**Returns:** `current_elo`, `elo_delta`, `events_count`, `best_delta`, `worst_delta`, `per_kit[]` with `{ kit, scope, elo_delta, events_count }`.

---

### `GET /api/leaderboard/global`

Global ranked ELO leaderboard (merged `player_ranked` + kit-rank players).

| Query | Default | Max |
| --- | --- | --- |
| `limit` | `50` | `100` |
| `offset` | `0` | — |

**Each entry:** `rank`, `uuid`, `name`, `elo`, `tier`, `wins`, `losses`, `matches_played`, `peak_elo`.

Plus: `type: "global"`, `total`, `limit`, `offset`.

---

### `GET /api/leaderboard/kit/{kit}`

Per-kit leaderboard from `player_stats.kit_stats` JSON (tier points, wins, losses, streak).

| Query | Default | Max |
| --- | --- | --- |
| `limit` | `50` | `100` |
| `offset` | `0` | — |

**Each entry:** `rank`, `uuid`, `name`, `elo`, `tier`, `wins`, `losses`, `win_streak`.

Kit name in URL is lowercased. `{kit}` must not contain `/`.

---

### `GET /api/leaderboard/kills`

Sorted by total kills (`player_stats.kills`).

**Each entry:** `rank`, `uuid`, `name`, `kills`, `deaths`, `kd_ratio`, `win_streak`, `kill_streak`.

---

### `GET /api/leaderboard/wins`

Sorted by duel wins (`player_stats.duel_wins`).

**Each entry:** `rank`, `uuid`, `name`, `wins`, `losses`, `win_rate`, `win_streak`.

---

## Example requests

```bash
# Server info
curl -H "X-API-Key: your-secret" "http://localhost:8080/api/server/info"

# Player lookup by name
curl -H "X-API-Key: your-secret" "http://localhost:8080/api/player/Notch"

# Ranked match history only
curl -H "X-API-Key: your-secret" \
  "http://localhost:8080/api/player/Notch/matches?ranked=true&limit=20"

# Global top 10
curl -H "X-API-Key: your-secret" "http://localhost:8080/api/leaderboard/global?limit=10"

# Nodebuff kit ladder
curl -H "X-API-Key: your-secret" "http://localhost:8080/api/leaderboard/kit/nodebuff"
```

---

## Plugin Java API (not HTTP)

Separate from the REST server, SwiftCore registers a **Bukkit Services** API for other plugins:

**Interface:** `org.lime.swiftCore.api.SwiftCoreApi`

```java
SwiftCoreApi api = Bukkit.getServicesManager().load(SwiftCoreApi.class);
```

| Method | Purpose |
| --- | --- |
| `getConnection()` | Shared database connection |
| `getDataFolder()` | Plugin data folder |
| `getTierNameByPoints(int)` | Global tier name from ELO |
| `getKitTierNameByPoints(kit, points)` | Per-kit tier name |
| `resolveName(UUID)` | Player display name |
| Hunter Troops / Color Party helpers | Event/minigame integration hooks |

This API is **always registered** when SwiftCore enables — not controlled by `api.enabled`.

**Custom kit queue:** `CustomKitAPI` (in-memory per-player custom kit layouts) is internal to SwiftCore queue/duel flow — not exposed over HTTP.

---

## Reload behavior

| Change | Effect |
| --- | --- |
| Any `api.*` key | **Restart required** — `ApiServer` constructed once at enable |
| `/swiftcore reload config` | Does **not** restart HTTP listener or refresh `ApiConfig` |

---

## Security notes

- Change `api-key` from the default before enabling on any network-facing host.
- `cors-origin: "*"` allows any website to call the API **if** the key is exposed in client-side JS — keep keys server-side only.
- Rate limiting is per IP only (shared NAT may hit limits faster).
- No HTTPS — terminate TLS at a reverse proxy (nginx, Caddy) if exposed publicly.

---

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| API not starting | `enabled: false`, or default/empty `api-key` |
| 401 on all requests | Wrong or missing `X-API-Key` header |
| 429 responses | `rate-limit` exceeded for your IP |
| 404 player | Name never joined / not in stats DB |
| Empty `ranked` section | Player has no ranked row and no kit-tier config |
| Config change ignored | Restart server |
| Port in use | Another service on `api.port` — change port or stop conflict |

---

## See also

- [Match History Settings](CONFIG_MATCH_HISTORY.md) — data source for `/matches` endpoint
- [Ranked Settings](CONFIG_RANKED_SETTINGS.md) — ELO / `elo_rating_events`
- [Tier Ranks](CONFIG_TIER_RANKS.md) — global tier names in API responses
- [Per-Kit Tiers](CONFIG_PER_KITS_TIER.md) — kit ladder tiers in API
- [Core Config Settings](CONFIG_CORE_SETTINGS.md)
- [Cross-Server Settings](CONFIG_CROSS_SERVER_SETTINGS.md) — `cross_server` block (lines 1097+)
