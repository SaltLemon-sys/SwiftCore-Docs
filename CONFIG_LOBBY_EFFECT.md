# Lobby Effect Settings

Applies configurable potion effects to players while they are in the **lobby**. Effects are cached at startup/reload and removed immediately when a player leaves the lobby context (match, FFA, party, spectate, kit editor, tournament, or event).

**Config file:** `plugins/SwiftCore/miscellaneous/lobbyeffect.yml`

**Reload:** `/swiftcore reload lobbyeffect` or `/swiftcore reload all`

---

## Quick reference

| Key | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Master toggle for lobby effects |
| `check-interval-ticks` | `10` | How often online players are re-checked while staying in/out of lobby |
| `require-lobby-location` | `true` | If `true`, player must be inside the lobby radius set by `/setlobby`. If `false`, effects apply in any enabled world while not in combat/editing/spectating |
| `effects` | — | List of potion effects to apply |

Event hooks also update immediately on **join**, **teleport**, **world change**, and **quit**. Teleporting to lobby via `LobbyManager` reapplies effects after clearing match potions.

---

## Example config

```yaml
enabled: true
check-interval-ticks: 10
require-lobby-location: true

effects:
  speed:
    enabled: true
    type: SPEED
    amplifier: 1
    duration-ticks: 80
    ambient: false
    particles: false
    icon: false

  night_vision:
    enabled: false
    type: NIGHT_VISION
    amplifier: 0
    duration-ticks: 260
    ambient: false
    particles: false
    icon: false
```

---

## Effect entry fields

| Field | Description |
| --- | --- |
| `enabled` | Toggle this effect entry |
| `type` | Bukkit potion effect name (e.g. `SPEED`, `JUMP_BOOST`, `haste`) |
| `amplifier` | 0-based level (`0` = level I) |
| `duration-ticks` | Effect duration in ticks (refreshed while player stays eligible) |
| `ambient` | Translucent particles |
| `particles` | Show effect particles |
| `icon` | Show HUD effect icon |

Legacy aliases such as `fast_digging` → `haste` and `jump` → `jump_boost` are supported.

---

## When effects apply

A player receives lobby effects only when **all** of the following are true:

- `enabled: true` and at least one effect entry is enabled
- World is not disabled in SwiftCore config
- If `require-lobby-location: true`, player is inside lobby radius
- Player is **not** in: duel, FFA, party game, spectating, kit editing, tournament, or event

When any condition fails, configured lobby effects are **removed** from that player.

---

## Setup

1. Set lobby spawn: `/setlobby`
2. Edit `miscellaneous/lobbyeffect.yml`
3. Reload: `/swiftcore reload lobbyeffect`

No kit rule is required. This is a global lobby feature.

---

## Troubleshooting

| Problem | Check |
| --- | --- |
| No effects in lobby | `enabled: true`, effect entry `enabled: true`, valid `type` |
| Effects persist in duel | Player still counted as in lobby — check `require-lobby-location` |
| Effects never apply outside spawn point | Set `require-lobby-location: false` or expand lobby radius in config |
| Config change not applied | Run `/swiftcore reload lobbyeffect` |

---

## See also

- [Core Config Settings](CONFIG_CORE_SETTINGS.md) — lobby radius and spawn
- [Commands reference](COMMANDS.md) — `/setlobby`, `/swiftcore reload lobbyeffect`
- [Setup Guide](SETUP_GUIDE.md)
