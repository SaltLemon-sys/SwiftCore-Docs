# Match Settings (`config.yml` → `match`)

This page documents the **`match`** section of `plugins/SwiftCore/config.yml` (lines 49–186). These settings control duel/queue match timing, rounds, spectator behavior, inventory viewing, countdown presentation, command blocking during fights, match-found effects, start elevators, and round transitions.

**File:** `plugins/SwiftCore/config.yml`

**Reload:** `/swiftcore reload config` (refreshes `DuelManager`, `MatchFoundEffects`, and `ArenaElevatorManager` caches)

---

## Quick reference

| Group | Keys | Unit |
| --- | --- | --- |
| Timing | `countdown-time`, `spectator-time`, `max-fight-duration`, `duel-request-expiry` | seconds |
| Rounds | `duel-max-rounds`, `queue-default-rounds`, `first-to` | count / boolean |
| Combat UX | `inv-see`, `bed-status`, `kit-colored-armor`, `disabled-commands`, `sounds` | mixed |
| Animations | `start-elevator`, `round-rewind`, `match-found` | ticks / boolean |
| Countdown UI | `titles`, `final-title` | title maps |

---

## Overview — what happens in a match

```text
Queue match found / duel accepted
        │
        ▼
match-found effects (title, blindness, totem, delay)
        │
        ▼
Teleport to arena → optional start-elevator / door or fence animation
        │
        ▼
Countdown (match.titles + match.sounds.countdown)
        │
        ▼
Fight starts (match.final-title + match.sounds.start)
        │
        ├─ Round ends → optional round-rewind animation → next round
        └─ Match ends → loser spectates (spectator-time) → cleanup
```

---

## Core timing

### `countdown-time`

**Type:** integer (seconds) · **Default:** `4`

Seconds used for the pre-fight countdown. Each second can show one entry from `match.titles` (one title/subtitle pair per second, 20 ticks each).

**Effective countdown length:**

```text
displayed seconds = min(countdown-time, number of entries in match.titles)
```

**Example — classic 3-2-1:**

```yaml
match:
  countdown-time: 4
  titles:
    - title: ""
      subtitle: "&e➌"
    - title: ""
      subtitle: "&e➋"
    - title: ""
      subtitle: "&e➊"
```

With 3 title entries and `countdown-time: 4`, players see 3, 2, 1 (3 seconds), then the fight starts.

**Also used by:** `match.start-elevator.sync-with-countdown` (elevator duration can follow countdown length).

---

### `spectator-time`

**Type:** integer (seconds) · **Default:** `5`

After the **losing player** is eliminated in the **final round** of a duel, they fly/spectate at arena center for this many seconds before the match fully ends and both players return to lobby flow.

**Skipped when:** the kit uses Bridge rules (bridge kits end immediately).

**Example:**

```yaml
match:
  spectator-time: 8
```

Loser gets 8 seconds to watch the winner before post-match cleanup.

---

### `max-fight-duration`

**Type:** integer (minutes) · **Default:** `30`

Maximum time a duel/queue match can run before timing out. Per-kit overrides exist under `kit-rules.max-fight-duration.<kit>` in `config.yml`.

**Example:**

```yaml
match:
  max-fight-duration: 15

kit-rules:
  max-fight-duration:
    nodebuff: 10
    boxing: 5
```

`nodebuff` matches cap at 10 minutes; others use 15 unless overridden.

---

### `duel-request-expiry`

**Type:** integer (seconds) · **Default:** `60`

How long an incoming duel request stays valid before it expires automatically.

**Example:**

```yaml
match:
  duel-request-expiry: 120
```

Players have 2 minutes to accept a duel request.

---

## `crafting-in-fight`

**Type:** boolean · **Default:** `false`

Listed in `config.yml` but **not read by plugin code**. Crafting during fights is controlled per kit by **`kit-rules`** → `crafting` (Kit rule `CRAFTING`).

**Use instead:**

```yaml
kit-rules:
  crafting:
    default: false
    nodebuff: false
    builduhc: true
```

---

## `inv-see` — view opponent inventory

Shows a clickable chat link during duels so players can inspect the opponent's inventory in a read-only GUI.

```yaml
match:
  inv-see:
    enabled: true
    click-text: "&#FFD54F⏵ [ &nᴠɪᴇᴡ ɪɴᴠ&#FFD54F ] ⏴"
    hover-text: "&#FFD54F🔍 &#FFFFF0Click to see %opponent%'s inventory"
    gui-title: "&#FFB800%opponent%'s Inventory"
```

| Key | Purpose |
| --- | --- |
| `enabled` | Master toggle for inv-see links and GUI |
| `click-text` | Clickable text in chat (supports hex `&#RRGGBB`) |
| `hover-text` | Hover tooltip; `%opponent%` = other player's name |
| `gui-title` | Read-only inventory GUI title |

**Disable example:**

```yaml
match:
  inv-see:
    enabled: false
```

---

## `bed-status`

Symbols shown in scoreboard/tab placeholders for bedwars-style bed state.

```yaml
match:
  bed-status:
    alive: "✅"
    destroyed: "❌"
```

Used by PlaceholderAPI placeholders such as bed status in fight contexts. Customize for your server's emoji/style:

```yaml
match:
  bed-status:
    alive: "&a✓"
    destroyed: "&c✗"
```

---

## `kit-colored-armor`

**Type:** boolean · **Default:** `true`

When enabled, players in duels/party fights can receive team-colored armor (red/blue) based on team assignment instead of only the raw kit layout.

**Example:**

```yaml
match:
  kit-colored-armor: true
```

Set `false` if kits should always look exactly as defined in the kit editor with no team dye overlay.

---

## Rounds

### `duel-max-rounds`

**Type:** integer · **Default:** `20`

Maximum rounds allowed when:

- Sending duel requests (GUI dialog slider, custom rounds, `/duel` tab complete)
- Validating round counts

**Example:**

```yaml
match:
  duel-max-rounds: 10
```

Players cannot request best-of more than 10 through the GUI or commands.

---

### `queue-default-rounds`

Default round count for **queue matches** (unranked and ranked). Duel requests use the rounds the player picks; queue uses these defaults.

```yaml
match:
  queue-default-rounds:
    unranked:
      default: 1
      kits:
        nodebuff: 3
        debuff: 3
    ranked:
      default: 1
      kits:
        tiernodebuff: 3
        nodebuff: 3
```

| Path | Meaning |
| --- | --- |
| `unranked.default` | Default for normal queue kits |
| `unranked.kits.<kit>` | Override per kit name (case-insensitive) |
| `ranked.default` | Default for ranked queue |
| `ranked.kits.<kit>` | Override; keys can be `nodebuff`, `tiernodebuff`, etc. |

**Example behavior:**

- `/queue nodebuff` → best-of **3** (override)
- `/queue tank` → best-of **1** (default)
- Ranked `tiertank` → uses `ranked.default` unless overridden

Kit name lookup tries: exact name → name without `tier` prefix → `tier` + name.

---

### `first-to`

**Type:** boolean · **Default:** `false`

Controls how round wins are counted to end a match.

| Value | `rounds: 5` means |
| --- | --- |
| `false` (default) | **Best-of-N** — first to **3** wins (majority of 5) |
| `true` | **First-to-N** — first to **5** round wins wins the match |

**Applies to:** duel requests, ranked queue, party FFA, party split, party vs party.

**Example — first-to-5 duels:**

```yaml
match:
  first-to: true
```

A duel sent as 5 rounds ends when someone reaches **5** round wins, not 3.

**Example — classic esports best-of:**

```yaml
match:
  first-to: false
```

5-round duel = first to 3 round wins.

---

## `start-elevator`

Raises spawn platforms at match start using block displays / levitation (requires setup with FAWE schematics when enabled).

```yaml
match:
  start-elevator:
    enabled: false
    radius: 1
    depth: 5
    sync-with-countdown: true
    duration-ticks: 60
    levitation-amplifier: 1
    platform-offset: 0.5
    platform-material: IRON_BLOCK
    smooth: true
    update-interval: 2
    teleport-duration: 3
    easing: "ease-in-out"
    teleport-to-spawn-on-finish: false
    restore-before-finish-ticks: 20
    restore-timeout-ticks: 40
    sound: BLOCK_PISTON_EXTEND
    sound-volume: 1.0
    sound-pitch: 1.0
    disabled-kits:
      - nodebuff
      - boxing
      - sumo
```

| Key | Description |
| --- | --- |
| `enabled` | Master toggle |
| `radius` | Platform radius around spawn (blocks) |
| `depth` | Blocks below spawn included in schematic |
| `sync-with-countdown` | If true, elevator timing aligns with `countdown-time` |
| `duration-ticks` | Elevator animation length when not synced |
| `levitation-amplifier` | Levitation effect strength during rise |
| `platform-offset` | Vertical offset for the moving platform |
| `platform-material` | Block type shown on the elevator |
| `smooth` | Client-side BlockDisplay interpolation |
| `update-interval` | Ticks between position updates (higher = less CPU) |
| `teleport-duration` | Smooth teleport steps (max 59) |
| `easing` | Movement curve (`ease-in-out`, etc.) |
| `teleport-to-spawn-on-finish` | Teleport players to spawn when elevator finishes |
| `restore-before-finish-ticks` | Restore arena blocks before cleanup |
| `restore-timeout-ticks` | Backup restore if normal callback is slow |
| `sound` / `sound-volume` / `sound-pitch` | Elevator sound |
| `disabled-kits` | Kits that skip the elevator |

**Enable example:**

```yaml
match:
  start-elevator:
    enabled: true
    sync-with-countdown: true
    platform-material: GLASS
    disabled-kits:
      - sumo
```

**Note:** FastAsyncWorldEdit is required to auto-generate elevator schematics. Use arena setup commands after enabling.

---

## `round-rewind`

Arc animation when moving players back to spawn between **multi-round** duel rounds.

```yaml
match:
  round-rewind:
    enabled: false
    duration-ticks: 60
    arc-height: 4.0
    particles: true
    disabled-kits:
      - nodebuff
      - boxing
      - sumo
```

| Key | Description |
| --- | --- |
| `enabled` | Toggle arc rewind between rounds |
| `duration-ticks` | Animation length (minimum 20) |
| `arc-height` | Peak height of the arc path |
| `particles` | Portal particles along the path |
| `disabled-kits` | Kits that teleport instantly instead |

**Example — smooth rewind for UHC, instant for fast kits:**

```yaml
match:
  round-rewind:
    enabled: true
    duration-ticks: 40
    arc-height: 3.0
    disabled-kits:
      - nodebuff
      - boxing
      - sumo
      - stickfight
```

---

## Countdown titles and sounds

### `titles`

List of title/subtitle pairs shown **once per second** during countdown (newest/highest index shown first depending on list order — first list entry = first countdown second).

```yaml
match:
  titles:
    - title: ""
      subtitle: "&e➌"
    - title: ""
      subtitle: "&e➋"
    - title: ""
      subtitle: "&e➊"
```

**Custom branded countdown:**

```yaml
match:
  countdown-time: 5
  titles:
    - title: "&7Get ready..."
      subtitle: "&f5"
    - title: "&7Get ready..."
      subtitle: "&f4"
    - title: "&7Get ready..."
      subtitle: "&f3"
    - title: "&7Get ready..."
      subtitle: "&f2"
    - title: "&6&lGO!"
      subtitle: "&e1"
```

Each entry plays `match.sounds.countdown` once.

---

### `final-title`

Shown when the countdown finishes and the fight **starts** (first entry only).

```yaml
match:
  final-title:
    - title: ""
      subtitle: "&e🏆 &6Fight &e🏆"
```

**Example:**

```yaml
match:
  final-title:
    - title: "&a&lFIGHT!"
      subtitle: "&7Good luck"
```

Plays `match.sounds.start` when shown.

---

### `sounds`

```yaml
match:
  sounds:
    countdown: "BLOCK_NOTE_BLOCK_PLING"
    start: "BLOCK_NOTE_BLOCK_CHIME"
    win: "ENTITY_PLAYER_LEVELUP"
    lose: "ENTITY_VILLAGER_DEATH"
```

| Key | When it plays |
| --- | --- |
| `countdown` | Each countdown title tick |
| `start` | Fight start (`final-title`) |
| `win` | Player wins a duel/match |
| `lose` | Player loses a duel/match |

Use Bukkit sound names or namespaced keys (e.g. `minecraft:entity.player.levelup`).

---

## `disabled-commands`

Commands blocked while a player is **in an active duel match** (exact command match, case-insensitive).

```yaml
match:
  disabled-commands:
    - '/duel'
    - '/sc'
    - '/swiftcore'
```

**Example — block queue and party during fight:**

```yaml
match:
  disabled-commands:
    - '/duel'
    - '/queue'
    - '/party'
    - '/spawn'
    - '/swiftcore'
```

Entries may be written with or without `/`. Only the **base command** is checked (first token of the message).

**Note:** FFA uses `free-for-all.disabled-commands`; party games use `party.disabled-commands`.

---

## `match-found`

Controls the experience when a **queue match** is found (and similar match-start flows): delay, titles, blindness, action bars, totem pop, and spawn animations.

```yaml
match:
  match-found:
    enabled: true
    instant-queue: false
    blindness: true
    blindness-duration: 100
    teleport-delay: 60
    title: "&6&lMATCH FOUND"
    subtitle: "&eGet ready to fight!"
    sound: "ENTITY_EXPERIENCE_ORB_PICKUP"
```

### Top-level keys

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | Master toggle for match-found effects |
| `instant-queue` | boolean | `false` | Skip teleport delay — start match immediately |
| `blindness` | boolean | `true` | Apply blindness while waiting |
| `blindness-duration` | int (ticks) | `100` | Blindness length (20 ticks = 1 second) |
| `teleport-delay` | int (ticks) | `60` | Wait after "match found" before arena setup |
| `start-delay` | int (ticks) | alias | Same as `teleport-delay` |
| `delay` | int (ticks) | legacy | Fallback if others unset |
| `title` / `subtitle` | string | see config | Match-found title |
| `sound` | string | orb pickup | Sound on match found |

**Priority for delay:** `teleport-delay` → `start-delay` → `delay`

**Fast matches example:**

```yaml
match:
  match-found:
    enabled: true
    instant-queue: true
    blindness: false
    teleport-delay: 0
```

**Dramatic pause example (3 seconds):**

```yaml
match:
  match-found:
    teleport-delay: 60
    blindness: true
    blindness-duration: 80
    title: "&c&lOPPONENT FOUND"
    subtitle: "&7Prepare yourself..."
```

---

### `match-found.queue-join-actionbar`

Action bar while **searching** in queue.

```yaml
match:
  match-found:
    queue-join-actionbar:
      enabled: true
      message: "%kit_sprite% &#FFD54F⚔ &#FFFFF0Searching... Kit: &#FFD54F%kit% &#FFFFF0| &#FFD54F%time%"
```

| Placeholder | Meaning |
| --- | --- |
| `%kit%` | Queue kit display name |
| `%time%` | Time spent in queue |
| `%kit_sprite%` | Inventory sprite tag from [spritequeue.yml](CONFIG_SPRITEQUEUE.md) |

---

### `match-found.match-found-actionbar`

Action bar when opponent is found.

```yaml
match:
  match-found:
    match-found-actionbar:
      enabled: true
      message: "%kit_sprite% &#8AFF80✔ &#FFFFF0Match found! Opponent: &#FFD54F%opponent% &#FFFFF0| Kit: &#FFD54F%kit%"
```

| Placeholder | Meaning |
| --- | --- |
| `%opponent%` | Other player's name |
| `%kit%` | Kit name |
| `%kit_sprite%` | Kit sprite character |

---

### `match-found.totem-animation`

Totem-style item pop effect on match found.

```yaml
match:
  match-found:
    totem-animation:
      enabled: true
      show-title: true
      sound: "ITEM_TOTEM_USE"
      item: "TOTEM_OF_UNDYING"
      kits:
        nodebuff:
          sound: "ENTITY_WITHER_SPAWN"
          item: "SPLASH_POTION"
        diamond:
          sound: "ENTITY_ENDER_DRAGON_GROWL"
          item: "DIAMOND_SWORD"
```

| Key | Description |
| --- | --- |
| `enabled` | Toggle totem animation |
| `show-title` | Show totem title overlay |
| `sound` | Global totem sound |
| `item` | Global material shown |
| `kits.<kit>.sound` | Per-kit sound override |
| `kits.<kit>.item` | Per-kit item override |

---

### `match-found.door-animation`

**Legacy cage animation** — colored glass walls that rise at spawns. When **disabled**, SwiftCore falls back to **FenceV2** (`fencev2.yml`) if that is enabled.

```yaml
match:
  match-found:
    door-animation:
      enabled: false
      front-only-rise: true
      red-block: "RED_STAINED_GLASS"
      blue-block: "BLUE_STAINED_GLASS"
      red-top-block: "RED_STAINED_GLASS"
      blue-top-block: "BLUE_STAINED_GLASS"
      width: 5
      height: 3
      depth: 3
      rise-duration: 40
      disabled-kits:
        - sumo
        - boxing
```

| Key | Used by code | Description |
| --- | --- | --- |
| `enabled` | Yes | Cage animation on/off |
| `front-only-rise` | Yes | Only front wall rises vs all walls |
| `red-block` / `blue-block` | Yes | Team wall materials |
| `red-top-block` / `blue-top-block` | Yes | Optional ceiling blocks |
| `width` / `height` / `depth` | Yes | Cage dimensions |
| `rise-duration` | Yes | Rise animation ticks |
| `disabled-kits` | Yes | Kits that skip cage |
| `red-side-block` / `blue-side-block` | No* | Listed in config; side walls use FenceV2 (`fencev2.yml`) instead |

\*Side/back wall materials for the **FenceV2** animation are configured in **`fencev2.yml`**, not here.

**Animation priority at match start:**

```text
1. door-animation.enabled (cage) → CageAnimation
2. else fencev2.yml enabled       → FenceAnimation per spawn
3. else                           → no wall animation
```

**Use cage (config):**

```yaml
match:
  match-found:
    door-animation:
      enabled: true
      red-block: RED_STAINED_GLASS
      blue-block: BLUE_STAINED_GLASS
      disabled-kits:
        - sumo
```

**Use FenceV2 instead (recommended default in bundled config):**

```yaml
match:
  match-found:
    door-animation:
      enabled: false
```

Then configure `plugins/SwiftCore/fencev2.yml` (`enabled: true`, wall sizes, timing). Reload with `/swiftcore reload fencev2`.

---

## Recommended presets

### Standard competitive duels

```yaml
match:
  countdown-time: 4
  spectator-time: 5
  duel-max-rounds: 20
  first-to: false
  kit-colored-armor: true
  match-found:
    enabled: true
    teleport-delay: 60
    blindness: true
    door-animation:
      enabled: false
```

### Fast queue (minimal delay)

```yaml
match:
  match-found:
    instant-queue: true
    blindness: false
    teleport-delay: 20
    totem-animation:
      enabled: false
```

### Bo3 nodebuff queue default

```yaml
match:
  queue-default-rounds:
    unranked:
      default: 1
      kits:
        nodebuff: 3
        debuff: 3
  first-to: false
```

### First-to ranked grind

```yaml
match:
  first-to: true
  queue-default-rounds:
    ranked:
      default: 5
```

---

## Related files and settings

| Item | Location |
| --- | --- |
| FenceV2 animation | [CONFIG_FENCEV2.md](CONFIG_FENCEV2.md) (`fencev2.yml`) |
| Per-kit fight rules | `config.yml` → `kit-rules` |
| FFA countdown/titles | `config.yml` → `free-for-all` (separate section) |
| Party countdown | `config.yml` → `party.countdown-time` |
| Queue kit sprites | [CONFIG_SPRITEQUEUE.md](CONFIG_SPRITEQUEUE.md) (`miscellaneous/spritequeue.yml`) |
| Team colors/icons | `config.yml` → `team-settings` |

---

## Troubleshooting

| Problem | Check |
| --- | --- |
| Countdown too short | `countdown-time` vs number of `titles` entries |
| No match-found delay | `instant-queue: true` or `teleport-delay: 0` |
| Cage walls not showing | `door-animation.enabled: true` |
| Fence walls not showing | `door-animation.enabled: false` + `fencev2.yml` `enabled: true` |
| Commands work in duel | `disabled-commands` list and spelling (include `/`) |
| Queue always Bo1 | `queue-default-rounds` defaults and kit overrides |
| Match ends at 3 wins in "5 rounds" | `first-to: false` = best-of; set `first-to: true` for first-to-5 |
| Inv-see link missing | `inv-see.enabled: false` or messages not using inv-see flow |
| Elevator does nothing | `start-elevator.enabled`, FAWE, arena schematics |
| Round rewind ignored | `round-rewind.enabled`, kit in `disabled-kits` |
| Changes not applied | `/swiftcore reload config` |

---

## See also

- [Core Config Settings](CONFIG_CORE_SETTINGS.md)
- [GUI Settings](CONFIG_GUI_SETTINGS.md) — queue GUI alternative to signs
- [Sign Queue Settings](CONFIG_SIGN_QUEUE.md) — physical queue signs
- [Clan Settings](CONFIG_CLAN_SETTINGS.md) — clan points from FFA kills (separate from duel-economy)
- [Match History Settings](CONFIG_MATCH_HISTORY.md) — duel results saved to DB/GUI
- [Duel Economy Settings](CONFIG_DUEL_ECONOMY.md) — Vault/PlayerPoints kill/win rewards in duels
- [Arena Settings](CONFIG_ARENA_SETTINGS.md) — duel/party boundary kill and BUILD reset
- [Free For All Settings](CONFIG_FFA_SETTINGS.md) — FFA respawn, boundaries, random kit, combat tag
- [Spectator, Team & Placeholders](CONFIG_SPECTATOR_TEAM_PLACEHOLDERS.md)
- [Kit Mechanics & Rules](CONFIG_KIT_MECHANICS.md) — bedwars, golden head, kit-rules, max-fight-duration
- [Party Settings](CONFIG_PARTY_SETTINGS.md) — party countdown, disabled commands
- [Ranked Settings](CONFIG_RANKED_SETTINGS.md) — ranked rounds, queue-default-rounds
- [Tier Ranks](CONFIG_TIER_RANKS.md) — global tier ladder, ranked enable
- [Tier Commands](CONFIG_TIER_COMMANDS.md) — ranked milestone rewards
- [Kill Messages](CONFIG_KILL_MESSAGES.md) — private kill lines on round death
- [Kill Streak](CONFIG_KILL_STREAK.md) — milestone broadcasts and streak commands
- [Random Kit Profiles](CONFIG_RANDOM_KITS.md) — `/queue randomkit` behavior
- [Sign Queue Settings](CONFIG_SIGN_QUEUE.md) — click-to-queue signs
- [Cross-Server Setup Guide](../CROSS_SERVER_SETUP.md)
- [Kit Sprites (spritequeue.yml)](CONFIG_SPRITEQUEUE.md) — queue/match-found inventory icons
- [FenceV2 Settings](CONFIG_FENCEV2.md) — per-player wall animation (`fencev2.yml`, used when cage door-animation is off)
