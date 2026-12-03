---
description: Switching warehouses on and off, their options, the locations, and giving one to a player.
---

# 🏭 Warehouses (admin)

The **Warehouses** page of `/weedadmin` controls the warehouse system for the whole server. How players use warehouses is described in [warehouses](../warehouses/ "mention").

***

## <mark style="color:yellow;">**The switch**</mark>

**Warehouses** on or off. Off means:

* everyone inside is sent out with *Warehouses are closed right now*,
* the doors and blips disappear,
* warehouse plants stop growing and workers stop working and charging wages.

Nothing is deleted. Switch it back on and every warehouse continues where it stopped. The page shows how many players are inside right now.

***

## <mark style="color:yellow;">**Warehouse map**</mark>

Every location on a map, colored **For sale**, **Owned** or **Inside now**. Click one to see its price, or for a bought one: the owner, wallet, members, workers (and how many are unpaid), plants (ready and dying), who is inside, the expansions bought and the door state. **Teleport** takes you there.

***

## <mark style="color:yellow;">**Options**</mark>

| Option | Default | Meaning |
| --- | --- | --- |
| **For-sale blips** | On | Blips for warehouses nobody owns. |
| **Owned blips** | On | Blips for a player's own warehouses and the ones they are a member of. |
| **Buying at the doors** | On | Off: the marketplace is view only and staff hand out warehouses below. |
| **Door listing shows every warehouse** | On | On: every door lists all warehouses and any of them can be bought from any door. Off: a door only shows and sells its own warehouse. |

Every option applies at once.

***

## <mark style="color:yellow;">**Locations**</mark>

The doors where warehouses can be bought. The script ships ten, from Paleto Bay ($145,000) to Morning Wood ($289,000).

| Action | How |
| --- | --- |
| **New location** | Type a **Name** and a **Price**, stand where the door should be and press **Add where I stand**. Your position and heading become the door; the heading is the way players face when they come out. You have to be in the normal world, not inside a warehouse. |
| **Edit name and price** | Inline, on the row. |
| **Move the door to where I stand** | Moves an existing door. |
| **Delete** | Refused while a warehouse is bought there, and for the last location. |
| **Teleport** | Takes you to the door. |
| **Reset to the default list** | Back to the ten built-in locations. Refused while a warehouse is bought at a location only you added. |

* **The first change copies the whole list to the database**, and from then on the saved list replaces the built-in one.
* Up to 100 locations. Prices go from 0 to 100,000,000.
* When the **Warehouse prices** multiplier on the [settings.md](settings.md "mention") page is not 1×, the table also shows what players actually pay.

***

## <mark style="color:yellow;">**Give a warehouse**</mark>

Pick a free location, type the **Player ID** of an online player and press **Give**. The player gets the keys at once, free of charge. Because it cost nothing, selling it later refunds only its wallet.

This is how warehouses are handed out when **Buying at the doors** is off, for example as an event prize or through a whitelisted job.

***

## <mark style="color:yellow;">**Bought warehouses**</mark>

A table of every bought warehouse: id, location, owner, wallet, expansions, members, plants and whether the door is locked.

{% hint style="info" %}
There is no admin button to take a warehouse away. Only the owner can sell it.
{% endhint %}

***

## <mark style="color:yellow;">**Related settings**</mark>

On the [settings.md](settings.md "mention") page: **Warehouse prices**, **Worker wages**, **Warehouses per player** and **Members per warehouse** on the Simple tab, and **Workers**, **Expansion prices** and the sell refund on the Advanced tab.

The layout of the hall itself (where pots, tables, racks and workers stand) is placed with `/warehouseslots`, see [warehouse-layout.md](warehouse-layout.md "mention").
