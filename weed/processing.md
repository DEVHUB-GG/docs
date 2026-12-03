---
description: Drying racks, the packing table, and crossbreeding into the mutation strains.
---

# 🧪 Processing

Wet buds are worth little. They go through two steps to become something to sell: **drying** on a rack, then **packing** at a table into joints, bags or bricks. The packing table is also where pollen is **crossbred** into the rare mutation strains.

Players buy the **Drying Rack** and the **Packing Table** at the Weed Tools shop and place them like a pot. Every warehouse comes with one of each, and the owner can buy more.

***

## <mark style="color:yellow;">**Drying racks**</mark>

* **Placing**: up to 2 outdoor racks per player, 1.5 m apart. No ground check, but not on steep slopes or in banned zones.
* **Target options**: **Open drying rack** and **Pick up Drying Rack**. A rack can only be picked up by its owner, and only when it is empty.

A rack has **12 clips**, one bud each.

{% stepper %}
{% step %}
### Hang wet buds

**Hang 1**, or hang every wet bud of a strain at once.
{% endstep %}

{% step %}
### Wait

Each strain has its own drying time, from 8 minutes for Base to 20 for Albino. A whole load dries together. A small card above the nearest rack shows *Drying*, *Ready* or *Empty* and how long is left.
{% endstep %}

{% step %}
### Collect

**Collect** gives one **dried bud** per clip. What does not fit in your pockets stays on the rack.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
**Outdoor racks can be emptied by anyone.** A stranger cannot take the wet buds, but they can collect the dry ones. The owner gets a notification, and the theft is logged. Racks inside a warehouse are out of reach of passers-by.
{% endhint %}

Buds only dry while the server runs, like plants grow.

***

## <mark style="color:yellow;">**The packing table**</mark>

* **Placing**: 1 outdoor table per player.
* **Target options**: **Pack weed**, **Crossbreed** and **Pick up Packing Table**. Anyone can use an outdoor table, one player at a time; only the owner can pick it up.

| Product | Dried buds | Kit |
| --- | --- | --- |
| **Joint** | 1 | Joint Rolling Kit |
| **Bag** | 2 | Bagging Kit |
| **Brick** | 20 | Brick Wrap Kit |

{% hint style="info" %}
**Bricks can only be pressed at warehouse tables.** Outdoor tables make joints and bags.
{% endhint %}

Pick a product and a batch of up to 15. Every unit is a short scene at the table, played with the mouse:

| Product | Steps |
| --- | --- |
| Joint | Trim the leaves, split the bud, grind it, roll the joint. |
| Bag | Trim, split, weigh 3.5 g on the scale, fill and zip the baggy. |
| Brick | Trim, split, grind, press it in the mold, wrap it in foil. |

The buds and the kit are taken per finished unit, so stopping halfway keeps everything already packed.

***

## <mark style="color:yellow;">**Crossbreeding**</mark>

The four mutation strains are never sold. The only way to get them is to crossbreed at a packing table, outdoor or in a warehouse.

| Pollen + seed of | Becomes |
| --- | --- |
| Kush | **Golden** |
| Haze | **Blue** |
| Purple | **Red** |
| Frost | **Albino** |

{% stepper %}
{% step %}
### Bring the ingredients

One **pollen** and one **seed** of the same strain, plus a **Mutation Catalyst** from the Weed Tools shop. Pollen drops while harvesting; the better the plant's quality, the more often.
{% endstep %}

{% step %}
### Run the scene

Pick up the pipette, draw pollen from the vial, drop it on the seed, then do the same with the catalyst.
{% endstep %}

{% step %}
### The result

* **Success** (55% by default): the pollen, the seed and the catalyst are used, and the player gets 1 or 2 mutation seeds.
* **Failure**: the pollen and the catalyst are used, the seed is kept.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
With the skill tree running, crossbreeding needs **Weed level 5**, and each mutation needs its own skill (Golden, Blue, Red and Albino Genetics). Perks raise the success chance, can keep the catalyst on a failure and can give an extra seed. Without the skill tree nothing is locked. See [skillTree.lua](configuration/skilltree.lua.md "mention").
{% endhint %}

Base pollen and the pollen of the mutation strains have no crossbreed: Base and the mutations do not mutate further.
