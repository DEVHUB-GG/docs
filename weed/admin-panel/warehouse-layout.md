---
description: Placing the pot, table, rack, laptop, stash and worker spots inside the warehouse hall with /warehouseslots.
---

# 📐 Warehouse Layout

Every warehouse uses the same hall, and the **slots** decide where things stand in it: the pots, the packing tables, the drying racks, the laptop, the stash shelf and the spots where workers wait. The script ships a ready layout with 15 pot slots, 3 table slots and 3 rack slots. `/warehouseslots` lets you change it in game.

{% hint style="warning" %}
The number of slots caps the expansions. With 15 pot slots, nobody can ever own more than 15 pots in a warehouse, whatever the **Pots** expansion allows. Add slots to let players grow bigger.
{% endhint %}

***

## <mark style="color:yellow;">**Opening the tool**</mark>

Go inside any warehouse and type `/warehouseslots`. It needs the ACE permission `command`, like the admin panel.

## <mark style="color:yellow;">**Modes**</mark>

Switch with the **left** and **right arrows**:

| Mode | What you place |
| --- | --- |
| **Pots** | Pot slots. |
| **Packing tables** | Table slots. |
| **Drying racks** | Rack slots. |
| **Laptop** | The management laptop (one). |
| **Stash shelf** | The stash shelf (one). |
| **Botanist spots**, **Dryer spots**, **Packager spots** | Where idle workers of that role stand. |

**The order of a list is the upgrade order.** Slot #1 comes with every new warehouse, slot #2 with the first expansion, and so on. Place the slots in the order players should fill the room.

## <mark style="color:yellow;">**Controls**</mark>

| Key | Action |
| --- | --- |
| **LMB** | Place a slot where you aim. |
| **RMB** | Delete the nearest slot (within 1 m). |
| **G** | Pick a slot to edit. While editing: **arrows** move it, **PAGE UP** / **PAGE DOWN** change its height, **Q** / **E** turn it, **LMB** moves it to where you aim. |
| **B** | Snapping grid on or off (0.25 m, on by default). With the grid on, Q/E turn in 45° steps (15° with SHIFT). |
| **ENTER** | Save. |
| **BACKSPACE** | Close. Press it twice when there are unsaved changes. |

***

## <mark style="color:yellow;">**What a save does**</mark>

* The layout is saved to the database and replaces the built-in one, for every warehouse.
* Pots, tables and racks already placed move to their slot's new position at once, **keeping what is in them**.
* **A pot, table or rack whose slot no longer exists is removed.** Slots are numbered by their place in the list, so deleting any slot shortens the list: a warehouse that already uses the last slot loses what stands there. On a live server, add slots freely but think twice before deleting them.
* At least one pot slot is required, since every warehouse starts with pot #1. Each list holds up to 200 slots.
