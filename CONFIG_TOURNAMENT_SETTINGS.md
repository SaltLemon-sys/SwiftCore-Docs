# Tournament Settings (`config.yml` → `tournament`)

This page documents the **`tournament`** section of `plugins/SwiftCore/config.yml` (lines 851–957). These settings control **bracket elimination tournaments** — timing, win sounds, console reward commands, and **auto-host** scheduling.

**File:** `plugins/SwiftCore/config.yml`

**Related files:** `scoreboard.yml` (state: `tournament`) · `spawnitems.yml` (state: `tournament`) · `messages.yml` (tournament/autohost messages)

**Commands:** `/tournament host`, `join`, `leave`, `start`, `stop`, `status`, `autohost`

**Permissions:** `swiftcore.tournament.host` (host/start/stop/autohost) · `swiftcore.tournament.join` (join)

---

## Quick reference

| Key | Type | Default | Purpose |
| --- | --- | --- | --- |
| `default-max-players` | int | `32` | Documented default — **not used** by `/tournament host` (max is required arg) |
| `countdown-time` | int (seconds) | `60` | **Cached but unused** — see unwired notes |
| `match-delay-ticks` | int (ticks) | `100` | Delay before next fight (NON_BUILD arenas) |
| `end-delay-ticks` | int (ticks) | `100` | Delay before cleanup after tournament ends |
| `sounds.win` | string | `ENTITY_PLAYER_LEVELUP` | Sound on end title for all participants |
| `rewards.enabled` | boolean | `true` | Run console commands for 1st/2nd/3rd |
| `rewards.first/second/third` | string list | eco/give cmds | Console commands (`%player%`) |
| `auto-host.*` | section | disabled | Scheduled automatic tournaments |

---

## Tournament flow

```text
/tournament host <kit> <max> [SOLO|PARTY|CLAN]
        │
        ▼
Players /tournament join  (WAITING — tournament spawn items + tab context)
        │
        ▼
/tournament start  OR  auto-host join-time expires (min players met)
        │
        ▼
Reserve EVENT arena (fallback: regular kit arena)
        │
        ▼
STARTING → 3 second hardcoded delay → IN_PROGRESS
        │
        ▼
Sequential 1v1 (or team) fights via DuelManager
        ├─ BUILD arena → schematic reset between fights
        └─ NON_BUILD → match-delay-ticks before next pairing
        │
        ▼
One winner (or one party/clan left) → rewards + clan points → end-delay-ticks → cleanup
```

**Arena priority:** `/arena event <name>` arenas first, then regular arenas for the kit.

**While in tournament:** queue, duel, FFA, spectate (non-tournament), and most other activities are blocked.

**Blocked kits:** Hunter Troops and Color Party kits cannot be used for tournaments.

---

## Default config (core)

```yaml
tournament:
  default-max-players: 32
  countdown-time: 60
  match-delay-ticks: 100
  end-delay-ticks: 100
  sounds:
    win: "ENTITY_PLAYER_LEVELUP"
  rewards:
    enabled: true
    first:
      - "eco give %player% 1000"
      - "give %player% diamond 5"
    second:
      - "eco give %player% 500"
      - "give %player% gold_ingot 10"
    third:
      - "eco give %player% 250"
```

---

## Setup (from config comments)

1. `/arena create <name>` — set `pos1`, `pos2`, bounds (`centre`, `corner1`, `corner2`)
2. `/arena kits <name> <kit>`
3. **`/arena event <name>`** — reserves arena for tournaments/events (preferred)
4. Match kit arena type (`BUILD` vs `NON_BUILD`) to kit requirements

Event arenas are **not** used for normal queue duels when marked event-only.

---

## Tournament types

| Type | Join rule | Win condition |
| --- | --- | --- |
| `SOLO` | Individual players | Last player alive |
| `PARTY` | Party owner joins with whole party | Last party with any member alive |
| `CLAN` | Clan leader joins with clan members | Last clan with any member alive |

Teammates cannot damage each other during tournament fights (`PARTY` / `CLAN`).

---

## `default-max-players`

**Type:** integer · **Default:** `32`

Loaded into `TournamentManager` but **never read** when hosting. `/tournament host` **requires** `<maxplayers>` as the third argument.

Use this value as documentation for your staff, or when configuring **`auto-host.max-players`**.

---

## `countdown-time`

**Type:** integer (seconds) · **Default:** `60`

**Status: unwired.** Value is cached in `TournamentManager.loadCachedConfig()` but nothing calls `getCachedCountdownTime()`.

After `/tournament start`, the plugin uses a **hardcoded 3-second** delay (`60 ticks`) before fights begin — not this config key.

---

## `match-delay-ticks`

**Type:** integer (ticks) · **Default:** `100` (5 seconds)

Delay after a fight ends before the **next pairing** starts — for **NON_BUILD** arenas only.

**BUILD** arenas reset via schematic first, then wait **1 second** (`20 ticks`) before the next fight.

```yaml
tournament:
  match-delay-ticks: 60   # 3 seconds between fights
```

---

## `end-delay-ticks`

**Type:** integer (ticks) · **Default:** `100`

Wait after tournament ends before:

- Teleporting players out / cleanup
- Arena reset
- Removing tournament from active state

```yaml
tournament:
  end-delay-ticks: 200   # 10 seconds victory screen time
```

---

## `sounds.win`

**Type:** Bukkit sound name · **Default:** `ENTITY_PLAYER_LEVELUP`

Played to **all tournament participants and eliminated spectators** when the end title is shown — not only the winner.

Invalid names are silently ignored. Falls back to `match.sounds.win` in code if tournament key is blank.

---

## `rewards`

Console commands executed when the tournament ends. **`%player%`** is replaced with the recipient's name.

| Placement | Who receives | How determined |
| --- | --- | --- |
| `first` | Winner | Last player/party/clan standing |
| `second` | Runner-up | **Last player eliminated** |
| `third` | Third place | **Second-to-last eliminated** |

Commands run as **console** — no `/` prefix.

```yaml
tournament:
  rewards:
    enabled: true
    first:
      - "lp user %player% permission set tournament.winner true"
      - "eco give %player% 5000"
    second:
      - "eco give %player% 2000"
    third:
      - "eco give %player% 1000"
```

**Separate from:** [Clan Settings](CONFIG_CLAN_SETTINGS.md) `clans.points.tournament-win` (clan point totals, not console commands).

**Separate from:** [Duel Economy Settings](CONFIG_DUEL_ECONOMY.md) (per-duel Vault rewards inside fights).

Offline players: commands still run using offline name lookup if UUID is known.

---

## `auto-host`

Automatically creates tournaments on a repeating schedule.

```yaml
tournament:
  auto-host:
    enabled: false
    interval: 30          # minutes after previous tournament ends
    join-time: 120        # seconds to join before auto-start
    min-players: 4        # cancel if not met at auto-start
    max-players: 32
    type: SOLO            # SOLO, PARTY, or CLAN
    kits:
      - "nodebuff"
      - "diamond"
      - "combo"
    broadcast-announcements: true
    reminder-interval: 30   # 0 = no reminders during join phase
```

### How auto-host works

```text
Server enable → if enabled, schedule first tournament after interval
        │
        ▼
attemptHostTournament()
        ├─ Active tournament exists? → broadcast error, reschedule
        ├─ No valid kit in rotation? → skip (kit must exist — arenas NOT checked)
        ├─ Online players < min-players? → broadcast error, reschedule
        └─ Create tournament → join phase (join-time seconds)
                 │
                 ├─ Reminders every reminder-interval (if > 0 and < join-time)
                 │
                 └─ join-time expires
                          ├─ participants < min-players → cancel + broadcast reason
                          └─ enough players → startTournament() automatically
```

**Kit rotation:** Cycles `kits` list in order. Skips kits that **don't exist**. Does **not** skip kits with no arenas until start fails.

**Host UUID:** Auto-hosted tournaments use a console placeholder host (no real player host).

### Runtime control

| Command | Effect |
| --- | --- |
| `/tournament autohost` | Show status |
| `/tournament autohost on` | Enable (runtime only — does not edit YAML) |
| `/tournament autohost off` | Disable |
| `/tournament autohost reload` | Reload `auto-host` from config + restart scheduler |

---

## Placeholders

Requires PlaceholderAPI · identifier **`swiftcore`**.

| Placeholder | Returns | Notes |
| --- | --- | --- |
| `%swiftcore_tournament_kit%` | Active kit | |
| `%swiftcore_tournament_type%` | SOLO/PARTY/CLAN | |
| `%swiftcore_tournament_round%` | Round number | **Always `0`** — `currentRound` never incremented |
| `%swiftcore_tournament_alive%` | Participant count | Not the same as scoreboard `tournament_alive` during fights |
| `%swiftcore_tournament_max%` | Max players | |
| `%swiftcore_tournament_state%` | WAITING/STARTING/IN_PROGRESS/ENDED/NONE | |
| `%swiftcore_tournament_host%` | Host name | Empty for auto-host |
| `%swiftcore_in_tournament%` | true/false | |

**Scoreboard** uses `tournament_match_number` via internal placeholders (`matchNumber` — fight count, not bracket round).

Cross-server: lobby players with no local tournament may be transferred to a `TOURNAMENT` limbo server on `/tournament join` (see [Cross-Server Setup Guide](../CROSS_SERVER_SETUP.md)).

---

## Reload behavior

| Key(s) | `/swiftcore reload config` | `/tournament autohost reload` | Restart |
| --- | --- | --- | --- |
| `match-delay-ticks`, `end-delay-ticks`, `sounds`, `rewards` | **No** | — | **Yes** (or wait for plugin restart) |
| `auto-host.*` | **No** | **Yes** | Also works on enable |
| `countdown-time`, `default-max-players` | **No** | — | N/A (unwired) |

`TournamentManager.loadCachedConfig()` is **not** called from `/swiftcore reload config`.

---

## Unwired / misleading items

| Item | Status |
| --- | --- |
| `countdown-time` | Cached, **never applied** — 3s hardcoded start delay |
| `default-max-players` | Cached, **never used** — host command requires explicit max |
| `%swiftcore_tournament_round%` | Uses `currentRound` which is **never updated** — use scoreboard fight counter instead |
| Auto-host kit skip | Comment says "no arenas" — code only checks **kit exists** |
| `rewards` code default | Java fallback `enabled: false` if key missing; shipped config has `true` |

---

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| Can't start tournament | Fewer than 2 participants, no free event/kit arena |
| No event arena used | No `/arena event` arenas — falls back to regular |
| Countdown config ignored | `countdown-time` is unwired — expected |
| Rewards not running | `rewards.enabled: false`; reload doesn't pick up changes — restart |
| Auto-host never fires | `auto-host.enabled: false`; empty `kits` list disables auto-host |
| Auto-host cancels | Not enough joins at end of `join-time` (< `min-players`) |
| Wrong 2nd/3rd rewards | Based on elimination order, not a formal bronze match |
| Clan points missing | See [Clan Settings](CONFIG_CLAN_SETTINGS.md) |
| HunterTroops/ColorParty kit | Blocked from tournament host/join |

---

## See also

- [Clan Settings](CONFIG_CLAN_SETTINGS.md) — `points.tournament-win` clan points
- [Match Settings](CONFIG_MATCH_SETTINGS.md) — underlying duel system for each fight
- [Match History Settings](CONFIG_MATCH_HISTORY.md) — each tournament fight saved as a row
- [Arena Settings](CONFIG_ARENA_SETTINGS.md) — BUILD reset behavior
- [Party Settings](CONFIG_PARTY_SETTINGS.md) — PARTY-type tournaments
- [Duel Economy Settings](CONFIG_DUEL_ECONOMY.md) — separate from tournament rewards
- [Cross-Server Setup Guide](../CROSS_SERVER_SETUP.md) — tournament server transfers
- [Cross-Server Settings](CONFIG_CROSS_SERVER_SETTINGS.md) — `TOURNAMENT` server type
- `scoreboard.yml` / `spawnitems.yml` — `tournament` state
- [Event Settings](CONFIG_EVENT_SETTINGS.md) — separate `/event` minigame system (next section)
