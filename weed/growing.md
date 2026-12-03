---
description: Placing a pot, caring for the plant, and harvesting it.
---

# 🌱 Growing

Everything on this page works the same outdoors and in a warehouse, unless it says otherwise.

***

## <mark style="color:yellow;">**Placing a pot**</mark>

Using a **Grow Pot** starts a placement preview that follows the camera.

| Key | Action |
| --- | --- |
| **ENTER** / left mouse | Place. |
| **BACKSPACE** / right mouse | Cancel. |
| **Q** / **E** | Rotate (hold **SHIFT** to rotate slowly). |
| **B** | Snap to a 0.75 m grid. |

The preview turns red and tells the player why when a spot is not allowed:

* **Natural ground only**: grass, dirt, mud, sand or forest floor. *Pots can only stand on grass, dirt or sand.*
* **Not too steep**: *The ground is too steep.*
* **Within 6 m** of the player.
* **2 m from the next plant**, and at most 20 plants within 15 m, counting everyone's.
* **10 outdoor pots per player.**
* **Not in a banned zone** (Legion Square, Mission Row PD, Pillbox Hospital, Tinsel Towers and LSIA by default).
* **Only in the normal world**, not inside an instance.

{% hint style="info" %}
Admins decide where these rules bend. A **free planting zone** lets pots stand on any surface (shelves, tables, floors), which is how you turn an MLO into a grow room. A **limit zone** gives players their own limits in an area. See [zones.md](admin-panel/zones.md "mention"). The numbers above are on the [settings.md](admin-panel/settings.md "mention") page.
{% endhint %}

***

## <mark style="color:yellow;">**From pot to plant**</mark>

Every pot and plant has a third-eye option, **Check plant**, that opens the plant panel. Standing next to a plant also shows a small **status card** above it, which works as a quick menu: arrows to pick, ENTER to confirm, BACKSPACE to go back.

| Stage | What it needs |
| --- | --- |
| **1 · Empty pot** | Soil. |
| **2 · Soil** | A seed. |
| **3 · Seedling** | Water and fertilizer while it grows. |
| **4 · Young plant** | From 25% growth. |
| **5 · Vegetating** | From 50% growth. |
| **6 · Flowering** | From 75% growth. Buds appear and grow until 100%, when the plant is ready. |

Soil, seed, water, fertilizer and the rescue spray each play a short **care scene**: a mouse minigame on props next to the pot (pour the soil, plant the seed, fill the feed cup to the line). `ESC` stops a scene and nothing is used. Admins can switch the scenes off, and then a short animation plays instead.

{% hint style="warning" %}
Only the owner can add soil and plant the seed. Anyone can water, feed, rescue, harvest or destroy an outdoor plant. Keep your plants somewhere quiet.
{% endhint %}

***

## <mark style="color:yellow;">**Soil and fertilizer**</mark>

| Item | Growth | Yield |
| --- | --- | --- |
| **Garden Loam** (soil) | +0% | +0% |
| **Coco Grow Mix** (soil) | +12% | +3% |
| **Dark Humus Substrate** (soil) | +4% | +13% |
| **Leaf Feed** (fertilizer) | +3% | +0% |
| **Veg Surge Nutrient** (fertilizer) | +18% | +0% |
| **Bloom Booster** (fertilizer) | +5% | +17% |

* **Growth** makes the plant grow faster, **yield** gives it more buds.
* The soil stays for the whole grow. The fertilizer used last replaces the previous one's bonus.
* Soil and fertilizer bonuses add up, and a UV lamp in a warehouse adds another +15% growth and +10% yield.

***

## <mark style="color:yellow;">**Care**</mark>

A growing plant has three bars: **water**, **fertilizer** and **health**.

* **Water** and **fertilizer** drain over time, at a speed set per strain. A plant starts at 30% of each, so water it right after planting.
  * **Water Jug**: +40%, allowed at 80% or less.
  * **Fertilizer**: +50%, allowed at 30% or less.
* **Health** recovers slowly while both are above zero. When either runs dry, growth stops and health drains.
* **Under 50% health** the plant grows at half speed.
* **At 0% health** the plant is **dying**: it cannot be watered, fed or harvested, and the owner gets a notification. It has 40 minutes to be saved with a **Rescue Spray**; after that an outdoor plant dies and its pot is gone. A dead warehouse plant leaves its pot in place.
* **Lasting damage** lowers the plant's maximum health. Outdoor plants take some just from the weather while they grow, and every plant takes more while it is low on water or fertilizer. The **Rescue Spray** removes part of it, and works on any damaged plant, not only dying ones.

{% hint style="success" %}
**The health at harvest decides how many buds are visible.** A plant at 60% health shows about 60% of its buds. A well kept warehouse plant, out of the weather, gives the most.
{% endhint %}

### Hidden quality

Every plant also has a hidden quality from 0 to 100. It drops while the water or fertilizer sits outside the comfortable range (roughly 35 to 95% water, 25 to 95% fertilizer) and decides how many buds the plant grows: 4 at the worst, 12 at the best, more with yield bonuses. The count is fixed when the plant starts flowering, so it is the care up to that point that matters. Quality also raises the pollen chance at harvest.

### Plants only grow while the server runs

Every timer uses server uptime. A restart or a night with the server off does not let plants grow, dry out or die. Plants are saved every two minutes and on every restart.

***

## <mark style="color:yellow;">**Harvesting**</mark>

When a plant reaches 100%, **Harvest** opens a close-up of the bush:

* Hover a bud, hold the left mouse button and pull it off.
* **A** / **D** rotate the camera, **W** / **S** change the height, the scroll wheel zooms. `ESC` finishes.

Each bud gives one **wet bud** of the strain, and sometimes **pollen**, which is used for [crossbreeding](processing.md "mention"). Plants never drop seeds.

Only one player can harvest a plant at a time. When the last bud is picked, the pot goes back to an empty pot that keeps its owner and needs fresh soil.

***

## <mark style="color:yellow;">**Picking up and destroying**</mark>

* **Pick up pot**: the owner can take back a pot that is still empty or only has soil. The soil is lost.
* **Destroy plant**: removes the plant, the soil and the pot. Nothing comes back.

When someone harvests or destroys a plant they do not own, the owner gets a notification, and the action shows up in the `Theft` logs.

***

## <mark style="color:yellow;">**Map blips**</mark>

Players see blips for their own pots, drying racks and packing tables (only theirs, nobody else's). A pot's blip changes color: white when empty, green while growing, yellow when ready, red when dying.
