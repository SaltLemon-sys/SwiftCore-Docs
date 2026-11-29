# SkyWars Loot (`database/skywars-loot.yml`)

This page documents **`plugins/SwiftCore/database/skywars-loot.yml`** — tiered random chest loot and snowball/egg knockback tuning for kits with the **`skywars`** kit rule. Chests are filled automatically when SkyWars matches start and when duel rounds reset.

**File:** `plugins/SwiftCore/database/skywars-loot.yml`

**Reload:** `/swiftcore reload config` or `/swiftcore reload all` (no dedicated subcommand)

**Implementation:** `org.lime.swiftCore.skywars.SkyWarsLootManager`

---

## Quick reference

| Key | Type | Default | Purpose |
| --- | --- | --- | --- |
| `skywars-loot.enabled` | boolean | `true` | Master switch for chest filling |
| `scan-radius` | int | `10` | Block cube radius to search for chests |
| `tier1.min-items` / `max-items` | int | `2` / `4` | Loot count per spawn-island chest |
| `tier1.items` | list | — | Item pool for `pos1` / `pos2` chests |
| `tier2.min-items` / `max-items` | int | `4` / `7` | Loot count per mid-map chest |
| `tier2.items` | list | — | Item pool for centre chests |
| `projectile-knockback.strength` | double | `0.5` | Snowball/egg knockback horizontal scale |
| `projectile-knockback.y-force` | double | `0.3` | Vertical velocity added on hit |

All keys live under the root section **`skywars-loot:`**.

---

## When chests are filled

`fillChests(arena, kitName)` is called from duel, party, and bot-duel start paths. It **returns immediately** unless:

1. `skywars-loot.enabled: true`, and  
2. The kit has kit rule **`skywars: true`**.

| Trigger | When |
| --- | --- |
| Duel / queue match start | After teleport to arena, before kits given |
| Duel next round | Arena reset + `fillChests` before kits re-given |
| Party FFA / Split / Vs | Party game start (and round resets where applicable) |
| Bot duel | Bot match start |

**Arena requirements:** `pos1`, `pos2`, and `centre` must all be set on the arena or filling is skipped.

---

## Chest tier layout

```text
Arena schematic
        │
        ├─ pos1 ± scan-radius  →  tier1 loot (spawn island chests)
        ├─ pos2 ± scan-radius  →  tier1 loot (other spawn island)
        └─ centre ± scan-radius →  tier2 loot (mid-map chests)
```

For each anchor (`pos1`, `pos2`, `centre`), the plugin scans a **cube** from `-scan-radius` to `+scan-radius` on X/Y/Z and collects blocks of type **`CHEST`** or **`TRAPPED_CHEST`**.

Each matching chest is **cleared** and repopulated with random loot from the appropriate tier pool.

---

## Loot generation

For each chest:

1. Pick item count = random integer in **`[min-items, max-items]`** (inclusive).
2. Shuffle the tier’s `items` pool.
3. Take the first N entries from the shuffled list (N = count, capped by pool size).
4. Place stacks in **random inventory slots** (not stacked into slot 0).

**Implications:**

- Same chest never gets two copies of the same pool entry in one roll (selection is without replacement from the shuffled list).
- If `max-items` > pool size, you get at most `pool.size()` items.
- Invalid materials in string entries are **silently skipped** when parsing config.

---

## Item formats

### Simple string

```yaml
- "IRON_SWORD"        # amount 1
- "BREAD:5"           # material:amount
- "ARROW:8"
```

Uses Bukkit `Material.matchMaterial` on the name before `:`.

### Map with enchantments

```yaml
- material: IRON_SWORD
  enchantments:
    SHARPNESS: 2
    UNBREAKING: 1
- material: BOW
  amount: 1
  enchantments:
    POWER: 2
    INFINITY: 1
```

Enchantment keys are resolved via `Registry.ENCHANTMENT` (`SHARPNESS`, `POWER`, etc.). Unknown enchant names are skipped.

---

## Projectile knockback

When a player with kit rule **`skywars: true`** hits another player with a **snowball** or **egg**, knockback uses `projectile-knockback` from this file — **unless** the kit also has dedicated rules that take priority:

| Priority | Kit rule | Knockback source |
| --- | --- | --- |
| 1 | `snowballknockback` (snowballs only) | `config.yml` → `kit-rules.snowball-knockback` |
| 2 | `eggknockback` (eggs only) | `config.yml` → `kit-rules.egg-knockback` |
| 3 | `skywars` | `skywars-loot.yml` → `projectile-knockback` |

Velocity is applied away from shooter with horizontal scale `strength` and Y component set to `y-force`.

---

## Related kit rules (not in this file)

These are enabled per kit via `/kit rules`, not in `skywars-loot.yml`:

| Rule | ID | Behavior |
| --- | --- | --- |
| SkyWars chests | `skywars` | Enables chest fill + fallback projectile knockback |
| Auto-smelt | `skywarsautosmelt` | Ores/logs break into smelted drops |
| Wood → planks | `skywarswoodtoplanks` | Logs drop 4 planks instead of logs |

See [Kit Mechanics & Rules](CONFIG_KIT_MECHANICS.md).

---

## Examples

### Default-style pools (bundled)

```yaml
skywars-loot:
  enabled: true
  scan-radius: 10

  tier1:
    min-items: 2
    max-items: 4
    items:
      - "IRON_SWORD"
      - "BREAD:5"
      - "LEATHER_CHESTPLATE"
      - "COBBLESTONE:16"

  tier2:
    min-items: 4
    max-items: 7
    items:
      - "GOLDEN_APPLE:2"
      - "DIAMOND_SWORD"
      - material: BOW
        enchantments:
          POWER: 2
          INFINITY: 1

  projectile-knockback:
    strength: 0.5
    y-force: 0.3
```

### Larger mid-map pulls, tighter spawns

```yaml
skywars-loot:
  enabled: true
  scan-radius: 12

  tier1:
    min-items: 1
    max-items: 3
    items:
      - "STONE_SWORD"
      - "BREAD:3"

  tier2:
    min-items: 6
    max-items: 8
    items:
      - "DIAMOND_CHESTPLATE"
      - "ENDER_PEARL:2"
      - "GOLDEN_APPLE:1"
```

### Disable chest fill but keep knockback values loaded

```yaml
skywars-loot:
  enabled: false
  projectile-knockback:
    strength: 0.8
    y-force: 0.4
```

Chests won’t refill when `enabled: false`, but knockback getters still return the configured values for skywars kits.

---

## Reload behavior

| Command | Effect |
| --- | --- |
| `/swiftcore reload config` | `SkyWarsLootManager.reload()` — re-reads YAML, clears internal chest cache map |
| `/swiftcore reload all` | Same |

Already-running matches are **not** re-looted until the next `fillChests` call (new match or next duel round).

---

## Unwired or misleading behavior

| Item | Detail |
| --- | --- |
| `arenaChestCache` field | Declared and cleared on reload but **never populated** — chests are rescanned every `fillChests` call |
| Dedicated reload command | None (`reloadSkyWarsLoot()` exists but only used from config/all reload) |
| Double chests | Each physical chest block is filled independently; no special double-chest pairing |
| Barrels / shulker boxes | Not scanned — only `CHEST` and `TRAPPED_CHEST` |

---

## Troubleshooting

| Problem | Check |
| --- | --- |
| Chests empty after match | Kit rule `skywars: true`; `enabled: true`; arena has `pos1`, `pos2`, `centre` |
| Only some chests fill | Chest must be within `scan-radius` of pos1, pos2, or centre |
| Mid chests same as spawn | Tier2 only scans **centre** — move mid chests closer or increase `scan-radius` |
| Too much / too little loot | Adjust `min-items` / `max-items` and pool size |
| Enchanted items missing enchants | Valid enchant name; check server registry for modded enchants |
| Snowball knockback unchanged | Kit may have `snowballknockback` / `eggknockback` overriding skywars values |
| Config edits ignored | `/swiftcore reload config` |
| Party non-skywars kit | `fillChests` is called but no-ops without `skywars` rule |

---

## See also

- [Arena Settings](CONFIG_ARENA_SETTINGS.md) — `pos1`, `pos2`, `centre`, schematic reset
- [Kit Mechanics & Rules](CONFIG_KIT_MECHANICS.md) — `skywars`, `skywarsautosmelt`, `skywarswoodtoplanks`, snowball/egg knockback in `config.yml`
- [Match Settings](CONFIG_MATCH_SETTINGS.md) — duel round reset flow
- [Party Settings](CONFIG_PARTY_SETTINGS.md) — party game starts that call chest fill
- [Parkour Checkpoints](CONFIG_PARKOUR.md) — other arena-scoped `database/` file
