# Arena Settings (`config.yml` → `arena`)

This page documents the **`arena`** section of `plugins/SwiftCore/config.yml` (lines 765–775). These settings control **match/party arena boundary enforcement**, **BUILD arena reset on startup**, and the **grace period before FFA auto-reset timers run**.

**File:** `plugins/SwiftCore/config.yml`

**Related per-arena data:** `plugins/SwiftCore/data/arenas.yml` (bounds, FFA flag, auto-reset interval via `/arena autoreset`)

**Reload:** Outbound keys are cached in `ArenaListener` at startup — **restart the server** after changing boundary settings. Startup reset and auto-reset delay are also read at enable time.

---

## Quick reference

| Key | Type | Default | Purpose |
| --- | --- | --- | --- |
| `instant-kill-arena-outbound` | boolean | `true` | Kill immediately when leaving duel/party bounds |
| `delay-kill-outbound.enabled` | boolean | `false` | Grace timer before boundary death (duels/party) |
| `delay-kill-outbound.delay` | int (seconds) | `10` | Countdown length |
| `delay-kill-outbound.title` | string | warning title | Title each tick (`%time%`) |
| `delay-kill-outbound.subtitle` | string | return subtitle | Subtitle each tick (`%time%`) |
| `delay-kill-outbound.actionbar` | string | warning actionbar | Action bar each tick (`%time%`) |
| `delay-kill-outbound.sound` | string | `BLOCK_NOTE_BLOCK_PLING` | Sound each tick |
| `reset-on-startup` | boolean | `false` | Paste all BUILD arena schematics on startup |
| `auto-reset-startup-delay` | int (seconds) | `480` | Wait before FFA auto-reset timers start |

---

## Arena vs FFA boundaries

SwiftCore has **two separate outbound systems**:

| Context | Config section | Handler |
| --- | --- | --- |
| Duels, bot duels, party games | **`arena`** (this page) | `handleArenaOutbound()` |
| Free-for-all | **`free-for-all`** | `handleFFAOutbound()` |

FFA outbound (teleport-back, instant kill, delay actionbar) is documented in [Free For All Settings](CONFIG_FFA_SETTINGS.md). Changing `arena.*` does **not** affect FFA players.

```text
Player leaves cuboid bounds
        │
        ├─ In FFA?          → free-for-all.* settings
        │
        └─ In duel/party?   → arena.* settings (this page)
                 │
                 ├─ Bridge/Bedwars duel (horizontal exit) → teleport + temp spectate (NOT arena.*)
                 └─ Other kits → instant kill OR delay-kill countdown
```

---

## Default config

```yaml
arena:
  instant-kill-arena-outbound: true
  delay-kill-outbound:
    enabled: false
    delay: 10
    title: "&cReturn to arena!"
    subtitle: "&eReturn to arena in &c%time%s"
    actionbar: "&cReturn to safe zone or you will be killed! &e%time%s"
    sound: "BLOCK_NOTE_BLOCK_PLING"
  reset-on-startup: false
  auto-reset-startup-delay: 480
```

---

## Outbound boundary flow (duels & party)

When a player in an **active duel** or **party game** moves outside the arena cuboid (`pos1`/`pos2` or centre-based bounds):

```text
Leave bounds (horizontal)
        │
        ├─ Duel + Bridge/Bedwars kit → centre teleport + 5s temp spectate respawn (ignores arena.*)
        │
        └─ Otherwise → handleArenaOutbound()
                 │
                 ├─ Round locked (countdown/ending)? → cancel any countdown, no kill
                 │
                 ├─ instant-kill=true OR delay-kill=false → messages.arena-boundary-death + setHealth(0)
                 │
                 └─ instant-kill=false AND delay-kill=true
                          → title/subtitle/actionbar/sound each second
                          → return inside bounds? cancel countdown
                          → timer hits 0? arena-boundary-death + setHealth(0)
```

**Death message:** `messages.yml` → `messages.arena-boundary-death` (not configurable in `config.yml`).

**Returning in time:** Player sees a hardcoded green chat line: `✓ You returned to the arena!` and the countdown stops.

---

## `instant-kill-arena-outbound`

**Type:** boolean · **Default:** `true`

When `true`, leaving duel/party bounds **kills the player immediately** (`player.setHealth(0)`), triggering normal match death handling.

When `false`, outbound behavior depends on `delay-kill-outbound.enabled`:

| `instant-kill` | `delay-kill.enabled` | Result |
| --- | --- | --- |
| `true` | any | Instant kill |
| `false` | `false` | Instant kill (delay disabled = no grace) |
| `false` | `true` | Grace countdown with UI |

**Example — strict boundaries (default competitive feel):**

```yaml
arena:
  instant-kill-arena-outbound: true
```

**Example — grace period before death:**

```yaml
arena:
  instant-kill-arena-outbound: false
  delay-kill-outbound:
    enabled: true
    delay: 10
```

---

## `delay-kill-outbound`

Grace timer for **duels and party games** when instant kill is off and delay is enabled.

### `enabled`

**Type:** boolean · **Default:** `false`

Must be `true` **and** `instant-kill-arena-outbound: false` for the countdown to run.

### `delay`

**Type:** integer (seconds) · **Default:** `10` in config (`5` in code fallback if key missing)

Seconds before death. Updates every **1 second** (20 ticks). `%time%` in text fields is replaced with remaining seconds.

### `title`, `subtitle`, `actionbar`, `sound`

Shown **each second** while outside bounds. Empty strings skip that element. Colors use `&` codes.

Invalid `sound` names are silently ignored.

**Example — loud warning with pling:**

```yaml
arena:
  instant-kill-arena-outbound: false
  delay-kill-outbound:
    enabled: true
    delay: 15
    title: "&c&lOUT OF BOUNDS"
    subtitle: "&7Back in &e%time%&7s"
    actionbar: "&cReturn now! &e%time%s"
    sound: "BLOCK_NOTE_BLOCK_BASS"
```

---

## Bridge / Bedwars exceptions

Kit rules **`BRIDGE`** and **`BEDWARS`** change outbound behavior in **duels** (not the same as `arena.*` keys):

| Situation | Duel behavior |
| --- | --- |
| Fall below `killBelowY` | Void kill credit / respawn flow (bed destroyed → real death) |
| Walk outside cuboid horizontally | Teleport to centre → temp spectate → respawn at spawn after 5s |

Party games use `handleArenaOutbound()` for horizontal exits (bridge/bedwars do **not** get the duel centre-teleport bypass). Void (`killBelowY`) still uses kit-specific respawn or instant death.

See [Kit Mechanics & Rules](CONFIG_KIT_MECHANICS.md) for bridge/bedwars kit rules.

---

## `reset-on-startup`

**Type:** boolean · **Default:** `false`

When `true`, on server start SwiftCore queues a **paste reset** for every **BUILD** arena that:

1. Has `corner1` and `corner2` set
2. Has a matching FAWE schematic in the clipboards folder

Requires **FastAsyncWorldEdit (FAWE)**. If FAWE is missing, startup reset is skipped with a log message.

Reset runs **3 seconds** after enable (`60 ticks` delay) so worlds can load first.

**When to use:** Shared host restarts where BUILD arenas (SkyWars, Sumo platforms, etc.) should return to a clean schematic state without manual `/arena reset`.

**Example:**

```yaml
arena:
  reset-on-startup: true
```

Manual reset anytime: `/arena reset <name>`.

---

## `auto-reset-startup-delay`

**Type:** integer (seconds) · **Default:** `480` (8 minutes)

After the server starts, FFA **per-arena auto-reset timers** do nothing until this grace period elapses. Prevents immediate mass resets right after reboot while players are still joining.

The background checker (`ArenaAutoResetTask`) runs on an interval (default **60 seconds** via `arena.auto-reset-check-interval` in code — **not** in the shipped `config.yml`; add manually to tune).

**Per-arena interval** is **not** in `config.yml`. Set it in-game:

```text
/arena autoreset <arenaname> <seconds>
```

Requirements for an arena to auto-reset:

- FFA enabled on the arena (`/arena ffa`)
- `autoResetTime > 0` in `arenas.yml`
- Timer expired since last reset
- Server uptime past `auto-reset-startup-delay`

**Example — shorter grace after restart:**

```yaml
arena:
  auto-reset-startup-delay: 120   # 2 minutes
```

---

## Reload behavior

| Key(s) | `/swiftcore reload config` | Notes |
| --- | --- | --- |
| `instant-kill-arena-outbound`, `delay-kill-outbound.*` | **No** | Cached in `ArenaListener.cacheConfig()` at startup only |
| `reset-on-startup` | **No** | Read once on enable |
| `auto-reset-startup-delay` | **No** | Read when `ArenaAutoResetTask` is constructed |

**Restart the server** after editing this section.

---

## Dynamic arena generation

Demand-driven arena generation is configured separately in
`plugins/SwiftCore/miscellaneous/dynamicarena.yml`. It reuses the existing
FAWE copy/paste pipeline; no alternate world generator is used.

Set `enabled: true` to discover sources automatically. Every persisted,
fully configured static arena that is not FFA becomes a source family.
Event-enabled arenas supply only the EVENT pool; all other sources supply
the GENERAL pool. Generated arenas are never treated as sources.

```yaml
enabled: true
spacing: 500
ready-cache: 1
acquisition-timeout-seconds: 30
name-prefix: dynamic_

lifecycle:
  mode: persistent
  maximum-generated: 0
  idle-delay-seconds: 300
  trim-interval-seconds: 60
```

Static source arenas remain in normal matchmaking. Consumers always try the
existing static and provisioned generated arenas first. Generation begins only
after that synchronous lookup finds no compatible AVAILABLE arena and submits
an asynchronous acquisition request. Startup and reload do not pre-generate
copies.

After real demand touches a source family, `ready-cache: 1` may maintain one
AVAILABLE generated copy for that family in the background; larger values
maintain that many. Untouched families are not filled, and merely reserving or
releasing an arena does not create first-time demand.

Each copy is pasted in its source arena's world, at the same anchor and along
the +X axis. The root `spacing` key controls the offset: slot zero starts at
`+spacing`, then `+2 * spacing`, and so on.
Persisted slot and region metadata are reused after restart, occupied slots
and overlapping regions are skipped, and arenas in different worlds do not
block one another.

Generation validates every automatically discovered source and destination,
keeps the new arena disabled while copying and preparing reset/elevator
assets, and only makes it available after every required step succeeds. FAWE
generation jobs are serialized through a global FIFO queue.

When dynamic arenas are enabled, every fully configured static NON_BUILD
source is prepared asynchronously. SwiftCore loads its existing `.schem`, or
captures the live source region once and persists a new schematic when none
exists. Captures are serialized to avoid a burst of FAWE work. Demand that
arrives during preparation waits for the source snapshot; a failed source is
reported and skipped while other compatible source families remain usable.

NON_BUILD generation always pastes the loaded clean source schematic directly.
It never copies the source's live blocks at demand time. The pasted instance
still receives translated bounds, spawns, custom positions and metadata, plus
bed and elevator asset preparation before it becomes AVAILABLE. Enabling or
reloading prepares source snapshots only—it does not generate arena instances.

For BUILD sources that are already in use, generation pastes from the existing
clean reset clipboard instead of copying live player-modified blocks. If that
clipboard is unavailable, the manager tries other compatible source families
and logs the limitation rather than copying the unsafe in-use BUILD region.
AVAILABLE BUILD sources may still use the live region under the existing BUILD
rules.

Lifecycle modes:

- `persistent`: generated arenas and their metadata/schematics survive restarts.
- `session`: generated arenas are cleared and unregistered during shutdown.
- `trim`: persistent arenas above the ready cache are removed after the idle
  delay; in-use, resetting, provisioning, and waiter-reserved arenas are never
  trimmed. `maximum-generated: 0` means unlimited.

Duels, ranked matches, bot duels, and party games first reserve existing
compatible arenas. If none are free, they wait for generation and resume
automatically. A GENERAL type+kit request can use each non-event source of the
same type that is assigned to that normal/ranked kit or has no assigned kits.
Ready generated copies are reused fairly across matching source families.
Auto-selected tournaments use only matching event source families. Exact-name
event hosting, FFA arenas, and explicit preferred-arena requests never
generate replacements.

Use `/swiftcore reload dynamicarena` (or `/swiftcore reload all`) after editing
this file. Existing in-use matches are not moved. Incomplete static arenas are
logged and excluded until corrected.

Keep every source fully set up, including bounds, spawns, BUILD reset data, and
elevator data where applicable. `spacing` should exceed the widest source
region to avoid repeated blocked-slot scans.

---

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| Delay kill never runs | `instant-kill-arena-outbound` still `true`, or `delay-kill-outbound.enabled: false` |
| FFA boundary unchanged | FFA uses `free-for-all.*`, not `arena.*` |
| Bridge duel doesn't instant-kill on exit | Expected — bridge uses centre teleport + respawn |
| Startup reset skipped | FAWE not installed, `reset-on-startup: false`, or no schematic for arena |
| FFA auto-reset fires too soon after reboot | Lower `auto-reset-startup-delay` or wait full grace period |
| Config edits ignored | Restart required (ArenaListener cache) |
| Wrong death message text | Edit `messages.yml` → `arena-boundary-death`, not `config.yml` |

---

## See also

- [Setup Guide](SETUP_GUIDE.md) — step-by-step arena, FFA, event, and tournament setup
- [Duel Economy Settings](CONFIG_DUEL_ECONOMY.md) — next section in `config.yml` (Vault / PlayerPoints rewards)
- [Free For All Settings](CONFIG_FFA_SETTINGS.md) — FFA outbound (`teleport-back-on-outbound`, FFA delay kill)
- [Match Settings](CONFIG_MATCH_SETTINGS.md) — duel rounds, void handling context
- [Party Settings](CONFIG_PARTY_SETTINGS.md) — party games use `arena.*` for horizontal outbound
- [Kit Mechanics & Rules](CONFIG_KIT_MECHANICS.md) — bridge/bedwars kit rules
- [Sign Queue Settings](CONFIG_SIGN_QUEUE.md) — preceding section in `config.yml`
- [Tournament Settings](CONFIG_TOURNAMENT_SETTINGS.md) — uses `/arena event` arenas
- [Event Settings](CONFIG_EVENT_SETTINGS.md) — next section in `config.yml` (`/event` minigames)
- [Parkour Checkpoints](CONFIG_PARKOUR.md) — pressure-plate routes per arena (`database/parkour.yml`)
- [SkyWars Loot](CONFIG_SKYWARS_LOOT.md) — tiered chest loot per arena (`database/skywars-loot.yml`)
- [Core Config Settings](CONFIG_CORE_SETTINGS.md)
