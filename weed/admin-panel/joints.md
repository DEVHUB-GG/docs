---
description: Joint smoking on or off, and what every strain does to the player.
---

# 🚬 Joints

By default joints are only a product to sell. The **Joints** page switches smoking on and decides what each strain does. What players experience is described on [joints-and-trips.md](../joints-and-trips.md "mention").

## <mark style="color:yellow;">**The header**</mark>

| Field | Default | Meaning |
| --- | --- | --- |
| **Joint smoking** | Off | On: every joint becomes a usable item. |
| **Smoke (s)** | 12 | How long the smoking animation lasts. The joint is used up when it ends. |
| **Cooldown (s)** | 18 | Wait before the next joint. |
| **HP drain (s)** | 20 | How long the extra HP above full takes to drain back. |

***

## <mark style="color:yellow;">**One card per strain**</mark>

| Field | Meaning |
| --- | --- |
| **Armor** | Armor added on top of the current armor, up to 100. |
| **Extra HP** | Health above full, draining back over the HP drain time. |
| **Effect** | **No trip** (the look below) or a trip: **Chill**, **Arcade**, **Rave** or **Horror**. A trip brings its own music, filters, walk and show for one song, so the look fields disappear. |

Without a trip, the look is built from these fields:

| Field | Meaning |
| --- | --- |
| **Duration (s)** | How long the look lasts. Another joint while high pushes the end further out. |
| **Screen filter** and **Strength** | A color filter over the screen, 0 to 1. |
| **Walk** | A walk style while high. |
| **Screen effect** | A screen effect that runs the whole time. |
| **Camera shake** and **Shake strength** | A camera sway, 0 to 3. |
| **Wobble** | A wobbly drug overlay fading in and out, 0 to 1. |
| **Sprint ×** | Sprint speed, 1 to 1.49 (the game's own limit). |
| **Motion blur** | On or off. |
| **Staggering** | The character staggers like a drunk. |

**Test on me** runs the effect on yourself with the values on screen, saved or not. **Stop my effect** in the footer ends it. The restore button on a card puts that strain back to its defaults.

***

## <mark style="color:yellow;">**Saving**</mark>

**Save** applies at once: the next joint anyone smokes uses the new values. If one field is invalid, nothing is saved and the panel tells you which. **Restore defaults** puts every strain back the way it ships.
