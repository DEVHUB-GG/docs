---
description: The nine strains, their numbers, and every item the script uses.
---

# 🌿 Strains & Items

## <mark style="color:yellow;">**The strains**</mark>

Five base strains are sold as seeds; four mutation strains only come from [crossbreeding](processing.md "mention"). The better the strain, the slower it uses water and fertilizer, the longer it dries and the more it is worth.

| Strain | Id | Type | Buds | Water lasts | Fertilizer lasts | Drying | Value × |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Base | `base` | Base | 4-12 | 45 min | 70 min | 8 min | 1.0 |
| Kush | `kush` | Base | 4-12 | 55 min | 85 min | 9 min | 1.12 |
| Haze | `haze` | Base | 4-12 | 70 min | 105 min | 11 min | 1.28 |
| Purple | `purple` | Base | 4-12 | 90 min | 135 min | 13 min | 1.45 |
| Frost | `frost` | Base | 4-12 | 115 min | 170 min | 15 min | 1.65 |
| Golden | `golden` | Mutation of Kush | 6-14 | 55 min | 85 min | 12 min | 1.9 |
| Blue | `blue` | Mutation of Haze | 6-14 | 70 min | 105 min | 14 min | 2.15 |
| Red | `red` | Mutation of Purple | 6-14 | 90 min | 135 min | 17 min | 2.45 |
| Albino | `albino` | Mutation of Frost | 6-14 | 115 min | 170 min | 20 min | 2.8 |

* **Buds**: from the worst to the best quality, before soil, fertilizer and UV yield bonuses.
* **Water lasts** / **Fertilizer lasts**: from full to empty.
* **Value ×**: multiplies the base value of every product of that strain. See [exports-and-events.md](exports-and-events.md "mention").
* **Grow time** is set per strain as well, on the [settings.md](admin-panel/settings.md "mention") page (Advanced > **Growing per strain**). All times are server uptime.

| Where seeds come from | Strains |
| --- | --- |
| Wild bushes | Base, Kush |
| The seed dealer | Base, Kush, Haze, Purple, Frost |
| Crossbreeding | Golden, Blue, Red, Albino |

***

## <mark style="color:yellow;">**Items**</mark>

All 78 items start with `devhub_weed_`. Ready-made definitions for qb-core (`items/qb`), ox\_inventory (`items/ox`) and ESX (`items/esx`), and an image for every item (`items/img`), ship with the resource, see [installation.md](installation.md "mention").

### Supplies and equipment

| Item | Label | Use |
| --- | --- | --- |
| `devhub_weed_pot` | Grow Pot | **Usable**: starts placing a pot. |
| `devhub_weed_soil_basic` | Garden Loam | Soil, no bonus. |
| `devhub_weed_soil_enhanced` | Coco Grow Mix | Soil, +12% growth, +3% yield. |
| `devhub_weed_soil_premium` | Dark Humus Substrate | Soil, +4% growth, +13% yield. |
| `devhub_weed_fert_basic` | Leaf Feed | Fertilizer, +3% growth. |
| `devhub_weed_fert_enhanced` | Veg Surge Nutrient | Fertilizer, +18% growth. |
| `devhub_weed_fert_premium` | Bloom Booster | Fertilizer, +5% growth, +17% yield. |
| `devhub_weed_water` | Water Jug | One watering. |
| `devhub_weed_revive` | Rescue Spray | Saves a dying plant and repairs lasting damage. |
| `devhub_weed_kit_joint` | Joint Rolling Kit | One joint. |
| `devhub_weed_kit_bag` | Bagging Kit | One bag. |
| `devhub_weed_kit_brick` | Brick Wrap Kit | One brick. |
| `devhub_weed_catalyst` | Mutation Catalyst | One crossbreed. |
| `devhub_weed_drying_rack` | Drying Rack | **Usable**: starts placing a rack. |
| `devhub_weed_table` | Packing Table | **Usable**: starts placing a table. |

### Per strain

Seven items for each of the nine strains. Replace `<strain>` with the strain id, for example `devhub_weed_bag_kush`.

| Item | Label | Use |
| --- | --- | --- |
| `devhub_weed_seed_<strain>` | Kush Seed | Planted in a pot with soil. |
| `devhub_weed_top_<strain>` | Wet Kush Bud | Picked from plants and bushes, dried on a rack. |
| `devhub_weed_dry_<strain>` | Dried Kush Bud | Packed at a table. |
| `devhub_weed_pollen_<strain>` | Kush Pollen | Crossbreeding. |
| `devhub_weed_joint_<strain>` | Kush Joint | A product; **usable** while smoking is on. |
| `devhub_weed_bag_<strain>` | Kush Bag | A product. |
| `devhub_weed_brick_<strain>` | Kush Brick | A product. |

{% hint style="warning" %}
Do not rename the items. The script looks them up by these names. Change the **labels** in your inventory instead: the interface shows whatever label your inventory has.
{% endhint %}

{% hint style="info" %}
`devhub_sellDrugs` already lists every Weed bag and brick in its default config, so the two work together out of the box.
{% endhint %}
