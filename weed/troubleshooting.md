---
description: The things people ask about most, and the fix for each.
---

# 🩺 Troubleshooting

***

## <mark style="color:yellow;">**Setup**</mark>

<details>

<summary><code>/weedadmin</code> does nothing</summary>

You do not have the ACE permission. The panel is gated by `command`, the same permission every DevHub script uses.

```javascript
add_ace group.admin command allow
add_principal identifier.license:YOUR_LICENSE group.admin
```

The command also does nothing in the first seconds after a restart, while the script is still loading.

</details>

<details>

<summary>Plants, racks or the warehouse are invisible, or show up as a red question mark</summary>

`devhub_weed_assets` is not started, or it starts after the script. It ships every model and has to come first:

```javascript
ensure devhub_lib
ensure devhub_weed_assets
ensure devhub_weed
```

</details>

<details>

<summary>Nothing works at all after I renamed the resource</summary>

Rename it back to `devhub_weed`. The resource name is baked into the escrow, the exports, the events and the interface.

</details>

<details>

<summary>Do I have to import <code>sql.sql</code>?</summary>

No. The script creates its tables on start. Import it only when your database user may not create tables, and then set `Config.AutoCreateSQL = false` in [server.lua](configuration/server.lua.md).

</details>

<details>

<summary>A player bought something and nothing arrived</summary>

The item is missing from your inventory. Add the items from the file for your framework in `items/` (`qb`, `ox` or `esx`) and copy the images from `items/img/`, see [installation.md](installation.md "mention"). Every item name starts with `devhub_weed_`.

</details>

***

## <mark style="color:yellow;">**Growing**</mark>

<details>

<summary>"Pots can only stand on grass, dirt or sand"</summary>

That is the natural ground rule: pots need grass, dirt, mud, sand or forest floor. To allow pots on floors, shelves and tables in a specific building, draw a **free planting zone** there on the [zones.md](admin-panel/zones.md "mention") page. To drop the rule everywhere, switch off **Natural ground only** on the [settings.md](admin-panel/settings.md "mention") page.

</details>

<details>

<summary>My plant stopped growing</summary>

It is out of water or fertilizer: growth stops while either bar is empty. Under 50% health it grows at half speed, and a dying plant does not grow at all until it is rescued with a **Rescue Spray**.

Also remember that plants only grow while the server runs.

</details>

<details>

<summary>My outdoor plant gave far fewer buds than it showed while growing</summary>

The number of visible buds follows the plant's health at harvest. Outdoor plants take lasting damage from the weather as they grow, and more while they are low on water or fertilizer, which lowers their maximum health. A **Rescue Spray** repairs part of that damage on any plant, not only dying ones. Warehouse plants take no weather damage.

</details>

<details>

<summary>Someone harvested or destroyed my plant</summary>

Outdoor plants can be harvested and destroyed by anyone. That is the risk of growing outside. The owner gets a notification when it happens, and it is logged under `Theft` if you set up [Discord logs](configuration/server.lua.md). For a safe grow, use a warehouse.

</details>

<details>

<summary>Grow times are too short or too long</summary>

Change **Growth speed** on the Simple tab of the [settings.md](admin-panel/settings.md "mention") page to scale every strain at once, or set exact minutes per strain under Advanced > **Growing per strain**. The same page holds the water and fertilizer drain and the drying times.

</details>

***

## <mark style="color:yellow;">**Processing**</mark>

<details>

<summary>I can't press bricks</summary>

Bricks are pressed only at warehouse tables. Outdoor tables make joints and bags.

</details>

<details>

<summary>"This strain has no known mutation"</summary>

Only Kush, Haze, Purple and Frost crossbreed (into Golden, Blue, Red and Albino). Base and the mutation strains have no further mutation, so their pollen cannot be crossbred.

</details>

<details>

<summary>Crossbreeding says I need a level or a skill</summary>

With the skill tree running, crossbreeding needs Weed level 5, and each mutation its own skill. Lower `Shared.SkillLevels.crossbreed` or set an entry of `Shared.SeedUnlocks` to `false` in [skillTree.lua](configuration/skilltree.lua.md) to remove a requirement.

</details>

<details>

<summary>Joints can't be used</summary>

Smoking is off by default. Switch on **Joint smoking** on the [joints.md](admin-panel/joints.md "mention") page.

</details>

***

## <mark style="color:yellow;">**Warehouses**</mark>

<details>

<summary>The warehouse doors and blips are gone</summary>

Warehouses are switched off on the **Warehouses** page of the admin panel. Switch them back on; nothing was deleted.

</details>

<details>

<summary>Players can't buy a warehouse</summary>

Check, in this order: **Buying at the doors** is on ([warehouses.md](admin-panel/warehouses.md "mention")), the player is under the **Warehouses per player** limit ([settings.md](admin-panel/settings.md "mention")), and they have the price in cash.

</details>

<details>

<summary>The Expansions page says "Not set up yet"</summary>

The hall has fewer slots for that track than a new warehouse needs. Go inside a warehouse and place them with `/warehouseslots`, see [warehouse-layout.md](admin-panel/warehouse-layout.md "mention").

</details>

<details>

<summary>Players can't buy more pots although the expansion has levels left</summary>

The pot expansion is capped by the pot slots in the hall, 15 with the default layout. Add more pot slots with `/warehouseslots`.

</details>

<details>

<summary>My workers stopped working</summary>

Open the **Staff** page of the laptop. A worker shows why it waits:

* **Paused · Unpaid**: the wallet could not pay the next hour. Deposit money and press **Pay & resume**; paused workers do not come back on their own.
* **Waiting for work**: something is missing in the stash, for example seeds, soil, water, kits, or room for the harvest. The reason is shown in brackets.

</details>

<details>

<summary>Workers never use some strains or products</summary>

They follow the **Priorities** on the Staff page. A strain or product switched off there is never used, and strains that are not in the default order start switched off. Bricks are off for packagers by default.

</details>
