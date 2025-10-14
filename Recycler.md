# Recycler ♻️🔧

The Recycler breaks items and blocks into small scrap pieces you can re-use. 📦
It is simple to start, but powerful once you feed it many different things.

## Crafting 🧪

Shaped recipe (3x3 crafting table):

```
I H I
F P t
C R G
```

Key:

- I = Iron scrap tag (`scrap_tech_workshop:scrap/metal/iron`)
- H = Hopper
- F = Fasteners tag (`scrap_tech_workshop:scrap/fasteners`)
- P = Piston
- t = Tech scrap tag (`scrap_tech_workshop:scrap/tech`)
- C = Copper scrap tag (`scrap_tech_workshop:scrap/metal/copper`)
- R = Redstone Block
- G = Glass Pane

Result: 1x Recycler

## GUI Basics 🖥️

Slots:

- 1 Input slot (left)
- 3x3 Output grid (right, 9 slots)
- 2 Upgrade slots (bottom) – reserved for future use

Status bar shows progress. When finished the item output 📦 appears on the right.
If an item has no recipe it is spat out again (no loss).

## Status Icons / States 🟢

- ⏳ IDLE: Waiting for an item
- ⚙️ WORKING: Processing the input
- ✅ DONE: Finished, waiting to be taken
- 🚫 NO_RECIPE: Item ejected (short cooldown)
- ⚠️ ERROR: Output full (take items out)

## How It Chooses a Recipe 📑

Recipes are grouped by folder names inside `data/.../recipes/recycler/`:

- `specific/` (highest priority) – for exact items (e.g. `oak_planks`)
- `common/` – general groups (e.g. tags like logs, ores)
- `fallback/` – last chance recipes

The code checks: specific > common > fallback. First matching group that has at least one recipe
wins. Inside a group it just picks the best match (by internal order / id).

## Fields You Can Use In a Recipe JSON 📝

```json
{
  "type": "scrap_tech_workshop:recycler",
  "match": {"tag": "minecraft:wool"},
  "primary_output": {"item": "scrap_tech_workshop:fiber_scrap", "min": 1, "max": 4},
  "byproducts": [
    {"item": "scrap_tech_workshop:wood_scrap", "chance": 0.10}
  ],
  "process_time": 160,
  "weight": 0
}
```

Supported keys (from the serializer):

- `match` → `{ "item": "namespace:item" }` or `{ "tag": "namespace:tag" }`
- `primary_output` → `item`, plus either `count` OR (`min` + `max`), optional `durability_scaling`
- `byproducts` (array) → each has `item`, optional `chance` (0.0–1.0), optional `count` or (`min` +
  `max`)
- `process_time` → in ticks / 20 (JSON uses seconds * 20; code multiplies seconds). In existing
  files it is already in ticks (e.g. 160, 200)
- `weight` → number used for internal tiebreaker (currently simple)

NOT present (and therefore not used): `priority`, `fallback` flags. Folder names do that job.

## Real Examples (from the mod data) 🧾

| Input Group / Item      | Primary Output | Range | Byproduct (chance)                  |
|-------------------------|----------------|-------|-------------------------------------|
| Any Wool (tag)          | Fiber Scrap    | 1–4   | Wood Scrap (10%)                    |
| Iron Ores (tag)         | Iron Scrap     | 2–6   | Fastener Scrap (10%)                |
| Copper Ores (tag)       | Copper Scrap   | 2–6   | Coil Scrap (20%)                    |
| Amethyst Clusters (tag) | Crystal Scrap  | 1     | Luminous Scrap (10%)                |
| Repeater (item)         | Circuit Scrap  | 1–3   | Tech Scrap (35%), Glass Scrap (10%) |
| Cobblestone (fallback)  | Metal Scrap    | 1–3   | Mineral Scrap (15%)                 |

(Exact numbers come from the bundled JSON recipe files.)

## Durability Scaling 🛡️

If a recipe sets `durability_scaling: true` in `primary_output` the amount is reduced if the tool
was heavily damaged (based on remaining durability). Existing bundled recipes currently do not use
it, but the feature is there.

## Safety and Feedback 🦺

- 🛡️ No item loss: unknown input is ejected
- ⏲️ Short cooldown before it will accept the same rejected item again
- 💥 Particles + sound when ejecting
- ⚠️ ERROR state if output is full (take items out)

## Tips 💡

- 🪨 Feed bulk ores early for a steady scrap base
- 🧹 Keep output clean so it does not block progress
- 🗂️ Add your own datapack with `specific/` recipes to override generic ones

Happy scrapping 🔧
