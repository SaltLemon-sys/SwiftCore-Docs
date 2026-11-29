# Core Config Settings (`config.yml`)

This page documents the **top-level core settings** at the start of `plugins/SwiftCore/config.yml` (lines 1–13). These options control licensing, diagnostics, world exclusions, arena chunk preloading, and global branding.

**File:** `plugins/SwiftCore/config.yml`

```yaml
license-key: "YOUR_LICENSE_KEY_HERE"
debug: false
disabled-worlds:
  - "example_world"
arena-lobby-loaded: false
prefix: "&8[&6SwiftCore&8] &r"
```

---

## Quick reference

| Setting | Type | Default | Reload | Restart |
| --- | --- | --- | --- | --- |
| `license-key` | string | `YOUR_LICENSE_KEY_HERE` | No effect | Required |
| `debug` | boolean | `false` | `/swiftcore reload config` | — |
| `disabled-worlds` | string list | `example_world` | `/swiftcore reload config` | — |
| `arena-lobby-loaded` | boolean | `false` | No effect | Required |
| `prefix` | string (colors) | `&8[&6SwiftCore&8] &r` | — | — |

---

## `license-key`

### What it does

Activates SwiftCore against the license server. The plugin reads this value **once at startup**. If validation fails, SwiftCore disables itself and the server keeps running without the plugin.

### When to set it

- **First install:** Replace the placeholder with the key from your purchase (BuiltByBit / product page).
- **Manual installs:** Paste your key into `config.yml` before or after the first start.
- **BuiltByBit downloads:** The key may be auto-injected into the JAR and written back to `config.yml` on first enable — you usually do not need to edit it by hand.

### Example

```yaml
license-key: "SFO3-XXXX-XXXX-XXXX"
```

Quotes are optional but recommended if the key contains special characters.

### Behavior notes

- If the license server is unreachable (timeout / connection error), SwiftCore logs a warning and may continue in **offline mode** instead of shutting down.
- If the key is invalid (not a connectivity issue), the plugin is disabled and you must fix the key and **restart** the server.
- Changing the key in `config.yml` without restarting has **no effect** until the next restart.

### Troubleshooting

| Symptom | What to check |
| --- | --- |
| Plugin disabled on startup | Key spelling, extra spaces, wrong product key |
| "License server unreachable" | Firewall, DNS, or temporary outage — plugin may still run offline |
| Key keeps resetting | BuiltByBit build auto-writing the injected key (expected) |

---

## `debug`

### What it does

Turns on **verbose diagnostic logging** in the server console. When enabled, SwiftCore prints extra detail about internal state, listener decisions, and cross-server flows. This helps staff trace bugs without reading source code.

### When to use it

- **Temporarily** while investigating player reports (kit editor items not moving, scoreboard stuck, match transfer issues, fence animation problems, etc.).
- During cross-server setup to verify queue/duel/party transfer and intent handling.
- When diagnosing why a listener cancelled an inventory or combat action.

### When not to use it

- Leave `debug: false` on production under normal load. Debug mode adds many log lines and can clutter console/log files.

### Example

```yaml
debug: true
```

Then reproduce the issue and watch the console for tags such as:

- `[KitEditor Debug]` — kit editor inventory clicks and cancellations
- `[Scoreboard Debug]` — scoreboard state on world change
- `[CrossServer Debug]` — party/match return from arena servers
- `[FenceV2 Debug]` — match-found fence animation
- `[MatchFound Debug]` — cage/fence selection at match start
- `[Arena Debug]` — respawn, block break, arena reset
- `[Spectator Debug]` — spectator movement and restrictions

### Apply changes

```text
/swiftcore reload config
```

No restart required. Set back to `false` after debugging.

---

## `disabled-worlds`

### What it does

Lists world names where **SwiftCore features should not run**. Matching is **case-insensitive** (`world` and `World` are the same).

In disabled worlds, SwiftCore generally:

- Skips spawn-item handling, scoreboard updates, fight restrictions, arena logic, and related listeners for players in that world.
- Sends players to the **lobby** (if `/setlobby` has been configured) when they join or are already online in a disabled world.

Use this for worlds that should stay vanilla or are managed by another plugin (plots, creative, hub sub-worlds, minigame instances, etc.).

### When to use it

- You run multiple worlds on one server and only some should use SwiftCore (e.g. practice lobby + PlotSquared world).
- A world should never receive queue items, duel restrictions, or arena behavior.
- Players accidentally spawn in a non-practice world and should be redirected to lobby.

### Example

```yaml
disabled-worlds:
  - "plots"
  - "creative"
  - "skyblock_world"
```

Remove the placeholder `example_world` entry unless that world actually exists on your server.

### Example scenario

Your practice lobby is `world` and you have a separate `build` world for staff:

```yaml
disabled-worlds:
  - "build"
```

Players who join or respawn in `build` are moved to lobby and do not get SwiftCore match/queue behavior there.

### Apply changes

```text
/swiftcore reload config
```

World names must match Bukkit world folder names exactly (as shown in `/minecraft:execute in` tab completion or your world list).

---

## `arena-lobby-loaded`

### What it does

Controls whether SwiftCore **preloads arena and lobby chunks at startup** (via chunk force-loading) or loads them **lazily on first use**.

| Value | Behavior |
| --- | --- |
| `true` | On startup (after a short delay), force-loads corner chunks for every configured arena and the lobby chunk. First matches start with less chunk-load lag. |
| `false` (default in bundled config) | Skips startup preload. Arenas are preloaded when first used in a duel, queue match, FFA, or party game. |

### When to set `true`

- Production arena servers where you want the **first match of the day** to feel instant.
- Servers with a fixed set of arenas and enough memory/CPU for force-loaded chunks.
- You see players falling through the world or waiting on first arena use.

### When to set `false`

- Development or test servers with many unused arenas.
- Limited RAM — force-loading all arena corners increases loaded chunk count.
- You prefer faster startup over first-match chunk warmup.

### Example

```yaml
arena-lobby-loaded: true
```

On startup with `true`, console may show:

```text
[ChunkyIntegration] Force-loaded chunks for 12 arenas.
[ChunkyIntegration] Force-loaded lobby chunk at ...
```

With `false`:

```text
[ChunkyIntegration] arena-lobby-loaded is false - skipping initial arena and lobby preload. Arenas will be loaded after first use.
```

### Apply changes

**Restart the server.** This value is read when `ChunkyIntegration` initializes at plugin enable; `/swiftcore reload config` does not re-read it.

### Related

- Optional **Chunky** plugin integration is detected if installed, but preloading uses Bukkit chunk force-loading regardless.
- Arena corners (`pos1` / `pos2`) must be set for an arena to be included in preload.

---

## `prefix`

### What it does

Global **chat prefix string** for SwiftCore branding. Supports legacy color codes (`&6`, `&8`, etc.) and hex (`&#FFD700`) where your message pipeline supports them.

Default:

```yaml
prefix: "&8[&6SwiftCore&8] &r"
```

Renders roughly as: gray brackets, gold “SwiftCore”, then reset formatting.

### When to change it

- Rebrand messages to your network name (e.g. `&8[&bMyPractice&8] &r`).
- Match colors used in scoreboard/tab (`scoreboard.yml`, `tab.yml`).

### Important note about messages

Most player-facing text is defined **per message** in `messages.yml`, not by auto-prepending this config value to every line. For example:

- Duel, queue, and party messages → `messages.yml` under `messages.*`
- Friend system prefix → `messages.yml` → `messages.friend.prefix` (used as `%prefix%` in friend messages)

Edit `messages.yml` for fine-grained control; keep `config.yml` `prefix` aligned with your server brand if you use it in custom integrations or future features.

### Example

```yaml
prefix: "&8[&b&lPRACTICE&8] &7"
```

---

## Recommended setup order

1. Set **`license-key`** and restart until SwiftCore enables successfully.
2. Configure **`disabled-worlds`** for any non-practice worlds, then reload config.
3. Set **`arena-lobby-loaded`** before going live on arena servers (restart required).
4. Customize **`prefix`** and **`messages.yml`** for your network brand.
5. Enable **`debug`** only while troubleshooting, then turn off and reload config.

---

## Related commands and files

| Item | Purpose |
| --- | --- |
| `/swiftcore reload config` | Reloads `debug` and `disabled-worlds` |
| `/setlobby` | Lobby used when players are in disabled worlds |
| `messages.yml` | Per-feature chat messages and friend prefix |
| `docs/CROSS_SERVER_SETUP.md` | Cross-server setup (uses `debug` heavily during testing) |
| README.md → **Core** table | Short summary of these same keys |

---

## See also

- [Commands Reference](COMMANDS.md) — every SwiftCore command and usage
- [GUI Settings](CONFIG_GUI_SETTINGS.md) — duel, queue, ranked menus, and Paper Dialog
- [Match Settings](CONFIG_MATCH_SETTINGS.md) — countdown, rounds, match-found, elevator
- [Free For All Settings](CONFIG_FFA_SETTINGS.md) — FFA respawn, boundaries, combat tag, random FFA
- [Spectator, Team & Placeholders](CONFIG_SPECTATOR_TEAM_PLACEHOLDERS.md) — spectate, team branding, ping colors
- [Kit Mechanics & Rules](CONFIG_KIT_MECHANICS.md) — bedwars, golden head, projectiles, kit-rules
- [Party Settings](CONFIG_PARTY_SETTINGS.md) — party games, broadcast, size limits
- [Ranked Settings](CONFIG_RANKED_SETTINGS.md) — ELO, matchmaking, placements
- [Random Kit Profiles](CONFIG_RANDOM_KITS.md) — virtual random kit pools
- [Tier Ranks](CONFIG_TIER_RANKS.md)
- [Tier Commands](CONFIG_TIER_COMMANDS.md)
- [Per-Kit Tiers](CONFIG_PER_KITS_TIER.md) — global ranked tier ladder
- [Cross-Server Setup Guide](../CROSS_SERVER_SETUP.md)
- [Terms of Service](../TERMS_OF_SERVICE.md)
