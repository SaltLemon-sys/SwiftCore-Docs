# FenceV2 Animation (`fencev2.yml`)

This page documents **`plugins/SwiftCore/fencev2.yml`** — the per-player cage wall animation used at duel and party team spawns when the legacy arena cage is off. Walls are **BlockDisplay** entities (client-side visuals) plus optional **barrier** blocks; they rise before the fight, stay open during countdown, then close or disappear when the match starts.

**File:** `plugins/SwiftCore/fencev2.yml` (copied from the jar on first run if missing)

**Reload:** `/swiftcore reload fencev2` · also reloaded by `/swiftcore reload config` and `/swiftcore reload all`

**Implementation:** `org.lime.swiftCore.duel.FenceAnimation`

---

## Quick reference

| Group | Keys | Unit |
| --- | --- | --- |
| Master switch | `enabled` | boolean |
| Dimensions | `size.width`, `size.height` | blocks (columns / rows) |
| Wall parts | `walls.*` | materials, booleans, persist flags |
| Timing | `animation.*` | ticks (20 ticks = 1 second) |
| Collision | `barrier.enabled` | boolean |
| Placement | `distance.front`, `distance.sides`, `distance.back` | blocks from spawn |
| Eject (documented only*) | `wall.eject_radius`, `wall.eject_forward` | blocks |
| Kit skip list | `disabled-kits` | kit names |
| Ready-up | `ready-up.*` | boolean + action bar messages |
| Audio | `sounds.wall_*` | Adventure sound keys |

\*See [Unwired keys](#unwired-or-misleading-keys) — eject settings are loaded but not applied in code.

---

## When FenceV2 runs

FenceV2 is **not** a standalone feature toggle for all game modes. It is chosen inside **match-found door animation** logic:

```text
Match / party team spawn (arena pos1 / pos2)
        │
        ▼
Is match.match-found.door-animation.enabled (CageAnimation)?
        │
   yes ─┴─► Legacy cage at arena schematic (FenceV2 skipped)
        │
   no  ───► Is fencev2.yml enabled AND kit not in disabled-kits?
                │
           yes ─► FenceV2 per player at their spawn yaw
                │
           no  ─► No wall animation (cage hidden if cage was enabled but kit-disabled)
```

**Used for:**

- 1v1 duels and queue matches (`MatchFoundEffects.startDoorAnimation`)
- Party team modes with an arena (`startPartyDoorAnimation`) — not party FFA

**Not used for:** FFA, events, tournaments, or bot duels unless they go through the same match-found path.

**Prerequisite:** In bundled `config.yml`, cage door animation is **`enabled: false`** so FenceV2 is the default path. If you turn cage **`enabled: true`**, FenceV2 will not run unless the kit is in the cage’s own `disabled-kits` list.

See [Match Settings → door-animation](CONFIG_MATCH_SETTINGS.md#match-founddoor-animation) for the cage vs FenceV2 split.

---

## Animation timeline

Each online player at a spawn gets their **own** session (walls oriented from that spawn’s **yaw**).

```text
t = 0                    Spawn BlockDisplays (+ barriers if enabled)
        │
        ▼
t = delay_before_move    Walls interpolate UP by move_up_by (opening sound loop)
        │
        ▼
t = delay + duration     "Opened" sound once; hold for effectiveHoldDuration
        │
        ├─ close_animation: true  → slide DOWN (closing sound loop) → finalize
        └─ close_animation: false → displays removed at end of hold (no slide)
        │
        ▼
Finalize                 Remove displays/barriers; optional persist real blocks;
                         eject player if still inside footprint; "closed" sound once
```

**Party hold sync:** For party games, `effectiveHoldDuration` is derived from `party.countdown-time` so the wall stays up for the countdown window:

```text
effectiveHoldDuration = max(0, party.countdown-time × 20 − delay_before_move − duration)
```

**Duels:** When no countdown override is passed, `animation.hold_duration` is used as-is.

**Early start (ready-up):** When both players punch a barrier to ready up, `beginClose()` removes barriers immediately but lets an in-progress close animation finish naturally.

---

## Settings

### `enabled`

**Type:** boolean · **Default:** `true`

Master switch. When `false`, no FenceV2 sessions are created; match flow continues without wall animation.

---

### `size`

| Key | Default | Description |
| --- | --- | --- |
| `width` | `3` | Horizontal span of each wall (block columns), centered on spawn |
| `height` | `4` | Vertical rows from spawn block Y upward |

Minimum enforced in code: `1` for both.

---

### `walls`

Controls which wall segments exist, team colors, rise behavior, and post-close persistence.

| Key | Default | Description |
| --- | --- | --- |
| `front-only-rise` | `true` | If `true`, only the **front** wall BlockDisplays animate up/down; side, back, and ceiling displays spawn but stay fixed. If `false`, all segments rise and close together. |
| `red-block` / `blue-block` | `RED_STAINED_GLASS` / `BLUE_STAINED_GLASS` | Front wall material (team 1 / team 2) |
| `top-block` | `true` | Spawn ceiling layer |
| `red-top-block` / `blue-top-block` | stained glass | Ceiling materials |
| `side-blocks` | `true` | Left/right walls |
| `red-side-block` / `blue-side-block` | stained glass | Side materials |
| `back-side-block` | `true` | Back wall |
| `red-back-block` / `blue-back-block` | stained glass | Back materials |
| `front-persist` / `top-persist` / `side-persist` / `back-persist` | `false` | After close, place **real** blocks at display positions instead of removing them |

**Materials:** Any valid Bukkit `Material` name (e.g. `OAK_FENCE`, `RED_STAINED_GLASS`). Invalid names fall back to `RED_STAINED_GLASS`.

**Persist rules:** Persist only runs when **`animation.close_animation: true`**. Real blocks replace `AIR` or `BARRIER` at display locations. Persisted blocks are cleared on `stop()`, reload, or session cleanup.

---

### `animation`

| Key | Default | Unit | Description |
| --- | --- | --- | --- |
| `duration` | `20` | ticks | Interpolation time for UP and DOWN moves |
| `delay_before_move` | `20` | ticks | Idle time after spawn before walls rise |
| `move_up_by` | `3.0` | blocks | Vertical translation of animating displays |
| `hold_duration` | `40` | ticks | How long walls stay open after fully risen (duels) |
| `close_animation` | `true` | boolean | `true` = slide down + closing sounds; `false` = vanish after hold |

---

### `barrier`

| Key | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Place temporary `BARRIER` blocks in wall volume so players cannot walk through during countdown |

Barriers are placed only in **air** cells. They are removed at finalize (or early via `beginClose` when the fight starts). Ready-up detects **left-click** on a `BARRIER` block during countdown.

---

### `distance`

| Key | Default (file) | Code fallback | Description |
| --- | --- | --- | --- |
| `front` | `3` | `3` | Blocks in front of spawn (player facing direction) |
| `sides` | `3` | `1` | Blocks left/right of center |
| `back` | `3` | `1` | Blocks behind spawn |

Walls are laid out from spawn **yaw** (same approach as legacy cage animation).

---

### `wall`

| Key | Default | Description |
| --- | --- | --- |
| `eject_radius` | `5.0` | Documented in YAML — **not used** (see below) |
| `eject_forward` | `4.0` | Documented in YAML — **not used** (see below) |

At finalize, if the player is still inside the front/back and left/right footprint, they are teleported to **`frontDistance + 1`** blocks forward from spawn. That logic is hardcoded and does not read `eject_*`.

---

### `disabled-kits`

**Type:** list of kit names · **Default:** `sumo`, `boxing`

Case-insensitive. Listed kits skip FenceV2 entirely (same idea as cage `door-animation.disabled-kits`).

---

### `ready-up`

Lets players **left-click a barrier block** during countdown to signal ready and optionally skip waiting for the rest of the countdown.

| Key | Default (file) | Code default | Description |
| --- | --- | --- | --- |
| `enabled` | `true` | `false` | Enable ready-up mechanic |
| `message` | green check action bar | — | Shown to the player who readied |
| `opponent-ready-message` | yellow lightning | — | Shown to the other player |
| `both-ready-message` | green swords | — | Shown to both when starting early |

Messages use legacy `&` color codes and are sent as **action bars** only.

**Requirements:** Duel `Match` in countdown, FenceV2 enabled, active fence session for that player, barrier click (`FightRestrictionListener` → `DuelManager.handleFenceReadyUp`).

**Not supported:** Party games (no duel `Match` ready state), FFA, or ready-up when `ready-up.enabled: false`.

When both players are ready, countdown tasks are cancelled, door animation begins closing, and the fight starts immediately.

---

### `sounds`

Each sound block:

| Key | Description |
| --- | --- |
| `enabled` | `false` disables that sound |
| `key` | Adventure key, e.g. `minecraft:block.grindstone.use` or Bukkit-style names |
| `source` | `MASTER`, `PLAYER`, etc. (Adventure `Sound.Source`) |
| `volume` / `pitch` | Floats |
| `interval` | For opening/closing loops: repeat every N ticks; `0` = no repeat |

| Node | When played |
| --- | --- |
| `wall_opening` | Repeats during UP move |
| `wall_opened` | Once when UP completes |
| `wall_closing` | Repeats during DOWN move (if close animation on) |
| `wall_closed` | Once at finalize |

If a sound section is missing or `enabled: false`, that cue is skipped silently.

---

## Examples

### Default-style duel cages (bundled file)

Uses stained glass, front-only rise, barriers, ready-up, and smooth close:

```yaml
enabled: true
size:
  width: 3
  height: 4
walls:
  front-only-rise: true
  red-block: "RED_STAINED_GLASS"
  blue-block: "BLUE_STAINED_GLASS"
animation:
  duration: 20
  delay_before_move: 20
  hold_duration: 40
  close_animation: true
```

Pair with `config.yml`:

```yaml
match:
  match-found:
    door-animation:
      enabled: false
```

### Instant open / no slide close (sumo-like feel for other kits)

```yaml
animation:
  delay_before_move: 5
  duration: 10
  hold_duration: 20
  close_animation: false
ready-up:
  enabled: false
```

Walls pop away after hold with no downward animation or closing loop sound.

### Oak fence aesthetic (all walls move)

```yaml
walls:
  front-only-rise: false
  red-block: "OAK_FENCE"
  blue-block: "SPRUCE_FENCE"
  side-blocks: true
  back-side-block: true
  top-block: false
```

---

## Reload behavior

`/swiftcore reload fencev2` calls `FenceAnimation.loadConfig()`, which:

1. **Cancels** all active fence sessions (tasks, displays, barriers).
2. **Removes** any persisted real blocks from prior sessions.
3. Re-reads `fencev2.yml` from disk.

**Warning:** Reloading during live matches will tear down walls mid-countdown. Prefer reload on an empty practice server or between rounds.

Also triggered by:

- `/swiftcore reload config` (via `MatchFoundEffects.reloadConfig()`)
- `/swiftcore reload all`

Does **not** require a full server restart.

---

## Unwired or misleading keys

| Key | Status |
| --- | --- |
| `wall.eject_radius` | Loaded and logged in debug only — **no effect** on teleport |
| `wall.eject_forward` | Loaded and logged in debug only — **no effect** on teleport |

Actual eject uses spawn footprint + `distance.front` / `distance.sides` / `distance.back`, teleporting to `(frontDistance + 1)` forward when the player is still inside.

---

## Troubleshooting

| Problem | Check |
| --- | --- |
| No walls at all | `fencev2.yml` `enabled: true`; `match.match-found.door-animation.enabled: false`; kit not in `disabled-kits` |
| Cage glass instead of FenceV2 | Cage door-animation still `enabled: true` — disable it or add kit to cage `disabled-kits` |
| Walls wrong direction | Arena spawn **yaw** at `pos1` / `pos2` — walls face from spawn rotation |
| Players walk through walls | `barrier.enabled: true`; barriers only fill air — solid arena blocks are not overwritten |
| Ready-up does nothing | `ready-up.enabled: true`; left-click **barrier** (not display entity); duel countdown active |
| Ready-up in party | Not implemented — duel matches only |
| Hold time wrong in party | Driven by `party.countdown-time`, not `hold_duration` |
| Sounds missing | `sounds.*.enabled` and valid `key`; check client resource pack / sound settings |
| Persist blocks left behind | Persist flags + `close_animation: true`; reload or match end calls cleanup |
| Changes ignored | `/swiftcore reload fencev2` (not just `/reload` of another plugin) |

Enable SwiftCore debug mode for `[FenceV2 Debug]` log lines (spawn counts, tick schedule, skipped reasons).

---

## See also

- [Match Settings](CONFIG_MATCH_SETTINGS.md) — countdown, match-found effects, legacy `door-animation`
- [Party Settings](CONFIG_PARTY_SETTINGS.md) — `party.countdown-time` (party fence hold sync)
- [Arena Settings](CONFIG_ARENA_SETTINGS.md) — spawn positions `pos1` / `pos2`
- [Kit Mechanics & Rules](CONFIG_KIT_MECHANICS.md) — kit names for `disabled-kits`
