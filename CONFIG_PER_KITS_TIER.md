# Per-Kit Tier Settings (`config.yml` → `per-kits-tier`)

This page documents the **`per-kits-tier`** section of `plugins/SwiftCore/config.yml` (lines 675–704). When configured, each ranked kit gets its **own ELO ladder**, tier names, and optional reward commands — separate from the global `tier-ranks` ladder.

**File:** `plugins/SwiftCore/config.yml`

**Storage:** `plugins/SwiftCore/database/kitsrank.yml` (per-player, per-kit ELO)

**Default install:** The example `tank` block is **commented out** — with no entries, SwiftCore uses **global** `tier-ranks` only.

**Reload:** `KitsRankManager.reloadConfig()` exists but is **not** called on `/swiftcore reload config` — **restart** after changing this section.

---

## Quick reference

| Key (per kit) | Purpose |
| --- | --- |
| `starting-tier` | Default ELO for this kit; also “Unranked” threshold for display |
| `<tierId>.name` | Colored tier display name |
| `<tierId>.tier-range` | Inclusive ELO range `"min-max"` |
| `<tierId>.command` | Optional single console command when entering this tier |

Use the **normal kit name** (e.g. `tank`, `nodebuff`) — not the ranked variant. Internally stored as `tier<kitname>` (e.g. `tiertank`).

---

## Example configuration

```yaml
per-kits-tier:
  tank:
    starting-tier: 0
    iron1:
      name: '&7Iron I'
      tier-range: 0-400
      command: ''
    iron2:
      name: '&7Iron II'
      tier-range: 401-600
      command: ''
    gold1:
      name: '&6Gold I'
      tier-range: 801-1000
      command: 'give %player% golden_apple 4'
    diamond1:
      name: '&3Diamond I'
      tier-range: 1201-1500
      command: 'eco give %player% 250'
```

Add one top-level key per kit that has ranked (`tier<kit>`) queue support.

---

## How it fits in ranked

```text
Ranked match ends (tiernodebuff)
        │
        ├─ Kit ELO  → KitsRankManager (kitsrank.yml) + per-kits-tier names
        ├─ Global ELO → player_ranked + tier-ranks names
        │
        ▼
Global display ELO = average of ALL kits in per-kits-tier
Matchmaking rating = (global ELO + this kit's ELO) / 2
```

| System | Config | Storage |
| --- | --- | --- |
| **Per-kit tier** | `per-kits-tier` | `database/kitsrank.yml` |
| **Global tier** | `tier-ranks` | `player_ranked` table |

When **`per-kits-tier` is empty**, global ELO comes only from `player_ranked.tier_points` and global tier names from `tier-ranks`.

When **any kit** is configured here, global **display** ELO becomes the **average** of every configured kit's points (missing kits use their `starting-tier`).

See [Ranked Settings](CONFIG_RANKED_SETTINGS.md) and [Tier Ranks](CONFIG_TIER_RANKS.md).

---

## Kit naming

| You configure | Ranked kit in game | Stored in kitsrank.yml |
| --- | --- | --- |
| `tank` | `tiertank` | `tiertank: 950` |
| `nodebuff` | `tiernodebuff` | `tiernodebuff: 1100` |

Placeholders and commands accept either form; the manager normalizes internally.

---

## `starting-tier`

Optional per-kit default ELO when the player has no stored value for that kit.

```yaml
tank:
  starting-tier: 0
```

| Use | Behavior |
| --- | --- |
| Missing stored ELO | Returns `starting-tier` (default **0** if omitted) |
| `%swiftcore_tier_rank<kit>%` | Shows **§7Unranked** while points `<= starting-tier` |
| Migration | Legacy stats below starting tier are not auto-migrated |

```yaml
nodebuff:
  starting-tier: 1000
```

With `starting-tier: 1000`, players need **1001+** kit ELO before placeholders show a named tier (same pattern as global `tier-ranks.starting-tier`).

---

## Tier entries

Each tier under a kit (except `starting-tier`) is a subsection:

```yaml
gold1:
  name: '&6Gold I'
  tier-range: 801-1000
  command: 'give %player% emerald 1'
```

| Field | Description |
| --- | --- |
| `name` | Display name (`&` color codes) |
| `tier-range` | Inclusive `"min-max"` ELO range |
| `command` | Optional — **one** console command when player **enters** this range |

### Tier matching

- First tier where `points >= min AND points <= max` wins
- Avoid overlapping ranges and gaps (same rules as `tier-ranks`)
- Tier id (`gold1`, `iron2`) is internal only — players see `name`

### `command` (per-tier reward)

Unlike `tier-commands` (global point thresholds), kit tier `command`:

- Fires when ELO **enters a tier range** (was outside, now inside)
- Runs **after ranked matches** via `addPoints()`
- Single command string (not a list); empty/`''` = disabled
- `%player%` replaced with player name; runs as console
- **No one-time tracking** — re-entering the range after dropping ELO can run again

See [Tier Commands](CONFIG_TIER_COMMANDS.md) for the global milestone system (different trigger logic).

---

## Placeholders

Requires the kit to exist in `per-kits-tier`:

| Placeholder | Returns |
| --- | --- |
| `%swiftcore_tier_rank<kit>%` | Kit tier name (e.g. `%swiftcore_tier_ranktank%`) |
| `%swiftcore_tier_points<kit>%` | Kit ELO |
| `%swiftcore_ranked_nextrank<kit>%` | Next tier name for that kit |
| `%swiftcore_ranked_progress<kit>%` | Progress % toward next tier (0–100) |
| `%swiftcore_highest_tier_rank%` | Tier name of player's highest kit ELO |
| `%swiftcore_highest_tier_points%` | Highest kit ELO value |

Global placeholders (`%swiftcore_tier_rank%`, `%swiftcore_tier_points%`) use **averaged** kit ELO and **`tier-ranks`** names — not per-kit ladders.

If the kit has **no** `per-kits-tier` entry, dynamic kit placeholders fall back to **Unranked** / legacy stats tier points.

---

## Ranked match feedback

After a ranked match, post-game messages use **kit** tier from `per-kits-tier` when configured:

- `ranked-elo-win` / `ranked-elo-loss` show kit points and kit tier
- Kit tier up/down titles compare old vs new **kit** tier names
- `EloHistoryManager` records separate `kit` and `global` scope events

---

## Data file (`kitsrank.yml`)

```yaml
players:
  <uuid>:
    tiernodebuff: 1050
    tiertank: 820
```

- Auto-saved asynchronously when ELO changes
- Loaded on join (`preloadPlayerAsync`)
- Unloaded on quit (`unloadPlayer`)
- `/swiftcore resetrank` resets kit points to **0** for all configured kits

---

## Examples

### Single ranked kit with custom ladder

```yaml
per-kits-tier:
  nodebuff:
    starting-tier: 1000
    silver:
      name: '&7Silver'
      tier-range: 1001-1200
      command: ''
    gold:
      name: '&6Gold'
      tier-range: 1201-999999
      command: 'broadcast &6%player% hit Gold in Nodebuff!'
```

### Multiple kits sharing structure

Copy the same tier blocks under each kit key (`tank`, `gapple`, `builduhc`, …). Each kit tracks ELO independently.

### Rewards on tier entry only

```yaml
  tank:
    starting-tier: 0
    gold1:
      name: '&6Gold I'
      tier-range: 801-1000
      command: 'give %player% diamond 2'
```

---

## Reload behavior

| Action | Effect |
| --- | --- |
| `/swiftcore reload config` | **Does not** reload `per-kits-tier` cache |
| Server restart | Rebuilds kit tier cache from config |
| `KitsRankManager.reloadConfig()` | API/internal only — not wired to reload command |

---

## Troubleshooting

| Problem | Check |
| --- | --- |
| Placeholders always Unranked | Kit key under `per-kits-tier`; ELO above `starting-tier` |
| Global ELO looks wrong | Average of **all** configured kits — add all ranked kits or expect skew |
| Kit tier not updating after match | Ranked match only; kit must be `tier<name>` ranked kit |
| Reward command not running | Non-empty `command`; player **online**; entered new tier **range** |
| Command runs multiple times | No one-time flag — dropping and re-entering range re-fires |
| `tiertank` vs `tank` in YAML | Use normal name `tank` at top level |
| Config change ignored | Restart server |
| API shows wrong kit tier | API uses `per-kits-tier` only — never falls back to `tier-ranks` for kit tier |

---

## See also

- [Tier Ranks](CONFIG_TIER_RANKS.md) — global ladder
- [Tier Commands](CONFIG_TIER_COMMANDS.md) — global ELO milestone rewards
- [Ranked Settings](CONFIG_RANKED_SETTINGS.md) — ELO formula, matchmaking
- `database/kitsrank.yml` — persisted per-kit ELO
