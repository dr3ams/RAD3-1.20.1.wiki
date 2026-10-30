Mod: [Enhanced AI](https://www.curseforge.com/minecraft/mc-mods/enhanced-ai) [[wiki](https://www.insane96.eu/projects/mods/enhancedai/?version=1.20.1&module=general)]

# ⚔️ Enhanced AI: Survival Guide & Mechanics Overview

> **Notice to all players:** Standard vanilla mob mechanics do not apply here. Mobs are significantly more intelligent, coordinated, and aggressive. Read this guide carefully to avoid unexpected deaths.

## 🛡️ Core Global Changes & Anti-Cheese

### 1. Extended Vision & Wall Penetration (X-Ray)
- **Sight Range:** Mobs detect targets from **24 to 48 blocks away** (vanilla standard is only 16).
- **X-Ray Detection:** Approximately **50% of mobs spawn with X-ray vision**, allowing them to track you through solid walls within a **12 to 24 block** radius.
- **Pack Alerting:** When a mob spots you, it alerts surrounding allies within a **32-block radius**.
- **Trapdoors & Edges:** Mobs are no longer tricked by open trapdoors and will correctly pathfind to your standing position even if you are crouching over an edge.

### 2. Anti-Cheese Tactics
- **Boats & Minecarts:** Trapping hostile mobs in boats or minecarts will **not** work; mobs actively break free.
- **Mob Jockeys & Riding:** Mobs can mount one another dynamically (e.g., creepers riding spiders or zombies).
- **Mob Throwing & Teleportation:** Larger monsters can pick up smaller allies and throw them directly at you, or even teleport them into melee range.
- **Smart Target Prioritization:** Monsters rarely fight each other when accidentally struck (infighting reduced by 90%) and will focus their attention on players.
- **Explosion Awareness:** Mobs flee from primed Creepers and active TNT.

### 3. Special Equipment & Gadgets
Monsters can spawn carrying utility items:
- **Shields:** Mobs occasionally wield shields to negate incoming attacks.
- **Fishing Rods:** Monsters can hook you from up to **24 blocks away** and reel you directly into melee range.
- **Ender Pearls:** Ranged or melee mobs may carry Ender Pearls to teleport across gaps when you try to escape.
- **Cobweb Launchers:** Certain mobs fire web projectiles (up to 22 blocks away) that deal damage and inflict **Slowness I**.
- **Unarmed Combat Punishments:** Punching or attacking certain mobs without a proper weapon will trigger a counter-bite dealing **3.0 extra damage**.

---

## 👾 Specific Mob Behaviors

### 💥 Creepers
*The classic green hazard is now an active base-breaching specialist.*

- **Wall Piercing Swell (65%):** Creepers can begin igniting even with a wall between you and them.
- **Breaching Tactics (7.5%):** Some creepers detonate intentionally near fortifications to blow open pathways for other mobs to flood in.
- **Launching Creepers (5%):** Can ignite and literally throw themselves through the air directly at you.
- **Walking Fuse (10%):** Can continue moving toward you while swelling up.
- **Pre-1.2 Beta Strafing (35%):** Will circle around you during combat rather than running straight forward.
- **Angry Creepers (3%):** Rare, named creepers with a larger blast radius ($4.0$), a custom sound effect, and an **instant explosion upon death**.
- **Chain Reactions (25%):** Creepers hit by external explosions will ignite instantly like TNT.

---

### 🏹 Skeletons & Pillagers
*Snipers with deadly accuracy and range.*

- **Engagement Range:** Skeletons and Pillagers will target and shoot you from **24 to 32 blocks away**.
- **High Accuracy:** Arrows feature significantly reduced projectile spread, especially on Normal and Hard difficulties.
- **Strafing Mechanics:** 90% of skeletons will strafe unpredictably while drawing their bows.
- **Wither Skeletons:** Carry bows loaded with **Wither arrows** instead of flame arrows.

---

### 🧪 Witches
*Now acting as versatile combat casters and raid support.*

- **Aggressive Potion Lobbing:** Witches throw negative potions with longer range (up to **24 blocks**), faster cooldowns, and a **15% chance to leave lingering clouds**.
  - Negative effects thrown: *Weakness, Slowness, Hunger, Mining Fatigue, Poison, Blindness, and Strong Harming*.
- **Emergency Buffs:**
  - Will drink Swiftness and Regeneration if you are more than 6 blocks away.
  - Will throw **Invisibility** at their feet when dropping below 40% health.
  - Will deploy **Slow Falling** if dropped from heights greater than 8 blocks.
  - Instant **Water Breathing** when submerged and high chance of **Fire Resistance** when ignited.
- **Support Healing:** In raids or allied combat, they actively heal and buff other hostile mobs with Strength, Swiftness, and Regeneration (or Harming to heal Undead).
- **Dark Art (20%):** If you engage a witch within 10 blocks, she has a 20% chance to perform a dark ritual—summoning a villager and striking it with lightning to create more witches.

---

### ⛏️ Zombies & Underground Mining
*Safety behind walls is no longer guaranteed underground.*

- **Miner Mobs (100% below Y=32):**
  - Hostile mobs spawning underground at or below **$Y = 32$** spawn with the **Miner ability** and a stone pickaxe.
  - They will systematically mine through blocks, doors, and fortifications to reach you in all three dimensions.
  - *Tip: Secure your underground bunkers with blast-resistant or obsidian-tier blocks where possible.*
- **Mob Leaders (5%):** Elite leader zombies spawn with **4× Health** and **+15 Armor**. Damaging them triggers massive reinforcements.
- **Climbing & Sprinting:** Mobs have a chance to sprint and can climb ladders to pursue you.
- **Shockwaves:** Mobs dropping from heights of 3 or more blocks emit a shockwave upon landing that damages and knocks up nearby players.

---

### 👁️ Endermen
- **Anti-Cheese Teleportation (20%):** Hiding under 2-block ceilings or standing in shallow water is no longer a safe exploit. If an Enderman cannot hit you, it has a 20% chance to forcefully **teleport you to its location**.

---

### 🕷️ Spiders & Cave Spiders
- **Anti-Stuck Wall Launch:** If a spider gets stuck on a wall for more than 2 seconds, it will detach and launch itself directly at you.
- **Webbing:** Ranged web attacks will slow you down and leave you vulnerable.

---

### 🔥 Nether Mobs (Blazes & Ghasts)
- **Blazes:**
  - Fire bursts of **3 to 8 fireballs** (sometimes firing 2 at once).
  - Significantly reduced charge and recharge times.
- **Ghasts:**
  - Can fire **1 to 3 fireballs** in rapid succession.
  - **Blind-Fire Breaching (30%):** Ghasts have a 30% chance to bombard walls with fireballs even if they lose direct line-of-sight, breaking cover to expose you.

---

### 🟢 Slimes & Magma Cubes
- **Jump Delays:** Slimes jump much more frequently (delay reduced to 5–15 ticks).
- **Spawn Size:** Can spawn up to **Size 5** (larger and stronger than vanilla max).
- **Magma Cubes:** Swim through lava **3× faster**.

---

### 🌊 Drowned
- **Daytime Hostility:** Drowned do not enter passive states during the day; they will actively hunt players.
- **Sun Resistance:** Immune to burning in sunlight for the first **15 seconds (300 ticks)** after emerging.
- **Breaching & Drowning:** Can leap out of the water and pull players under to drain breath meters quickly.

---

### 📦 Shulkers & The Warden
- **Shulkers:**
  - Heavily armored when closed (30 Armor) and peeking (20 Armor).
  - Shulker bullets inflict higher-tier Levitation (Levitation II on Normal, Levitation IV on Hard).
- **The Warden:**
  - Sonic boom range expanded to **20 blocks**.

---

## 🌾 Friendly & Neutral Entities

### 🧑‍🌾 Villagers
- **Reputation Matters:** Villagers will no longer passively tolerate abuse. If your reputation drops below **-100**, villagers will punch back.
- **Alarm Bells:** Panicking villagers alert Iron Golems and guards from up to **40 blocks away**.

### ⛄ Snow Golems
- Snowballs deal **1.0 damage** to targets and apply a **freezing effect**.
- Snowballs heal allied Snow Golems when striking them.

### 🐷 Passive Animals
- Hitting one animal in a herd causes nearby animals within **32 blocks** to panic together.

---

## 💡 Surviving the Early Game

| Danger | Recommended Countermeasure |
| :--- | :--- |
| **Underground Miners** | Avoid setting up early permanent bases below $Y=32$. |
| **Wall Breachers** | Do not linger near thin exterior walls when Creepers are nearby. |
| **X-Ray & Pack Aggro** | Keep your base perimeter well-lit up to 50 blocks out. |
| **Ender Pearl / Rod Mobs** | Always carry a shield and maintain fallback corridors with choke points. |
| **Enderman Teleport** | Engage Endermen in open ground with proper armor rather than relying on 2-block ceilings. |