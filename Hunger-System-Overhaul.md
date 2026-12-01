# 🍖 Hunger System Overhaul

RAD3 includes a custom hunger overhaul implemented via **KubeJS**. Rather than treating food as a simple health recovery mechanic, the system ties what you eat - and how well - to meaningful changes in stamina, combat performance, and survivability.

---
## The Four Tiers

Your current tier is determined every few seconds and adjusts your attributes automatically. A message appears in chat whenever you cross a threshold.

### 🔴 ZERO - Starving
Triggered when the hunger bar itself is nearly empty.

- Idle stamina regen is heavily reduced
- Sprinting costs significantly more stamina
- Melee attacks cost more stamina
- Shield heart regeneration is slowed

### 🟡 LOW - Fed
Triggered when the hunger bar is full but saturation is empty or very low. This is the default state for players eating basic vanilla food.

- Minor combat roll recharge improvement
- No stamina bonuses

Eating bread, raw meat, or other low-saturation food keeps you alive but does not make you effective. Cook your food.

### 🟢 MID - Well-Fed
Triggered when saturation reaches a moderate threshold. Achievable with a single quality cooked meal from any of the Delight mods.

- Idle stamina regen improved
- Melee stamina cost reduced
- Max health increased by one bonus heart
- Combat roll recharge improved

### 🟠 HIGH - Peak Nourishment
Triggered when saturation reaches a high threshold. Requires one of the better dishes from the Delight mods or a feast-tier item.

- Idle stamina regen significantly improved
- Sprint *and* melee stamina costs reduced
- Fastest combat roll recharge
- Bonus shield heart (via Shielding Health)

---

## On-Eat Bonuses
<img width="602" height="380" alt="image" src="https://github.com/user-attachments/assets/02fb7a8d-0f59-4a27-8133-915cb0d35d0f" />

Every food registered in the system grants additional bonuses when eaten, beyond what the tier system provides passively.

**Fixed potion effect** - each dish has a thematically matched effect applied immediately on eating. Meat dishes grant Strength, seafood grants Water Breathing or Dolphin's Grace, cave foods grant Night Vision, and so on. Check the item tooltip for the exact effect and duration.

**Random XP** - a small amount of experience is awarded on every registered meal. The amount varies each time.

**Random bonus effect** - dishes marked with ✦ in their tooltip have a chance to roll an additional effect from a weighted pool on eating. Common rolls include Speed, Haste, Jump Boost, and Regeneration. Rare rolls include Haste II, Strength II, and Fire Resistance. The `✦ Inspired!` message in the action bar confirms when a bonus effect triggered.

---
## Mods Involved

The system integrates with the following mods:

| Mod | Role |
|---|---|
| **KubeJS** | Script execution, event hooks, all system logic |
| **Better Paragliders** | Exposes stamina attributes modified by hunger tier |
| **ParCool** | Stamina costs for parkour actions affected by ZERO tier penalties |
| **Combat Roll** | Roll recharge attribute modified at LOW, MID, and HIGH tiers |
| **Shielding Health** | Shield heart value and shield regen rate modified by HIGH and ZERO tiers |
| **Farmer's Delight** | Primary registered food source |
| **Miner's Delight** | Registered food source |
| **Ocean's Delight** | Registered food source |
| **Nether's Delight** | Registered food source |
