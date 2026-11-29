# Spectator, Team & Placeholder Settings

This page documents three related sections of `plugins/SwiftCore/config.yml` (lines 252–279):

- **`spectator`** — spectate behavior, visibility, and movement
- **`team-settings`** — red/blue team labels, colors, and glow for party team modes
- **`placeholders`** — global PlaceholderAPI display tweaks (unranked label, ping colors)

**File:** `plugins/SwiftCore/config.yml`

---

## Quick reference

| Section | Reload notes |
| --- | --- |
| `spectator` | Most keys read live when spectating; **`spectator-teleport-distance` requires restart** |
| `team-settings` | `/swiftcore reload config` updates duels cache; party team cache reloads on **restart**; PAPI cache ~30s |
| `placeholders` | PlaceholderAPI cache refreshes ~30 seconds after config change |

---

## `spectator`

Controls players who spectate duels, FFA, party games, and tournaments via `/spectate` or elimination spectate flow.

```yaml
spectator:
  hide-from-tab: false
  hide-cage-from-spectators: true
  spectator-gamemode: SURVIVAL
  spectator-teleport-distance: 150
```

### Flow overview

```text
/spectate <player>
        │
        ▼
Teleport to target → set gamemode + flight + invulnerable
        │
        ├─ Hide spectator from fighters (always)
        ├─ Hide spectators from each other (always)
        ├─ hide-cage-from-spectators? hide match cage walls from spectator
        └─ Follow target; snap back if too far (teleport-distance)
```

---

### Spectator visibility

Spectators are always hidden from active fighters and from other spectators in
the same arena. A spectator still sees every active fighter. Visibility is
reapplied after joins and cross-server transfers to prevent packet-order races.

---

### `hide-from-tab`

**Type:** boolean · **Default:** `false`

Listed in config but **not read by plugin code** currently. Changing this has no effect until implemented.

Tab visibility for spectators is handled by tablist context logic (`TablistManager.setupSpectatorContext`) without this flag.

---

### `hide-cage-from-spectators`

**Type:** boolean · **Default:** `true`

When `true`, spectators do **not** see the rising cage / door animation blocks (`CageAnimation`) for the arena they are watching.

When `false`, spectators see the same cage walls as fighters during match-found animation.

**Example:**

```yaml
spectator:
  hide-cage-from-spectators: false
```

Staff can see cage timing while spectating.

---

### `spectator-gamemode`

**Type:** string (Bukkit `GameMode`) · **Default:** `SURVIVAL`

Game mode applied when spectating starts. SwiftCore also enables flight and invulnerability regardless of mode.

**Valid examples:** `SURVIVAL`, `ADVENTURE`, `CREATIVE`

```yaml
spectator:
  spectator-gamemode: ADVENTURE
```

Also used for **party elimination temp spectators** (`PartyGameManager`).

**Note:** `SPECTATOR` gamemode is not the default; the plugin uses survival + flight for item-based spectate controls from `spawnitems.yml`.

---

### `spectator-teleport-distance`

**Type:** number (blocks) · **Default:** `150`

Maximum distance a spectator can move from their **follow target** before being teleported back to the target.

Read once at `SpectatorManager` startup — **restart required** after changing.

**Example — tight follow cam:**

```yaml
spectator:
  spectator-teleport-distance: 50
```

**Example — free camera within arena:**

```yaml
spectator:
  spectator-teleport-distance: 300
```

Additional rules (always active):

- Leaving arena bounds teleports spectator to arena **centre**
- Spectators are hidden from **fighting** players (fighters cannot see spectators)

---

## `team-settings`

Red/blue team branding for **party split** and **party vs party** modes. Also feeds scoreboard/tab PlaceholderAPI placeholders `%swiftcore_team_icon%` and `%swiftcore_team_color%`.

```yaml
team-settings:
  red-team-icon: '&c[R] &c'
  red-team-color: '&c'
  blue-team-icon: '&9[B] &9'
  blue-team-color: '&9'
  team-glow-enabled: true
```

### Where team settings apply

| Feature | Uses team-settings |
| --- | --- |
| Party Split | Icons, colors, optional glow, colored armor |
| Party vs Party | Icons, colors, optional glow, colored armor |
| 1v1 Duels | Icons cleared (empty) on scoreboard — no team prefix in duels |
| `%swiftcore_team_icon%` / `%swiftcore_team_color%` | Reads scoreboard placeholders set during party team games |

---

### `red-team-icon` / `blue-team-icon`

Prefix text shown in scoreboard/tab for team members.

```yaml
team-settings:
  red-team-icon: '&c&l[R] &c'
  blue-team-icon: '&9&l[B] &9'
```

Supports `&` legacy colors and hex (`&#RRGGBB`).

**Party Split assignment:**

- **Team 1 (blue side)** → `blue-team-icon` + `blue-team-color`
- **Team 2 (red side)** → `red-team-icon` + `red-team-color`

---

### `red-team-color` / `blue-team-color`

Color prefix for team player names in tab/party GUIs and team-colored kit armor (when `match.kit-colored-armor` is enabled).

```yaml
team-settings:
  red-team-color: '&c'
  blue-team-color: '&9'
```

Used in `PartyManageGUI` team displays and `giveKitWithTeamColor` during party games.

---

### `team-glow-enabled`

**Type:** boolean · **Default:** `true`

When enabled, applies a **glowing outline** to party split / party vs party teams at fight start (via `TablistManager.applyTeamGlow`).

**Disabled for:** Hunter Troops party kit (special mode).

**Example — no glow (cleaner tab/scoreboard):**

```yaml
team-settings:
  team-glow-enabled: false
```

Glow is removed when the party game ends.

---

### Team branding example

```yaml
team-settings:
  red-team-icon: '&4&lRED &c'
  red-team-color: '&c'
  blue-team-icon: '&1&lBLUE &9'
  blue-team-color: '&9'
  team-glow-enabled: true
```

Use in scoreboard (`scoreboard.yml`):

```yaml
- '&7Team: %swiftcore_team_icon%'
- '%swiftcore_team_color%%player%'
```

---

## `placeholders`

Global formatting for **PlaceholderAPI** placeholders registered by SwiftCore (`%swiftcore_*%`). Does not change placeholder names — only how some values render.

```yaml
placeholders:
  unranked-tier-name: "&7Unranked"
  ping-colors:
    good: "<#B5F063>"
    mid: "<#E0D3A7>"
    bad: "<#FF5D5D>"
  ping-thresholds:
    good: 50
    mid: 100
```

---

### `unranked-tier-name`

Text shown when ranked/tier placeholders would otherwise display **"Unranked"** (player has no ranked data or is unranked).

```yaml
placeholders:
  unranked-tier-name: "&8&lUNRANKED"
```

**Hex example:**

```yaml
placeholders:
  unranked-tier-name: "<#AAAAAA>Unranked"
```

**Affected placeholders (examples):**

- `%swiftcore_tier%`
- `%swiftcore_tier_rank%`
- `%swiftcore_overall_tier%`
- `%swiftcore_overall_rank%`
- Other tier/rank placeholders that fall back to unranked

Cached ~30 seconds in `KitPlaceholder`.

---

### `ping-colors` and `ping-thresholds`

Color-code ping values for colored ping placeholders based on latency thresholds.

```yaml
placeholders:
  ping-colors:
    good: "<#B5F063>"
    mid: "<#E0D3A7>"
    bad: "<#FF5D5D>"
  ping-thresholds:
    good: 50
    mid: 100
```

**Logic:**

| Ping (ms) | Color used |
| --- | --- |
| `≤ good` (50) | `ping-colors.good` (green) |
| `≤ mid` (100) | `ping-colors.mid` (yellow) |
| `> mid` | `ping-colors.bad` (red) |

**Placeholder output format:** `{color}{ping}` — e.g. green `42` or red `187` (MiniMessage hex prefix + number).

**Placeholders:**

| Placeholder | Shows |
| --- | --- |
| `%swiftcore_player_ping_colored%` | Your ping, color-coded |
| `%swiftcore_opponent_ping_colored%` | Opponent ping in duels, color-coded |

**Strict EU server example:**

```yaml
placeholders:
  ping-thresholds:
    good: 30
    mid: 60
  ping-colors:
    good: "<#55FF55>"
    mid: "<#FFAA00>"
    bad: "<#FF5555>"
```

**Relaxed global server example:**

```yaml
placeholders:
  ping-thresholds:
    good: 80
    mid: 150
```

Use in scoreboard during fights:

```yaml
- '&7Ping: %swiftcore_player_ping_colored% &8| &7Opponent: %swiftcore_opponent_ping_colored%'
```

---

## Recommended presets

### Standard competitive server

```yaml
spectator:
  hide-cage-from-spectators: true
  spectator-gamemode: SURVIVAL
  spectator-teleport-distance: 150

team-settings:
  red-team-icon: '&c[R] &c'
  blue-team-icon: '&9[B] &9'
  team-glow-enabled: true

placeholders:
  unranked-tier-name: "&7Unranked"
  ping-thresholds:
    good: 50
    mid: 100
```

### Staff-heavy spectating

```yaml
spectator:
  hide-cage-from-spectators: false
  spectator-teleport-distance: 200
```

### Minimal team UI

```yaml
team-settings:
  red-team-icon: '&c'
  blue-team-icon: '&9'
  red-team-color: '&c'
  blue-team-color: '&9'
  team-glow-enabled: false
```

---

## Related files

| Item | Location |
| --- | --- |
| Spectate command | `/spectate` — `messages.yml` spectate messages |
| Spectator items | `spawnitems.yml` → spectating items |
| Scoreboard spectating state | `scoreboard.yml` → `SPECTATING` |
| Tab spectating context | `tab.yml` |
| Party team modes | Party split / vs party commands |

---

## Troubleshooting

| Problem | Check |
| --- | --- |
| Spectators visible to fighters | Should not happen — report if it does |
| Spectators visible to each other | Should not happen — report if it does |
| Cage blocks block spectator view | `hide-cage-from-spectators: true` |
| Teleport distance change ignored | Restart server |
| `hide-from-tab` does nothing | Not implemented in code |
| Team icon not in duels | Normal — duels clear `team_icon` |
| Team icon missing in party split | `team-settings` icons; player in team game |
| Unranked label wrong | `placeholders.unranked-tier-name`; wait ~30s or restart |
| Ping colors wrong | Thresholds and MiniMessage hex in `ping-colors` |
| Team glow stuck | `team-glow-enabled`; game end should call `removeAllTeamGlow` |

---

## See also

- [Placeholders reference](PLACEHOLDERS.md) — full `%swiftcore_*%`, scoreboard internal, and message placeholder catalog
- [Match Settings](CONFIG_MATCH_SETTINGS.md) — `kit-colored-armor` works with team colors
- [Free For All Settings](CONFIG_FFA_SETTINGS.md)
- [Core Config Settings](CONFIG_CORE_SETTINGS.md)
- [Kit Mechanics & Rules](CONFIG_KIT_MECHANICS.md) — HP indicator, kit-rules
- [Party Settings](CONFIG_PARTY_SETTINGS.md) — team imbalance, party games
- [Ranked Settings](CONFIG_RANKED_SETTINGS.md)
- README.md → PlaceholderAPI placeholder list
