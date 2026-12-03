---
description: >-
  What Weed offers, the whole chain from seed to brick, and how outdoor growing
  and warehouses fit together.
---

# 🌊 Script Flow

Weed is a full cannabis chain: players buy supplies, grow plants outdoors or in a warehouse they own, dry and pack the harvest, and crossbreed their way to rare strains. The script never sells the product itself. Bags, joints and bricks are items for your own selling script, drug runs or gang economy, and the [exports](exports-and-events.md "mention") give that script the value of every product.

There is no job to take. Anyone with a pot and a seed can start.

***

## <mark style="color:yellow;">**The chain**</mark>

{% stepper %}
{% step %}
### Get supplies

A pot, soil, water and fertilizer at the **Weed Tools** shop in Sandy Shores. Seeds from the roaming **seed dealer**, or for free from **wild bushes**.

[shop-and-dealer.md](shop-and-dealer.md "mention")
{% endstep %}

{% step %}
### Plant and grow

Place the pot on natural ground, fill it with soil, plant the seed. Water and feed it while it grows through six stages. Neglect it and it slows down, takes lasting damage and eventually dies.

[growing.md](growing.md "mention")
{% endstep %}

{% step %}
### Harvest

At 100%, pull the buds off the bush one by one in a close-up scene. Each gives a wet bud, sometimes with pollen.
{% endstep %}

{% step %}
### Dry

Hang the wet buds on a drying rack and collect them as dried buds a few minutes later.

[processing.md](processing.md "mention")
{% endstep %}

{% step %}
### Pack

At a packing table, turn dried buds and a kit into joints (1 bud), bags (2) or bricks (20, warehouse tables only).
{% endstep %}

{% step %}
### Sell, smoke or crossbreed

Sell the product through your own scripts. With smoking switched on, joints give armor, extra HP and a high, and the rare strains a full trip. Pollen, a seed and a catalyst crossbreed into one of the four mutation strains, worth up to 2.8 times as much.

[joints-and-trips.md](joints-and-trips.md "mention")
{% endstep %}
{% endstepper %}

***

## <mark style="color:yellow;">**Outdoors or in a warehouse**</mark>

| | Outdoors | Warehouse |
| --- | --- | --- |
| **Cost** | A pot and supplies. | A warehouse ($145,000 and up) plus expansions. |
| **Plants** | 10 per player by default. | 1 to start, up to 15 with the default layout. |
| **Safety** | Anyone can water, harvest or destroy your plants, and empty your drying rack. | A private, lockable instance. Only members get in. |
| **Weather** | Outdoor plants take lasting damage as they grow, so they give fewer buds. | No weather damage, UV lamps for faster growth and more buds. |
| **Bricks** | Not possible. | Pressed at the warehouse tables. |
| **Labour** | All by hand. | NPC workers grow, dry and pack while you are away. |

Outdoor growing is the cheap, risky start. A warehouse is the long-term business a crew saves up for.

[warehouses](warehouses/ "mention")

***

## <mark style="color:yellow;">**Progression**</mark>

With [devhub\_skillTree](https://store.devhub.gg/product/6438994) installed, every step of the chain gives Weed XP. Levels unlock perks: more buds per plant, faster drying and packing, cheaper supplies, better crossbreeding odds, stronger joints, and the four mutation strains themselves.

[skilltree.lua.md](configuration/skilltree.lua.md "mention")

***

## <mark style="color:yellow;">**The admin panel**</mark>

Almost everything is configured in game with `/weedadmin` and applied live: every grow time, care rate and price, the shop and its clerk, zones where planting is banned or free, wild bush areas, joint effects, warehouse locations and options. You also see every plant and warehouse on the server and can give items and warehouses to players.

[admin-panel](admin-panel/ "mention")

***

## <mark style="color:yellow;">**Server time**</mark>

Every timer in the script, from growth to drying to worker wages, runs on **server uptime**. Time the server is offline is skipped: nothing grows, dries out or dies while the server is down, and a restart never costs anyone their crop.
