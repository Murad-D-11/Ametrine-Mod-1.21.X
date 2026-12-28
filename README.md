# Ametrine Mod

A Fabric mod for Minecraft 1.21 that adds ametrine as a new gem, along with a chisel for reshaping blocks.

**[Portfolio write-up](https://dashdamirovmurad.com/projects.html#ametrine_mod)** on my website.

![Ametrine blocks in game](docs/ametrine-build.jpg)

## Content

**Blocks**

| Block | Notes |
|---|---|
| Ametrine Block | |
| Raw Ametrine Block | |
| Ametrine Ore | Drops 2 to 5 experience |
| Deepslate Ametrine Ore | Drops 3 to 6 experience |

**Items:** Raw Ametrine, Ametrine and the Chisel. Everything is gathered in the mod's own creative tab.

Recipes cover crafting, and smelting or blasting raw ametrine. Each block has a loot table.

## The chisel

Right-click a block to turn it into a decorative form. Each use costs 1 of its 132 durability.

| From | To |
|---|---|
| Stone | Stone Bricks |
| Cobblestone | Stone |
| Deepslate | Deepslate Bricks |
| Netherrack | Nether Bricks |
| Andesite, Diorite, Granite | Their polished forms |
| Blackstone | Polished Blackstone Bricks |
| Tuff, Tuff Slab | Tuff Bricks, Tuff Brick Slab |
| Mud | Mud Bricks |
| Clay | Bricks |
| End Stone | End Stone Bricks |
| Sand, Red Sand | Sandstone, Red Sandstone |
| Sandstone, Red Sandstone | Their chiseled forms |
| Quartz Block | Chiseled Quartz Block |
| Dripstone Block | Pointed Dripstone |

## Build and run

You need Java 21. Players also need the [Fabric Loader](https://fabricmc.net/use/) and Fabric API.

```bash
./gradlew runClient    # start a development client
./gradlew build        # the mod jar is written to build/libs/
```

On Windows, use `gradlew.bat`.
