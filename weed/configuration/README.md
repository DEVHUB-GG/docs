---
description: >-
  The handful of files you edit by hand, and everything else that lives in the
  in-game admin panel instead.
---

# 🛠️ Configuration

{% hint style="info" %}
**Most of the configuration is not in a file.** Grow times, care, prices, shop stock, the seed dealer, zones, wild bushes, joint effects, warehouse locations, expansions and workers are all edited **in game** from `/weedadmin` and saved to the database. Changes apply straight away for every player.

Start with [admin-panel](../admin-panel/ "mention"). Come back here only for the five files below.
{% endhint %}

The files live in the `configs/` folder of the resource and are never encrypted.

| File | What it holds |
| --- | --- |
| [shared.lua](shared.lua.md) | The skill tree switch and the debug prints. |
| [client.lua](client.lua.md) | The placement keys. |
| [server.lua](server.lua.md) | The database switch, the Discord logs and the server hooks for your own resources. |
| [skillTree.lua](skilltree.lua.md) | The Weed category of `devhub_skillTree`: XP per action, the crossbreeding level, every skill node. |
| [translation.lua](translation.lua.md) | Every text the player and the admin can see. |

***

## <mark style="color:yellow;">**Where the rest of it lives**</mark>

| What | Where it is edited |
| --- | --- |
| Grow speed, water and feed drain, soil and fertilizer boosts, care, harvest, limits, feature switches | [settings.md](../admin-panel/settings.md "mention") |
| Every shop price, seed prices and dealer stock, street values, expansion prices, worker wages | [settings.md](../admin-panel/settings.md "mention") |
| The Weed Tools shop: name, clerk, position, blip, on or off | [shop.md](../admin-panel/shop.md "mention") |
| Banned zones, free planting zones and zones with their own limits | [zones.md](../admin-panel/zones.md "mention") |
| Wild bush areas | [wild-weed.md](../admin-panel/wild-weed.md "mention") |
| Smoking on or off and the effect of every strain | [joints.md](../admin-panel/joints.md "mention") |
| Warehouse doors, prices, buying, blips, giving a warehouse to a player | [warehouses.md](../admin-panel/warehouses.md "mention") |
| The layout of pots, tables and racks inside the warehouse hall | [warehouse-layout.md](../admin-panel/warehouse-layout.md "mention") |
| Interface colors | [ui-color-customization.md](../ui-color-customization.md "mention") |

{% hint style="success" %}
Every value changed in the panel is stored on top of the built-in defaults, so you can experiment freely: the Settings page has a reset button on every value, and the Shop, Zones, Wild weed and Joints pages have **Restore the defaults**.
{% endhint %}
