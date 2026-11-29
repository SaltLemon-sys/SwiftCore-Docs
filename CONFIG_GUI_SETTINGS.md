# GUI Settings (`config.yml` → `gui`)

This page documents the **`gui`** section of `plugins/SwiftCore/config.yml` (lines 15–47). These toggles control whether players use **inventory menus** or **commands** for duels, queues, and ranked play, and whether duels use the **Paper Dialog** rounds UI (1.21.7+) or the classic **`menus/rounds.yml`** inventory.

**File:** `plugins/SwiftCore/config.yml`

```yaml
gui:
  duel-gui-enabled: true
  right-click-player-duel-gui-enabled: false
  queue-gui-enabled: true
  mode-gui-enabled: true
  ranked-kit-gui-enabled: true
  ranked-queue-gui-enabled: true
  duel-dialog:
    enabled: false
    title: "&6Duel Settings"
    body:
      - "&7%sender% &fvs &7%target%"
      - "&7Kit: &e%kit%"
    rounds-label: "Rounds"
    rounds-format: "Rounds: %2$s"
    slider-width: 310
    initial-rounds: 1
    send-button: "&aSend Duel"
    send-tooltip: "&7Send a duel request with the selected rounds."
    close-button: "&cClose"
    close-tooltip: "&7Close without sending a duel request."
    advanced-button:
      enabled: true
      text: "&7View Advanced Options"
      tooltip: "&7Open the classic rounds menu."
```

---

## Quick reference

| Setting | Type | Default | What it controls |
| --- | --- | --- | --- |
| `gui.duel-gui-enabled` | boolean | `true` | Kit selection GUI for `/duel <player>` |
| `gui.right-click-player-duel-gui-enabled` | boolean | `false` | Right-click lobby player → duel kit GUI |
| `gui.queue-gui-enabled` | boolean | `true` | Queue GUI for `/queue` and `/unranked` |
| `gui.mode-gui-enabled` | boolean | `true` | *(Config only — not read by plugin yet)* |
| `gui.ranked-kit-gui-enabled` | boolean | `true` | *(Config only — not read by plugin yet)* |
| `gui.ranked-queue-gui-enabled` | boolean | `true` | Ranked queue GUI for `/ranked` |
| `gui.duel-dialog.*` | section | see below | Paper Dialog duel rounds step |

| Reload command | Applies to |
| --- | --- |
| `/swiftcore reload config` | `duel-gui-enabled`, `queue-gui-enabled`, `ranked-queue-gui-enabled`, `right-click-player-duel-gui-enabled` |
| `/swiftcore reload duelgui` | `duel-dialog` text/layout cache + `menus/duelgui.yml` |
| `/swiftcore reload all` | Everything above |

---

## How the duel flow fits together

```text
/duel <player>                    Right-click player (lobby)
       │                                    │
       ▼                                    ▼
  duel-gui-enabled?              right-click-player-duel-gui-enabled?
       │                                    │
       ├─ true → menus/duelgui.yml          ├─ true → menus/duelgui.yml
       └─ false → must use                  └─ false → shortcut disabled
                  /duel <player> <kit> [rounds]

After kit is chosen (GUI or command):
       │
       ▼
  gui.round-gui-enabled?  (related — not in this section)
       │
       ├─ false → send duel immediately (1 round)
       └─ true  → rounds step:
                    ├─ duel-dialog.enabled + Paper 1.21.7+ → Paper Dialog
                    └─ otherwise → menus/rounds.yml inventory
```

**Menu layout files** (separate from this config section):

| File | Purpose |
| --- | --- |
| `plugins/SwiftCore/menus/duelgui.yml` | Duel kit icons, slots, lore |
| `plugins/SwiftCore/menus/rounds.yml` | Classic best-of-1/3/5 + custom rounds |
| `plugins/SwiftCore/menus/unrankedqueue.yml` | Unranked queue menu |
| `plugins/SwiftCore/menus/rankedqueue.yml` | Ranked queue menu |
| `plugins/SwiftCore/menus/rankedkits.yml` | Ranked kit picker (ranked duels) |

Edit menu **appearance** in those YAML files. Use **`gui.*` toggles** here to enable/disable GUI shortcuts and choose the rounds UI type.

For pages, categories, MiniMessage, sprites, and supported menu YAML files, see [Menu System: Pages, Categories, and MiniMessage](CONFIG_MENU_SYSTEM.md).

---

## Cached multi-page menu schema

SwiftCore has a shared cached menu format for selected menu YAML files. It supports old flat slot configs, multiple pages, category tabs, MiniMessage, sprites/heads in inventory items, dynamic amounts, and cached reloads.

Full beginner-friendly setup docs are here: [Menu System: Pages, Categories, and MiniMessage](CONFIG_MENU_SYSTEM.md).

---

## `gui.duel-gui-enabled`

### What it does

When `true`, `/duel <player>` (no kit argument) opens the **kit selection inventory** from `menus/duelgui.yml`.

When `false`, `/duel <player>` shows usage and players must duel via command only:

```text
/duel <player> <kit> [rounds]
```

### When to use

| Value | Use when |
| --- | --- |
| `true` | Most practice servers — players pick kits from a menu |
| `false` | You want command-only duels, custom items that run `/duel Name kit`, or minimal GUI |

### Examples

**GUI enabled (default):**

```yaml
gui:
  duel-gui-enabled: true
```

```text
/duel Steve          → opens kit menu
/duel Steve tank 3   → still works (skips kit menu)
```

**GUI disabled:**

```yaml
gui:
  duel-gui-enabled: false
```

```text
/duel Steve          → "Usage: /duel <player> <kit> [rounds]"
/duel Steve tank 3   → sends best-of-3 duel request
```

### Notes

- Right-click duel shortcut also checks this flag — if duel GUI is disabled, right-click does nothing even when `right-click-player-duel-gui-enabled` is `true`.
- Ranked tier kits (`tier*`) cannot be used in direct duels via command.

---

## `gui.right-click-player-duel-gui-enabled`

### What it does

When `true`, **right-clicking another player in the lobby** opens the duel kit selection GUI (same as `/duel <player>`).

When `false`, right-click does **not** open duels. `/duel` and other duel flows still work normally.

### When to use

| Value | Use when |
| --- | --- |
| `true` | Casual lobby where players duel by clicking each other |
| `false` | Prevent accidental duel menus, reduce spam, or avoid conflict with other right-click plugins |

### Example

```yaml
gui:
  duel-gui-enabled: true
  right-click-player-duel-gui-enabled: true
```

Player right-clicks another lobby player → kit GUI opens for that target.

### Requirements (all must pass)

The click only works when **both** players are in a “lobby” state:

- Not in queue, duel, FFA, party game, party, tournament, event, or spectating
- Not on a dedicated match/arena server (cross-server mode)
- Target is not an NPC (Citizens / `NPC` metadata or tag)
- Target has duel requests enabled in player settings

### Example — disable shortcut only

```yaml
gui:
  duel-gui-enabled: true
  right-click-player-duel-gui-enabled: false
```

```text
/duel Steve     → kit GUI still works
Right-click Steve → nothing (shortcut off)
```

### Reload

Cached on config reload via `/swiftcore reload config` or `/swiftcore reload all`.

---

## `gui.queue-gui-enabled`

### What it does

Controls the **unranked queue menu** when players run queue commands **with no kit argument**.

Affected commands:

- `/queue` (alias for unranked queue)
- `/unranked`

When `true`, empty usage opens `menus/unrankedqueue.yml`.

When `false`, players must join queue by kit name:

```text
/queue <kit>
/unranked <kit>
```

### When to use

| Value | Use when |
| --- | --- |
| `true` | Standard setup — lobby item runs `/unranked` and opens the menu |
| `false` | Command-only queue, sign queue, or custom NPC menus |

### Examples

**GUI enabled:**

```yaml
gui:
  queue-gui-enabled: true
```

```text
/unranked           → opens queue menu
/queue tank         → joins tank queue directly
```

**GUI disabled:**

```yaml
gui:
  queue-gui-enabled: false
```

```text
/unranked           → shows queue usage message
/unranked tank      → joins tank queue
```

### Lobby spawn item example

In `spawnitems.yml`, the default unranked item uses the command:

```yaml
command: /unranked
```

With `queue-gui-enabled: true`, clicking that item opens the queue GUI.

### Customize the menu

Edit `plugins/SwiftCore/menus/unrankedqueue.yml` for slots, materials, PlaceholderAPI lore, and click commands — not this config section.

---

## `gui.ranked-queue-gui-enabled`

### What it does

Controls the **ranked queue menu** for `/ranked` with no arguments.

When `true`, `/ranked` opens `menus/rankedqueue.yml`.

When `false`, `/ranked` shows usage; players use subcommands like `/ranked stats` or join ranked queue via kit command (`/queue tiertank` etc.).

### When to use

| Value | Use when |
| --- | --- |
| `true` | Ranked hub with a visual kit picker |
| `false` | Ranked disabled UI or command-only ranked joins |

### Examples

**GUI enabled:**

```yaml
gui:
  ranked-queue-gui-enabled: true
```

```text
/ranked              → opens ranked queue menu
/ranked stats        → still shows stats
```

**GUI disabled:**

```yaml
gui:
  ranked-queue-gui-enabled: false
```

```text
/ranked              → usage message
/queue tiertank      → join ranked queue by kit (if ranked is enabled globally)
```

### Notes

- Ranked must also be enabled in your ranked config (`ranked.enabled` or equivalent) — this toggle only controls the **GUI**, not the ranked system itself.
- Menu layout: `plugins/SwiftCore/menus/rankedqueue.yml`.

---

## `gui.mode-gui-enabled` and `gui.ranked-kit-gui-enabled`

### What the config says

These keys appear in `config.yml` and the README as toggles for:

- **Mode selection GUI** — choose Unranked vs Ranked before picking a duel kit
- **Ranked kit GUI** — pick a ranked kit when sending a ranked duel

### Current plugin behavior

As of this codebase, **`gui.mode-gui-enabled` and `gui.ranked-kit-gui-enabled` are not read by Java code**. Changing them has no effect yet.

The underlying GUIs still exist:

- `ModeSelectionGUI` → expects `plugins/SwiftCore/menus/mode.yml` (create manually if you use this flow)
- `RankedKitGUI` → uses `plugins/SwiftCore/menus/rankedkits.yml`

### Practical guidance

- Leave defaults unless you are waiting for a future build that wires these toggles.
- For duels today, use **`duel-gui-enabled`** + **`menus/duelgui.yml`** (unranked kits) or **`/duel <player> <kit> [rounds]`**.
- For ranked **queue**, use **`ranked-queue-gui-enabled`** + **`menus/rankedqueue.yml`**.

---

## `gui.duel-dialog` (Paper Dialogs)

### What it does

Configures the **modern Paper Dialog** shown during the **rounds/settings step** of a duel request — after the player picks a kit in the duel GUI.

When all of the following are true:

1. `gui.duel-dialog.enabled: true`
2. Server runs **Paper 1.21.7+** with Dialog API available
3. Player is going through the rounds step (`gui.round-gui-enabled` is not `false`)

…SwiftCore shows a dialog with title, body text, a **rounds slider**, Send/Close buttons, and optional **View Advanced Options** (opens classic `menus/rounds.yml`).

If the dialog is disabled or unavailable, SwiftCore falls back to **`menus/rounds.yml`** automatically.

### When to enable

- You run Paper **1.21.7 or newer** and want a cleaner rounds UI.
- You want a slider for rounds instead of only fixed best-of buttons.

### When to keep disabled

- Older Paper versions or forks without Dialog API.
- You prefer the inventory rounds menu or have heavily customized `menus/rounds.yml`.

### Full example — branded dialog

```yaml
gui:
  duel-dialog:
    enabled: true
    title: "&6&lDuel &7| &e%kit%"
    body:
      - "&7You (&f%sender%&7) vs &f%target%"
      - "&7Kit: &e%kit%"
      - "&7Pick rounds below, then send."
    rounds-label: "Best of"
    rounds-format: "Best of %2$s"
    slider-width: 280
    initial-rounds: 3
    send-button: "&a&lSend Request"
    send-tooltip: "&7Challenge %target% to %kit%"
    close-button: "&cCancel"
    close-tooltip: "&7Close without sending"
    advanced-button:
      enabled: true
      text: "&7Classic menu"
      tooltip: "&7Open best-of-1/3/5 inventory"
```

### Placeholders

Use these in `title`, `body` lines, and button text:

| Placeholder | Replaced with |
| --- | --- |
| `%sender%` | Player sending the duel |
| `%target%` | Player being challenged |
| `%opponent%` | Same as `%target%` |
| `%kit%` | Kit display name |
| `%rounds%` | Current slider value (dynamic) |
| `%max_rounds%` | Max from `match.duel-max-rounds` |

PlaceholderAPI placeholders are also supported when PlaceholderAPI is installed.

### `rounds-format` and `%2$s`

Paper passes two values to the slider label format:

- `%s` or `%1$s` → the `rounds-label` text (e.g. `"Rounds"`)
- `%2$s` → the **live slider number**

**Correct:**

```yaml
rounds-format: "Rounds: %2$s"
rounds-format: "Best of %2$s"
```

**Wrong (shows "Rounds: Rounds"):**

```yaml
rounds-format: "Rounds: %s"
```

SwiftCore auto-corrects the common `"Rounds: %s"` mistake to `"Rounds: %2$s"`.

### Sub-keys

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | boolean | `false` | Master toggle for Paper Dialog rounds UI |
| `title` | string | `&6Duel Settings` | Dialog title |
| `body` | string list | sender/target/kit lines | Body text lines |
| `rounds-label` | string | `Rounds` | Label above the number slider |
| `rounds-format` | string | `Rounds: %2$s` | Slider value display format |
| `slider-width` | int | `310` | Slider width in pixels (min 100) |
| `initial-rounds` | int | `1` | Default slider position (min 1, capped by max rounds) |
| `send-button` | string | `&aSend Duel` | Primary action button text |
| `send-tooltip` | string | send help text | Send button tooltip (static in Paper) |
| `close-button` | string | `&cClose` | Close button text |
| `close-tooltip` | string | close help text | Close button tooltip |
| `advanced-button.enabled` | boolean | `true` | Show button to open classic rounds inventory |
| `advanced-button.text` | string | `&7View Advanced Options` | Advanced button label |
| `advanced-button.tooltip` | string | classic menu hint | Advanced button tooltip |

Max rounds on the slider come from **`match.duel-max-rounds`** in `config.yml` (not in the `gui` section).

### Minimal enable example

```yaml
gui:
  duel-dialog:
    enabled: true
```

All other keys fall back to defaults shown in the bundled `config.yml`.

### Fallback behavior

```yaml
gui:
  duel-dialog:
    enabled: true
```

On Paper **without** Dialog API → silently uses `menus/rounds.yml`.

With `debug: true`, failed dialog opens log:

```text
[Duel Dialog Debug] Failed to open Paper dialog for PlayerName: ...
```

### Reload

```text
/swiftcore reload duelgui
```

Or `/swiftcore reload config` + `/swiftcore reload duelgui` if you changed both config and `menus/duelgui.yml`.

---

## Recommended presets

### Standard practice server (menus everywhere)

```yaml
gui:
  duel-gui-enabled: true
  right-click-player-duel-gui-enabled: false
  queue-gui-enabled: true
  ranked-queue-gui-enabled: true
  duel-dialog:
    enabled: false
```

### Command-only (no GUI shortcuts)

```yaml
gui:
  duel-gui-enabled: false
  right-click-player-duel-gui-enabled: false
  queue-gui-enabled: false
  ranked-queue-gui-enabled: false
```

### Modern Paper 1.21.7+ with dialog rounds

```yaml
gui:
  duel-gui-enabled: true
  right-click-player-duel-gui-enabled: true
  queue-gui-enabled: true
  ranked-queue-gui-enabled: true
  duel-dialog:
    enabled: true
    initial-rounds: 1
    advanced-button:
      enabled: true
```

---

## Related settings (outside this section)

| Key | Location | Effect |
| --- | --- | --- |
| `gui.round-gui-enabled` | `config.yml` (not shown in lines 15–47) | If `false`, skips rounds GUI/dialog and sends 1-round duel immediately |
| `match.duel-max-rounds` | `config.yml` | Max rounds for dialog slider and custom rounds |
| `menus/duelgui.yml` | data folder | Kit selection layout |
| `menus/rounds.yml` | data folder | Classic rounds inventory |

---

## Troubleshooting

| Problem | Check |
| --- | --- |
| `/duel <player>` does nothing / shows usage | `duel-gui-enabled` |
| Right-click opens duel menu unexpectedly | `right-click-player-duel-gui-enabled` |
| `/unranked` shows usage instead of menu | `queue-gui-enabled` |
| `/ranked` shows usage instead of menu | `ranked-queue-gui-enabled` + ranked system enabled |
| Dialog never appears | `duel-dialog.enabled`, Paper 1.21.7+, `gui.round-gui-enabled` not false |
| Dialog shows wrong round label | `rounds-format` — use `%2$s` for the number |
| Kit menu empty | `menus/duelgui.yml` kit IDs must match existing kits |
| Changes not applied | `/swiftcore reload config` or `/swiftcore reload duelgui` |

---

## See also

- [Core Config Settings](CONFIG_CORE_SETTINGS.md) — `debug`, license, worlds
- [Match Settings](CONFIG_MATCH_SETTINGS.md) — countdown, rounds, match-found, animations
- [Free For All Settings](CONFIG_FFA_SETTINGS.md) — FFA join, boundaries, combat tag
- [Spectator, Team & Placeholders](CONFIG_SPECTATOR_TEAM_PLACEHOLDERS.md)
- [Kit Mechanics & Rules](CONFIG_KIT_MECHANICS.md)
- [Party Settings](CONFIG_PARTY_SETTINGS.md)
- [Ranked Settings](CONFIG_RANKED_SETTINGS.md)
- [Tier Ranks](CONFIG_TIER_RANKS.md)
- [Random Kit Profiles](CONFIG_RANDOM_KITS.md)
- [Sign Queue Settings](CONFIG_SIGN_QUEUE.md) — queue signs vs GUI
- [Cross-Server Setup Guide](../CROSS_SERVER_SETUP.md)
- README.md → **GUI Toggles** and **Configuration Files**
