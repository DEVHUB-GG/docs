---
description: >-
  Player-owned grow warehouses: buying one, getting in, the hall inside, the
  door lock and selling.
---

# 🏭 Warehouses

A warehouse is an indoor grow operation a player buys at a door on the map. Inside is a private hall with pots, packing tables, drying racks, a stash, a laptop to manage it all and NPC workers who keep growing while the owner is offline. The owner adds members with permissions and grows the warehouse with expansions.

{% hint style="info" %}
Warehouses are optional. Switch them off for the whole server on the **Warehouses** page of [admin-panel](../admin-panel/ "mention"); outdoor growing keeps working either way.
{% endhint %}

| Page | What it covers |
| --- | --- |
| [laptop-panel.md](laptop-panel.md) | Every page of the management laptop, members and permissions. |
| [expansions-and-stash.md](expansions-and-stash.md) | The six expansion tracks, UV lamps, and the built-in stash. |
| [workers.md](workers.md) | Botanists, dryers and packagers: hiring, wages, priorities. |

***

## <mark style="color:yellow;">**Buying a warehouse**</mark>

Every location has a door with a third-eye target:

| Target | Shown to |
| --- | --- |
| **View warehouse** | Anyone who is not the owner or a member. Opens the marketplace. |
| **Enter warehouse** | Members, or anyone when the door is unlocked. |
| **Locked** | Everyone else while the door is locked. |

**The marketplace** shows the warehouses on a map of San Andreas or as a list, with the region, the price and the state of each one (*Your warehouse*, *Member*, *Sold*, *For sale*). The detail side lists the payment method, the starting stash (30 items), the pot slots (1) and the resale refund (40%). **Purchase warehouse** opens a confirmation with the balance before and after.

The ten default locations, cheapest first:

| Location | Region | Price |
| --- | --- | --- |
| Paleto Bay | Blaine County | $145,000 |
| Grapeseed | Blaine County | $158,000 |
| Zancudo River | Blaine County | $166,000 |
| Great Chaparral | Blaine County | $179,000 |
| La Puerta | Los Santos | $192,000 |
| Grand Senora Desert | Blaine County | $205,000 |
| Mission Row | Los Santos | $214,000 |
| La Mesa | Los Santos | $236,000 |
| Downtown Vinewood | Los Santos | $262,000 |
| Morning Wood | Los Santos | $289,000 |

* **Payment** is taken in cash by default. The price is always read on the server.
* **One warehouse per player** by default. Memberships in other warehouses do not count toward it.
* **A new warehouse** comes locked, with an empty wallet, one pot, one packing table, one drying rack and a 30 item stash.

{% hint style="success" %}
Locations, prices, the per-player limit and whether players can buy at all are set on the **Warehouses** page of the admin panel. With buying switched off, staff hand warehouses out from the same page. See [warehouses.md](../admin-panel/warehouses.md "mention").
{% endhint %}

***

## <mark style="color:yellow;">**Getting in and out**</mark>

{% stepper %}
{% step %}
### Enter at the door

The screen fades, the hall loads, and the player is moved into the warehouse's own routing bucket. Every warehouse is a private instance: players in different warehouses never see each other, and no NPCs spawn inside.
{% endstep %}

{% step %}
### Work inside

The laptop on the desk (**Manage warehouse**, members only), the stash shelf (**Open stash**), the pots, tables and racks, the TV on the wall and the workers are all there.
{% endstep %}

{% step %}
### Leave

**Leave warehouse** at the exit puts the player back outside the door. A player who disconnects inside is placed at the door on their next join.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
There are no break-ins. Nobody gets through a locked door without being a member.
{% endhint %}

***

## <mark style="color:yellow;">**The door lock**</mark>

Members with the **Lock** permission switch the door from the laptop header or the **Members** page:

* **Locked**: only the owner and members can enter.
* **Unlocked**: anyone can walk in and look around. Visitors cannot use the laptop, the stash or the pots, and the TV hides the money from them.

***

## <mark style="color:yellow;">**The hall**</mark>

Every warehouse uses the same hall from `devhub_weed_assets`, a 16 × 12 m grow room placed under the map. Each player inside spawns it for themselves, so the warehouses cost the server nothing while they are empty.

Where the pots, tables, racks, laptop, stash shelf and worker spots stand is decided by the slot layout, which admins edit in game. See [warehouse-layout.md](../admin-panel/warehouse-layout.md "mention").

***

## <mark style="color:yellow;">**The TV**</mark>

A screen on the wall shows the warehouse live to everyone inside:

* **All pots**, **Ripe now** and **Trouble spots** (dying or running low).
* **Cashbox**: the wallet and how many hours of wages it covers. Members only; visitors see how busy the crew is instead.
* **Output** of the past seven days: picked, dried, joints, bags, bricks.
* **Strain lineup**, the **Crew** with what each worker is doing, and **Drying & storage** with the rack clips and the stash fill.

***

## <mark style="color:yellow;">**Blips**</mark>

| Blip | Shown for |
| --- | --- |
| **Weed Warehouse · name** (green) | Warehouses the player owns or is a member of. |
| **Weed Warehouse for sale** (white) | Warehouses nobody owns. |

Warehouses owned by other players have no blip. Both kinds can be switched off for everyone in the admin panel.

***

## <mark style="color:yellow;">**Selling**</mark>

Only the owner can sell, from the **Wallet** page of the laptop.

* **Refund**: 40% of the price paid, plus the whole wallet balance. Money spent on expansions is not refunded. A warehouse given by the staff cost nothing, so selling it refunds only the wallet.
* **What is lost**: plants, equipment and what is in it, the stash contents, workers, members, expansions and the history. Anyone inside is walked out to the door.
