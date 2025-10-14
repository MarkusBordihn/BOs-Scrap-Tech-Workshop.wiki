# Scrap Piles 🗃️🔄

Small low profile piles of junk you can find, place, merge 🔄 and harvest for random scrap.
They are quick to grab early and scale with tools (Fortune / Silk Touch) if enabled. 🏆

## Variants 🧩

Implemented variants (from the enum):

- 🌀 Mixed
- 🪙 Metal
- 🤖 Tech

The block remembers its variant in the `variant` state. Only piles of the same variant can merge.

## Size Levels 📏

A pile has a size from 1 to 4 (block state `size`).

- Each collection reduces size by 1 ➖
- Size 1 removed after collection ❌
- Visual shape expands slightly with higher size (flatter than a full block)

You can build bigger piles by placing the same variant next to another and using merge (see below)
or by partial merges the code handles automatically.

## Getting Scrap 💎

Two main ways:

1. 🖱️ Right‑click (normal click) on the pile → collect 1 portion, size decreases
2. 🚶 Walk over it (auto pickup must be enabled) → auto collect, with cooldown

When collected:

- 🎲 Random scrap chosen based on variant (loot table logic)
- 💥 Small particle burst + pickup sound
- 📦 If inventory full the item drops on the ground

## Auto Pickup 🤏

If enabled in config the pile tries to give you items when you step on it.
A per‑player cooldown prevents constant spam unless delay is set to 0.

## Auto Merge 🔄

If enabled you can Shift + Right‑click to try merging with horizontal neighbors of the same variant:

- If combined size ≤ 4 they fuse 🔗
- If combined size > 4 overflow remains as a smaller pile next door
  Merging can also trigger on block tick shortly after placement.

## Decay ⏳

Optional aging (config):

- Random tick may shrink the pile by 1
- Size 1 piles disappear completely 💨
  Adds gentle world cleanup over time

## Tool Enchant Interactions 🪄

- 🪄 Silk Touch (if allowed) → drops the pile block itself (preserves size? Block code returns a
  single item; size is not serialized, so you get one pile item)
- 🍀 Fortune (if allowed) → extra copies of generated scrap with a small per‑level chance (about 33%
  roll per level per scrap piece)

## Waterlogging 💧

Piles can be waterlogged. They keep acting the same while inside shallow water.

## Sounds & Effects 🔊

- 🔈 Pickup: standard item pickup + sometimes XP style sound when fully removed
- 💥 Particles: custom scrap dust when harvesting

## Spawning (World Generation Logic) 🌍

There is a controlled spawner system:

- ⏱️ Periodic tick tries random positions near players
- 🧮 Chunk cap: limits how many scrap piles can exist per chunk
- 🔄 Attempts per tick & interval define performance cost
- 🎲 Variant selection balances between Mixed / Metal / Tech based on dimension & random logic

If spawn is disabled or no players are around, nothing spawns.

## Config Features (friendly summary) ⚙️

(Names taken from code; wording simplified)

- 🌱 spawnEnabled / spawnIntervalTicks / spawnAttemptsPerTick / spawnChunkCap → world spawning
  control
- 🤏 autoPickupEnabled / autoPickupDelayTicks → step collection
- 🔄 autoMergeEnabled → merge behavior
- ⏳ decayEnabled / decayChance → natural shrink and removal
- 🪄 silkTouchEnabled → allow Silk Touch block pickup
- 🍀 fortuneEnabled → enable extra scrap with Fortune

## Strategy Tips 🧠

- 🏃 Grab piles early for a balanced mix of scrap types
- 🍀 Use Fortune pick late game for better returns
- 🔄 Merge small piles first, then harvest bigger size for efficiency (less walking)
- 💨 Let low value piles decay if you do not need that scrap type

## Troubleshooting 🛠️

Problem: Nothing drops → Inventory full? Check output on ground.
Problem: Not merging → Variants must match and auto merge must be enabled (or use Shift +
Right‑click).
Problem: Slow spawning → Increase attempts or lower chunk cap in config.

Keep an eye out for little clusters – they add up fast 🌱
