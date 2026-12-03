---
description: The NPC crew that keeps a warehouse growing while nobody is there.
---

# 👷 Workers

Workers are NPCs hired on the **Staff** page of the laptop. They run on the server, so they keep working while nobody is inside and while the owner is offline. Everything they need comes from the [stash](expansions-and-stash.md "mention"), and everything they make goes back into it.

Players inside the warehouse see them walking between the pots and racks. Each worker gets a random name and look, and keeps them.

***

## <mark style="color:yellow;">**The three roles**</mark>

| Role | Per warehouse | Hire | Wage | What they do |
| --- | --- | --- | --- | --- |
| **Botanist** | up to 10 | $9,000 | $2,400 / hour | Fills pots with soil, sows, waters, feeds, rescues and harvests the plants. |
| **Dryer** | up to 4 | $7,500 | $1,900 / hour | Hangs wet buds on the drying racks and brings the dried buds back. |
| **Packager** | up to 4 | $10,500 | $2,700 / hour | Rolls joints and fills bags from dried buds and kits. |

The total number of workers is also limited by the **Worker places** expansion: one place to start, up to ten.

### Botanists

* Work in this order: rescue dying plants, water, feed, harvest, sow, fill pots with soil.
* Water a plant at 35% water and feed it at 25% fertilizer.
* Use the best soil and fertilizer in the stash first: premium, then enhanced, then basic.
* Harvest the buds into the stash as wet buds, with the normal pollen chance. A botanist waits when the stash is too full to take the harvest.

### Dryers

* Take dried buds off the racks first, as many as the stash can take.
* Then hang up to 12 wet buds at a time on the first rack with free clips.

### Packagers

* A joint is 1 dried bud and a joint kit; a bag is 2 dried buds and a bagging kit.
* Joints and bags are on by default. Bricks are off by default and can be switched on in the priorities.

{% hint style="info" %}
Workers do not get player perks from the skill tree. They work at the base speeds and chances.
{% endhint %}

***

## <mark style="color:yellow;">**Hiring, wages and firing**</mark>

* **Hiring** needs the **Hire** permission. The wallet must hold the hire cost **plus the first hour**; both are paid at once.
* **Wages** are paid up front for every started hour of server uptime, straight from the wallet.
* **Firing** needs the **Fire** permission and asks for confirmation. The hour already paid is not refunded.

### When the wallet runs dry

A worker whose next hour cannot be paid is **paused**: the task is dropped and the Staff page shows *Paused · Unpaid*. Paused workers do **not** come back by themselves after a deposit. A member with the **Hire** permission presses **Pay & resume**, which pays one hour for every paused worker the wallet can cover.

{% hint style="warning" %}
The Overview and Wallet pages show how many hours of wages the wallet covers. Keep an eye on it before a long absence: a paused crew does nothing until someone pays them.
{% endhint %}

***

## <mark style="color:yellow;">**The Staff page**</mark>

* **One card per role**: hired / maximum, hire cost and hourly wage, and the **Hire** button (*Team full* or *Wallet too low* when it cannot be used).
* **The crew list**: name, role, *Working*, *Idle* or *Paused*, what the worker is doing right now (for example *Planting Kush · Pot 4*) and when the next hour is due.
* **Why a worker waits**: shown in brackets, for example *no seeds in the stash*, *no free pot*, *the stash is full*, *no free rack clip* or *no joint kits*. This tells you exactly what to put in the stash.

### Priorities

Members with the **Hire** permission decide what the crew works on. Drag the rows to reorder them and switch each one on or off:

| List | Decides |
| --- | --- |
| **Botanists plant** | Which seeds are sown, in which order. |
| **Dryers hang** | Which strains of wet buds are dried. |
| **Packagers make** | Joints, bags, bricks. |
| **Packagers use** | Which strains of dried buds are packed. |

**Even mix** (on by default) makes the crew work on whatever has been made least so far. Switched off, they always take the first product in the list that has supplies.

***

## <mark style="color:yellow;">**Server time, not real time**</mark>

Workers, like the plants, run on server uptime. Time the server is offline is skipped: no work is done and no wages are charged. The same applies while warehouses are switched off in the admin panel.

{% hint style="success" %}
Hire cost, wage and the maximum per role are on the **Settings** page of the admin panel (Advanced > **Workers**), and **Worker wages** on the Simple tab scales every wage at once. See [settings.md](../admin-panel/settings.md "mention").
{% endhint %}
