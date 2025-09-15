# Recycler

The Recycler is a central machine in Scrap Tech Workshop that transforms items into useful
materials.

## Overview

The Recycler processes various items and converts them into smaller components - perfect for
recovering reusable materials from old tools, excess blocks, or scrap items.

## Crafting Recipe

```
[Iron Scrap] [Hopper] [Iron Scrap]
[Fasteners] [Piston] [Tech Scrap]
[Copper Scrap] [Redstone] [Glass Scrap]
```

- 2x Iron Scrap
- 1x Hopper
- 1x Fasteners
- 1x Piston
- 1x Tech Scrap
- 1x Redstone
- 1x Copper Scrap
- 1x Glass Scrap

## How to Use

1. **Input**: Place items in the input slot (left side)
2. **Processing**: The machine shows progress via an arrow
3. **Output**: Processed materials appear in the 3x3 output grid (right side)

### Status Indicators

- **Ready**: Waiting for input
- **Processing**: Shows progress percentage
- **Done**: Processing completed
- **No Recipe**: Item is automatically ejected

## Common Recycling Operations

| Input             | Output            | Notes                                   |
|-------------------|-------------------|-----------------------------------------|
| Wool (any color)  | 1-4 Fiber Scrap   | + Wood Scrap byproduct (chance)         |
| Iron Ores         | 2-6 Iron Scrap    | + Fastener Scrap byproduct (chance)     |
| Copper Ores       | 2-6 Copper Scrap  | + Metal Scrap byproduct (chance)        |
| Cobblestone       | 1-3 Metal Scrap   | + Mineral Scrap byproduct (15% chance)  |
| Repeater          | 1-3 Circuit Scrap | + Tech Scrap (35%) + Glass Scrap (10%)  |
| Amethyst Clusters | 1-3 Crystal Scrap | + Luminous Scrap byproduct (10% chance) |

*Note: Exact outputs depend on installed datapacks and recipe configurations*

## Recipe System

### Priorities

The Recycler uses an intelligent recipe selection system:

- **Specific recipes** take precedence over general ones
- **Higher priority** (larger number) is preferred
- **Deterministic selection** when priorities are equal

### Safety Features

- **No lost items**: Unprocessable items are automatically ejected
- **Visual feedback**: Sound and particles when items are ejected
- **Loop protection**: Brief cooldown prevents endless re-insertion

## For Modpack Authors

### Recipe Format

```json
{
  "type": "scrap_tech_workshop:recycler",
  "match": {
    "tag": "minecraft:planks"
  },
  "primary_output": {
    "item": "minecraft:stick",
    "min": 1,
    "max": 2
  },
  "priority": 10,
  "fallback": false
}
```

### Important Fields

- **`priority`** (default: 0): Higher numbers = higher priority
- **`fallback`** (default: false): Marks fallback recipes
- **`match`**: Can use `item` or `tag`
- **`min`/`max`**: Random output quantity

### Strategy Examples

#### Specific vs. General

```json
// Specific for oak planks (high priority)
{
  "match": {"item": "minecraft:oak_planks"},
  "priority": 10,
  "primary_output": {"item": "minecraft:stick", "count": 4}
}

// General for all planks (lower priority)
{
  "match": {"tag": "minecraft:planks"},
  "priority": 5,
  "primary_output": {"item": "minecraft:stick", "min": 1, "max": 2}
}
```

#### Fallback Safety

```json
// Main recipe for iron ingots
{
  "match": {"item": "minecraft:iron_ingot"},
  "priority": 10,
  "primary_output": {"item": "minecraft:iron_nugget", "count": 9}
}

// Fallback for unknown metals
{
  "match": {"tag": "forge:ingots"},
  "fallback": true,
  "primary_output": {"item": "minecraft:iron_nugget", "min": 3, "max": 6}
}
```

### Organization

```
datapacks/my_pack/data/namespace/recipes/recycler/
├── primary/          # Main recipes (fallback=false)
│   ├── metals.json
│   └── woods.json
└── fallback/         # Safety recipes (fallback=true)
    └── generics.json
```

## For Developers

### Technical Details

- **Backward compatible**: Existing recipes work unchanged
- **Performance**: O(n log n) selection, cached during processing
- **Thread-safe**: Uses standard Minecraft patterns
- **Network**: No additional bandwidth required

### API Integration

The new `RecyclerRecipeSelector` class can be used for custom implementations:

```java
Optional<RecyclerRecipe> recipe = RecyclerRecipeSelector
  .selectBestRecipe(level, inputStack);
```

### Status System

New `RecyclerStatus.NO_RECIPE` for safe item handling with automatic ejection and user feedback.

---

*The Recycler system is designed to be simple for players, flexible for modpack authors, and
extensible for developers.*
