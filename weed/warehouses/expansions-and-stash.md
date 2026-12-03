---
description: The six expansion tracks, UV lamps, and the warehouse stash.
---

# 📈 Expansions & Stash

## <mark style="color:yellow;">**Expansions**</mark>

A new warehouse is small: one pot, one packing table, one drying rack, a 30 item stash and room for one worker. The owner grows it on the **Expansions** page of the laptop, one level at a time.

| Track | Starts at | Each level adds | Default top | First level | What it gives |
| --- | --- | --- | --- | --- | --- |
| **Pots** | 1 | 1 pot | 15 pots | $4,500 | Another pot in the grow area. |
| **Packing tables** | 1 | 1 table | 3 tables | $22,000 | Another packing table. Bricks can only be pressed at warehouse tables. |
| **Drying racks** | 1 | 1 rack | 3 racks | $11,000 | Another drying rack. |
| **Stash** | 30 items | 15 items | 150 items | $7,500 | More room in the stash. |
| **Worker places** | 1 | 1 place | 10 places | $16,000 | Room for one more NPC worker. |
| **UV lights** | 0 | 1 lamp | 15 lamps | $6,500 | A purple UV lamp over one more pot. |

* **Prices rise** with every level: each one costs more than the last by a fixed factor per track (×1.07 for pots up to ×1.45 for tables), rounded to $100.
* **Pots, tables, racks and UV** are also capped by the slots placed in the hall. With the default layout that is 15 pots, 3 tables and 3 racks. Admins add more slots with [warehouse-layout.md](../admin-panel/warehouse-layout.md "mention").
* **Paid from the wallet**. A level the wallet cannot afford shows how much is missing.
* **Owner only**. Members see the page but the button reads *Owner only*.
* A track shows *Not set up yet* when the hall has fewer slots for it than a new warehouse needs. An admin has to place them first.

### UV lamps

A pot under a UV lamp grows **15% faster** and gives **10% more buds**, on top of its soil and fertilizer. Lamps are hung in pot order, pot 1 first, and a UV level that would light more pots than the warehouse has is refused: *Every pot already has a UV lamp. Buy more pots first.*

{% hint style="success" %}
Every price, the price growth per level and the UV boost are editable on the **Settings** page of the admin panel: Advanced > **Expansion prices** and **Soil, fertilizer & UV boosts**, and Simple > **Warehouse prices** to scale them all at once. See [settings.md](../admin-panel/settings.md "mention").
{% endhint %}

***

## <mark style="color:yellow;">**The stash**</mark>

Every warehouse has one stash, shared by its members and its workers. It is built into the script: it does not use your inventory's stashes, so it works the same on every framework and inventory.

* **Opening it**: the stash shelf in the hall (**Open stash**) or the **Stash** page of the laptop. It needs the **Stash** permission.
* **Capacity** is counted in items, not slots or weight: 30 to start, up to 150 with the Stash expansion.
* **What fits**: only this script's supplies and products. Pots, tables, racks and items from other scripts do not.

| Tab | Items |
| --- | --- |
| **Growing** | Seeds, soils, fertilizers, water, Rescue Spray. |
| **Drying** | Wet and dried buds. |
| **Packing** | Dried buds and the joint, bagging and brick kits. |
| **Crossbreeding** | Pollen, seeds and the catalyst. |
| **Products** | Joints, bags and bricks. |

The window has two panes, **In the stash** and **Your pockets**. Pick an item, choose the amount (or **1**, **10**, **All**) and press **Put in** or **Take out**. Taking out needs room in your pockets.

{% hint style="info" %}
The stash is where the workers take their supplies from and put their output into. Botanists need seeds, soil, water and feed in it; dryers take wet buds from it and bring dried buds back; packagers take dried buds and kits from it and leave joints and bags. See [workers.md](workers.md "mention").
{% endhint %}
