# Parkour Checkpoints (`database/parkour.yml`)

This page documents **`plugins/SwiftCore/database/parkour.yml`** — persistent storage for **pressure-plate checkpoints** on duel and party arenas. The bundled file is an empty template (`arenas: {}`); data is written in-game via **`/parkour`** when staff bind plates to arena names.

Parkour is a **kit rule**, not a standalone game mode. Kits with `parkour: true` use these checkpoints for progression, death respawn, and win detection.

**File:** `plugins/SwiftCore/database/parkour.yml`

**Setup command:** `/parkour <arena> <checkpoint1|checkpoint2|…|clear|list>` (permission: `swiftcore.parkour.setup`)

**Implementation:** `org.lime.swiftCore.parkour.ParkourManager`

---

## Quick reference

| Key | Type | Purpose |
| --- | --- | --- |
| `arenas` | map | Arena name → checkpoint definitions |
| `arenas.<arena>.checkpointN` | section | One plate location (`world`, `x`, `y`, `z`) |

There are **no other keys** in this file — timing, messages, and behavior come from kit rules, `messages.yml`, and match/party code.

---

## Overview — how parkour works

```text
Staff: /parkour <arena> checkpoint1 → click pressure plate
        │
        ▼
Saved to parkour.yml (checkpoint1, checkpoint2, … in order)
        │
        ▼
Match/party starts with kit rule parkour: true
        │
        ├─ initPlayerParkour(player, arenaName) — progress = 0
        │
        ▼
Player steps on checkpoint plates IN ORDER (1 → 2 → … → N)
        │
        ├─ Death → respawn at last reached checkpoint (or spawn if none)
        │
        └─ Final checkpoint → winner
              ├─ Duel → endRound(winner)
              ├─ Party FFA → FFA winner
              └─ Party Split / Vs → finisher's team wins
```

**Win condition:** First player to reach the **last** configured checkpoint wins the round/match (duel) or game (party). This is a race, not last-man-standing combat.

---

## File schema

### Empty template (shipped)

```yaml
arenas: {}
```

### After setup (example)

```yaml
arenas:
  parkour1:
    checkpoint1:
      world: duel_world
      x: 120
      y: 65
      z: -40
    checkpoint2:
      world: duel_world
      x: 145
      y: 70
      z: -22
    checkpoint3:
      world: duel_world
      x: 160
      y: 72
      z: 5
```

| Field | Description |
| --- | --- |
| Arena key | Lowercased arena name (must match an arena from `/arena`) |
| `checkpointN` | 1-based index; must be contiguous for `isArenaReady` |
| `world` | World name string |
| `x`, `y`, `z` | **Block** coordinates of the pressure plate (integer) |

**Do not hand-edit** unless you know the arena name and exact plate blocks. Prefer `/parkour` so coordinates match in-game plates.

---

## Setup workflow

### 1. Enable parkour on a kit

Set the kit rule **`parkour: true`** (via `/kit rules` GUI or kit storage). Default for all kits is `false` (`KitRule.PARKOUR`).

Parkour kits often pair with:

- **`instant-respawn: true`** — on death, teleport straight back to last checkpoint (or spawn) and re-give kit
- Without instant respawn — brief spectator countdown (5s) before respawn

See [Kit Mechanics & Rules](CONFIG_KIT_MECHANICS.md) for kit rule details.

### 2. Place pressure plates on the arena map

Supported plate types include stone, wood variants, bamboo, cherry, crimson/warped, mangrove, polished blackstone, and light/heavy weighted plates (`ParkourListener.isPressurePlate`).

### 3. Register checkpoints

```text
/parkour parkour1 checkpoint1    → click plate (30s timeout)
/parkour parkour1 checkpoint2    → click next plate
/parkour parkour1 list           → shows count + Ready / Not Ready
/parkour parkour1 clear          → removes all checkpoints for arena
```

**Ready** means every slot from `checkpoint1` through `checkpointN` is set (no gaps/nulls).

**Important:** `isArenaReady` is only used for **`/parkour list` feedback**. Duels and party games **do not** block start if checkpoints are missing — players simply cannot progress without valid plates.

### 4. Assign arena to kit / start matches

Use the same arena name in `/arena` setup that you used in `/parkour`. On match start, `initPlayerParkour` binds players to `arena.getName()`.

---

## Runtime behavior

### Checkpoint progression

- Players must hit plates **in order**: next plate must be `current + 1`.
- Re-stepping an old plate does nothing.
- Skipping ahead does nothing.
- Match is by **block position** (x/y/z + world), not plate material.

### Death handling (parkour kits)

When a parkour kit player dies in a duel or party game:

- Death is cancelled (no drops).
- Respawn location = **last reached checkpoint**, centered with `+0.5, +1, +0.5` on the block.
- If no checkpoint yet → arena spawn (`pos1`/`pos2` in duels, party spawn logic).

Controlled by `ArenaListener` + `INSTANT_RESPAWN` kit rule.

### Feedback

| Channel | Content |
| --- | --- |
| Chat | `messages.yml` → `parkour-checkpoint-reached`, winner lines |
| Action bar | Hardcoded `&a✓ Checkpoint X/Y` on each plate |
| Scoreboard | Placeholder `parkour_checkpoint` set on player scoreboard |
| PlaceholderAPI | `%swiftcore_parkour_checkpoint%` → current index or `N/A` |
| Sound | `ENTITY_PLAYER_LEVELUP` on each checkpoint |

Winner messages:

| Mode | Message key |
| --- | --- |
| Duel | `parkour-duel-winner` |
| Party FFA | `parkour-ffa-winner` |
| Party Split / Vs | `parkour-team-winner` |

---

## Where parkour initializes

| Context | Code path |
| --- | --- |
| 1v1 / queue duel | `DuelManager.startMatch` → `initPlayerParkour` for both players |
| Party FFA / Split / Vs | `PartyGameManager` start methods |
| Bot duel | `BotDuelManager` when kit has parkour rule |

**Not used:** FFA arenas, tournaments, events, or open challenge flow (unless they go through duel/party with a parkour kit).

---

## Permissions

| Permission | Default | Purpose |
| --- | --- | --- |
| `swiftcore.parkour.setup` | op | `/parkour` setup, clear, list |

---

## Reload and persistence

| Action | Effect |
| --- | --- |
| `/parkour … checkpointN` + click plate | Writes to `parkour.yml` immediately via `saveParkourData()` |
| `/parkour … clear` | Removes arena section and saves |
| Server restart | Reloads from disk on `ParkourManager` construction |
| `/swiftcore reload config` | **Does not** reload parkour data |
| `ParkourManager.reload()` | Exists in code but **no command calls it** |

**Manual YAML edits** require a **full plugin reload or server restart** to apply (or call `reload()` from custom code). In-flight player checkpoint progress is in memory only.

---

## Unwired or misleading behavior

| Item | Detail |
| --- | --- |
| `ParkourManager.reload()` | Implemented but not exposed via `/swiftcore reload` |
| `isArenaReady` | Informational for `/parkour list` only — matches can start on “Not Ready” arenas |
| Shrinking checkpoint count | Saving may leave stale `checkpointN` keys in YAML if you clear individual slots without `/parkour clear`; prefer `clear` and re-setup |
| Tab complete | Suggests `checkpoint1`–`checkpoint5` only; higher numbers work if typed manually |
| Setup timeout | Fixed **600 ticks (30s)** in code — not configurable in `parkour.yml` |

---

## Examples

### Two-checkpoint duel map

```yaml
arenas:
  race:
    checkpoint1:
      world: arenas
      x: 0
      y: 64
      z: 10
    checkpoint2:
      world: arenas
      x: 0
      y: 64
      z: 50
```

Kit rule (conceptual):

```yaml
# kit rules storage — enable via /kit rules or kit editor
parkour: true
instant-respawn: true
```

### Scoreboard line (optional)

Use `%swiftcore_parkour_checkpoint%` in `scoreboard.yml` for duel/party lines while racing.

---

## Troubleshooting

| Problem | Check |
| --- | --- |
| Plates do nothing | Kit has `parkour: true`; player is in active duel/party on that arena |
| Plate doesn’t register in setup | Must **physically step on** plate (`PHYSICAL` interact); 30s session not expired |
| Wrong checkpoint order | Plates must be hit 1 → 2 → 3; verify `/parkour list` count |
| Death sends to wrong spot | Last checkpoint reached; if 0, uses spawn — check `instant-respawn` |
| Arena name mismatch | `/parkour` arena name must match `arena.getName()` used in match |
| `list` shows Not Ready | Gap in checkpoint sequence — re-run setup or `clear` |
| Edited YAML ignored | Restart server; no reload subcommand for parkour |
| Win doesn’t end duel | Final checkpoint must equal **total** checkpoint count in file |

---

## See also

- [Arena Settings](CONFIG_ARENA_SETTINGS.md) — arena creation, spawns, schematic reset
- [Match Settings](CONFIG_MATCH_SETTINGS.md) — duel rounds when parkour ends (`endRound`)
- [Party Settings](CONFIG_PARTY_SETTINGS.md) — party FFA / split / vs using parkour kits
- [Kit Mechanics & Rules](CONFIG_KIT_MECHANICS.md) — `parkour`, `instant-respawn`, and other kit rules
- `messages.yml` — all `parkour-*` player messages
