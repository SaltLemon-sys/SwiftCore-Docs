# Event Settings (`config.yml` → `events`)

This page documents the **`events`** section of `plugins/SwiftCore/config.yml` (lines 958–1027). The YAML block is mostly **setup documentation**; only **two numeric keys** exist at the bottom. Events are **staff-hosted minigame brackets** (Sumo, Spleef, etc.) on a **single reserved arena**.

**File:** `plugins/SwiftCore/config.yml`

**Related files:** `scoreboard.yml` (states: `event`, `event_waiting`) · `spawnitems.yml` (states: `event`, `spectating`) · `messages.yml` (event messages)

**Commands:** `/event host`, `join`, `leave`, `start`, `cancel`, `info`

**Permissions:** `swiftcore.event.host` · `swiftcore.event.join`

---

## Quick reference

| Key | Type | Default | Purpose |
| --- | --- | --- | --- |
| `default-max-players` | int | `24` | **Cached but unused** — host command requires explicit max |
| `countdown-time` | int (seconds) | `60` | **Cached but unused** — hardcoded 3s start delay in code |

The large comment block (lines 958–1024) is **documentation only** — commands, setup steps, placeholders, and event types are not separate config keys.

---

## Events vs tournaments

| | **Events** (`/event`) | **Tournaments** (`/tournament`) |
| --- | --- | --- |
| Arena | Host **must pick** a specific event arena | Prefers event arenas, falls back to regular |
| Arena required | **`/arena event` mandatory** | Event arenas preferred |
| Fight system | Custom `EventManager` pairing | Uses `DuelManager` |
| Config rewards | None in `events` | `tournament.rewards` console commands |
| Clan points | No | Yes (`clans.points.tournament-win`) |

See [Tournament Settings](CONFIG_TOURNAMENT_SETTINGS.md) for the bracket duel system.

---

## Default config

```yaml
events:
  default-max-players: 24
  countdown-time: 60
```

---

## Event flow

```text
/event host <TYPE> <arena> <maxplayers> <kit>
        │
        ▼
Arena reserved (IN_USE) — must be event-enabled + AVAILABLE
        │
        ▼
Players /event join → circle around centre + event spawn items
        │
        ▼
/event start  (≥2 players)
        │
        ▼
STARTING → 3 second hardcoded delay → IN_PROGRESS
        │
        ▼
Pair two random alive players → pos1 / pos2 → kit applied
        │
        ├─ Loser → spectate at centre (spectating items)
        └─ Winner → centre + event items, wait for next fight
        │
        ▼
3 second delay → next pairing → repeat until one winner
        │
        ▼
Broadcast winner → reset arena → return all to lobby/default items
```

**Join lock:** Cannot join after state leaves `WAITING`.

**While in event:** queue, duel, FFA, ranked, tournament, party games, and external spectate are blocked.

---

## Setup requirements

From config comments (all in-game commands, not YAML):

1. `/arena create <name>`
2. `/arena pos1`, `/arena pos2` — fight spawns
3. `/arena centre` — waiting circle + between-fight teleport
4. `/arena corner1`, `/arena corner2` — bounds / BUILD reset
5. **`/arena event <name>`** — **required**; tab-complete for `/event host` only lists event arenas
6. Arena must be **AVAILABLE** when hosting
7. Kit arena type (`BUILD` / `NON_BUILD`) must match arena type

Unlike tournaments, events **do not** fall back to non-event arenas.

---

## Commands

| Command | Permission | Description |
| --- | --- | --- |
| `/event host <type> <arena> <max> <kit>` | `swiftcore.event.host` | Create event; arena locked immediately |
| `/event join` | `swiftcore.event.join` | Join waiting event (circle spawn) |
| `/event leave` | — | Leave (eliminates if in progress) |
| `/event start` | `swiftcore.event.host` | Force start (min 2 players) |
| `/event cancel` | `swiftcore.event.host` | Cancel and free arena |
| `/event info` | — | Type, arena, players, state, kit |

**Example:**

```text
/event host SUMO sumo1 16 sumo
/event join
/event start
```

Color Party kits are **blocked** from events (`ColorPartyKitGuard`).

---

## Event types

`EventType` enum — passed to `/event host` as the first argument. Behavior is primarily driven by the **kit** and **kit rules**, not separate type logic in most cases.

| Type | Typical use | Built-in fallback if kit missing items |
| --- | --- | --- |
| `SUMO` | Knockback / void wins | None — use a sumo kit with `sumo` kit rule |
| `SPLEEF` | Break blocks under opponents | Diamond shovel if kit has no items |
| `TNT_RUN` | Platform breaks behind you | Kit rules (`tntsumo`, etc.) |
| `GULAG` | Simple 1v1 | Wooden sword if kit has no items |
| `BRACKETS` | Standard kit fights | Full kit from `<kit>` argument |

The `<kit>` argument is **always required** and must exist. Kit rules (hunger, regen, sumo water, spleef break rules) apply via `KitRulesListener` during fights.

---

## Fight rules (code behavior)

- **Waiting/starting:** All event participants are invulnerable (damage cancelled).
- **In progress:** Only the two current fighters can take/deal damage; spectators are protected.
- **Death:** Handled without lobby drop — loser respawns into **centre spectate** (not immediate lobby).
- **Match history:** Saved per fight when kit name is set (same as duels).
- **Quit:** Treated as leave (may eliminate mid-event).

Config comment says losers go to lobby immediately; in practice **eliminated players spectate at arena centre** until the event ends.

---

## Placeholders

Requires PlaceholderAPI · identifier **`swiftcore`**.

| Placeholder | Returns |
| --- | --- |
| `%swiftcore_event_type%` | SUMO / SPLEEF / etc. |
| `%swiftcore_event_arena%` | Reserved arena name |
| `%swiftcore_event_kit%` | Host kit argument |
| `%swiftcore_event_alive%` | Current `participants` count (alive during bracket) |
| `%swiftcore_event_max%` | Max players from host command |
| `%swiftcore_event_state%` | WAITING / STARTING / IN_PROGRESS / ENDED / NONE |
| `%swiftcore_event_host%` | Host player name |
| `%swiftcore_in_event%` | true / false |

Cross-server: lobby `/event join` with no local event may transfer to an `EVENT` limbo server (see [Cross-Server Setup Guide](../CROSS_SERVER_SETUP.md)).

---

## `default-max-players`

**Type:** integer · **Default:** `24`

Loaded in `EventManager.loadCachedConfig()` but **never used**. `/event host` requires `<maxplayers>` as the third argument (same pattern as tournaments).

Use `24` as a staff guideline when hosting manually.

---

## `countdown-time`

**Type:** integer (seconds) · **Default:** `60`

**Status: unwired.** Cached via `getCachedCountdownTime()` but nothing reads it.

Actual timing:

| Phase | Delay in code |
| --- | --- |
| After `/event start` | **3 seconds** (`60 ticks`) before first fight |
| Between fights | **3 seconds** (`60 ticks`) before next pairing |

Changing this key has **no effect** until the code is wired.

---

## Reload behavior

| Key | `/swiftcore reload config` | Restart |
| --- | --- | --- |
| `events.*` | **No** — `EventManager.loadCachedConfig()` not called | Values read at plugin enable |

Both keys are effectively **documentation + future hook points** today.

---

## Unwired / misleading items

| Item | Status |
| --- | --- |
| `default-max-players` | Cached, never applied |
| `countdown-time` | Cached, never applied — 3s hardcoded |
| Config comment: losers → lobby | Losers **spectate at centre** mid-event; lobby on event end |
| Event type special logic | Mostly label; kit + kit rules drive gameplay |
| No `events.rewards` | Unlike `tournament.rewards` — no config reward commands |

---

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| `/event host` fails | Arena not event-enabled, not setup, in use, or type mismatch with kit |
| No event arenas in tab | Run `/arena event <name>` on dedicated arenas |
| Countdown config ignored | `countdown-time` is unwired |
| Can't join | Event already started, full, or player busy (duel/FFA/queue/etc.) |
| ColorParty kit blocked | Use party FFA instead |
| Arena not freed | Event cancelled/ended — check reset; `/arena` status |
| Join from lobby does nothing | No active event locally — cross-server may transfer |

---

## See also

- [Tournament Settings](CONFIG_TOURNAMENT_SETTINGS.md) — bracket duels on DuelManager (preceding section)
- [Arena Settings](CONFIG_ARENA_SETTINGS.md) — event arena flag, BUILD reset
- [Kit Mechanics & Rules](CONFIG_KIT_MECHANICS.md) — sumo, spleef, tnt kit rules
- [Match Settings](CONFIG_MATCH_SETTINGS.md) — match history saved from event fights
- [Spectator, Team & Placeholders](CONFIG_SPECTATOR_TEAM_PLACEHOLDERS.md) — other placeholders
- [Cross-Server Setup Guide](../CROSS_SERVER_SETUP.md) — EVENT server type
- [Cross-Server Settings](CONFIG_CROSS_SERVER_SETTINGS.md) — `cross_server` config reference
- [Match History Settings](CONFIG_MATCH_HISTORY.md) — next section in `config.yml`
- `scoreboard.yml` / `spawnitems.yml` — `event` states
