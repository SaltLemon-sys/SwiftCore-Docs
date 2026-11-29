# Setup Guide — Kits, Arenas, FFA, Events & Tournaments

Step-by-step guide for **staff** setting up SwiftCore content in-game. This covers the commands and order of operations; config tuning is in the linked `CONFIG_*.md` pages.

**Permission:** Most setup commands need `swiftcore.arena` and/or `swiftcore.admin`. See [Commands reference](COMMANDS.md).

**Data files:**

| File | What it stores |
| --- | --- |
| `data/arenas.yml` | Arena positions, kits, FFA/event flags, custom spawns |
| `data/kits/` | Kit inventories and rules |
| `database/parkour.yml` | Parkour checkpoint plates |
| `database/skywars-loot.yml` | SkyWars chest tiers per arena |

---

## Overview — what uses an arena

```text
                    ┌─────────────────────────────────────┐
                    │         /arena create + setup        │
                    │  pos1, pos2, centre, corner1/2      │
                    └─────────────────┬───────────────────┘
                                      │
          ┌───────────────────────────┼───────────────────────────┐
          │                           │                           │
          ▼                           ▼                           ▼
   /arena kits (assign)      /arena ffa (toggle)         /arena event (toggle)
          │                           │                           │
          ▼                           ▼                           ▼
   Queue / duel / ranked      /ffa <arena> [pos]        /event host …
   Party games                Random FFA (config)        (event-only arenas)
          │                                                   │
          └───────────────────────┬───────────────────────────┘
                                  ▼
                         /tournament host …
                    (prefers event arenas, falls back to duel arenas)
```

**Mutually exclusive modes per arena:**

| Mode | Command | Duel queue? | FFA? | Event host? |
| --- | --- | --- | --- | --- |
| **Duel** (default) | — | Yes | No | No |
| **FFA** | `/arena ffa <name>` | No | Yes | No |
| **Event/Tournament reserve** | `/arena event <name>` | No | No | Yes (required for `/event`) |

You cannot enable FFA and event mode on the same arena. Disable one before enabling the other.

---

## Prerequisites

| Requirement | Used for |
| --- | --- |
| **FastAsyncWorldEdit (FAWE)** | BUILD arena schematics, `/arena reset`, `/arena copypaste`, tournament/event BUILD resets |
| **PlaceholderAPI** (optional) | Tab/scoreboard `%swiftcore_*%` placeholders |
| **`swiftcore.arena`** | All `/arena` subcommands |
| **`swiftcore.admin`** | `/kit create`, `/kit setinv`, etc. |

Set lobby spawn once: `/setlobby` (permission `swiftcore.admin`).

---

## Part 1 — Create a kit

Every arena needs at least one **kit** assigned before FFA or matchmaking can use it.

### 1. Create the kit

```text
/kit create <name> <build|nonbuild>
```

- **`build`** — arena can be reset with schematics (SkyWars, Spleef, etc.).
- **`nonbuild`** — static map; no schematic reset between fights.

### 2. Set inventory and display name

```text
/kit setinv <name>          ← stand where you want, fill your inventory, run command
/kit displayname <name> <display name>
```

Optional:

```text
/kit rule <name>              ← GUI for kit rules (sumo, bedwars, parkour, etc.)
/kit permission <name> <perm> ← restrict who can queue with this kit
/kit copy <name>              ← creates ranked kit tier<name> for /ranked
```

See [Kit Mechanics & Rules](CONFIG_KIT_MECHANICS.md).

---

## Part 2 — Duel arena (queue / `/duel`)

Use this for **1v1 matchmaking**, party games, and ranked queues.

### Required positions

An arena is **complete** when all five are set (`/arena info` shows `Setup: Complete`):

| Step | Command | Purpose |
| --- | --- | --- |
| 1 | `/arena create <name> <build\|nonbuild>` | Register arena |
| 2 | Stand at **player 1 spawn** → `/arena pos1 <name>` | Fight spawn A |
| 3 | Stand at **player 2 spawn** → `/arena pos2 <name>` | Fight spawn B |
| 4 | Stand at **centre** → `/arena centre <name>` | Spectators, bridge respawn, event waiting circle |
| 5 | Stand at **boundary corner** → `/arena corner1 <name>` | Cuboid bounds + schematic region |
| 6 | Stand at **opposite corner** → `/arena corner2 <name>` | Completes bounds; BUILD arenas auto-save FAWE clipboard |

### Assign kits

```text
/arena kits <name> <kitname>
```

You can assign **multiple kits** to one arena. Matchmaking picks an arena that supports the queued kit.

Remove all assignments:

```text
/arena clearkits <name>
```

### Verify

```text
/arena info <name>
/arena teleport <name>
```

### Optional duel arena tools

| Command | Purpose |
| --- | --- |
| `/arena killbelowy <name> <y>` | Kill players below Y (void); `disable` to turn off |
| `/arena reset <name>` | Paste BUILD schematic (requires FAWE + corners) |
| `/arena update <name>` | Re-snapshot BUILD schematic after map edits |
| `/arena copypaste <source> <newName>` | Duplicate map + positions at your location |
| `/arena rename <old> <new>` | Rename arena |
| `/arena group set <arena> <group>` | Pool arenas (see [Arena groups](#arena-groups)) |

Boundary behavior (instant kill vs grace timer) is in `config.yml` → `arena.*` — [Arena Settings](CONFIG_ARENA_SETTINGS.md).

---

## Part 3 — FFA arena

FFA arenas are **separate** from duel arenas. Enabling FFA blocks that arena from duels.

### Setup checklist

1. Complete **full duel setup** (pos1, pos2, centre, corner1, corner2).
2. Assign at least one kit: `/arena kits <name> <kit>`.
3. Enable FFA: `/arena ffa <name>` (toggles on/off).

```text
/arena create skywarsffa build
/arena pos1 skywarsffa
/arena pos2 skywarsffa
/arena centre skywarsffa
/arena corner1 skywarsffa
/arena corner2 skywarsffa
/arena kits skywarsffa skywars
/arena ffa skywarsffa
```

### Join FFA (players)

```text
/ffa <arenaname>
/leaveffa
```

### Custom spawn positions (FFA only)

For multi-island or hub spawns, define named positions **after** FFA is enabled:

```text
/arena setpos <arenaname> <positionname>    ← stand at spawn, run command
/arena delpos <arenaname> <positionname>
```

Players join a specific spawn:

```text
/ffa <arenaname> <positionname>
```

Example — four SkyWars islands:

```text
/arena setpos skywarsffa island1
/arena setpos skywarsffa island2
/arena setpos skywarsffa island3
/arena setpos skywarsffa island4

/ffa skywarsffa island1
```

Custom positions are stored in `data/arenas.yml` under `customPositions`. Names are **case-insensitive**.

For **Pillars of Fortune** duels/parties (non-FFA arenas), use the same storage with:

```text
/swiftcore player spawner position update <arenaname> spawn1
/swiftcore player spawner position update <arenaname> spawn2
```

See [Pillars of Fortune Settings](CONFIG_PILLARS_OF_FORTUNE.md).

### FFA auto-reset (BUILD maps)

```text
/arena autoreset <arenaname> <seconds>
```

- Requires FFA enabled.
- Use `0` to disable.
- Server waits `arena.auto-reset-startup-delay` after reboot before timers run — [Arena Settings](CONFIG_ARENA_SETTINGS.md).

### Random kit FFA

Configure in `config.yml` → `free-for-all.random-ffa`:

```yaml
free-for-all:
  random-ffa:
    enabled: true
    arenas:
      practiceffa:
        include: []      # empty = all assigned kits eligible
        exclude: []
```

Then `/ffa practiceffa` or `/ffa random [arena]` picks a random kit. See [FFA Settings](CONFIG_FFA_SETTINGS.md).

### FFA config (not in-game)

Outbound rules, respawn, countdown, combat tag: `config.yml` → `free-for-all.*` — [FFA Settings](CONFIG_FFA_SETTINGS.md).

---

## Part 4 — Event arena & hosting

Events are **staff-hosted minigames** (Sumo, Spleef, etc.) on a **single reserved arena**. Unlike tournaments, `/event host` **must** pick an event-marked arena — no fallback.

### Setup checklist

1. Full arena setup (pos1, pos2, centre, corner1, corner2).
2. **`/arena event <name>`** — marks arena event-only (cannot duel or FFA on it).
3. Kit type must match arena type (`build` kit → `build` arena).

```text
/arena create sumo1 nonbuild
/arena pos1 sumo1
/arena pos2 sumo1
/arena centre sumo1
/arena corner1 sumo1
/arena corner2 sumo1
/arena event sumo1
```

**Do not** run `/arena ffa` on event arenas.

### Host and run an event

**Permission:** `swiftcore.event.host` (host/start/cancel), `swiftcore.event.join` (join)

```text
/event host <TYPE> <arena> <maxPlayers> <kit>
/event join
/event start
/event info
/event cancel
```

**Event types:** `SUMO`, `SPLEEF`, `TNT_RUN`, `GULAG`, `BRACKETS`

**Example:**

```text
/event host SUMO sumo1 16 sumo
/event join
/event start
```

| Phase | What happens |
| --- | --- |
| Host | Arena locked (`IN_USE`); must be `AVAILABLE` |
| Join | Players placed in circle around **centre** |
| Start | 3s delay → random 1v1 pair at **pos1** / **pos2** |
| Fight | Loser spectates at centre; winner waits at centre |
| End | Last player wins; arena reset; everyone returned to lobby flow |

Color Party kits are **blocked** from events.

Full behavior: [Event Settings](CONFIG_EVENT_SETTINGS.md).

---

## Part 5 — Tournament setup & hosting

Tournaments are **bracket elimination** using the normal duel system (not the event fight engine).

### Arena setup

Same physical setup as duels. **Recommended:** mark dedicated arenas with `/arena event <name>` so they are not used for queue duels.

```text
/arena create tourney1 build
/arena pos1 tourney1
/arena pos2 tourney1
/arena centre tourney1
/arena corner1 tourney1
/arena corner2 tourney1
/arena kits tourney1 nodebuff
/arena event tourney1
```

**Arena selection at host time:**

1. Available **event** arena matching kit type (`BUILD` / `NON_BUILD`)
2. Any available **event** arena
3. Regular **duel** arena for that kit

Hunter Troops and Color Party kits **cannot** be used.

### Host and run a tournament

**Permission:** `swiftcore.tournament.host`, `swiftcore.tournament.join`

```text
/tournament host <kit> <maxPlayers> [SOLO|PARTY|CLAN]
/tournament join
/tournament start
/tournament status
/tournament stop
```

**Example — solo 16-player Nodebuff:**

```text
/tournament host nodebuff 16 SOLO
/tournament join
/tournament start
```

| Type | Who joins | Win condition |
| --- | --- | --- |
| `SOLO` | Individual players | Last player |
| `PARTY` | Party owner joins whole party | Last party with a member alive |
| `CLAN` | Clan leader joins clan | Last clan with a member alive |

### Auto-host (scheduled)

Enable in `config.yml` → `tournament.auto-host`, then:

```text
/tournament autohost on
/tournament autohost status
/tournament autohost reload
```

Rewards, delays, sounds: [Tournament Settings](CONFIG_TOURNAMENT_SETTINGS.md).

---

## Arena groups (multiple copies of one map)

Use groups when you have **several identical arenas** (e.g. `nodebuff1`, `nodebuff2`, `nodebuff3`) and want shared kit/FFA/event settings.

```text
/arena group set nodebuff1 nodebuff
/arena group set nodebuff2 nodebuff
/arena group set nodebuff3 nodebuff
/arena group display nodebuff "&bNodebuff Arenas"
/arena group sync nodebuff1
/arena group info nodebuff
```

- **`group set`** — add arena to a group ID.
- **`group sync <sourceArena>`** — copy **non-location** settings (kits, FFA flag, event flag, auto-reset, killBelowY) from source to all group members.
- **Positions are per-arena** — each copy still needs its own pos1/pos2/centre/corners.

When you `/arena kits` or `/arena ffa` on one grouped arena, settings sync to the group automatically.

---

## Optional — Parkour checkpoints

For kits with **`parkour: true`** kit rule:

```text
/parkour <arena> checkpoint1    ← then click a pressure plate
/parkour <arena> checkpoint2
/parkour <arena> list
/parkour <arena> clear
```

Checkpoints must be reached **in order** during duels/party games. Data: `database/parkour.yml`. See [Parkour Checkpoints](CONFIG_PARKOUR.md).

---

## Optional — Pillars of Fortune

Minigame kit rule: random items every 5 seconds on a pre-built pillar map. SwiftCore does **not** generate pillars or walls — build the arena yourself.

1. Create arena and set positions (`pos1`, `pos2`, `centre`, corners, `killbelowy`).
2. Stand on each player pillar and save spawns:
   ```text
   /swiftcore player spawner position update <arena> spawn1
   /swiftcore player spawner position update <arena> spawn2
   ```
3. Create kit and enable rule **`pillarsoffortune`** via `/kit rules <kit>`.
4. Assign kit: `/arena kits <arena> <kit>`.
5. Configure item pool in `miscellaneous/pillaroffortune.yml` and reload:
   ```text
   /swiftcore reload pillaroffortune
   ```

Full details: [Pillars of Fortune Settings](CONFIG_PILLARS_OF_FORTUNE.md).

---

## Optional — Lobby effects

Apply potion effects while players are in the lobby (removed instantly when they enter a match, FFA, party, spectate, etc.).

1. Set lobby: `/setlobby`
2. Edit `miscellaneous/lobbyeffect.yml`
3. Reload: `/swiftcore reload lobbyeffect`

Full details: [Lobby Effect Settings](CONFIG_LOBBY_EFFECT.md).

---

## Optional — SkyWars loot tiers

For BUILD FFA / SkyWars-style arenas, tier chest loot is configured in `database/skywars-loot.yml` per arena name — not via `/arena`. See [SkyWars Loot](CONFIG_SKYWARS_LOOT.md).

---

## Quick reference — `/arena` commands

| Command | Description |
| --- | --- |
| `create <name> <build\|nonbuild>` | New arena |
| `delete <name>` | Remove arena |
| `list` / `info <name>` | List or inspect |
| `pos1` / `pos2` / `centre` | Spawns and centre |
| `corner1` / `corner2` | Bounds + BUILD schematic |
| `kits <name> <kit>` | Assign kit (repeat for multiple) |
| `clearkits <name>` | Remove all kits |
| `ffa <name>` | Toggle FFA mode |
| `event <name>` | Toggle event/tournament reserve |
| `setpos <name> <pos>` | FFA custom spawn |
| `delpos <name> <pos>` | Remove custom spawn |
| `autoreset <name> <sec>` | FFA auto-reset interval |
| `reset <name\|all>` | Paste schematic |
| `teleport <name>` | TP to centre |
| `copypaste <source> <new>` | Duplicate arena at your location |
| `update <name>` | Refresh BUILD schematic |
| `killbelowy <name> [y\|disable]` | Void kill height |
| `rename <old> <new>` | Rename |
| `group set/remove/display/info/sync` | Arena pooling |

Full command list: [Commands reference](COMMANDS.md).

---

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `Setup: Incomplete` | Set all five positions; `/arena info` shows missing |
| `Arena must have an assigned kit` (FFA) | `/arena kits <name> <kit>` before `/arena ffa` |
| Cannot enable event — already FFA | `/arena ffa <name>` again to disable, then `/arena event` |
| `/ffa` says not FFA mode | Run `/arena ffa <name>` |
| `/ffa` position not found | `/arena setpos` only works when FFA enabled; check spelling |
| `/event host` arena not in tab | Arena needs `/arena event <name>` |
| Event arena not free | Wait for event to end or `/event cancel` |
| Kit type mismatch on event | Match `build`/`nonbuild` on kit and arena |
| Tournament no arena | Add `/arena event` arena with matching kit type, or regular duel arena |
| Reset does nothing | Install FAWE; set corner1/corner2; BUILD type for normal reset |
| Duel uses wrong arena | Assign kit with `/arena kits`; check arena not FFA/event-only |
| Group arenas out of sync | `/arena group sync <sourceArena>` |

---

## See also

- [Commands reference](COMMANDS.md) — all player and admin commands
- [Arena Settings](CONFIG_ARENA_SETTINGS.md) — boundary death, startup reset
- [FFA Settings](CONFIG_FFA_SETTINGS.md) — join/respawn/outbound config
- [Event Settings](CONFIG_EVENT_SETTINGS.md) — event flow and placeholders
- [Tournament Settings](CONFIG_TOURNAMENT_SETTINGS.md) — rewards, auto-host, delays
- [Kit Mechanics & Rules](CONFIG_KIT_MECHANICS.md) — sumo, bedwars, bridge, etc.
- [Lobby Effect Settings](CONFIG_LOBBY_EFFECT.md) — lobby potion effects
- [Pillars of Fortune Settings](CONFIG_PILLARS_OF_FORTUNE.md) — random item drop mode
- [Placeholders reference](PLACEHOLDERS.md) — scoreboard/tab tokens
- [Match Settings](CONFIG_MATCH_SETTINGS.md) — duel rounds, queue behavior
