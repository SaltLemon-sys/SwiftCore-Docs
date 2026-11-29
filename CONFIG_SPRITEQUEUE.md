# Kit Sprites (`spritequeue.yml`)

This page documents **`plugins/SwiftCore/miscellaneous/spritequeue.yml`** — kit-to-sprite mappings for queue and match-found UI. Sprites render as Minecraft **inventory icon glyphs** (MiniMessage `<sprite:…>` tags) in action bars, chat messages, and PlaceholderAPI expansions.

**File:** `plugins/SwiftCore/miscellaneous/spritequeue.yml`

**Reload:** `/swiftcore reload config` or `/swiftcore reload all` (no dedicated subcommand)

**Implementation:** `MatchFoundEffects.loadQueueSpriteConfig()` / `getQueueSprite()`

---

## Quick reference

| Key | Type | Default | Purpose |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | Load kit sprite map |
| `default-sprite` | string | `""` | Fallback when kit has no entry |
| `default-atlas` | string | `minecraft:items` | Atlas for shorthand kit values |
| `kits.<kit>` | string or section | — | Per-kit sprite definition |

---

## What sprites are used for

Sprites appear wherever SwiftCore injects `%kit_sprite%`, `%queue_sprite%`, or `%sprite%`:

| Surface | Config / code |
| --- | --- |
| Queue searching action bar | `config.yml` → `match.match-found.queue-join-actionbar.message` |
| Match-found action bar | `config.yml` → `match.match-found.match-found-actionbar.message` |
| Queue match-found chat | `messages.yml` → `queue-found-match` (placeholders from `SwiftCore` / `QueueMatchHandler`) |
| PlaceholderAPI | `%swiftcore_kit_sprite%`, `%swiftcore_queue_sprite%`, `%swiftcore_sprite%`, `%swiftcore_kit_sprite_<kit>%` |

**Requires:** A client that supports Adventure/MiniMessage **sprite tags** (Paper 1.21+ style inventory sprites). Older clients may show nothing or broken text for sprite tags.

See [Match Settings → action bars](CONFIG_MATCH_SETTINGS.md#match-foundqueue-join-actionbar) for the message templates that consume these placeholders.

---

## Resolution flow

```text
getQueueSprite(kitName)
        │
        ├─ spritequeue.yml enabled: false? → return "" for all lookups
        │
        ├─ kits.<kitName lowercased> in cache? → return mapped <sprite:…> tag
        │
        ├─ kit starts with "tier" (e.g. tiernodebuff)?
        │     └─ try kits.<name without "tier"> → return if found
        │
        └─ else → return default-sprite (may be empty)
```

**Ranked kits:** `tiernodebuff` automatically falls back to the `nodebuff` entry if present.

**Random kit profiles:** Lookup uses the **queue kit name** (e.g. `randomkit`), not the kit rolled after matchmaking. Map `randomkit` in `kits` if you use random profiles.

---

## Settings

### `enabled`

**Type:** boolean · **Default:** `true`

When `false`, the sprite cache is not populated and `getQueueSprite()` always returns an empty string (placeholders expand to nothing).

---

### `default-sprite`

**Type:** string · **Default:** `""` (empty)

Sprite shown for kits **without** a `kits` entry. Empty means no icon — only the rest of your message text appears.

Supports the same formats as kit entries (shorthand item name, `item/…` path, or full `<sprite:…>` tag).

**Legacy alias:** Code also accepts a root key `default` if `default-sprite` is missing.

**Example — generic sword for unmapped kits:**

```yaml
default-sprite: "iron_sword"
default-atlas: "minecraft:items"
```

---

### `default-atlas`

**Type:** string · **Default:** `minecraft:items`

Atlas namespace used when a kit value is a **simple name** (not a full sprite path or tag).

| Input in YAML | Normalized tag |
| --- | --- |
| `potion` | `<sprite:items:item/potion>` |
| `item/potion` | `<sprite:items:item/potion>` |
| `blocks:stone` | `<sprite:items:blocks:stone>` |
| `<sprite:items:item/emerald>` | Used as-is (normalized quoting) |

Per-kit sections can override atlas with their own `atlas:` key.

---

### `kits`

Map of **kit name → sprite**. Keys are case-insensitive (stored lowercased).

#### Shorthand (string value)

```yaml
kits:
  nodebuff: "potion"
  crystal: "end_crystal"
  bridge: "blue_terracotta"
```

Uses `default-atlas` and prefixes `item/` when no `/` or `:` is present.

#### Full path string

```yaml
kits:
  nodebuff: "item/potion"
```

#### Pre-built MiniMessage tag

```yaml
kits:
  custom: '<sprite:items:item/emerald>'
```

#### Nested section (custom atlas)

```yaml
kits:
  sword:
    atlas: "minecraft:items"
    sprite: "item/diamond_sword"
```

Nested sections also accept `tag` or `item` instead of `sprite` (same meaning).

Empty or blank values are skipped (kit not added to cache).

---

## Placeholders

### In SwiftCore messages / action bars

| Placeholder | Same value? | Notes |
| --- | --- | --- |
| `%kit_sprite%` | Yes | Primary name in docs |
| `%queue_sprite%` | Yes | Alias |
| `%sprite%` | Yes | Alias |

Additional placeholders in queue action bar (from `config.yml`, not `spritequeue.yml`):

| Placeholder | Meaning |
| --- | --- |
| `%kit%` | Kit display name |
| `%time%` | Queue wait `m:ss` |
| `%in_queue%` | Players in that kit’s queue |

### PlaceholderAPI (`swiftcore` expansion)

| Placeholder | Returns |
| --- | --- |
| `%swiftcore_kit_sprite%` | Sprite for viewer’s current context kit |
| `%swiftcore_queue_sprite%` | Same |
| `%swiftcore_sprite%` | Same |
| `%swiftcore_kit_sprite_<kit>%` | Sprite for specific kit (e.g. `_nodebuff`) |
| `%swiftcore_queue_sprite_<kit>%` | Same |
| `%swiftcore_sprite_<kit>%` | Same |

**Context kit resolution** (`resolveCurrentKitName`) checks in order:

1. Unranked queue kit  
2. Ranked queue kit  
3. Active duel match kit  
4. Party game kit  
5. FFA arena’s assigned kit  
6. Active tournament kit  
7. Active event kit  

If none apply, returns `default-sprite`.

---

## Examples

### Minimal — a few popular kits

```yaml
enabled: true
default-sprite: ""
default-atlas: "minecraft:items"

kits:
  nodebuff: "potion"
  crystal: "end_crystal"
  tank: "diamond_sword"
  randomkit: "random_kit"
```

### With fallback icon

```yaml
enabled: true
default-sprite: "iron_sword"
default-atlas: "minecraft:items"

kits:
  nodebuff: "potion"
  tiernodebuff: "potion"   # optional; tier-prefix fallback already maps tiernodebuff → nodebuff
```

### Mixed formats

```yaml
kits:
  nodebuff: "potion"
  bridge:
    atlas: "minecraft:items"
    sprite: "item/blue_terracotta"
  vip: '<sprite:items:item/nether_star>'
```

### Wire into match-found UI

`config.yml`:

```yaml
match:
  match-found:
    queue-join-actionbar:
      enabled: true
      message: "%kit_sprite% &#FFD54F⚔ Searching... Kit: &#FFD54F%kit% &#FFFFF0| &#FFD54F%time%"
    match-found-actionbar:
      enabled: true
      message: "%kit_sprite% &#8AFF80✔ Match found! Opponent: &#FFD54F%opponent% &#FFFFF0| Kit: &#FFD54F%kit%"
```

---

## Reload behavior

| Command | Effect |
| --- | --- |
| `/swiftcore reload config` | Re-reads `spritequeue.yml` via `MatchFoundEffects.cacheConfig()` |
| `/swiftcore reload all` | Same |

**No** `/swiftcore reload spritequeue` subcommand exists.

Reload clears and rebuilds the in-memory sprite cache. Players already in queue keep their action bar task; the next tick uses the updated sprite strings.

---

## Bundled file notes

The default jar copy of `spritequeue.yml` lists several kits **multiple times** (e.g. `tank`, `axe`, `bow` repeated). YAML maps keep only the **last** value per key — duplicates are harmless but redundant. Safe to dedupe when editing your live file.

---

## Unwired or misleading keys

| Item | Status |
| --- | --- |
| All documented root keys | Wired |
| Root key `default` | Legacy fallback for `default-sprite` only |
| Nested `tag` / `item` | Aliases for `sprite` in kit sections — wired |

**Not controlled by this file:**

| Behavior | Where |
| --- | --- |
| Whether action bars show at all | `config.yml` → `match.match-found.*-actionbar.enabled` |
| Chat match-found text | `messages.yml` → `queue-found-match` |
| Random kit **resolved** sprite after queue | Still uses queue name until match starts; map `randomkit` explicitly |

---

## Troubleshooting

| Problem | Check |
| --- | --- |
| No icon in action bar | `enabled: true`; kit entry exists; client supports sprite tags |
| Wrong icon | Kit name spelling matches `kits` key (lowercase internally) |
| Ranked kit no icon | Add `nodebuff` entry or specific `tiernodebuff` — `tier*` strips prefix |
| Random queue no icon | Add `randomkit:` under `kits` |
| Placeholder empty in tab/scoreboard | PAPI string must be parsed; viewer needs queue/match/event context |
| `%kit_sprite%` literal in chat | Message must go through MiniMessage/`parseColoredText`; plain `&` legacy may not parse `<sprite>` |
| Changes ignored | `/swiftcore reload config` (not messages-only reload) |
| Invalid sprite path | Use valid item sprite IDs (`item/potion`, etc.); test with full `<sprite:…>` tag |

---

## See also

- [Match Settings](CONFIG_MATCH_SETTINGS.md) — queue/match-found action bar templates
- [Random Kit Profiles](CONFIG_RANDOM_KITS.md) — `randomkit` sprite and queue naming
- [Open Challenge Settings](CONFIG_OPEN_CHALLENGE.md) — separate miscellaneous config file
- [Core Config Settings](CONFIG_CORE_SETTINGS.md) — general reload behavior
