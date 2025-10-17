# Energy System

## Quick Start

Scrap Tech Workshop uses **batteries** to power devices. Think of it like your phone or laptop
battery!

- **Energy Cell:** Small battery for tools (like a phone battery)
- **Energy Cell Block:** Medium battery for machines (like a laptop battery)
- **Power Cell Bank:** Large battery for industrial equipment (like a car battery)

## Battery Types

### Energy Cell (Small Battery)

Perfect for portable tools like the Scrap Multitool.

- **Capacity:** 5000 mAh
- **Power:** 18.5 Wh (enough for ~100 tool uses)
- **Use:** Handheld tools, portable devices

💡 **Think of it as:** A smartphone battery

### Energy Cell Block (Medium Battery)

Used in small machines like the Collector Station and Recycler.

- **Made from:** 6 Energy Cells combined
- **Capacity:** 10000 mAh (twice a single cell!)
- **Power:** 111 Wh (enough for ~200 machine operations)
- **Use:** Stationary machines, workshops

💡 **Think of it as:** A laptop battery or power tool battery pack

### Power Cell Bank (Large Battery)

For heavy-duty industrial machines.

- **Made from:** 4 Energy Cell Blocks combined
- **Capacity:** 10000 mAh
- **Power:** 444 Wh (enough for ~800 operations)
- **Use:** Large factories, solar storage, continuous operation

💡 **Think of it as:** An electric car battery

## How Does It Work?

### Charging Your Devices

1. **Craft or find** an Energy Cell
2. **Place it** in your device's battery slot
3. **Watch the energy bar** fill up automatically
4. **Replace** when empty (you'll get an empty cell back)

### Energy Flow

```
Energy Cell → Device's Internal Storage → Powers Operations
```

Your device stores some energy internally (like a buffer), so it keeps working even if you remove
the battery for a moment.

## Understanding the Numbers

### Capacity (mAh)

**mAh = milliampere-hours**

- Higher number = Battery lasts longer
- 5000 mAh = can provide 5000 mA for 1 hour
- Or 500 mA for 10 hours
- Or 50 mA for 100 hours

**Simple rule:** Bigger number = more battery life!

### Power (Wh)

**Wh = Watt-hours** (total energy stored)

- Energy Cell: 18.5 Wh = small
- Energy Cell Block: 111 Wh = medium
- Power Cell Bank: 444 Wh = large

**Simple rule:** Higher Wh = device runs longer before needing a battery swap!

## Device Power Usage

| Device              | Battery Type      | How Long It Lasts |
|---------------------|-------------------|-------------------|
| Scrap Multitool     | Energy Cell       | ~100 uses         |
| Collector Station   | Energy Cell Block | ~200 cycles       |
| Recycler            | Energy Cell Block | ~100 operations   |
| Industrial Machines | Power Cell Bank   | ~800 operations   |

## Crafting Batteries

### Energy Cell

Found in loot or crafted from scrap materials (recipe varies by world).

### Energy Cell Block

```
[Cell] [Cell] [Cell]
[Wire] [BMS]  [Wire]
[Cell] [Cell] [Cell]
```

Combine 6 Energy Cells + Copper Wire + BMS (Battery Management System)

### Power Cell Bank

```
[Block] [Block]
[Wire]  [Wire]
[Block] [Block]
```

Combine 4 Energy Cell Blocks + Advanced Wiring

## Tips & Tricks

### Battery Management

- ✅ **Always carry spare batteries** - swap them quickly!
- ✅ **Upgrade to blocks** - they last longer than single cells
- ✅ **Recharge stations** - coming soon for automatic recharging
- ✅ **Check the energy bar** - green = full, red = almost empty

### Efficiency

- 🔋 **Bigger battery ≠ slower** - all batteries charge at the same speed
- 🔋 **Internal storage helps** - your device keeps working while you swap batteries
- 🔋 **Empty cells are reusable** - just recharge them (feature coming soon!)

## Compatibility with Other Mods

The Scrap Tech energy system can work with other popular tech mods:

- **Forge Energy (FE/RF):** Compatible via converters
- **IndustrialCraft² (EU):** Use IC2 adapters
- **Mekanism (Joules):** Universal cables work
- **Immersive Engineering:** Direct 12V/48V connection

### Conversion Reference

If you're using other mods, here's how our batteries compare:

| Our Battery | Forge Energy (FE) | IndustrialCraft² (EU) | Mekanism (J) |
|-------------|-------------------|-----------------------|--------------|
| Energy Cell | 18,500 FE         | 4,625 EU              | 66,600 J     |
| Cell Block  | 111,000 FE        | 27,750 EU             | 399,600 J    |
| Power Bank  | 444,000 FE        | 111,000 EU            | 1,598,400 J  |

## Technical Details (For Advanced Users)

<details>
<summary>Click to expand technical specifications</summary>

### Battery Cell Configurations

- **1S1P:** 1 cell (3.7V, 5000 mAh)
- **3S2P:** 6 cells - 3 in series × 2 in parallel (11.1V, 10000 mAh)
- **4S:** 4 blocks in series (44.4V, 10000 mAh)

### Voltage Details

- **Energy Cell:** 3.7V (standard Li-Ion)
- **Energy Cell Block:** 11.1V (≈12V nominal)
- **Power Cell Bank:** 44.4V (≈48V nominal)

### Transfer Rates

- **Energy Cell:** 50 mA = 185 mW
- **Energy Cell Block:** 200 mA = 2.22 W
- **Power Cell Bank:** 500 mA = 22.2 W

### Energy Formulas

```
Power (W) = (mA × V) / 1000
Energy (Wh) = (mAh × V) / 1000
FE = mAh × Voltage
EU = (mAh × Voltage) / 4
J = mAh × Voltage × 3.6
```

### Real-World Parallels

- **3.7V (Energy Cell):** Smartphone batteries, power tools, flashlights
- **12V (Cell Block):** Car batteries, RV systems, boat electronics
- **48V (Power Bank):** E-bikes, golf carts, telecom, solar installations

### Why These Configurations?

**3S2P (Energy Cell Block):**

- 3 cells in series = 3 × 3.7V = 11.1V (voltage boost)
- 2 strings in parallel = 2 × 5000 mAh = 10000 mAh (capacity boost)
- Result: 6 cells total with both higher voltage AND capacity

**4S (Power Cell Bank):**

- 4 blocks in series = 4 × 11.1V = 44.4V (high voltage)
- Same capacity (10000 mAh) but much higher power delivery
- Result: Industrial-grade power for heavy machinery

</details>
