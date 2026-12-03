---
description: >-
  /weedadmin: where almost the whole script is configured, live, without
  touching a file.
---

# 🔨 Admin Panel

`/weedadmin` is where you run the script: every number, price, zone, location and switch is changed here, saved to the database and applied at once for every player. No file editing, no restart.

## <mark style="color:yellow;">**Opening it**</mark>

* Type `/weedadmin`, or open `/admindevhub` and pick **Weed**.
* You need the ACE permission `command`, see [installation.md](../installation.md "mention"). Without it the command silently does nothing, and the server rejects every panel action even if the interface is forced open.
* `ESC` closes the panel.

{% hint style="info" %}
Changes are stored **on top of the built-in defaults**. Every page has a way back: a reset button per value on the Settings page, and **Restore the defaults** on the Shop, Zones, Wild weed and Joints pages.
{% endhint %}

***

## <mark style="color:yellow;">**The pages**</mark>

| Page | What it is for |
| --- | --- |
| **Overview** | Plants on the server, by stage and strain, and the placed equipment. |
| **Plants** | Every plant: find it, teleport to it, grow it, refill it, clear or delete it. |
| **Equipment** | Every drying rack and packing table: teleport to it or delete it. |
| [warehouses.md](warehouses.md) | The warehouse switch, options, locations, and giving a warehouse to a player. |
| **Give items** | Any item of the script to any online player. |
| [zones.md](zones.md) | Banned zones, free planting zones and zones with their own limits. |
| [wild-weed.md](wild-weed.md) | The areas where wild bushes grow. |
| [shop.md](shop.md) | The Weed Tools shop: name, clerk, position, blip. |
| [joints.md](joints.md) | Smoking on or off and the effect of every strain. |
| [settings.md](settings.md) | Every number: grow times, care, prices, limits, workers, expansions, features. |

Buttons that destroy something ask for a second click within three seconds (*Click again*). The result of every action appears as a short message next to the close button.

***

## <mark style="color:yellow;">**Overview**</mark>

* **Total plants**, split into outdoor and warehouse, plus **Ready**, **Dying** and **Players online**.
* **Plants by stage**: empty pot, soil ready, seedling, young plant, vegetating, flowering.
* **Plants per strain** and the **placed equipment** with the number of warehouses.

***

## <mark style="color:yellow;">**Plants**</mark>

A searchable list of every plant on the server, outdoor and in warehouses. Filter by **All**, **Ready**, **Dying** or **In warehouses**, or search by id, owner or strain.

| Button | What it does |
| --- | --- |
| **Teleport** | Takes you to the plant, into the warehouse if that is where it stands. |
| **Grow 100%** | Finishes the plant: stage 6, buds ready to pick. Only works on a plant with a seed. |
| **Refill** | Water, fertilizer and health to 100%, lasting damage removed. |
| **Clear plant** | Back to an empty pot. |
| **Delete** | Removes the pot entirely. |

{% hint style="warning" %}
**Delete** acts on the first click. Every action except Teleport is logged under `Admin > World`, see [server.lua](../configuration/server.lua.md "mention").
{% endhint %}

***

## <mark style="color:yellow;">**Equipment**</mark>

Every drying rack and packing table, with its owner and where it stands. **Teleport** works for all of them; **Delete** only for outdoor equipment, since warehouse equipment belongs to its warehouse and only goes away with it.

***

## <mark style="color:yellow;">**Give items**</mark>

Pick a **Player ID** (your own by default) and an **Amount**, then click any item to hand it over. Items are grouped into supplies, equipment, seeds, wet buds, dry buds, pollen and products, with a search box on top.

* At most 100 per click.
* The player has to be online and have room in their inventory.
* Every give is logged under `Admin > Give`.

***

## <mark style="color:yellow;">**The zone debugger**</mark>

`/weedzones` draws every zone around you in the world: red for banned, green for free planting, blue for zones with their own limits. A box on screen tells you what is allowed where you stand and your count against each limit. Type it again to close it.

`/weedzones point` prints your position in the F8 console, handy for writing coordinates down.
