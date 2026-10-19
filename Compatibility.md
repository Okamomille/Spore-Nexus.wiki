# Compatibility

## Requirements

| | |
|---|---|
| Minecraft | 26.2 |
| NeoForge | Required on NeoForge |
| Fabric | Fabric Loader and **Fabric API** |
| Architectury API | Required on both loaders |
| JEI | Optional |
| Jade | Optional |

## JEI

All Spore Nexus recipes are shown in JEI, including:

- **Spore Nexus Altar** recipes
- **Mycelian Core** recipes
- **Mutations**: which two mushrooms give which mushroom, and the chance
- **Mushroom harvest**: what each mushroom drops, with the chances

## Jade

- **Mushrooms**: remaining growth time, light problems, soil and accelerator bonuses, total speed, and the mutation the mushroom can trigger (with its chance and the reason it is blocked, if any).
- **Growth Accelerators**: range and whether they are active, without a mushroom in range, or overridden by a better accelerator.
- **Mushroom Harvesters**: area, how full the inventory is, and the time to the next scan.

## Pipes, hoppers and automation

The Mushroom Harvesters expose their inventory so that **hoppers and pipes from other mods** (item transfer on both NeoForge and Fabric) can take items out of them. Nothing can be inserted into a harvester.

## Modpacks

You can add your own resource mushrooms with one JSON file, see [Modpack & custom integration](Modpack-&-custom-integration).
