# Sign Queue Settings (`config.yml` → `sign-queue`)

This page documents the **`sign-queue`** section of `plugins/SwiftCore/config.yml` (lines 757–764). These settings control **queue sign appearance and refresh rate** — physical signs players click to join unranked or ranked queues.

**File:** `plugins/SwiftCore/config.yml`

**Sign registry:** `plugins/SwiftCore/data/queue_signs.yml` (which signs exist, kit, ranked/unranked)

**Reload:** `/swiftcore reload signqueue` (or `/swiftcore reload all`). After editing `config.yml`, run **`reload config` first**, then **`reload signqueue`** so format/interval changes apply.

---

## Quick reference

| Key | Type | Default | Purpose |
| --- | --- | --- | --- |
| `update-interval` | int (ticks) | `20` | How often all queue signs refresh |
| `format` | string list (max 4) | 4-line template | Sign text with placeholders |

---

## Default config

```yaml
sign-queue:
  update-interval: 20
  format:
    - "&7[&6Queue&7]"
    - "&e%kit%"
    - "&7Players:"
    - "&e%players%&7/%max%"
```

---

## How sign queues work

```text
Admin: /swiftcore sign set <kit> [ranked|unranked]
        │
        ▼
Sign registered → data/queue_signs.yml
        │
        ▼
Repeating task (update-interval ticks) refreshes all signs
        │
        ▼
Player right-clicks sign
        ├─ UNRANKED → join/leave unranked queue for kit
        └─ RANKED   → join/leave ranked queue (tier<kit>)
```

Signs are normal Minecraft **sign blocks**. SwiftCore overwrites up to **4 lines** from `format` on each update.

---

## `update-interval`

**Type:** integer (ticks) · **Default:** `20` (1 second)

How often every registered queue sign is updated with live queue counts.

```yaml
sign-queue:
  update-interval: 40   # every 2 seconds
```

Minimum effective value is **1 tick**. Lower values update more often but use slightly more CPU on busy networks.

The task starts on plugin enable and restarts when you `/swiftcore reload signqueue`.

---

## `format`

Up to **4 strings** = sign lines 1–4. Extra lines in config are ignored.

### Placeholders

| Placeholder | Replaced with |
| --- | --- |
| `%kit%` | Kit display name (from kit config / DataManager) |
| `%players%` | Current players in queue for that sign’s kit |
| `%max%` | Always **`2`** (hardcoded — not configurable) |
| `%type%` | `RANKED` or `UNRANKED` |
| `%type_lower%` | `ranked` or `unranked` |

Color codes use `&`.

### Queue count source

| Sign type | Count from |
| --- | --- |
| **Unranked** | `QueueManager.getQueueSize(kit)` |
| **Ranked** | `RankedManager.getQueueSize(kit)` |

Ranked signs still use the **normal kit name** in registration (e.g. `nodebuff`); ranked queue internally uses `tiernodebuff`.

### Example layouts

**Default-style:**

```yaml
sign-queue:
  format:
    - "&7[&6Queue&7]"
    - "&e%kit%"
    - "&7Players:"
    - "&e%players%&7/%max%"
```

**Ranked emphasis:**

```yaml
sign-queue:
  format:
    - "&c&lRANKED"
    - "&f%kit%"
    - "&7In queue:"
    - "&a%players%"
```

**Compact (2 lines used):**

```yaml
sign-queue:
  format:
    - "&6%kit% &7Queue"
    - "&e%players% &7waiting"
```

If `format` is empty, the same 4-line default as above is used internally.

---

## Setting up signs (admin)

| Command | Description |
| --- | --- |
| `/swiftcore sign set <kit> [ranked\|unranked]` | Register sign you’re looking at (default: unranked) |
| `/swiftcore sign remove` | Unregister sign you’re looking at |
| `/swiftcore sign list` | List all queue signs |

**Permission:** `swiftcore.admin` (or OP) to set/remove/break queue signs.

**Examples:**

```
/swiftcore sign set nodebuff
/swiftcore sign set nodebuff ranked
/swiftcore sign remove
```

Requirements:

- Target block must be a **sign**
- Kit must exist in the kit manager
- Ranked signs require `tier-ranks.enable: true` for joins to work

Breaking a queue sign without unregistering is blocked for non-admins. Admins breaking a sign auto-unregisters it.

---

## Player interaction

**Right-click** a queue sign:

| Type | First click | Second click (same kit queue) |
| --- | --- | --- |
| Unranked | Join queue | Leave queue |
| Ranked | Join ranked queue | Leave ranked queue |

Blocked while in a match, FFA, or party game (`queue-cannot-while-in-match`).

Does **not** resolve random kit profiles — register signs with concrete kit names.

---

## Reload behavior

| Change | Command |
| --- | --- |
| `sign-queue.format` / `update-interval` in config.yml | `/swiftcore reload config` then `/swiftcore reload signqueue` |
| Sign locations only (`queue_signs.yml` via commands) | `/swiftcore reload signqueue` |
| Everything | `/swiftcore reload all` |

`/swiftcore reload config` alone does **not** restart the sign update task or refresh cached format.

---

## Troubleshooting

| Problem | Check |
| --- | --- |
| Sign text never updates | Sign registered? `update-interval` reasonable; run `reload signqueue` |
| `%players%` always 0 | Correct kit on sign; players actually in that queue |
| Ranked sign does nothing | `tier-ranks.enable: true`; ranked kit `tier<name>` exists |
| `%max%` wrong | Hardcoded to `2` — display only, not matchmaking logic |
| Format has 5+ lines | Only first 4 lines appear on signs |
| Config edit no effect | `reload config` + `reload signqueue` |
| Cannot break sign | Need `swiftcore.admin` or unregister first |

---

## See also

- [Arena Settings](CONFIG_ARENA_SETTINGS.md) — next section in `config.yml` (boundary + reset)

- [GUI Settings](CONFIG_GUI_SETTINGS.md) — queue GUI alternative to signs
- [Ranked Settings](CONFIG_RANKED_SETTINGS.md) — ranked queue behavior
- [Match Settings](CONFIG_MATCH_SETTINGS.md) — unranked queue / matchmaking
- [Random Kit Profiles](CONFIG_RANDOM_KITS.md) — not supported on signs directly
