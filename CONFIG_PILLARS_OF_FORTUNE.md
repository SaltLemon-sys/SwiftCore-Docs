# Pillars of Fortune Settings

**Pillars of Fortune** is a kit rule that gives living players a random item every **5 seconds** during duels and party games. Arena structure, pillars, void walls, and elimination use your **existing arena setup** — SwiftCore does not generate blocks for this mode.

**Config file:** `plugins/SwiftCore/miscellaneous/pillaroffortune.yml`

**Kit rule:** `pillarsoffortune` (enable via `/kit rules <kit>`)

**Reload:** `/swiftcore reload pillaroffortune` or `/swiftcore reload all`

---

## Quick reference

| Key | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Master toggle for the item drop system |
| `min-players` | `2` | Minimum online participants required to start a Pillars session |
| `items` | — | Weighted random item pool |

Only **`enabled`**, **`min-players`**, and **`items`** are configurable. Drop interval is fixed at **5 seconds** (100 ticks).

---

## Example config

```yaml
enabled: true
min-players: 2

items:
  oak_planks:
    material: OAK_PLANKS
    min-amount: 16
    max-amount: 32
    weight: 10
  stone_sword:
    material: STONE_SWORD
    amount: 1
    weight: 3
  ender_pearl:
    material: ENDER_PEARL
    min-amount: 1
    max-amount: 2
    weight: 1
```

---

## Item entry fields

| Field | Description |
| --- | --- |
| `enabled` | Optional; defaults to `true` |
| `material` | Bukkit material name |
| `amount` | Fixed stack size (used when `min-amount` / `max-amount` omitted) |
| `min-amount` | Minimum stack size for random rolls |
| `max-amount` | Maximum stack size for random rolls |
| `weight` | Relative drop weight (higher = more common) |

If inventory is full, overflow items drop at the player's feet.

---

## Arena setup

Build your Pillars map manually (pillars, bedrock, void, kill height, etc.). SwiftCore only handles **spawn placement** and **item drops**.

### 1. Create and configure the arena

Use normal arena setup:

```text
/arena create <name> build
/arena pos1 <name>
/arena pos2 <name>
/arena centre <name>
/arena corner1 <name>
/arena corner2 <name>
/arena killbelowy <name> <y>
/arena kits <name> <kitname>
```

Set **`killbelowy`** (or rely on existing void/kill logic) for elimination — Pillars uses the same height-based elimination as other modes.

### 2. Set multiple spawn positions

Stand on each pillar/spawn and save a named position:

```text
/swiftcore player spawner position update <arenaname> spawn1
/swiftcore player spawner position update <arenaname> spawn2
/swiftcore player spawner position update <arenaname> spawn3
/swiftcore player spawner position update <arenaname> spawn4
```

Positions are stored in `data/arenas.yml` under `customPositions`. Names are sorted alphabetically when assigning players.

**Alternative (FFA arenas only):**

```text
/arena ffa <arenaname>
/arena setpos <arenaname> spawn1
```

Both commands write to the same `customPositions` map.

### 3. Enable the kit rule

```text
/kit rules <kitname>
```

Enable **`pillarsoffortune`** on the kit used for duels or party games.

### 4. Reload item pool (optional)

```text
/swiftcore reload pillaroffortune
```

---

## Spawn assignment

When a Pillars match starts:

1. If the arena has **custom positions**, players are teleported to them in sorted name order (`spawn1`, `spawn2`, …). Extra players wrap around (player 5 uses `spawn1` again if you have 4 spawns).
2. If no custom positions exist, fallback order is: `pos1` → `pos2` → `centre`.

---

## Game flow

```text
Kit has pillarsoffortune rule
        ↓
Duel or party match starts (≥ min-players)
        ↓
Players placed at arena custom spawns
        ↓
Every 5s → random weighted item to each living player
        ↓
Death / void / killbelowy → normal SwiftCore elimination
        ↓
Last player wins → normal match/party cleanup
```

Works in **duels**, **party FFA**, **party split**, and **party vs party** when the kit rule is enabled.

---

## Troubleshooting

| Problem | Check |
| --- | --- |
| No item drops | `enabled: true`, kit rule `pillarsoffortune` enabled, ≥ `min-players` online |
| Players spawn at centre only | Set custom positions with `/swiftcore player spawner position update` |
| Party with 1 player no drops | Raise party size or lower `min-players` (minimum is 2) |
| Items not updating | `/swiftcore reload pillaroffortune` |
| Elimination not working | Configure arena `killbelowy` / void like any other mode |

---

## See also

- [Kit Mechanics & Rules](CONFIG_KIT_MECHANICS.md) — kit rules overview
- [Arena Settings](CONFIG_ARENA_SETTINGS.md) — positions, kill Y, schematics
- [Setup Guide](SETUP_GUIDE.md) — full arena workflow
- [Commands reference](COMMANDS.md) — spawn position command
