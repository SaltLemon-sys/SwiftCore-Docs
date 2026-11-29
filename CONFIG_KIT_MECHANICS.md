# Kit Mechanics & Rules Settings

This page documents `plugins/SwiftCore/config.yml` lines **282–454**: bedwars feedback, consumables/projectiles, minigame modes (TNT Tag, Flower Crown, TNT Sumo), kit editor behavior, and global **kit-rules** tuning.

Many features require the matching **kit rule** enabled on a kit (via `/kit rules` or kit editor). See the kit-rule mapping table at the end.

**Reload:** `/swiftcore reload config` refreshes most values via `KitRulesListener.cacheProjectileConfig()`, `GoldenHeadItem.reload()`, and `HPIndicatorManager.cacheConfig()`. **`kit-rules.pre-potions`** reloads on `/swiftcore reload all` only (`reloadPrePotions()`).

---

## Quick reference

| Section | Purpose |
| --- | --- |
| `bedwars` | Bed break sound/title (kit rule: `bedwars`) |
| `golden-head` | Golden Head item eat behavior (rule: `goldenhead`) |
| `tnt` / `fireball` | Cooldowns + knockback for TNT/fireball jumps |
| `tnt-tag` | TNT Tag minigame (rule: `tnttag`) |
| `flower-crown` | Flower Crown minigame (rule: `flowercrown`) |
| `tnt-sumo` | TNT Sumo hits/explosions (rule: `tntsumo`) |
| `snowball` / `egg` | Projectile knockback (rules: `snowballknockback`, `eggknockback`) |
| `kit-editor` | Player kit editor save/shulker/FFA lock |
| `kit-rules` | Cooldowns, hearts, decay, HP bar, pre-potions, etc. |

---

## `bedwars`

```yaml
bedwars:
  reload-arrows: true
  reload-arrow-time: 5
  bed-break-sound: ENTITY_ENDER_DRAGON_GROWL
  bed-break-title:
    - title: "&cYour bed has been destroyed!"
      subtitle: "&fYou will no longer respawn"
```

| Key | Wired | Description |
| --- | --- | --- |
| `bed-break-sound` | Yes | Sound when opponent bed is destroyed |
| `bed-break-title` | Yes | Title/subtitle shown to bed owner when bed breaks |
| `reload-arrows` | No* | Listed in config; not read by Java code |
| `reload-arrow-time` | No* | Listed in config; not read by Java code |

\*Use kit rules / kit contents for arrow behavior instead.

### When it applies

Requires kit rule **`bedwars`** enabled. Match ends only after bed destruction; void kills and bed-break messaging use `messages.yml` templates (`bedwars-kill-message`, `bedwars-bed-destroyer`).

### Example

```yaml
bedwars:
  bed-break-sound: ENTITY_WITHER_SPAWN
  bed-break-title:
    - title: "&4&lBED DESTROYED"
      subtitle: "&7You can no longer respawn!"
```

Bed status placeholders use `match.bed-status` (see [Match Settings](CONFIG_MATCH_SETTINGS.md)).

---

## `golden-head`

Custom **player head** item with vanilla eat animation, visual slot cooldown, and potion effects. Legacy `PIGLIN_HEAD` kits auto-migrate.

```yaml
golden-head:
  texture-url: "http://textures.minecraft.net/texture/aa0c0ff130897f404ece7e74896bc3b830bd3cba566c9e0f475fbd3fc8c769e4"
  display-name: "&6&lGolden Head"
  consume-seconds: 1.6
  g-head-cooldown: 8
  message: "&fYou ate a &6Golden Head &fand Gained. &dRegeneration III &7(0:08) &f& &eAbsorption II &7(2:00)"
  ate-sound: "entity.generic.eat"
  effects:
    - effect: "minecraft:absorption"
      duration: 120
      amplifier: 1
      has-particles: false
    - effect: "minecraft:regeneration"
      duration: 8
      amplifier: 2
      has-particles: false
```

| Key | Description |
| --- | --- |
| `texture-url` | Mojang texture URL for the skull skin |
| `display-name` | Item name |
| `consume-seconds` | Hold right-click duration (like food) |
| `g-head-cooldown` | Visual item cooldown in hotbar after eating (seconds) |
| `message` | Chat message on consume |
| `ate-sound` | Sound on eat |
| `effects` | Potion effects list |

**Effect entry fields:**

| Field | Description |
| --- | --- |
| `effect` | Namespaced or Bukkit effect id (e.g. `minecraft:regeneration`) |
| `duration` | Seconds |
| `amplifier` | 0 = level I, 1 = level II, etc. |
| `has-particles` | Show effect particles |

**Kit rule:** `goldenhead`

**Example — fast eat, short cooldown:**

```yaml
golden-head:
  consume-seconds: 1.0
  g-head-cooldown: 5
  effects:
    - effect: "minecraft:regeneration"
      duration: 5
      amplifier: 1
      has-particles: false
```

---

## `tnt`

TNT placement/jump behavior when kit rules **`tntjumps`** and/or **`autotnt`** are enabled.

```yaml
tnt:
  source-damage: -1
  knockback:
    radius:
      x: 2
      y: 2
      z: 2
    multiplier: 1.5
    y-force: 1.5
  cooldown:
    enabled: true
    cooldown: 2
    rename-item: '&fCooldown: &e<time> &fseconds'
```

| Key | Description |
| --- | --- |
| `source-damage` | `-1` = vanilla TNT damage; `0` = no damage; positive = custom damage |
| `knockback.radius.*` | Box around TNT for knockback application |
| `knockback.multiplier` | Horizontal knockback strength |
| `knockback.y-force` | Vertical knockback |
| `cooldown.enabled` | TNT use cooldown |
| `cooldown.cooldown` | Cooldown seconds |
| `cooldown.rename-item` | Action bar text while cooling; `<time>` = seconds left |

**Example — low-damage cannon:**

```yaml
tnt:
  source-damage: 0
  knockback:
    multiplier: 2.0
    y-force: 2.0
  cooldown:
    enabled: true
    cooldown: 3
```

---

## `fireball`

Fire charge shooting when rules **`shootfireball`** / **`fireballjumps`** are enabled.

```yaml
fireball:
  shooter-damage: 0
  knockback:
    radius:
      x: 2
      y: 2
      z: 2
    multiplier: 1.5
    y-force: 1.5
  cooldown:
    enabled: true
    cooldown: 2
    rename-item: '&fCooldown: &e<time> &fseconds'
```

Same structure as `tnt` knockback/cooldown. **`shooter-damage`** is listed in config but **not read** by code — fireball self-damage uses explosion/yield logic instead.

With **`fireballjumps`**, explosion yield is `0` and knockback applies to shooter when hit rules match.

---

## `tnt-tag`

TNT Tag elimination mode — one player holds TNT; timer counts down; holder explodes if not passed in time.

```yaml
tnt-tag:
  timer: 15
  actionbar-holder: "&c💣 You will be Exploded in: &f%time%s"
  actionbar-others: "&e💣 TNT Exploding in: &f%time%s &7| &c%holder%"
  sounds:
    tag: "ENTITY_ITEM_PICKUP"
    tick: "BLOCK_NOTE_BLOCK_HAT"
    explosion: "ENTITY_GENERIC_EXPLODE"
```

| Key | Description |
| --- | --- |
| `timer` | Seconds before holder explodes |
| `actionbar-holder` | Holder action bar; `%time%` = seconds left |
| `actionbar-others` | Others' action bar; `%time%`, `%holder%` |
| `sounds.tag` | When TNT is passed |
| `sounds.tick` | Timer tick sound |
| `sounds.explosion` | Elimination explosion |

**Kit rule:** `tnttag`

**Example — fast-paced tag:**

```yaml
tnt-tag:
  timer: 10
  actionbar-holder: "&c&lTAG! &f%time%s"
```

---

## `flower-crown`

Flower Crown mode — protect your flower; steal others' flowers; last holder wins.

```yaml
flower-crown:
  timer: 20
  actionbar-holder: "&d🌸 Protect your Flower: &f%time%s"
  actionbar-others: "&e🌸 Protecting Timer: &f%time%s &7| &e%holder%"
  flower-item: "POPPY"
  sounds:
    give: "ENTITY_ITEM_PICKUP"
    steal: "ENTITY_EXPERIENCE_ORB_PICKUP"
    tick: "BLOCK_NOTE_BLOCK_HARP"
    win: "ENTITY_PLAYER_LEVELUP"
    eliminate: "ENTITY_VILLAGER_NO"
```

| Key | Description |
| --- | --- |
| `timer` | Protection timer length (seconds) |
| `actionbar-holder` / `actionbar-others` | `%time%`, `%holder%` placeholders |
| `flower-item` | Material given as crown (e.g. `POPPY`, `DANDELION`) |
| `sounds.*` | give, steal, tick, win, eliminate |

**Kit rule:** `flowercrown`

Disabled in party games if kit not allowed — message `party-flower-crown-disabled` in `messages.yml`.

---

## `tnt-sumo`

TNT Sumo — instant TNT explosions, hit limits, block break timing.

```yaml
tnt-sumo:
  knockback:
    grounded:
      strength: 0.3
      y-force: 0.2
    airborne:
      strength: 1.5
      y-force: 0.8
    airborne-threshold: 0.5
  max-hits: 10
  block-break-time: 40
```

| Key | Description |
| --- | --- |
| `knockback.grounded.strength` / `y-force` | Knockback when on ground |
| `knockback.airborne.strength` / `y-force` | Knockback when in air |
| `knockback.airborne-threshold` | Y velocity threshold for "airborne" |
| `max-hits` | Hits before elimination |
| `block-break-time` | Ticks before placed blocks break (20 ticks = 1s) |

**Kit rule:** `tntsumo`

---

## `snowball` and `egg`

Projectile knockback when kit rules **`snowballknockback`** / **`eggknockback`** are enabled.

```yaml
snowball:
  knockback:
    strength: 0.5
    y-force: 0.3

egg:
  knockback:
    strength: 0.5
    y-force: 0.3
```

| Key | Description |
| --- | --- |
| `knockback.strength` | Horizontal knockback multiplier |
| `knockback.y-force` | Vertical component |

**Example — stronger snowball KB:**

```yaml
snowball:
  knockback:
    strength: 0.8
    y-force: 0.5
```

---

## `kit-editor`

Player kit layout editor settings.

```yaml
kit-editor:
  auto-save-on-close: true
  strict-layout-validation: true
  post-ffa-leave-edit-lock-ms: 5000
  shulker-box-editor:
    enabled: true
```

| Key | Default | Description |
| --- | --- | --- |
| `auto-save-on-close` | `true` | Save kit layout when closing editor inventory |
| `strict-layout-validation` | `true` | Reject layouts containing items beyond the kit's original item budget |
| `post-ffa-leave-edit-lock-ms` | `5000` | Block kit editor for this many ms after leaving FFA (anti-exploit). `0` = disabled |
| `shulker-box-editor.enabled` | `true` | Allow editing shulker contents inside kit editor |

Set `strict-layout-validation: false` to save arbitrary inventory contents for
all kits. A kit with the `custom-items` rule enabled bypasses strict validation
regardless of this global setting. If a strict save fails, the editor remains
active so the player can remove invalid items and retry.

**Example — no auto-save (staff approval flow):**

```yaml
kit-editor:
  auto-save-on-close: false
  post-ffa-leave-edit-lock-ms: 10000
```

**Example — disable shulker editing:**

```yaml
kit-editor:
  shulker-box-editor:
    enabled: false
```

---

## `kit-rules`

Global tuning for kit rule behavior. Individual kits enable/disable rules via `/kit rules <kit>` or the kit rules GUI — this section sets **numbers and defaults** when rules are on.

```yaml
kit-rules:
  gapple-cooldown: 5
  god-apple-cooldown: 300
  enderpearl-cooldown: 16
  hearts:
    crystal: 20
    uhc: 10
    nodebuff: 10
  max-fight-duration:
    bedwars: 300
    bridge: 180
  damage-multiplier:
    default: 2.0
  block-decay:
    decay-time: 6
    cascade:
      enabled: true
      delay: 3
  bridge-points:
    default: 5
  hp-indicator:
    title: "&c❤"
    render-distance: 32
    scope: both
    update-interval: 2
  lava-raise:
    enabled: true
    start-delay-ticks: 100
    layer-interval-ticks: 20
    blocks-per-tick: 256
  pre-potions:
    sound: "ENTITY_WITCH_DRINK"
```

---

### Cooldowns (seconds)

| Key | Kit rules using it |
| --- | --- |
| `gapple-cooldown` | `visualgapplecooldown` |
| `god-apple-cooldown` | `visualgodapplecooldown` |
| `enderpearl-cooldown` | `visualenderpearlcooldown` |

```yaml
kit-rules:
  gapple-cooldown: 3
  god-apple-cooldown: 120
  enderpearl-cooldown: 12
```

---

### `hearts`

Custom max health per kit when rule **`hearts`** is enabled. Value is in **hearts** (10 = 20 HP).

```yaml
kit-rules:
  hearts:
    crystal: 20
    uhc: 10
    nodebuff: 10
    gapple: 12
```

---

### `max-fight-duration`

Per-kit match timeout in **minutes** when rule **`maxfightduration`** is enabled. Falls back to `match.max-fight-duration`.

```yaml
kit-rules:
  max-fight-duration:
    bedwars: 300
    bridge: 180
    nodebuff: 15
```

---

### `damage-multiplier`

Damage multiplier when rule **`damagemultiplier`** is enabled.

```yaml
kit-rules:
  damage-multiplier:
    default: 2.0
    nodebuff: 3.0
    sumo: 1.5
```

---

### `block-decay`

When rule **`blockdecay`** is enabled, blocks players touch decay and disappear.

| Key | Description |
| --- | --- |
| `decay-time` | Seconds until block breaks |
| `cascade.enabled` | Spread decay to nearby blocks |
| `cascade.delay` | Seconds between cascade steps |

```yaml
kit-rules:
  block-decay:
    decay-time: 4
    cascade:
      enabled: true
      delay: 2
```

---

### `bridge-points`

```yaml
kit-rules:
  bridge-points:
    default: 5
```

Listed for kit rule **`bridgepoints`** but **not read by Java code** currently. Bridge wins use end-portal goal detection (`checkBridgeGoal`) per round.

---

### `hp-indicator`

Floating health display below nametags when rule **`hpindicator`** is enabled.

```yaml
kit-rules:
  hp-indicator:
    title: "&c❤"
    render-distance: 32
    scope: both
    update-interval: 2
```

| Key | Description |
| --- | --- |
| `title` | Prefix before HP number |
| `render-distance` | Blocks to send score packets (client renders ~10–12 blocks) |
| `scope` | `fighters`, `spectators`, or `both` |
| `update-interval` | Ticks between refreshes; `0` = damage events only |

---

### `lava-raise`

When rule **`lavaraise`** is enabled, stationary lava fills air blocks from
the arena's lowest configured corner Y to its highest Y. The generated lava is
restored immediately when the round or match ends, before the arena reset.

```yaml
kit-rules:
  lava-raise:
    enabled: true
    start-delay-ticks: 100
    layer-interval-ticks: 20
    blocks-per-tick: 256
```

| Key | Description |
| --- | --- |
| `enabled` | Global switch; the kit must also have the `lavaraise` rule |
| `start-delay-ticks` | Delay after `Fight!` before the first layer |
| `layer-interval-ticks` | Pause between completed Y layers |
| `blocks-per-tick` | Work limit used to prevent large arena lag spikes |

The arena must have `corner1` and `corner2` configured. Lava flow is disabled
inside an active Lava Raise arena so all generated blocks can be cleaned
reliably. Reload with `/swiftcore reload lavaraise` or `/swiftcore reload config`.

---

### `pre-potions`

Effects applied at **match/round start** when rule **`prepotions`** is enabled.

```yaml
kit-rules:
  pre-potions:
    sound: "ENTITY_WITCH_DRINK"
    nodebuff:
      - type: SPEED
        amplifier: 1
        duration: 600
        ambient: true
        particles: false
        icon: true
      - type: STRENGTH
        amplifier: 0
        duration: 600
        ambient: true
        particles: false
        icon: true
    default:
      - type: RESISTANCE
        amplifier: 0
        duration: -1
        ambient: true
        particles: false
        icon: true
```

| Effect field | Description |
| --- | --- |
| `type` | Bukkit `PotionEffectType` name |
| `amplifier` | 0-based level |
| `duration` | Ticks (`-1` = infinite until cleared) |
| `ambient` | Translucent particles |
| `particles` | Normal particles |
| `icon` | HUD effect icon |

Per-kit keys match kit names (lowercase). `default` applies to any prepotions kit without a specific entry.

**Reload:** `/swiftcore reload all` (not plain `reload config`).

---

## Kit rule → config mapping

Enable rules on kits via `/kit rules <kit>`. These config sections apply when the rule is on:

| Kit rule | Config section(s) |
| --- | --- |
| `bedwars` | `bedwars.*`, `kit-rules.hearts`, `max-fight-duration.bedwars` |
| `goldenhead` | `golden-head.*` |
| `tntjumps` / `autotnt` | `tnt.*` |
| `shootfireball` / `fireballjumps` | `fireball.*` |
| `tnttag` | `tnt-tag.*` |
| `flowercrown` | `flower-crown.*` |
| `tntsumo` | `tnt-sumo.*` |
| `snowballknockback` | `snowball.*` |
| `eggknockback` | `egg.*` |
| `visualgapplecooldown` | `kit-rules.gapple-cooldown` |
| `visualgodapplecooldown` | `kit-rules.god-apple-cooldown` |
| `visualenderpearlcooldown` | `kit-rules.enderpearl-cooldown` |
| `hearts` | `kit-rules.hearts.<kit>` |
| `maxfightduration` | `kit-rules.max-fight-duration.<kit>` |
| `damagemultiplier` | `kit-rules.damage-multiplier.*` |
| `blockdecay` | `kit-rules.block-decay.*` |
| `hpindicator` | `kit-rules.hp-indicator.*` |
| `lavaraise` | `kit-rules.lava-raise.*` |
| `prepotions` | `kit-rules.pre-potions.*` |
| `bridge` | Bridge goal arenas (end portal blocks at spawns) |
| `bridgepoints` | `kit-rules.bridge-points` *(config only, not wired)* |
| `custom-items` | `kit-editor`, custom items menus |
| `pillarsoffortune` | `miscellaneous/pillaroffortune.yml` — random item drops every 5s; see [Pillars of Fortune](CONFIG_PILLARS_OF_FORTUNE.md) |

Full rule list: `KitRule` enum in source / `/kit rules` GUI descriptions.

**Reload:** `/swiftcore reload pillaroffortune` for Pillars item pool. Lobby effects (not a kit rule) use `/swiftcore reload lobbyeffect` — see [Lobby Effect Settings](CONFIG_LOBBY_EFFECT.md).

---

## Recommended presets

### Standard nodebuff UHC tuning

```yaml
kit-rules:
  gapple-cooldown: 5
  enderpearl-cooldown: 16
  hearts:
    nodebuff: 10
  pre-potions:
    sound: "ENTITY_WITCH_DRINK"
    nodebuff:
      - type: SPEED
        amplifier: 1
        duration: 600
        ambient: true
        particles: false
        icon: true
```

### Build UHC TNT/fireball

```yaml
tnt:
  source-damage: 0
  cooldown:
    cooldown: 2
fireball:
  cooldown:
    cooldown: 2
  knockback:
    multiplier: 1.8
    y-force: 1.6
```

### Minigame party kits

```yaml
tnt-tag:
  timer: 12
flower-crown:
  timer: 25
  flower-item: "BLUE_ORCHID"
tnt-sumo:
  max-hits: 8
```

---

## Troubleshooting

| Problem | Check |
| --- | --- |
| Golden head instant-eats | Paper data components; update Paper |
| TNT/fireball no cooldown UI | Rule enabled + `cooldown.enabled: true` |
| No knockback from fireball | `shootfireball` + `fireballjumps` rules |
| TNT Tag never starts | `tnttag` rule on kit |
| HP bar not showing | `hpindicator` rule + `hp-indicator.scope` |
| Pre-potions not applied | `prepotions` rule + kit entry under `pre-potions` |
| Pre-potion config not updating | Use `/swiftcore reload all` |
| Bridge points setting ignored | `bridge-points` not wired in code yet |
| Bed arrow reload ignored | `reload-arrows` not wired in code yet |
| Kit editor open after FFA | Lower `post-ffa-leave-edit-lock-ms` or set `0` |

---

## See also

- [Match Settings](CONFIG_MATCH_SETTINGS.md) — `match.max-fight-duration`, bed status placeholders
- [Party Settings](CONFIG_PARTY_SETTINGS.md) — party game countdowns, disabled kits
- [Ranked Settings](CONFIG_RANKED_SETTINGS.md)
- [Free For All Settings](CONFIG_FFA_SETTINGS.md) — FFA kit rules active in FFA
- [Core Config Settings](CONFIG_CORE_SETTINGS.md)
- `messages.yml` — bedwars kill/destroyer messages
- [SkyWars Loot](CONFIG_SKYWARS_LOOT.md) — tiered chest loot + projectile knockback (kit rule: `skywars`)
- [Parkour Checkpoints](CONFIG_PARKOUR.md) — arena plate routes (kit rule: `parkour`)
