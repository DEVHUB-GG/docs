---
description: Where players may not plant, where they may plant anywhere, and where their own limits apply.
---

# 🗺️ Zones

The **Zones** page draws three kinds of areas on the map:

| Kind | Color in the world | What it does |
| --- | --- | --- |
| **Banned** | Red | No pots, drying racks or packing tables. |
| **Free planting** | Green | Pots go on any surface: floors, shelves, tables. No ground check, only walls and ceilings are refused. Made for grow rooms in MLOs. |
| **Limits** | Blue | Players get their own limits for pots, racks and tables here, separate from their normal outdoor limit. |

The defaults ban planting at Legion Square, Mission Row PD, Pillbox Hospital, Tinsel Towers and LSIA, and make the Bush Planet grow room a free planting zone. There are no limit zones by default.

***

## <mark style="color:yellow;">**Making a zone**</mark>

{% stepper %}
{% step %}
### New zone here

Press **New zone here**. A 25 m circle appears at your position, of the kind selected in the filter at the top (or a limit zone when **All** is selected).
{% endstep %}

{% step %}
### Edit it

| Field | Meaning |
| --- | --- |
| **Name** | Shown to players in messages, for example *Limit reached: 3 plants in Grove Street*. |
| **Type** | Banned, Free planting or Limits. |
| **Shape** | **Circle**: distance on the map, any height. **Sphere**: real 3D distance, for a room inside a building. **Polygon**: any outline. |
| **Radius** | For circles and spheres, 0.5 to 3000 m. **Use my position** moves the centre to you. |

For a **polygon**, walk to each corner and press **Add my position** (3 to 64 points). **Min Z** and **Max Z** limit its height; leave them empty for any height. You can close the panel to walk around: unsaved zones stay in the panel until you save.
{% endstep %}

{% step %}
### Save zones

The zones go live for every player straight away.
{% endstep %}
{% endstepper %}

### Free planting options

| Field | Meaning |
| --- | --- |
| **Pot spacing** | Metres between pots inside the zone. Empty uses the normal spacing (2 m). |
| **Density cap** | How many pots may stand close together, or **No cap**. |

The plant limit and the reach still apply inside a free zone. A free zone wins over a banned zone where the two overlap, so only draw one over a banned area on purpose.

### Limit options

**Pots**, **Drying racks** and **Packing tables**, per player. Leave a field empty to keep the normal limit there, or set **0** to forbid that kind in the zone. What a player places inside counts only toward the zone, not toward their normal outdoor limit. Where limit zones overlap, the first one in the list wins.

***

## <mark style="color:yellow;">**Saving and restoring**</mark>

* Until the first save the page shows the built-in zones. **The first save copies them to the database**, and from then on the saved list replaces the defaults.
* **Restore the defaults** deletes the saved list and goes back to the built-in zones. It acts on the first click.
* **Delete** on a zone only takes effect when you save.

***

## <mark style="color:yellow;">**Checking your zones in the world**</mark>

**Show in the world** (or `/weedzones`) draws every zone around you in its color and shows what is allowed where you stand, with your count against each limit.
