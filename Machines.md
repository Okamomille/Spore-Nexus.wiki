# Machines

All machines are crafted with **Fungalsteel** (see [Fungi and Materials](Fungi-and-Materials)).

## Spore Nexus Altar

The machine that creates resource mushrooms.

**Recipe**

<img width="360" height="174" alt="Capture d&#39;écran 2026-10-19 131518" src="https://github.com/user-attachments/assets/781fa1ed-ac08-4eaf-b52f-9e0e13b8aca0" />



**Use**: open it, put a **fungus** in the mushroom slot and the 8 ingredients of the recipe in the other slots, and wait a few seconds. The fungus is replaced by the resource mushroom. The fungus stack must contain exactly one item.

Every resource mushroom has an Altar recipe. The fungus depends on the mushroom (Nexus, Great, Infernal, Mineral, Conductive, Crystallized or Golden, see the [Resource Mushrooms](Resource-Mushrooms) table). Use JEI to see all recipes. ([Recipes](Recipes) can be incomplete)

## Mycelian Core

The machine that makes the intermediate materials of the mod: fungi, spores, fibers, powders...

**Recipe**

<img width="359" height="171" alt="Capture d&#39;écran 2026-10-19 131513" src="https://github.com/user-attachments/assets/8b28d524-6534-4db9-92b2-1bf709f0425e" />



It is **two blocks tall**: the upper half is placed automatically. Keep the block above free.

**Use**: a mushroom or fungus, a **substrate** and **3 nutrients** make an output and sometimes a **secondary output**. See [Fungi and Materials](Fungi-and-Materials#mycelian-core-recipes) for the recipes. Use JEI to see all recipes. ([Recipes](Recipes) can be incomplete)

## Mushroom Harvesters

**Recipe**

<img width="359" height="174" alt="Capture d&#39;écran 2026-10-19 131523" src="https://github.com/user-attachments/assets/5026b7fd-e9de-4a82-8ee4-4dc2134e1d21" />



Automatically harvest **fully grown resource mushrooms** around them every 5 seconds (100 ticks). They have a **27 slot inventory** that you open with a right-click.

| Harvester | Area (x · y · z) | Craft recipe |
|---|---|---|
| Mushroom Harvester | 3 · 3 · 3 | 5 fungalsteel ingots, 2 iron bars, a chest and a hopper |
| Fungal Harvester | 5 · 3 · 5 | Mushroom Harvester surrounded by 4 Fungal Essence |
| Infernal Harvester | 7 · 3 · 7 | Fungal Harvester surrounded by 4 Infernal Essence |
| Ethereal Harvester | 9 · 3 · 9 | Infernal Harvester surrounded by 4 Ethereal Essence |

The area is centered on the harvester and covers one block above and one block below it.

- **Pipes and hoppers**: you can only take items **out** of a harvester. Nothing can be inserted. Hoppers, and pipes from other mods, can empty it (see [Compatibility](Compatibility)).
- **Full inventory**: when the harvester is full it pauses. If several harvesters cover the same mushroom, the bigger one has priority, and a full harvester lets the next one take over.
- **Breaking it** drops its contents.
- **Jade** shows the area, how full it is, and the time to the next scan.

## Growth Accelerators

**Recipe**

<img width="355" height="172" alt="Capture d&#39;écran 2026-10-19 131526" src="https://github.com/user-attachments/assets/5ce03fbe-3561-43d6-ae51-6b940c529b4d" />



Make every mushroom in range grow faster. Place them near your farm; they work in a cube around themselves (see the table in [Resource Mushrooms](Resource-Mushrooms#speed-bonuses)). Only the best accelerator in range applies to each mushroom, they do not stack.

| Accelerator | Speed | Range | Recipe |
|---|---|---|---|
| Growth Accelerator | x1.25 | 3x3x3 | 4 fungalsteel ingots, 2 fungalsteel blocks, 2 iron bars and a Fertilized Mycelium |
| Fungal Growth Accelerator | x1.5 | 5x5x5 | Growth Accelerator surrounded by 4 Fungal Essence |
| Infernal Growth Accelerator | x1.75 | 7x7x7 | Fungal Growth Accelerator surrounded by 4 Infernal Essence |
| Ethereal Growth Accelerator | x2 | 9x9x9 | Infernal Growth Accelerator surrounded by 4 Ethereal Essence |

Jade tells you whether an accelerator is **active**, has **no mushroom** in range, or is **overridden** by a better one.

## Spore soils

Resource mushrooms can only grow on these blocks. Better soil means faster growth.

| Soil | Speed | Recipe |
|---|---|---|
| Mycelium | x1 | Dirt surrounded by 8 Mushroom Spores |
| Fertilized Mycelium | x1.25 | Mycelium surrounded by 8 Mushroom Spores |
| Fungal Mycelium | x1.5 | Fertilized Mycelium surrounded by 4 Fungal Essence |
| Infernal Mycelium | x1.75 | Fungal Mycelium surrounded by 4 Infernal Essence |
| Ethereal Mycelium | x2 | Infernal Mycelium surrounded by 4 Ethereal Essence |

(The essence recipes use a plus shape: the upgraded block in the middle, the essences above, below and on both sides.)
