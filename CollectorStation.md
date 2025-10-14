# Collector Station 🏭🤖

The Collector Station is your automated hub for gathering and storing scrap and items from the world
around it.
Designed for tinkerers and automation fans, it can be upgraded, powered by batteries 🔋, and works
seamlessly with robots 🤖 for hands-free collection.

## Features ✨

- **Automated Collection Cycle:** 🔄
    - The Collector Station regularly scans its area for loose items and scrap, pulling them into
      its storage slots 📦.
    - The cycle includes: scanning, collecting, storing, and idling until the next scan. Upgrades
      can speed up this cycle ⚡.
- **Storage & Power:** 📦🔋
    - Multiple storage slots for collected items.
    - Battery slot (energy cell required for operation).
- **Upgrades:** 🛠️
    - Upgrade slots for speed, efficiency, and more.
- **Robot Integration:** 🤖
    - Works with Collector Station Robots for mobile or static collection.
    - Robots are rendered only on the client side for best performance, so you can have many robots
      without server lag.

## Process Cycle 🔄

The Collector Station operates in a repeating cycle, with each state visible via block animations
and sounds:

1. **No Power** 🔋❌: The station is out of energy or missing a battery. Insert a charged energy cell
   to continue.
2. **Charging** ⚡: The station draws power from its battery, preparing for the next collection run.
   If storage is full, it waits until space is available.
3. **Collecting** 📦: The station (and its robot, if present) gathers items and scrap from the area.
   Upgrades can speed up this phase.
4. **Returning** 🤖: The robot returns to the station, simulating the journey back with loot.
5. **Processing** 🛠️: The station sorts and stores the collected items, adding them to its inventory
   one by one with satisfying sound effects.
6. The cycle repeats, or pauses if storage is full or power runs out.

Each state is accompanied by unique sounds and visual cues, making it easy to see what your
Collector Station is doing at a glance.

## How to Use 🛠️

1. Place the Collector Station in your world.
2. Insert a battery (energy cell) 🔋 into the battery slot to power it up.
3. (Optional) Add upgrades 🛠️ to the upgrade slots for faster or more efficient collection.
4. Watch as items and scrap are automatically gathered into the storage slots 📦.
5. Deploy robots 🤖 to expand the collection range or automate remote pickup—robots will visually
   appear only for you, keeping multiplayer performance smooth.

## Robots 🤖

- **Collector Station Robot:**
    - A mobile helper that roams the area, picks up items, and delivers them to the Collector
      Station 🏭.
- **Collector Station Robot (Static):**
    - A stationary version, perfect for display, decoration, or special setups.

## Tips & Tricks 💡

- 🗃️ Combine with hoppers, chests, and other automation blocks for advanced setups.
- 🛠️ Use upgrades to increase efficiency and speed.
- 🤖 Robots are client-side only: you can fill your world with helpers without worrying about server
  lag!
