# SwiftCore Commands Reference

Complete reference for **every command registered** in SwiftCore (`plugin.yml`). Usage strings match the Java command executors unless noted.

**Aliases** are listed in parentheses. **Permission** `—` means no explicit check in the command handler (may still be restricted by Bukkit defaults or other plugins).

For config tied to commands, see the linked `CONFIG_*.md` pages in [See also](#see-also).

---

## Quick index

| Command | Aliases | Permission (typical) |
| --- | --- | --- |
| [`/swiftcore`](#swiftcore-sc) | `sc` | `swiftcore.admin` (most subcommands) |
| [`/kit`](#kit-kits) | `kits` | mixed — see below |
| [`/arena`](#arena) | — | `swiftcore.arena` |
| [`/queue`](#queue-q) | `q` | — |
| [`/unranked`](#unranked-ur) | `ur` | — |
| [`/leavequeue`](#leavequeue-lq) | `lq` | — |
| [`/ranked`](#ranked) | — | ranked enabled |
| [`/duel`](#duel-1v1) | `1v1` | `swiftcore.duel` (implicit) |
| [`/surrender`](#surrender-ff-forfeit-leave) | `ff`, `forfeit`, `leave` | — |
| [`/bot`](#bot) | — | `swiftcore.bot` |
| [`/openchallenge`](#openchallenge-oc) | `oc` | `swiftcore.openchallenge` |
| [`/ffa`](#ffa) | — | — |
| [`/leaveffa`](#leaveffa) | — | — |
| [`/party`](#party-p) | `p` | — |
| [`/openparty`](#openparty) | `findparty`, `parties` | — |
| [`/spectate`](#spectate) | — | — |
| [`/spectator`](#spectator-spec) | `spec` | — |
| [`/settings`](#settings) | — | — |
| [`/ranked`](#ranked) | — | — |
| [`/tournament`](#tournament-tourney) | `tourney` | join: default; host: `swiftcore.tournament.host` |
| [`/event`](#event) | — | join: default; host: `swiftcore.event.host` |
| [`/clan`](#clan) | — | admin: `swiftcore.clan.admin` |
| [`/friend`](#friend-f-friends) | `f`, `friends` | — |
| [`/matchhistory`](#matchhistory-matches-mh) | `matches`, `mh` | `swiftcore.matchhistory` |
| [`/killeffect`](#killeffect-ke-killeffects) | `ke`, `killeffects` | per-effect in `killeffects.yml` |
| [`/joinmessage`](#joinmessage-jm-joinmessages) | `jm`, `joinmessages` | per-message |
| [`/leavemessage`](#leavemessage-lm-leavemessages) | `lm`, `leavemessages` | per-message |
| [`/killsound`](#killsound-ks-killsounds) | `ks`, `killsounds` | — |
| [`/deathanimation`](#deathanimation-da-deatheffect) | `da`, `deatheffect` | per-effect |
| [`/traileffect`](#traileffect-trail-trails) | `trail`, `trails`, `traileffects` | `swiftcore.trail.*` / per trail |
| [`/parkour`](#parkour) | — | `swiftcore.parkour.setup` |
| [`/spawnitems`](#spawnitems) | — | `swiftcore.admin` |
| [`/setlobby`](#setlobby) | — | `swiftcore.admin` |
| [`/migrate`](#migrate) | — | `swiftcore.admin` |
| [`/day`](#day-night-sunset) | — | — |
| [`/night`](#day-night-sunset) | — | — |
| [`/sunset`](#day-night-sunset) | — | — |

---

## `/swiftcore` (`/sc`)

**Permission:** `swiftcore.admin` for all subcommands **except** [`invsee`](#swiftcore-invsee) (no admin check).

### `/swiftcore reload <type>`

Reloads configs, GUIs, or messages without restart.

| Type | What reloads |
| --- | --- |
| `config` | `config.yml`, duel/FFA/party/clan caches, random kits, skywars loot, kit rules projectiles, HP indicator, open challenge, match-found effects, fence animation (via match-found cache), economy, etc. |
| `messages` | `messages.yml` |
| `scoreboard` | `scoreboard.yml` — recreates scoreboards for online players |
| `duelgui` | `menus/duelgui.yml` |
| `duelrequests` | Duel requests GUI |
| `queue` | Unranked queue GUI |
| `rankedkitgui` | Ranked kit GUI |
| `rounds` | `menus/rounds.yml` |
| `spawnitems` | `spawnitems.yml` |
| `kiteditor` | Kit editor menus |
| `partymenus` | Party menu YAMLs |
| `modegui` | Mode selection GUI |
| `armortrim` | Armor trim editor |
| `shieldeditor` | Shield editor |
| `spectate` | Spectate GUI |
| `tab` | `tab.yml` |
| `fencev2` | `fencev2.yml` only |
| `killsound` | Kill sound config |
| `deathanimation` | Death animation GUI |
| `traileffect`, `trails` | Trail effect GUI |
| `openparty`, `openparties` | Open party GUI |
| `openchallenge`, `openchallenges` | `miscellaneous/miscellaneous.yml` open-challenge |
| `lobbyeffect`, `lobbyeffects` | `miscellaneous/lobbyeffect.yml` — lobby potion effects |
| `pillaroffortune`, `pillarsoffortune`, `pillars` | `miscellaneous/pillaroffortune.yml` — Pillars item pool |
| `matchhistory` | Match history GUI |
| `killeffect` | Kill effect GUI |
| `joinmessage`, `leavemessage` | Cached custom announcement menus |
| `playersettings` | Player settings GUI |
| `signqueue` | Sign queue registry |
| `menus` | All menu YAMLs + kill sound config (not full `config.yml`) |
| `all` | Everything above including limbo/cross-server config, pre-potions, lobby effects, and Pillars item pool |

For supported menu YAML files, pages, categories, MiniMessage, sprites, and examples, see [Menu System: Pages, Categories, and MiniMessage](CONFIG_MENU_SYSTEM.md).

### `/swiftcore player spawner position update <arena> <position>`

**Permission:** `swiftcore.admin`

Saves your current location as a named spawn point on an arena. Used by **Pillars of Fortune** (and stored in `data/arenas.yml` under `customPositions`).

```text
/swiftcore player spawner position update pillars1 spawn1
/swiftcore player spawner position update pillars1 spawn2
```

See [Pillars of Fortune Settings](CONFIG_PILLARS_OF_FORTUNE.md).

**Examples:**

```text
/swiftcore reload config
/swiftcore reload messages
/swiftcore reload all
```

### `/swiftcore sign <set|remove|list>`

Manage **click-to-queue** signs. Player must look at a sign within 5 blocks.

```text
/swiftcore sign set <kit> [ranked|unranked]
/swiftcore sign remove
/swiftcore sign list
```

Default queue type is **unranked** if omitted. See [Sign Queue Settings](CONFIG_SIGN_QUEUE.md).

### `/swiftcore elo <add|remove|set> <player> <amount>`

Adjust global ranked **points** for a player (offline names supported via `OfflinePlayer`).

```text
/swiftcore elo add Steve 50
/swiftcore elo set Steve 1200
```

### `/swiftcore eloreset <player>`

Resets ranked progress and per-kit tier points to 0.

### `/swiftcore rank set <player> <tier>`

Sets a player’s points to the **`min`** value of `ranked.tiers.<tier>` in `config.yml`.

```text
/swiftcore rank set Steve gold
```

### `/swiftcore monitor`

**Permission:** `swiftcore.monitor` (from cross-server config, not `swiftcore.admin`).

Prints network server list, player counts, and heartbeat status. Requires cross-server / limbo mode active.

### `/swiftcore invsee <uuid>`

**Permission:** none checked — any player who can run the command opens inventory-see GUI for the UUID.

Used internally from duel inv-see messages. Intended for staff workflows.

---

## `/kit` (`/kits`)

| Subcommand | Usage | Permission |
| --- | --- | --- |
| `create` | `/kit create <name> <build\|nonbuild>` | `swiftcore.admin` |
| `edit` | `/kit edit <name>` | — (must be in lobby, default state) |
| `delete` | `/kit delete <name>` | `swiftcore.kit.delete` |
| `list` | `/kit list` | `swiftcore.admin` |
| `give` | `/kit give <player> <kit>` | `swiftcore.admin` |
| `rule` | `/kit rule <kit>` | `swiftcore.admin` — opens rules GUI |
| `customitems` | `/kit customitems <kit>` | `swiftcore.admin.kit.customitems` |
| `copy` | `/kit copy <kit>` | `swiftcore.admin` — creates ranked `tier<kit>` |
| `displayname` | `/kit displayname <kit> <name>` | `swiftcore.admin` |
| `permission` | `/kit permission <kit> [perm\|clear]` | `swiftcore.admin` |
| `setinv` | `/kit setinv <kit>` | `swiftcore.admin` — saves your inventory as kit |
| `canbreak` | `/kit canbreak <kit> [all]` | `swiftcore.admin` — add breakable block from targeted block |

**Notes:**

- `edit` opens the kit editor GUI; blocked while in queue, duel, FFA, party, tournament, event, or spectating.
- `give` works from console; other player subcommands require a player sender.

---

## `/arena`

**Permission:** `swiftcore.arena` · **Player only**

| Subcommand | Usage |
| --- | --- |
| `create` | `/arena create <name> <build\|nonbuild>` |
| `delete` | `/arena delete <name>` |
| `list` | `/arena list` |
| `info` | `/arena info <name>` |
| `pos1` | `/arena pos1 <name>` — spawn 1 at your location |
| `pos2` | `/arena pos2 <name>` — spawn 2 |
| `centre` | `/arena centre <name>` — center / spectator point |
| `corner1` | `/arena corner1 <name>` — schematic region |
| `corner2` | `/arena corner2 <name>` |
| `kits` | `/arena kits <name> <kitname>` — assign kit |
| `clearkits` | `/arena clearkits <name>` |
| `ffa` | `/arena ffa <name>` — mark as FFA arena |
| `event` | `/arena event <name>` — mark for hosted events |
| `autoreset` | `/arena autoreset <name> <seconds>` |
| `reset` | `/arena reset <name\|all>` |
| `teleport` | `/arena teleport <name>` |
| `copypaste` | `/arena copypaste <source> <newName>` — FAWE clipboard |
| `setpos` | `/arena setpos <name> <posname>` — extra spawn point |
| `delpos` | `/arena delpos <name> <posname>` |
| `rename` | `/arena rename <name> <newname>` |
| `update` | `/arena update <name>` — refresh schematic snapshot |
| `killbelowy` | `/arena killbelowy <name> [y\|disable]` |
| `group set` | `/arena group set <arena> <group>` |
| `group remove` | `/arena group remove <arena>` |
| `group display` | `/arena group display <group> <display name>` |
| `group info` | `/arena group info <group>` |
| `group sync` | `/arena group sync <sourceArena>` |

See [Arena Settings](CONFIG_ARENA_SETTINGS.md).

---

## `/queue` (`/q`)

**Player only**

```text
/queue                    → opens queue GUI if gui.queue-gui-enabled
/queue <kit>              → join unranked queue (toggle: same kit again leaves)
/queue tier<kit>          → if ranked enabled, routes to ranked queue for base kit
```

**Blocked while:** in duel, FFA, party game, party, tournament, or event.

Random kit profiles resolve to a concrete kit on join. Requires kit permission.

**Permission note:** `swiftcore.queue.use` is declared in `plugin.yml` but **not checked** in `QueueCommand`.

See [Match Settings](CONFIG_MATCH_SETTINGS.md), [GUI Settings](CONFIG_GUI_SETTINGS.md).

---

## `/unranked` (`/ur`)

Same behavior as `/queue` — alias command sharing queue logic and GUI fallback.

---

## `/leavequeue` (`/lq`)

Leaves all unranked queues for the executing player.

---

## `/ranked`

**Player only** · Requires `ranked.enabled` in config.

```text
/ranked                         → ranked queue GUI (if enabled) or usage message
/ranked <kit>                   → join ranked queue (kit name without tier prefix)
/ranked stats                   → your ranked stats
/ranked stats <player>          → another player's stats (swiftcore.ranked.stats.others)
/ranked leave                   → leave ranked queue
```

Ranked kits are stored as `tier<kit>` internally (e.g. `/ranked nodebuff` → `tiernodebuff`).

See [Ranked Settings](CONFIG_RANKED_SETTINGS.md).

---

## `/duel` (`/1v1`)

**Player only**

```text
/duel <player>                      → open duel kit/round GUI for target
/duel <player> <kit>                → send request with kit
/duel <player> <kit> <rounds>       → send request with rounds (1..match.duel-max-rounds)
/duel accept                        → open duel requests GUI (or accept cross-server)
/duel accept <player>               → accept that player's request
```

**Rules:**

- Cannot use ranked kits (`tier*`) in direct duels.
- Random kit profiles resolve when sending.
- Target must have duel requests enabled (`/settings duelrequest`).
- Cross-server duels work when limbo/cross-server is configured.

See [Match Settings](CONFIG_MATCH_SETTINGS.md), [Duel Economy](CONFIG_DUEL_ECONOMY.md).

---

## `/surrender` (`/ff`, `/forfeit`, `/leave`)

Forfeits the current activity:

1. Bot duel (if in bot match)
2. Party game (if in party fight)
3. Normal duel (otherwise)

```text
/surrender
```

---

## `/bot`

**Permission:** `swiftcore.bot` · Requires **PracticeBot** addon.

```text
/bot <name> <kit>
```

Bot name: 1–16 characters, `[A-Za-z0-9_]`. Opens difficulty GUI if configured, else starts duel immediately.

---

## `/openchallenge` (`/oc`)

**Permission:** `swiftcore.openchallenge` to create

```text
/openchallenge <kit>
/openchallenge accept <uuid>
```

Broadcasts a public duel invite. See [Open Challenge Settings](CONFIG_OPEN_CHALLENGE.md).

---

## `/ffa`

**Player only**

```text
/ffa <arena> [position]       → join FFA arena (optional named spawn)
/ffa random                   → random kit on configured random FFA arena
/ffa random <arena>           → random kit on specific random-FFA arena
```

**Blocked while:** already in FFA, duel, queue, party, kit editor, tournament, or event.

See [FFA Settings](CONFIG_FFA_SETTINGS.md).

---

## `/leaveffa`

Leaves the current FFA arena and returns to lobby flow.

---

## `/party` (`/p`)

**Player only** — no `swiftcore.party.use` check in code.

### Management

| Subcommand | Usage |
| --- | --- |
| `create` | `/p create` |
| `invite` | `/p invite <player>` |
| `join` | `/p join <owner>` |
| `leave` | `/p leave` |
| `kick` | `/p kick <player>` |
| `disband` | `/p disband` |
| `accept` | `/p accept <challenger>` — party vs party challenge |
| `chat` | `/p chat` — toggle party chat |
| `owner` | `/p owner <player>` — transfer ownership |
| `settings` | `/p settings` — party settings GUI |
| `manage` | `/p manage` — party manage GUI |
| `info` | `/p info` |

### Games (owner, ≥2 members for FFA/Split)

| Subcommand | Usage |
| --- | --- |
| `ffa` | `/party ffa <kit>` |
| `split` | `/party split <kit>` |
| `vsparty` | `/party vsparty <owner> <kit>` |

See [Party Settings](CONFIG_PARTY_SETTINGS.md).

---

## `/openparty` (`/findparty`, `/parties`)

Opens GUI listing **public** parties players can join.

---

## `/spectate`

**Player only**

```text
/spectate              → open player picker GUI
/spectate <player>     → spectate that player (duel, FFA, party game, or tournament fighter)
```

Cross-server spectate supported when limbo is active.

---

## `/spectator` (`/spec`)

**Player only**

```text
/spectator leave       → stop spectating (normal or temp round spectate)
```

---

## `/settings`

**Player only** · Blocked on match/arena servers in cross-server setup.

```text
/settings                              → open settings GUI
/settings scoreboard [on|off]
/settings duelrequest [on|off]
/settings partybroadcast [on|off]
/settings partyinvite [on|off]
/settings autogg [on|off]
/settings autorequeue [on|off]
/settings focusmode [on|off]
/settings openchallengebroadcast [on|off]
```

**Note:** `visible` appears in tab complete but has **no handler** — use the GUI for visibility toggles.

Config: `menus/playersettings.yml`.

---

## `/tournament` (`/tourney`)

| Subcommand | Usage | Permission |
| --- | --- | --- |
| `host`, `create` | `/tournament host <kit> <maxPlayers> [SOLO\|PARTY\|CLAN]` | `swiftcore.tournament.host` |
| `join` | `/tournament join` | default join |
| `leave` | `/tournament leave` | — |
| `start`, `forcestart` | `/tournament start` | host |
| `stop`, `cancel` | `/tournament stop` | host |
| `status`, `info` | `/tournament status` | — |
| `autohost` | `/tournament autohost [on\|off\|reload\|status]` | host |

See [Tournament Settings](CONFIG_TOURNAMENT_SETTINGS.md).

---

## `/event`

| Subcommand | Usage | Permission |
| --- | --- | --- |
| `host`, `create` | `/event host <TYPE> <arena> <maxPlayers> <kit>` | `swiftcore.event.host` |
| `join` | `/event join` | default |
| `leave` | `/event leave` | — |
| `start`, `forcestart` | `/event start` | host |
| `cancel`, `stop` | `/event cancel` | host |
| `info`, `status` | `/event info` | — |

**Event types:** `SUMO`, `SPLEEF`, `TNT_RUN`, `GULAG`, `BRACKETS`

Arena must be marked `/arena event <name>` and available.

See [Event Settings](CONFIG_EVENT_SETTINGS.md).

---

## `/clan`

| Subcommand | Usage | Who |
| --- | --- | --- |
| `create` | `/clan create <name>` | Player (3–16 chars) |
| `disband` | `/clan disband` | Clan leader |
| `invite` | `/clan invite <player>` | Leader/officer |
| `join` | `/clan join <clanId>` | Player |
| `leave` | `/clan leave` | Member |
| `kick` | `/clan kick <player>` | Leader |
| `info` | `/clan info [clan]` | Anyone |
| `list` | `/clan list` | Anyone |
| `chat`, `c` | `/clan chat` | Member — toggle clan chat |
| `rename` | `/clan rename <name>` | Leader |
| `setpoints` | `/clan setpoints <clan> <points>` | `swiftcore.clan.admin` |
| `delete` | `/clan delete <clan>` | `swiftcore.clan.admin` |

**Unwired:** `/clan setcolor` appears in `messages.yml` help text but **no subcommand exists** in code.

See [Clan Settings](CONFIG_CLAN_SETTINGS.md).

---

## `/friend` (`/f`, `/friends`)

| Subcommand | Usage |
| --- | --- |
| `add` | `/friend add <player>` |
| `remove`, `delete` | `/friend remove <player>` |
| `accept` | `/friend accept <player>` |
| `deny`, `reject` | `/friend deny <player>` |
| `list` | `/friend list` |
| `toggle-notifications`, `tn` | Toggle friend login notifications |
| `toggle-requests`, `tr` | Toggle incoming friend requests |
| `help`, `?` | Help text |

Cross-server name resolution when limbo is enabled.

---

## `/matchhistory` (`/matches`, `/mh`)

**Permission:** `swiftcore.matchhistory`

```text
/matchhistory              → your history GUI
/matchhistory <player>     → another player's history (online or offline)
```

See [Match History Settings](CONFIG_MATCH_HISTORY.md).

---

## `/killeffect` (`/ke`, `/killeffects`)

Opens kill effect selection GUI. Individual effects require permissions from `killeffects.yml` / `plugin.yml` (e.g. `swiftcore.killeffect.firework`).

---

## `/joinmessage` (`/jm`, `/joinmessages`)

Opens the persistent custom join-message selector. Individual messages use
permissions from `menus/joinmessage.yml`, normally
`swiftcore.joinmessage.<id>`.

---

## `/leavemessage` (`/lm`, `/leavemessages`)

Opens the persistent custom leave-message selector. Individual messages use
permissions from `menus/leavemessage.yml`, normally
`swiftcore.leavemessage.<id>`.

---

## `/killsound` (`/ks`, `/killsounds`)

Opens kill **sound** selection GUI (separate from kill effects).

---

## `/deathanimation` (`/da`, `/deatheffect`)

Opens death animation selection GUI. Per-animation permissions in `plugin.yml`.

---

## `/traileffect` (`/trail`, `/trails`, `/traileffects`)

Opens trail particle selection GUI.

---

## `/parkour`

**Permission:** `swiftcore.parkour.setup`

```text
/parkour <arena> checkpoint<N>    → click a pressure plate to bind (30s timeout)
/parkour <arena> list
/parkour <arena> clear
```

See [Parkour Checkpoints](CONFIG_PARKOUR.md).

---

## `/spawnitems`

**Permission:** `swiftcore.admin`

```text
/spawnitems give <player>     → give lobby/spawn items for player's current state
/spawnitems reload            → reload spawnitems.yml
```

---

## `/setlobby`

**Permission:** `swiftcore.admin`

Sets the global lobby spawn to your current location.

---

## `/migrate`

**Permission:** `swiftcore.admin`

```text
/migrate strikepractice
```

Imports kits and arenas from StrikePractice plugin folder (async). Place source files in `plugins/StrikePractice/` or `plugins/SwiftCore/migrate/`.

---

## `/day`, `/night`, `/sunset`

**Player only** — sets **client-side** time (does not change world time).

| Command | Client time |
| --- | --- |
| `/day` | 1000 |
| `/night` | 13000 |
| `/sunset` | 12000 |

---

## Permissions declared but not enforced in commands

| Permission | Declared for | Actual enforcement |
| --- | --- | --- |
| `swiftcore.queue.use` | Queue | Not checked in `QueueCommand` / `UnrankedCommand` |
| `swiftcore.party.use` | Party | Not checked in `PartyCommand` |
| `swiftcore.kit.give` | Kit give | Uses `swiftcore.admin` instead in code |
| `swiftcore.kit.create` | Kit create | Uses `swiftcore.admin` instead in code |
| `swiftcore.kit.edit` | Kit edit | No permission check in `handleEdit` |

Use your permissions plugin to gate command nodes at the Bukkit level if needed.

---

## See also

- [Setup Guide](SETUP_GUIDE.md) — kits, arenas, FFA, custom positions, events, tournaments
- [Placeholders reference](PLACEHOLDERS.md)
- [Core Config Settings](CONFIG_CORE_SETTINGS.md)
- [Match Settings](CONFIG_MATCH_SETTINGS.md)
- [GUI Settings](CONFIG_GUI_SETTINGS.md)
- [Sign Queue Settings](CONFIG_SIGN_QUEUE.md)
- [FFA Settings](CONFIG_FFA_SETTINGS.md)
- [Party Settings](CONFIG_PARTY_SETTINGS.md)
- [Ranked Settings](CONFIG_RANKED_SETTINGS.md)
- [Tournament Settings](CONFIG_TOURNAMENT_SETTINGS.md)
- [Event Settings](CONFIG_EVENT_SETTINGS.md)
- [Clan Settings](CONFIG_CLAN_SETTINGS.md)
- [Open Challenge Settings](CONFIG_OPEN_CHALLENGE.md)
- [Cross-Server Settings](CONFIG_CROSS_SERVER_SETTINGS.md)
- [Arena Settings](CONFIG_ARENA_SETTINGS.md)
- [Parkour Checkpoints](CONFIG_PARKOUR.md)
- [Lobby Effect Settings](CONFIG_LOBBY_EFFECT.md)
- [Pillars of Fortune Settings](CONFIG_PILLARS_OF_FORTUNE.md)
- `messages.yml` — in-game usage/help text for several commands
