---
description: Every page of the warehouse laptop, and who in the crew may do what.
---

# 💻 The Laptop Panel

The laptop on the desk inside the warehouse is where the owner and the members run the place. Its target, **Manage warehouse**, is shown to members only. The panel closes when you walk away from the desk and refreshes itself every few seconds, so it always shows what is happening right now.

Every action is checked again on the server: the player has to be inside this warehouse, be a member and stand at the laptop.

***

## <mark style="color:yellow;">**The header**</mark>

* The warehouse name, the number of plants and workers, and the wallet balance.
* **Locked / Unlocked**: the door lock (needs the **Lock** permission).
* **Open stash**: jumps to the Stash page (needs the **Stash** permission).
* `ESC` closes the panel.

The sidebar groups the pages:

| Group | Pages |
| --- | --- |
| Operation | Overview, Grow room, Stash |
| Business | Staff, Expansions, Wallet, Charts |
| Settings | Members |

**Grow room** shows a red badge with the number of plants that need attention; **Staff** shows the worker count, red while anyone is paused.

***

## <mark style="color:yellow;">**Overview**</mark>

The warehouse at a glance. Every tile is clickable and opens the page behind it.

* **Total pots**: how many are planted and how many are empty or only have soil.
* **Ready**: plants ready to harvest, per strain.
* **Needs attention**: plants dying or low on care. A plant needs attention at 25% water or fertilizer, or under 50% health.
* **Warehouse wallet**: the balance and how many hours of wages it covers. It turns red under two hours.
* **Today**: harvested, dried, joints, bags and bricks made since midnight, the staff working right now and the money in and out today.
* **Strain mix** and the three plants that need attention most.

***

## <mark style="color:yellow;">**Grow room**</mark>

Every pot in the warehouse, live: number, strain, stage, growth, health, water, fertilizer and a status chip (*Needs soil*, *Needs seed*, *Growing*, *Ready*, *Needs water*, *Needs fertilizer*, *Low health*, *Dying*). Filter by **All**, **Ready**, **Growing**, **Attention** and **Dying**.

The page is read-only: plants are tended at the pots themselves, by members or by botanists.

***

## <mark style="color:yellow;">**Stash**</mark>

The same window the stash shelf opens, inside the laptop. See [expansions-and-stash.md](expansions-and-stash.md "mention").

***

## <mark style="color:yellow;">**Staff**</mark>

Hire, fire and pay the NPC crew, and set what they work on. See [workers.md](workers.md "mention").

***

## <mark style="color:yellow;">**Expansions**</mark>

Buy more pots, tables, racks, stash room, worker places and UV lamps. See [expansions-and-stash.md](expansions-and-stash.md "mention").

***

## <mark style="color:yellow;">**Wallet**</mark>

The warehouse's own money. It pays for hiring, wages and, by default, expansions.

* **Deposit**: any member, from their cash.
* **Withdraw**: members with the **Withdraw** permission, paid out in cash. One move is capped at $1,000,000.
* **Payroll**: what the crew costs per hour, when the next hour is due and how long the wallet lasts. Paused workers are listed here too.
* **Recent activity**: the last 25 money moves (deposits, withdrawals, wages, hires, expansions, refunds). Wage payments close together are merged into one line.
* **Sell warehouse**: owner only. See the Selling section of [warehouses](./ "mention").

***

## <mark style="color:yellow;">**Charts**</mark>

The last seven days in numbers:

* **Production**: harvested, dried, joints, bags and bricks per day, with the week's totals.
* **Money in & out**: per day, the net, and the three biggest kinds of the week.
* **Harvest per strain**: buds harvested this week.
* **Staff output**: tasks finished per day, per worker type.

***

## <mark style="color:yellow;">**Members**</mark>

The door lock, the member list and the permission matrix.

* **Add member**: type the **Server ID** of an online player and press **Add**. New members start with the **Stash** permission only. A warehouse has up to six members besides the owner.
* **Permissions**: one switch per member per permission. Members show as *Online · ID* or *Offline*.
* **Remove**: one button per member.

### Permissions

| Permission | Allows |
| --- | --- |
| **Lock** | Locking and unlocking the warehouse door. |
| **Stash** | Opening the warehouse stash, at the shelf and on the laptop. |
| **Withdraw** | Taking money out of the wallet. |
| **Hire** | Hiring workers, paying and resuming them, and setting their priorities. |
| **Fire** | Dismissing workers. |

**Every member**, with no permission at all, can open the laptop, see every page, deposit money and work the pots, racks and tables.

**Only the owner** buys expansions, adds and removes members, changes permissions and sells the warehouse. The owner always has every permission.

{% hint style="info" %}
Warehouse pots, tables and racks can never be picked up. They belong to their slot and only go away with the warehouse.
{% endhint %}
