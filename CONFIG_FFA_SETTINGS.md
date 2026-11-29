# Free For All Settings (`config.yml` → `free-for-all`)

This page documents the **`free-for-all`** section of `plugins/SwiftCore/config.yml` (lines 188–249). These settings control FFA join/leave flow, respawn behavior, countdowns, kill feedback, arena boundary rules, random-kit FFA, and combat tagging.

**File:** `plugins/SwiftCore/config.yml`

**Reload:** `/swiftcore reload config` (reloads `FFAManager`, `FFACombatManager`, and most FFA caches)

**Note:** Outbound boundary settings (`teleport-back-on-outbound`, `instant-kill-arena-outbound`, `delay-kill-outbound`) are cached in `ArenaListener` at startup — **restart the server** after changing those keys.

---

## Quick reference

| Key | Type | Default | Purpose |
| --- | --- | --- | --- |
| `rejoin-automatically` | boolean | `true` | Auto-respawn in FFA on death |
| `ffa-countdown` | int (seconds) | `4` | Invulnerability countdown on join/respawn |
| `titles` / `final-title` | list | 3-2-1 + fight | Countdown title screens |
| `disabled-commands` | string list | duel/sc/swiftcore | Blocked commands while in FFA |
| `sounds.countdown` / `start` | string | note sounds | Countdown audio |
| `kill-death-title` | section | enabled | Kill/death titles on FFA kills |
| `teleport-back-on-outbound` | boolean | `true` | Push player back when leaving bounds |
| `instant-kill-arena-outbound` | boolean | `false` | Kill instantly on boundary exit |
| `delay-kill-outbound` | section | 5s actionbar | Grace timer before boundary death |
| `leave-countdown` | section | 3s | Stand-still timer to leave FFA |
| `random-ffa` | section | disabled | Random kit per join/respawn |
| `combat` | section | 15s tag | FFA combat timer + anti-interrupt |

---

## FFA lifecycle overview

```text
/ffa <mode> [arena-instance]
or /ffa <arena> [position]
        │
        ▼
Join → invulnerability countdown (titles + sounds)
        │
        ▼
Fight in arena bounds
        │
        ├─ Leave bounds → instant kill OR teleport back OR delay-kill timer
        ├─ /leave or leave item → leave-countdown (must stand still, not in combat)
        ├─ Kill player → kill-death-title + stats + kit refresh (or loot drop)
        └─ Die → rejoin-automatically?
                 ├─ true  → respawn at spawn + countdown + new random kit (if random FFA)
                 └─ false → leave FFA and return to lobby flow
```

---

## Cross-server arena instances and limits

`/ffa <mode>` selects the least-populated compatible instance. Use
`/ffa <mode> <arena-instance>` to select an exact SwiftCore arena by name.
The legacy `/ffa <arena> [position]` form remains supported.

```yaml
free-for-all:
  instances:
    # 0 means unlimited.
    default-limit: 100
    limits:
      nodebuff-ffa-1: 60
      nodebuff-ffa-2: 80
    reservation-ttl-seconds: 20
    count-ttl-seconds: 20
```

Lobby servers reserve a slot atomically in Redis before transfer. The arena
server validates the reservation and capacity again before admitting the
player, preventing simultaneous joins from exceeding the instance limit.

---

## `rejoin-automatically`

**Type:** boolean · **Default:** `true`

When `true`, dying in FFA **respawns the player in the same arena** with kit (and countdown) instead of kicking them out.

When `false`, death **removes** the player from FFA (same as manual leave without saving random inventory).

**Example — instant respawn FFA:**

```yaml
free-for-all:
  rejoin-automatically: true
  ffa-countdown: 3
```

**Example — one-life FFA (death = leave):**

```yaml
free-for-all:
  rejoin-automatically: false
```

---

## `ffa-countdown`

**Type:** integer (seconds) · **Default:** `4`

Invulnerability period when **joining** FFA or **respawning** after death. Shows `titles` entries (up to this many) and ends with `final-title`.

Set `0` to skip countdown and start fighting immediately.

**Example:**

```yaml
free-for-all:
  ffa-countdown: 0
```

**With titles (3-second spawn shield):**

```yaml
free-for-all:
  ffa-countdown: 4
  titles:
    - title: ""
      subtitle: "&e➌"
    - title: ""
      subtitle: "&e➋"
    - title: ""
      subtitle: "&e➊"
  final-title:
    - title: ""
      subtitle: "&a&lGO!"
```

Each title entry = 1 second. Invulnerability lasts `titles` list length × 1 second (capped by how many entries exist).

---

## `titles` and `final-title`

Same structure as duel `match.titles` — list of maps with `title` and `subtitle` keys. Supports `&` color codes.

| List | When shown |
| --- | --- |
| `titles` | Once per second during FFA countdown |
| `final-title` | When countdown ends and invulnerability wears off |

Plays `sounds.countdown` on each title tick and `sounds.start` on final title.

---

## `disabled-commands`

Commands blocked while a player is in **FFA** (exact base command match).

```yaml
free-for-all:
  disabled-commands:
    - '/duel'
    - '/queue'
    - '/party'
    - '/swiftcore'
```

**Example — block everything except chat:**

```yaml
free-for-all:
  disabled-commands:
    - '/duel'
    - '/queue'
    - '/ranked'
    - '/party'
    - '/ffa'
    - '/spawn'
    - '/swiftcore'
```

Entries work with or without `/`. Duel matches use `match.disabled-commands` separately.

---

## `sounds`

```yaml
free-for-all:
  sounds:
    countdown: "BLOCK_NOTE_BLOCK_PLING"
    start: "BLOCK_NOTE_BLOCK_CHIME"
    win: "ENTITY_PLAYER_LEVELUP"
    lose: "ENTITY_VILLAGER_DEATH"
```

| Key | Used | When |
| --- | --- | --- |
| `countdown` | Yes | Each FFA countdown title |
| `start` | Yes | Final title when fight begins |
| `win` | Yes | Fallback kill sound when `kill-death-title.kill.sound` is empty |
| `lose` | Yes | Fallback death sound when `kill-death-title.death.sound` is empty |

Use **`kill-death-title.kill.sound`** / **`death.sound`** when you want to override these feedback sounds separately.

---

## `kill-death-title`

On-screen titles when one FFA player kills another (both must be in the same FFA arena).

```yaml
free-for-all:
  kill-death-title:
    enabled: true
    kill:
      title: 'You Killed'
      subtitle: '%player%'
      sound: "ENTITY_PLAYER_LEVELUP"
    death:
      title: 'You Were Killed'
      subtitle: 'by %player%'
      sound: "ENTITY_VILLAGER_HURT"
```

| Key | Description |
| --- | --- |
| `enabled` | Master toggle |
| `kill.title` / `kill.subtitle` | Shown to the killer |
| `death.title` / `death.subtitle` | Shown to the victim |
| `kill.sound` / `death.sound` | Per-player override; empty string falls back to `free-for-all.sounds.win/lose` |

**Placeholder:** `%player%` = the other player's name.

**Styled example:**

```yaml
free-for-all:
  kill-death-title:
    enabled: true
    kill:
      title: '&a&l+1 KILL'
      subtitle: '&7You eliminated &f%player%'
      sound: "ENTITY_PLAYER_LEVELUP"
    death:
      title: '&c&lELIMINATED'
      subtitle: '&7Killed by &f%player%'
      sound: ""
```

Kill sound from `KillSoundManager` / kill effects still run separately from this config.

---

## Arena boundary (outbound) behavior

When a player in FFA leaves the arena bounds, SwiftCore picks **one** path based on these flags (priority order):

```text
1. instant-kill-arena-outbound: true  → immediate FFA death
2. teleport-back-on-outbound: true   → teleport to arena centre + warning
3. else                               → delay-kill-outbound countdown → death if not back
```

### `teleport-back-on-outbound`

**Default:** `true`

Teleports the player back to arena centre (or midpoint of pos1/pos2) and sends the boundary warning message. Most common setup.

### `instant-kill-arena-outbound`

**Default:** `false`

Instantly counts as an FFA death when touching the boundary (triggers respawn or leave depending on `rejoin-automatically`).

### `delay-kill-outbound`

Used only when **both** instant kill and teleport-back are `false`.

```yaml
free-for-all:
  teleport-back-on-outbound: false
  instant-kill-arena-outbound: false
  delay-kill-outbound:
    delay: 5
    actionbar: "&cReturn to arena in &e%time%s"
```

Shows action bar countdown; player dies if they do not re-enter bounds in time.

**Preset — hard boundary (no rubber band):**

```yaml
free-for-all:
  teleport-back-on-outbound: false
  instant-kill-arena-outbound: true
```

**Preset — rubber band (default):**

```yaml
free-for-all:
  teleport-back-on-outbound: true
  instant-kill-arena-outbound: false
```

---

## `leave-countdown`

Stand-still timer when leaving FFA (e.g. `/leave` or leave spawn item). Moving or entering combat **cancels** the leave.

```yaml
free-for-all:
  leave-countdown:
    time: 3
    actionbar: "&cLeaving FFA in &e%time%s&c..."
    cancelled: "&cLeave cancelled"
    complete: "&aYou have left the FFA arena"
```

| Key | Description |
| --- | --- |
| `time` | Seconds player must stand still |
| `actionbar` | Countdown text; `%time%` = seconds left |
| `cancelled` | Shown when leave is cancelled (moved / combat) |
| `complete` | Shown when leave finishes |

**Example — quick leave:**

```yaml
free-for-all:
  leave-countdown:
    time: 1
    actionbar: "&7Leaving in &e%time%..."
```

**Combat block:** Players in FFA combat tag cannot start leave countdown (`ffa-leave-in-combat` message from `messages.yml`).

---

## `random-ffa`

Random kit selection for configured arenas. When enabled and an arena is listed under `arenas`, `/ffa <arena>` picks a random eligible kit (same as random FFA join flow).

```yaml
free-for-all:
  random-ffa:
    enabled: true
    loot-drop: false
    save-inventory: false
    arenas:
      nodebuffffa:
        mode: "exclude"
        kits:
          - tiernodebuff
          - boxing
      uhcffa:
        mode: "include"
        kits:
          - builduhc
          - gapple
          - archer
```

### Top-level keys

| Key | Default | Description |
| --- | --- | --- |
| `enabled` | `false` | Master toggle for random FFA |
| `loot-drop` | `false` | If true, killer keeps victim loot instead of kit refresh (random FFA players only) |
| `save-inventory` | `false` | Save inventory on leave/disconnect; restore on rejoin (random FFA) |
| `arenas` | — | Per-arena kit pool rules |

### Per-arena `mode`

| Mode | Kit pool |
| --- | --- |
| `include` | **Only** kits listed under `kits` (must exist) |
| `exclude` | All server kits **except** listed ones; also excludes `tier*` kits and random-kit aliases |

Kits are further filtered by **arena type** (duel vs party vs FFA kit compatibility).

### Examples

**Random nodebuff FFA — exclude ranked/minigame kits:**

```yaml
free-for-all:
  random-ffa:
    enabled: true
    arenas:
      practiceffa:
        mode: exclude
        kits:
          - boxing
          - sumo
          - stickfight
          - tiernodebuff
```

**Only UHC kits in one arena:**

```yaml
free-for-all:
  random-ffa:
    enabled: true
    arenas:
      uhcffa:
        mode: include
        kits:
          - builduhc
          - gapple
```

**Loot-based random FFA (keep items on kill):**

```yaml
free-for-all:
  random-ffa:
    enabled: true
    loot-drop: true
    save-inventory: true
    arenas:
      lootffa:
        mode: exclude
        kits: []
```

On respawn in random FFA, a **new** random kit may be selected from the pool.

---

## `combat` — FFA combat tag

Tags players who hit each other in FFA and optionally blocks third parties from interrupting fights.

```yaml
free-for-all:
  combat:
    enabled: true
    duration: 15
    anti-interruption: true
    anti-interruption-ffa-arena:
      - nodebuffffa
      - sumoffffa
    actionbar:
      enabled: true
      message: "&7You are in combat for &f%time%&7 seconds."
```

### Keys

| Key | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Enable combat tagging |
| `duration` | `15` | Combat tag length in **seconds** per opponent pair |
| `anti-interruption` | `true` | Block hitting players not in your combat tag |
| `anti-interruption-ffa-arena` | see below | Which arenas use anti-interruption |
| `actionbar.enabled` | `true` | Show combat timer action bar |
| `actionbar.message` | combat text | `%time%` = seconds remaining |

### `anti-interruption-ffa-arena` behavior

| List state | Effect |
| --- | --- |
| **Empty** | Anti-interruption applies to **all** FFA arenas |
| **Non-empty** | Anti-interruption applies **only** to listed arena names (case-insensitive) |

The comment in default config (`Empty list = all arenas`) is correct for an **empty** list. If you add arena names, only those arenas get anti-interruption.

**Example — anti-interrupt only on main FFA:**

```yaml
free-for-all:
  combat:
    enabled: true
    duration: 20
    anti-interruption: true
    anti-interruption-ffa-arena:
      - mainffa
```

**Example — combat tag without anti-interrupt:**

```yaml
free-for-all:
  combat:
    enabled: true
    duration: 10
    anti-interruption: false
    actionbar:
      enabled: true
      message: "&cCombat: &f%time%s"
```

Combat messages (`ffa-combat-start`, `ffa-combat-end`, `ffa-combat-interruption`) come from `messages.yml`.

---

## Recommended presets

### Standard practice FFA

```yaml
free-for-all:
  rejoin-automatically: true
  ffa-countdown: 3
  teleport-back-on-outbound: true
  instant-kill-arena-outbound: false
  kill-death-title:
    enabled: true
  combat:
    enabled: true
    duration: 15
    anti-interruption: true
    anti-interruption-ffa-arena: []
```

### Hardcore boundary FFA

```yaml
free-for-all:
  rejoin-automatically: true
  teleport-back-on-outbound: false
  instant-kill-arena-outbound: true
  ffa-countdown: 0
```

### Random kit FFA hub

```yaml
free-for-all:
  rejoin-automatically: true
  random-ffa:
    enabled: true
    arenas:
      hubffa:
        mode: exclude
        kits:
          - boxing
          - sumo
          - tiernodebuff
  combat:
    enabled: true
    anti-interruption: true
```

---

## Related settings (outside this section)

| Item | Location |
| --- | --- |
| Duel outbound boundaries | `config.yml` → `arena.*` (separate from FFA) |
| FFA arena setup | `/arena` commands, FFA flag on arena |
| FFA messages | `messages.yml` (`ffa-*`, `ffa-combat-*`) |
| Kit rules in FFA | `kit-rules` in `config.yml` |
| Cross-server FFA | `cross_server` + `/ffa` transfer flow |

---

## Troubleshooting

| Problem | Check |
| --- | --- |
| Death kicks from FFA | `rejoin-automatically: false` |
| No spawn protection | `ffa-countdown: 0` or empty `titles` |
| Can't leave FFA | In combat tag; move cancels leave countdown |
| Boundary doesn't kill | `instant-kill` / `teleport-back` / `delay-kill` priority |
| Boundary changes ignored | Restart server (ArenaListener cache) |
| Random kit not applied | `random-ffa.enabled`, arena name under `arenas` |
| No eligible random kits | `include`/`exclude` lists vs actual kit names |
| Third party can hit fights | `anti-interruption` and arena list |
| `sounds.win` does nothing | Not wired — use `kill-death-title.*.sound` |
| Commands work in FFA | `disabled-commands` spelling |

---

## See also

- [Arena Settings](CONFIG_ARENA_SETTINGS.md) — duel/party outbound (`arena.*`); FFA uses this section instead
- [Clan Settings](CONFIG_CLAN_SETTINGS.md) — `points.ffa-kill` awards clan points on FFA kills
- [Match Settings](CONFIG_MATCH_SETTINGS.md) — duel countdowns and match-found (similar title structure)
- [Spectator, Team & Placeholders](CONFIG_SPECTATOR_TEAM_PLACEHOLDERS.md)
- [Kit Mechanics & Rules](CONFIG_KIT_MECHANICS.md) — kit-editor, kit-rules, FFA kit behavior
- [Party Settings](CONFIG_PARTY_SETTINGS.md)
- [Ranked Settings](CONFIG_RANKED_SETTINGS.md)
- [Tier Ranks](CONFIG_TIER_RANKS.md)
- [Random Kit Profiles](CONFIG_RANDOM_KITS.md)
- [Kill Messages](CONFIG_KILL_MESSAGES.md) — match-only; FFA uses `kill-death-title` here
- [Kill Streak](CONFIG_KILL_STREAK.md) — FFA and duel streak broadcasts
- [Core Config Settings](CONFIG_CORE_SETTINGS.md)
- [GUI Settings](CONFIG_GUI_SETTINGS.md)
- [Cross-Server Setup Guide](../CROSS_SERVER_SETUP.md)
