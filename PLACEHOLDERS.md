# Placeholders reference

SwiftCore uses **four related placeholder systems**. They often look the same (`%something%`) but resolve through different code paths. Use this doc to pick the right syntax for scoreboards, tab, messages, GUIs, and external plugins (PlaceholderAPI).

**Related docs:** [CONFIG_SPECTATOR_TEAM_PLACEHOLDERS.md](./CONFIG_SPECTATOR_TEAM_PLACEHOLDERS.md) (ping colors, unranked tier name, team PAPI keys), [CONFIG_CROSS_SERVER_SETTINGS.md](./CONFIG_CROSS_SERVER_SETTINGS.md) (Limbo / global counts).

---

## Quick comparison

| System | Syntax | Where it works | Requires PAPI? |
| --- | --- | --- | --- |
| **PlaceholderAPI (SwiftCore expansion)** | `%swiftcore_<param>%` | Any PAPI consumer: scoreboard, tab, messages, GUIs, other plugins | Yes (expansion registers as `swiftcore`) |
| **Scoreboard internal** | `<key>` or `%key%` (simple keys only) | `scoreboard.yml` lines (via `ScoreboardProvider`) | No |
| **Runtime message map** | `%key%` replaced before send | `messages.yml` strings when code passes a map | No (PAPI runs after if installed) |
| **Cross-server global** | Same as PAPI: `%swiftcore_global_online%`, etc. | Only when `cross-server` Limbo is enabled | Yes |

---

## Processing order

### Scoreboard (`scoreboard.yml`)

For each line, `ScoreboardProvider` applies steps in this order:

1. **`[display=<key>]` / `[display=<!key>]`** — hide the line unless a boolean internal placeholder is set (see [Display conditions](#display-conditions)).
2. **`%animation:<name>%`** — cycling text from `scoreboard.yml` → `animations:` (via `AnimationManager`).
3. **Internal placeholders** — `<key>` and simple `%key%` (see [Scoreboard internal](#scoreboard-internal-placeholders)).
4. **PlaceholderAPI** — remaining `%...%` tokens (including `%swiftcore_*%`, `%player_name%`, `%server_online%`, etc.).

**PAPI caching:** Static placeholders are cached per player until cleared. “Dynamic” PAPI (contains `player_health`, `player_ping`, `server_tps`, `swiftcore_`, etc.) is resolved every tick.

### Messages (`messages.yml`)

`MessagesManager.sendMessage()`:

1. Replace `%key%` from the **runtime map** passed by the calling code.
2. `ScoreboardManager.resolveInternalPlaceholders()` — replaces `<key>` from scoreboard player data only.
3. `PlaceholderAPI.setPlaceholders()` if PlaceholderAPI is installed.

Custom templates in `menus/joinmessage.yml` and `menus/leavemessage.yml` use
the same pipeline. SwiftCore supplies `%player%`, `%player_uuid%`, and
`%server%` before internal placeholders and PlaceholderAPI are processed.

### Tab (`tab.yml`)

`TablistProvider` resolves PAPI on header/footer and name formats. Some duel/party values are also stored on `TablistPlayerData` (same keys as scoreboard internal, e.g. `opponent`, `current_round`).

### GUIs / spawn items

Most item names/lore call `PlaceholderAPI.setPlaceholders(player, text)` when PAPI is present (`SpawnItemsManager`, queue GUIs, party GUIs, etc.).

---

## PlaceholderAPI — `%swiftcore_*%`

**Class:** `KitPlaceholder`  
**Identifier:** `swiftcore` → use `%swiftcore_<params>%`  
**Registration:** On startup when PlaceholderAPI is installed.

When **cross-server Limbo** is enabled, many count placeholders delegate to `GlobalPlaceholders` first (network-wide totals). Otherwise they use local server data only.

### Cross-server / network (Limbo enabled)

| Placeholder | Description |
| --- | --- |
| `%swiftcore_global_online%` | Total online players across the network |
| `%swiftcore_server_name%` | This server's configured name |
| `%swiftcore_server_type%` | `LOBBY`, `ARENA`, `TOURNAMENT`, `EVENT`, etc. |
| `%swiftcore_lobby_count%` | Online lobby servers |
| `%swiftcore_arena_count%` | Online arena servers |
| `%swiftcore_tournament_count%` | Online tournament servers |
| `%swiftcore_event_count%` | Online event servers |
| `%swiftcore_lobby_players%` | Players on lobby servers |
| `%swiftcore_arena_players%` | Players on arena servers |
| `%swiftcore_tournament_players%` | Players on tournament servers |
| `%swiftcore_event_players%` | Players on event servers |
| `%swiftcore_in_queue%` | Total players in queue (all kits + ranked), cached ~2s |
| `%swiftcore_in_fight%` | Total players on arena/tournament/event servers, cached ~2s |
| `%swiftcore_in_queue_count_<kit>%` | Queue size for kit (global when Limbo active) |
| `%swiftcore_in_fight_count_<kit>%` | Network-wide fighting count for kit |

Also resolved globally when cross-server: `total_arenas`, `build_arenas`, `nonbuild_arenas`, `free_arenas` (via Limbo registry).

---

### Queue, arenas, and live counts

| Placeholder | Description |
| --- | --- |
| `%swiftcore_in_queue%` | Local or global total in queue |
| `%swiftcore_in_fight%` | Local or global total fighting |
| `%swiftcore_in_queue_count_<kit>%` | Queue size for kit ID (e.g. `nodebuff`, `tier`) |
| `%swiftcore_in_fight_count_<kit>%` | Active fights for kit |
| `%progress_bar%` | Ranked tier progress bar |
| `%progress_percent%` | Ranked tier progress percentage |
| `%swiftcore_progress_bar%` | Namespaced alias for the ranked progress bar |
| `%swiftcore_progress_percent%` | Namespaced alias for the ranked percentage |
| `%swiftcore_inqueue_<kit>%` | `true` / `false` — is **this player** in queue for kit |
| `%swiftcore_wait_time%` | Queue wait time `M:SS` (ranked queue included) |
| `%swiftcore_total_arenas%` | Total duel arenas |
| `%swiftcore_build_arenas%` | Build-type arenas |
| `%swiftcore_nonbuild_arenas%` | Non-build arenas |
| `%swiftcore_free_arenas%` | Arenas not in use |
| `%swiftcore_ffaplayers%` | Network-wide total players in all FFA instances |
| `%swiftcore_ffaplayers_<arena>%` | Network-wide players in the named FFA arena instance |
| `%swiftcore_ffa_players_<arena>%` | Same (alternate prefix) |
| `%swiftcore_ffa_instance_players_<arena>%` | Explicit alias for the named FFA instance count |
| `%swiftcore_ffareset_<arena>%` | Time until FFA arena reset (`M:SS` or `N/A`) |
| `%swiftcore_ffareset_<arena>%` with `<arena>` | Uses player's current FFA arena when param is literally `<arena>` |
| `%swiftcore_ffa_<kit>%` | Players in FFA for kit ID (not kills/deaths/kdr/duration) |

---

### Sprites (queue icons)

| Placeholder | Description |
| --- | --- |
| `%swiftcore_kit_sprite%` | Sprite for current context kit |
| `%swiftcore_queue_sprite%` | Alias |
| `%swiftcore_sprite%` | Alias |

Context kit = queued kit → ranked queue → active duel/party/FFA/tournament/event kit. See [CONFIG_SPRITEQUEUE.md](./CONFIG_SPRITEQUEUE.md).

---

### Per-kit dynamic placeholders

Replace `<kit>` with the **internal kit ID** (e.g. `nodebuff`, `builduhc`). Kit names with spaces use underscores in the placeholder.

| Pattern | Description |
| --- | --- |
| `%swiftcore_wins_<kit>%` | Duel wins on kit |
| `%swiftcore_losses_<kit>%` | Duel losses on kit |
| `%swiftcore_winstreak_<kit>%` | Win streak on kit |
| `%swiftcore_killstreak_<kit>%` | Kill streak on kit |
| `%swiftcore_ffa_kills_<kit>%` | FFA kills (kit or arena; `<arena>` = current arena) |
| `%swiftcore_ffa_deaths_<kit>%` | FFA deaths |
| `%swiftcore_ffa_kdr_<kit>%` | FFA K/D for kit/arena |
| `%swiftcore_ffakillstreak_<arena>%` | FFA session kill streak in arena |
| `%swiftcore_tier_rank_<kit>%` | Per-kit tier name (or unranked label) |
| `%swiftcore_tierrank_<kit>%` | Alias |
| `%swiftcore_tier_points_<kit>%` | Per-kit tier points |
| `%swiftcore_tierpoints_<kit>%` | Alias |
| `%swiftcore_ranked_nextrank_<kit>%` | Next tier name for kit |
| `%swiftcore_ranked_progress_<kit>%` | Progress % to next tier |

---

### Player stats (global)

| Placeholder | Aliases | Description |
| --- | --- | --- |
| `%swiftcore_wins%` | `duelwins` | Total duel wins |
| `%swiftcore_losses%` | `duellosses` | Total duel losses |
| `%swiftcore_winstreak%` | — | Global win streak |
| `%swiftcore_killstreak%` | — | Global kill streak |
| `%swiftcore_kills%` | — | Total kills |
| `%swiftcore_deaths%` | — | Total deaths |
| `%swiftcore_kdratio%` | `kd` | Global K/D |
| `%swiftcore_ffa_kills%` | — | Total FFA kills |
| `%swiftcore_ffa_deaths%` | — | Total FFA deaths |
| `%swiftcore_ffa_kdr%` | — | Total FFA K/D |
| `%swiftcore_ffa_duration%` | — | Time in current FFA session |

---

### Ranked / tier (overall)

| Placeholder | Aliases | Description |
| --- | --- | --- |
| `%swiftcore_tier_rank%` | `overall_rank`, `overall_tier`, `rank` | Current overall tier name |
| `%swiftcore_tier_points%` | `overall_points`, `overall_elo` | Global ELO/points |
| `%swiftcore_highest_tier_rank%` | `best_tier_rank`, `highest_tierrank` | Best kit tier name |
| `%swiftcore_highest_tier_points%` | `best_tier_points` | Best kit points |
| `%swiftcore_elo_change%` | — | Last ranked match ELO change |
| `%swiftcore_points%` | — | Points from last ranked result |
| `%swiftcore_tier%` | — | Tier from last ranked result |

**Config formatting:** `%swiftcore_tier_rank%` and related placeholders use `config.yml` → `placeholders.unranked-tier-name` when unranked. See [CONFIG_SPECTATOR_TEAM_PLACEHOLDERS.md](./CONFIG_SPECTATOR_TEAM_PLACEHOLDERS.md).

---

### Live match / duel

| Placeholder | Description |
| --- | --- |
| `%swiftcore_kit%` | Display name of active kit (duel, party, FFA, tournament, event) |
| `%swiftcore_opponent%` | Opponent name (respects opponent display settings) |
| `%swiftcore_player_head%` | MiniMessage `<head:name>` for the viewer; Steve fallback |
| `%swiftcore_own_head%` | Alias for viewer head |
| `%swiftcore_head%` | Alias for viewer head |
| `%swiftcore_opponent_head%` | MiniMessage `<head:name>` for visible duel opponent; Steve fallback |
| `%swiftcore_opponent_ping%` | Opponent ping (duel) |
| `%swiftcore_opponent_ping_colored%` | Colored opponent ping |
| `%swiftcore_player_ping_colored%` | Colored own ping |
| `%swiftcore_duration%` | Match or spectator duration |
| `%swiftcore_match_duration%` | Duel/party duration; spectator target duration; FFA → `N/A` |
| `%swiftcore_party_duration%` | Active party game duration |
| `%swiftcore_party_team%` | Current party fight team: `team1`, `team2`, or `none` |
| `%swiftcore_in_party_team%` | `true` when the player is in a party fight team |
| `%swiftcore_in_party_team1%` | `true` when the player is in team1 |
| `%swiftcore_in_party_team2%` | `true` when the player is in team2 |
| `%swiftcore_in_party_blue%` | Alias for team1 |
| `%swiftcore_in_party_red%` | Alias for team2 |
| `%swiftcore_party_same_team_<player>%` | `true` if the viewer and online `<player>` are in the same active party fight team |
| `%swiftcore_round_winner%` | Last round winner name |
| `%swiftcore_players_left%` | Alive in party FFA, or FFA arena count, or `0` |

**Head placeholder safety:** Minecraft 1.21.11 rejects player-head text objects in sidebar `set_player_team` packets. SwiftCore still emits heads as `<head:onlineName>` for rich MiniMessage surfaces, but strips `<head:...>` from sidebar scoreboard lines before packets are sent. Use GUI/chat/tab rich text or a resource-pack glyph if you need a visual head-like icon in the sidebar.
| `%swiftcore_total_players%` | Party size, FFA arena size, or `2` in duel |
| `%swiftcore_bed_status%` | Your bed symbol (from team-settings) |
| `%swiftcore_opponent_bed_status%` | Opponent bed symbol |

---

### Tournament

| Placeholder | Description |
| --- | --- |
| `%swiftcore_in_tournament%` | `true` / `false` |
| `%swiftcore_tournament_kit%` | Active tournament kit |
| `%swiftcore_tournament_type%` | Tournament type enum |
| `%swiftcore_tournament_round%` | Current round number |
| `%swiftcore_tournament_alive%` | Remaining participants |
| `%swiftcore_tournament_max%` | Max players |
| `%swiftcore_tournament_state%` | State name |
| `%swiftcore_tournament_host%` | Host player name |

---

### Events

| Placeholder | Description |
| --- | --- |
| `%swiftcore_in_event%` | `true` / `false` |
| `%swiftcore_event_type%` | Event type |
| `%swiftcore_event_arena%` | Arena name |
| `%swiftcore_event_kit%` | Kit name |
| `%swiftcore_event_alive%` | Alive count |
| `%swiftcore_event_max%` | Max players |
| `%swiftcore_event_state%` | State |
| `%swiftcore_event_host%` | Host name |

---

### Clan

| Placeholder | Description |
| --- | --- |
| `%swiftcore_has_clan%` | `true` / `false` |
| `%swiftcore_clan_name%` | Clan name |
| `%swiftcore_clan_tag%` | `[Name]` formatted tag |
| `%swiftcore_clan_leader%` | Leader name |
| `%swiftcore_clan_members%` | Member count |
| `%swiftcore_clan_points%` | Clan points |
| `%swiftcore_clan_count%` | Total clans on server |
| `%swiftcore_clan_top_name_<n>%` | Leaderboard position *n* clan name |
| `%swiftcore_clan_top_points_<n>%` | Points at position *n* |
| `%swiftcore_clan_top_members_<n>%` | Members at position *n* |
| `%swiftcore_clan_top_leader_<n>%` | Leader at position *n* |
| `%swiftcore_clan_color%` | **Unwired** — always returns empty string |

---

### Party / team branding

| Placeholder | Description |
| --- | --- |
| `%swiftcore_team_icon%` | Red/blue team icon from scoreboard data or `team-settings` |
| `%swiftcore_team_color%` | Team color prefix |
| `%swiftcore_partyffa_winner%` | Last party FFA winner |
| `%swiftcore_partysplit_winner_team%` | Winning team (split) |
| `%swiftcore_partyvs_winner_party%` | Winning party (vs) |

Team icons/colors come from `config.yml` → `team-settings`. Documented in [CONFIG_SPECTATOR_TEAM_PLACEHOLDERS.md](./CONFIG_SPECTATOR_TEAM_PLACEHOLDERS.md).

---

### Friends

Rendered for the **placeholder viewer** (the player context PAPI passes in):

| Placeholder | Description |
| --- | --- |
| `%swiftcore_friend_status%` | Online/offline label (from `messages.yml` friend display) |
| `%swiftcore_friend_status_raw%` | `online` / `offline` |
| `%swiftcore_friend_count%` | Total friends |
| `%swiftcore_friend_count_online%` | Online friends |
| `%swiftcore_friend_list%` | Multiline friend list |
| `%swiftcore_friend_list_inline%` | Comma-separated list |
| `%swiftcore_friend_notifications%` | Notifications on/off display |
| `%swiftcore_friend_notifications_raw%` | `enabled` / `disabled` |
| `%swiftcore_friend_requests%` | Requests on/off display |
| `%swiftcore_friend_requests_raw%` | `enabled` / `disabled` |

---

### Cosmetics & misc

| Placeholder | Description |
| --- | --- |
| `%swiftcore_death_animation%` | Selected death animation |
| `%swiftcore_trail_effect%` | Selected trail |
| `%swiftcore_parkour_checkpoint%` | Current parkour checkpoint |
| `%swiftcore_tnttag_player%` | Rotating tagged player name (event minigame) |
| `%swiftcore_flowercrown_player%` | Rotating flower crown holder |
| `%swiftcore_tnttag_timer%` | TNT tag timer |
| `%swiftcore_flowercrown_timer%` | Flower crown timer |

---

## Scoreboard internal placeholders

Set at runtime via `ScoreboardManager.setPlaceholder(player, key, value)` and read in `scoreboard.yml`.

### Syntax

| Form | Example | Notes |
| --- | --- | --- |
| Angle brackets | `<opponent>`, `<in_queue_kitname>` | Preferred for SwiftCore-owned keys |
| Percent (simple) | `%player%`, `%ping%` | Only keys **without** `_` and not starting with `swiftcore_`, `luckperms_`, `player_`, `server_`, `vault_` |
| PAPI | `%swiftcore_wait_time%`, `%player_name%` | External; resolved after internal pass |

**Special computed internal keys** (not only from `setPlaceholder`):

| Key | Source |
| --- | --- |
| `<player>`, `%player%` | Player name |
| `<player_head>`, `<own_head>`, `<head>` | Viewer head MiniMessage tag (`<head:onlineName>`; stripped from sidebar scoreboard packets) |
| `<opponent_head>` | Visible duel opponent head MiniMessage tag (`<head:onlineName>`; stripped from sidebar scoreboard packets) |
| `<ping>`, `%ping%` | Player ping |
| `<match_duration>` | Active duel/party duration; spectator target duration |
| `<spectating_time>` | Spectator session duration |
| `<spectating_players>` | Live count in spectated arena |
| `<opponent_hp>` | HP indicator opponent health |
| `<kit>`, `<fight_kitname>`, `<in_queue_kitname>`, `<spectating_kit>`, `<editing_kit>` | Kit display names (colorized) |

### Boolean flags (for `[display=...]`)

These are set to `"true"` / `"false"` (or cleared) by game logic:

| Key | When true |
| --- | --- |
| `in_queue` | In unranked kit queue |
| `in_fight` | In duel, party game, or similar |
| `in_match` | In duel match |
| `in_party` | In a party (lobby or fight) |
| `in_ffa`, `is_ffa` | In FFA arena |
| `spectating` | Spectating a match |
| `editing_kit` | In kit editor |
| `is_bestof` | Best-of duel |
| `is_boxing` | Boxing duel mode |

### Duel / queue keys

| Key | Description |
| --- | --- |
| `kit` | Kit display name |
| `opponent` | Opponent name |
| `opponent_ping` | Opponent ping |
| `round`, `current_round`, `total_rounds` | Round info |
| `own_wins`, `your_wins`, `opponent_wins` | Round wins |
| `hits`, `hits_opponent`, `hits_difference` | Boxing hit counts |
| `duel_kills`, `duel_deaths`, `match_kills`, `match_deaths` | Match K/D |
| `opponent_kills`, `opponent_deaths` | Opponent K/D |
| `duration`, `ended` | Match timing |
| `round_winner` | Last round winner |
| `in_queue_kitname`, `fight_kitname` | Kit names for queue/fight states |

### FFA keys

| Key | Description |
| --- | --- |
| `ffa_arena`, `arenaname` | Current FFA arena |
| `ffa_players` | Players in arena |

### Party keys

| Key | Description |
| --- | --- |
| `party_size`, `party_max_size`, `party_owner`, `party_mode` | Party info |
| `party_ffa_alive` | Alive in party FFA |
| `blue_alive`, `red_alive`, `blue_total`, `red_total` | Team split |
| `blue_wins`, `red_wins` | Team round wins |
| `your_party_alive`, `your_party_total` | Party vs party |
| `enemy_party_alive`, `enemy_party_total` | Enemy party |
| `team`, `team_icon`, `team_color` | Team label/branding |
| `ffa_wins` | Party FFA round wins |

### Spectator keys

| Key | Description |
| --- | --- |
| `spectating_player` | Target name |
| `spectating_arena` | Arena name |
| `spectating_kit` | Kit display name |
| `spectating_players` | Viewer count |

### Tournament / event keys (scoreboard state)

Same names as PAPI: `tournament_kit`, `tournament_round`, `event_type`, `event_alive`, etc. Set in `SwiftCore` reconnect refresh and `EventManager`.

---

## Display conditions

Hide scoreboard lines based on internal boolean placeholders:

```yaml
[display=<in_fight>] &7You are fighting!
[display=<!in_queue>] &7Not in queue
```

- `[display=<key>]` — show line only if `key` is `true` or `1`.
- `[display=<!key>]` — show line only if **not** true.

Conditions are stripped before the line is rendered. Multiple `[display=...]` on one line must **all** pass.

---

## Animations

```yaml
scoreboard:
  title: '%animation:swiftcore%'

animations:
  swiftcore:
    - '&#B388FFSwiftCore'
    - '&#FF7043SwiftCore'
```

Use `%animation:<name>%` in scoreboard title or lines. Defined under `animations:` in `scoreboard.yml`.

---

## Message placeholders (`messages.yml`)

These `%keys%` are **not** registered in PlaceholderAPI. Code replaces them when sending the message. Any `%swiftcore_*%` or other PAPI token in the same string still works if PlaceholderAPI is installed.

### Common runtime keys

| Key | Typical use |
| --- | --- |
| `%player%`, `%target%`, `%sender%`, `%opponent%` | Player names |
| `%kit%`, `%kit_display%` | Kit name / display name |
| `%rounds%`, `%round%`, `%total_rounds%` | Duel rounds |
| `%arena%`, `%arena_type%` | Arena info |
| `%time%`, `%duration%` | Timers |
| `%in_queue%`, `%players%` | Queue counts |
| `%server%` | Server name (join messages) |
| `%challenge_id%` | Open challenge ID |
| `%bot%`, `%mode%`, `%difficulty%` | Bot duel |
| `%tier%`, `%next_tier%`, `%points%`, `%progress_bar%` | Ranked messages |
| `%party_name%`, `%owner%` | Party |
| `%host%`, `%max%`, `%type%` | Tournament/event |
| `%enabled%`, `%animation%` | Settings / cosmetics |
| `%accepter%` | Open challenge accept |

If a key is missing from the map, the literal `%key%` remains (then PAPI may or may not resolve it).

### Config-driven action bars

`config.yml` match-found and similar strings use `%kit%`, `%opponent%`, `%kit_sprite%`, etc. Those are replaced by match/queue code before display — same idea as message maps.

---

## External PlaceholderAPI placeholders

SwiftCore does **not** register these; they come from other expansions when PAPI is installed:

| Expansion | Examples used in default configs |
| --- | --- |
| Player | `%player_name%`, `%player_ping%`, `%player_health%` |
| Server | `%server_online%`, `%server_tps%` |
| LuckPerms | `%luckperms_prefix%` |
| Vault | `%vault_prefix%` |

Scoreboard treats `player_*`, `server_*`, `luckperms_*`, `vault_*`, and anything with `_` in the name as PAPI (not internal `%key%`).

---

## Unwired / stub placeholders

| Placeholder | Behavior |
| --- | --- |
| `%swiftcore_clan_color%` | Always empty — `/clan setcolor` not wired to PAPI |

---

## Examples

### Scoreboard — queue state

```yaml
in-queue:
  - '&#CECECE⊛ Kit » <in_queue_kitname>'
  - '&#CECECE⊛ Wait » %swiftcore_wait_time%'
  - '[display=<in_fight>] &#FF7043In match!'
```

### Scoreboard — duel

```yaml
in-fight:
  - 'Round <current_round>/<total_rounds>'
  - 'You: <your_wins> | <opponent>: <opponent_wins>'
  - 'Ping: %swiftcore_player_ping_colored% vs %swiftcore_opponent_ping_colored%'
```

### Tab / other plugins

```
%swiftcore_tier_rank% | %swiftcore_in_queue% in queue
%swiftcore_wins_nodebuff% wins on Nodebuff
```

### messages.yml with PAPI

```yaml
duel:
  found:
    - '&7Opponent: &f%opponent% &8| &7Tier: %swiftcore_tier_rank%'
```

Here `%opponent%` is filled by code; `%swiftcore_tier_rank%` by PlaceholderAPI.

---

## Source files

| File | Role |
| --- | --- |
| `placeholder/KitPlaceholder.java` | All `%swiftcore_*%` PAPI expansion |
| `limbo/placeholder/GlobalPlaceholders.java` | Cross-server counts |
| `scoreboard/ScoreboardProvider.java` | Internal + PAPI scoreboard resolution |
| `scoreboard/ScoreboardManager.java` | `setPlaceholder`, `resolveInternalPlaceholders` |
| `util/MessagesManager.java` | Message `%map%` + PAPI |
| `tablist/TablistProvider.java` | Tab PAPI |
| `duel/DuelManager.java`, `party/PartyGameManager.java`, etc. | Set scoreboard internal keys |
