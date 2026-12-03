---
description: Every number of the script, on two tabs. Saved to the database, live for every player.
---

# ⚙️ Settings

The **Settings** page holds every number the script runs on. It has two tabs:

* **Simple**: a short list of global multipliers, limits and switches. Each multiplier changes many values at once.
* **Advanced**: the exact values per strain, item, worker and expansion.

The two work together. The exact Advanced values are applied first, then the Simple multipliers scale them: a strain set to 20 grow minutes takes 10 at a **Growth speed** of 2×. Wherever a multiplier changes the number, the field shows the result as *in game: X*.

{% hint style="success" %}
**Save** applies the changes at once on the server and for every player. Nothing needs a restart.
{% endhint %}

***

## <mark style="color:yellow;">**Simple tab**</mark>

Multipliers default to **1×**, which keeps the built-in values.

### Growing

| Setting | Range | What it changes |
| --- | --- | --- |
| **Growth speed** | 0.1× to 10× | How fast every strain grows. 2× halves the grow time. |
| **Water & fertilizer use** | 0.1× to 10× | How fast plants use water and fertilizer. |
| **Harvest yield** | 0.25× to 3× | How many buds a plant gives. |
| **Drying speed** | 0.1× to 10× | How fast buds dry on the racks. |
| **Pollen chance** | 0× to 10× | The chance of pollen with every picked bud. |
| **Crossbreeding success** | 0 to 100% | The base success chance of a crossbreed. Default 55%. |

### Limits per player

| Setting | Default | What it limits |
| --- | --- | --- |
| **Outdoor pots** | 10 | Pots one player may have outdoors. |
| **Outdoor drying racks** | 2 | Racks one player may place outdoors. |
| **Outdoor packing tables** | 1 | Tables one player may place outdoors. |

Warehouse pots, racks and tables do not count toward these limits.

### Prices

| Setting | What it scales |
| --- | --- |
| **Supply shop prices** | Every item of the Weed Tools shop. |
| **Seed prices** | The seed dealer's prices. |
| **Product values** | The reference values of buds, joints, bags and bricks that selling scripts read through the [exports](../exports-and-events.md "mention"). |

### Warehouses

| Setting | Default | What it changes |
| --- | --- | --- |
| **Warehouse prices** | 1× | The price of every warehouse location and every expansion. |
| **Worker wages** | 1× | The hourly wage of every worker. |
| **Warehouses per player** | 1 | How many warehouses one player may own. |
| **Members per warehouse** | 6 | Members besides the owner. |

### Features

All on by default.

| Switch | Off means |
| --- | --- |
| **Wild bushes** | No wild bushes anywhere. |
| **Seed dealer** | The seed dealer never shows up. |
| **Pot care minigames** | Soil, seed, water, feed and rescue play a short animation instead of the 3D care scene. |
| **Plant status card** | No card above the plant you look at. |
| **Drying rack card** | No card above the nearest drying rack. |
| **Map blips of own pots** | Players get no blips for their own pots and stations. |
| **Natural ground only** | Pots can go on any surface, not only grass, dirt and sand. |

***

## <mark style="color:yellow;">**Advanced tab**</mark>

| Card | What is inside |
| --- | --- |
| **Growing per strain** | One row per strain: grow, water, fertilizer and health minutes, and the drying time. Buds already hanging keep the time they were hung with. |
| **Plant care** | How much a watering and a dose fill, from what level players may water and feed, the starting water and fertilizer, health recovery and the time to die, what the Rescue Spray heals and repairs, outdoor damage, the low water and low fertilizer thresholds with their damage, and the buds at worst and best quality. |
| **Soil, fertilizer & UV boosts** | Growth and yield percent for each of the three soils, the three fertilizers and the UV lamp. |
| **Shop prices** | The price of every Weed Tools item. |
| **Seed Plug** | Price and stock per seed the dealer sells. A stock change arrives with his next stop. |
| **Product values** | The base value of a wet bud, dry bud, joint, bag and brick. |
| **Strain value** | The value multiplier of every strain. |
| **Workers** | Hire cost, hourly wage and the maximum per warehouse for botanists, dryers and packagers. |
| **Expansion prices** | The first-level price of every expansion, and how much more each next level costs. |
| **Packing & crossbreeding** | Dried buds per joint, bag and brick, mutation seeds per successful crossbreed, and the pollen chance at worst and best quality. |
| **World & warehouses** | The seed dealer's stay time, away time and seeds per visit, wild bush buds, regrowth and seed chance, plant spacing and density, and the warehouse sell refund. |

***

## <mark style="color:yellow;">**Working with the page**</mark>

* A **dot** marks a value changed in the panel. Hover a field to see its default.
* Every field has a reset button (*Back to the default value*), and every row of a table has *Restore this row*.
* The footer counts the unsaved changes. **Discard** throws them away, **Save** applies them.
* Pairs of values (minimum and maximum) are kept in order: the low one can never end up above the high one.

{% hint style="info" %}
Every save is logged under `Admin > Settings`, with what was changed. See [server.lua](../configuration/server.lua.md "mention").
{% endhint %}
