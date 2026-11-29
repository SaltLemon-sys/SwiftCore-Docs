# Menu System: Pages, Categories, and MiniMessage

SwiftCore menus are edited in `plugins/SwiftCore/menus/*.yml`. Some menus now support the cached multi-page menu system, which means you can add extra pages, category tabs, custom navigation buttons, MiniMessage text, sprites, and PlaceholderAPI placeholders without changing Java code.

Use `/swiftcore reload menus` after editing menu files.

---

## Supported Menu Files

These YAML files support pages, categories, navigation buttons, and MiniMessage components:

| File | What it controls | Main item section |
| --- | --- | --- |
| `menus/unrankedqueue.yml` | `/queue` and `/unranked` queue menu | `items` |
| `menus/rankedqueue.yml` | `/ranked` queue menu | `items` |
| `menus/duelgui.yml` | `/duel <player>` kit selection | `kits` |
| `menus/partyffa.yml` | Party FFA kit selection | `kits` |
| `menus/partysplit.yml` | Party Split kit selection | `kits` |
| `menus/partyvs.yml` | Party vs Party kit selection | `kits` |
| `menus/killeffect.yml` | `/killeffect` picker | `effects` |
| `menus/joinmessage.yml` | `/joinmessage` announcement picker | `messages` |
| `menus/leavemessage.yml` | `/leavemessage` announcement picker | `messages` |
| `menus/killsound.yml` | `/killsound` picker | `sounds` |
| `menus/traileffect.yml` | `/traileffect` picker | `trails` |
| `menus/deathanimation.yml` | `/deathanimation` picker | `animations` |

Other menu YAML files still use their old format unless specifically listed above.

Join/leave message entries additionally accept `message:` as either one string or
a list. They support legacy colors, MiniMessage, PlaceholderAPI, `%player%`,
`%player_uuid%`, and `%server%`. Access is controlled by each entry's
`permission`, normally `swiftcore.joinmessage.<id>` or
`swiftcore.leavemessage.<id>`. Use `/swiftcore reload joinmessage` or
`/swiftcore reload leavemessage` after editing.

---

## Simple Format

Old menu configs still work. This is the easiest format: one menu, fixed slots.

```yaml
gui:
  title: "&8Queue Menu"
  size: 54

items:
  tank:
    kit: tank
    material: DIAMOND_SWORD
    slot: 10
    display-name: "<#41A7FA>Tank"
    lore:
      - "<gray>Click to play Tank"
      - "<#41A7FA>In Queue: %swiftcore_in_queue_count_tank%"
```

For queue and kit menus, always set `kit:` or `kitid:` when the menu item name is not exactly the real kit name.

Example:

```yaml
items:
  axe:
    kit: axeandshield
    material: DIAMOND_AXE
```

Here the menu item is named `axe`, but clicking it queues the real kit `axeandshield`.

---

## Adding Pages

You can add another page by setting `page: 1`. Page numbers start at `0`.

```yaml
items:
  tank:
    kit: tank
    material: DIAMOND_SWORD
    page: 0
    slot: 10
    display-name: "<blue>Tank"

  sumo:
    kit: sumo
    material: SLIME_BALL
    page: 1
    slot: 10
    display-name: "<green>Sumo"
```

Add next/previous buttons under `gui.navigation`:

```yaml
gui:
  navigation:
    previous:
      slot: 45
      material: ARROW
      display-name: "&ePrevious Page"
      lore:
        - "&7Page %menu_page%/%menu_total_pages%"
    next:
      slot: 53
      material: ARROW
      display-name: "&aNext Page"
      lore:
        - "&7Page %menu_page%/%menu_total_pages%"
```

The buttons only show when there is a previous or next page.

---

## Adding Categories

Categories are tabs inside the same menu. For example, you can split queue kits into `All`, `PvP`, and `Special`.

```yaml
gui:
  title: "&8Queue"
  size: 54
  navigation:
    category:
      all:
        slot: 47
        material: COMPASS
        display-name: "<aqua>All Kits"
      pvp:
        slot: 49
        material: DIAMOND_SWORD
        display-name: "<red>PvP Kits"
      special:
        slot: 51
        material: NETHER_STAR
        display-name: "<light_purple>Special Kits"
  categories:
    all:
      title: "&8All Kits"
      pages:
        0:
          items:
            tank:
              kit: tank
              material: DIAMOND_SWORD
              slot: 10
              display-name: "<blue>Tank"
    pvp:
      title: "&8PvP Kits"
      pages:
        0:
          items:
            tank:
              kit: tank
              material: DIAMOND_SWORD
              slot: 10
              display-name: "<blue>Tank"
    special:
      title: "&8Special Kits"
      pages:
        0:
          items:
            sumo:
              kit: sumo
              material: SLIME_BALL
              slot: 10
              display-name: "<green>Sumo"
```

Category buttons stay visible while you are inside a category, so players can always switch tabs.

---

## Reusing Items With YAML Anchors

If the same kit appears in multiple categories, you can define it once and reuse it with YAML anchors.

```yaml
gui:
  categories:
    all:
      pages:
        0:
          items:
            tank: &tank
              kit: tank
              material: DIAMOND_SWORD
              slot: 10
              display-name: "<blue>Tank"
    pvp:
      pages:
        0:
          items:
            tank: *tank
```

This keeps the config shorter and easier to maintain.

---

## MiniMessage, Sprites, and Heads

Menu titles, item names, lore, page buttons, and category buttons support:

- Legacy colors: `&a`, `&6`, `&#FFAA00`
- MiniMessage colors: `<red>`, `<#41A7FA>`
- MiniMessage gradients: `<gradient:#ff7a18:#af002d>Text</gradient>`
- Shadow tags where inventory item components support them
- PlaceholderAPI placeholders
- SwiftCore placeholders
- Sprite/head component tags where the Minecraft client supports them in item metadata

Example:

```yaml
display-name: "<shadow:#000000aa><gradient:#ff7a18:#af002d>Crystal Queue</gradient></shadow>"
lore:
  - "<sprite:items:item/end_crystal> <white>In Queue: <light_purple>%swiftcore_in_queue_count_clasiccpvp%"
  - "<head:entity/player/wide/steve> <gray>Fallback head example"
```

Important: sprite/head tags are allowed in inventory menu items, but scoreboard packet text still strips unsafe head tags to avoid client crashes.

---

## Common Item Keys

These keys work on menu items:

| Key | Example | Meaning |
| --- | --- | --- |
| `material` | `DIAMOND_SWORD` | Bukkit material for the icon |
| `slot` | `10` | Slot on the current page |
| `page` | `1` | Page number, starting from `0` |
| `kit` | `axeandshield` | Real kit/queue name for `items` |
| `kitid` | `tank` | Real kit name for kit selection menus |
| `display-name` | `"<green>Tank"` | Item name |
| `display_name` | `"&aTank"` | Old alias for item name |
| `lore` | list | Item lore lines |
| `dynamic_amount` | `%swiftcore_in_fight_count_tank%` | Dynamic item amount |
| `custom-model-data` | `1001` | Custom resource pack model |
| `glow` | `true` | Enchantment glint |
| `permission` | `swiftcore.killeffect.lightning` | Required permission for cosmetic items |
| `click_commands` | list | Commands for queue/ranked queue items |

---

## Placeholders

Queue menus commonly use:

```text
%swiftcore_in_queue_count_<kit>%
%swiftcore_in_fight_count_<kit>%
```

Examples:

```yaml
lore:
  - "<green>In Queue: %swiftcore_in_queue_count_tank%"
  - "<red>In Fight: %swiftcore_in_fight_count_tank%"
```

Menu navigation placeholders:

```text
%menu_page%
%menu_total_pages%
%menu_category%
```

Duel/party kit menus can use:

```text
%kit%
%kit_id%
%player%
%target%
```

PlaceholderAPI placeholders also work if PlaceholderAPI is installed.

---

## Reloading

After changing menu YAML files:

```text
/swiftcore reload menus
```

Useful smaller reloads:

```text
/swiftcore reload queue
/swiftcore reload rankedqueue
/swiftcore reload duelgui
/swiftcore reload partymenus
/swiftcore reload killeffect
/swiftcore reload killsound
/swiftcore reload traileffect
/swiftcore reload deathanimation
```

Use `/swiftcore reload all` if you changed both menus and other plugin configs.

---

## Troubleshooting

If an item shows but clicking does nothing:

- Check `kit:` or `kitid:` matches the real kit name.
- Check the item is inside the correct section: `items`, `kits`, `effects`, `sounds`, `trails`, or `animations`.
- Check the item is inside the current category/page.

If a page button does not show:

- The next button only appears when another page exists.
- The previous button only appears after page `0`.
- Make sure `gui.navigation.next.slot` and `gui.navigation.previous.slot` are inside the menu size.

If text does not look right:

- Use quotes around MiniMessage strings.
- Keep YAML special characters inside quotes.
- Test legacy color first, then add gradients/sprites after the menu loads.
