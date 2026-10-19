# ⚔️ Dungeon Raid 
<img width="1005" height="429" alt="image" src="https://github.com/user-attachments/assets/4140414c-436c-42bf-ab35-171243316653" />


The Dungeon Raid System is a KubeJS-driven roguelite layer built on top of the LRS Dynamic Dungeon mod. It tracks player performance inside the dungeon dimension, rewards kills and chest looting with Raid Tokens, and maintains a persistent XP/Rank progression system across all runs. Every run is unique thanks to room events, rival raiders, cursed chests, and chest guardians.

---

## How a Run Works

1. Use a **Dungeon Pass** on the portal to enter the dungeon dimension
2. Kill mobs and open chests — both contribute to a shared **score pool**
3. Score converts to **Raid Tokens** on exit, deposited automatically into your **Raid Vault**
4. XP is earned from kills and chests, advancing your **Rank**
5. Higher rank = harder mobs, better token multiplier, and higher rival raider spawn chance

---

## Scoring & Tokens
<img width="606" height="222" alt="image" src="https://github.com/user-attachments/assets/61307216-6d1a-4658-92cb-1e9c34f17619" />

All kills and chest opens feed a single shared score pool. At the end of a run, score is divided by `scorePerToken` to calculate raw tokens, then multiplied by your rank bonus.

| Action | Score |
|---|---|
| Normal kill | 1 pt |
| Miniboss kill | 2 pts |
| Boss kill | 10 pts |
| Chest opened | 4 pts |

- Token cap: 32 per run regardless of rank multiplier
- Tokens go directly into your **Raid Vault** — not your inventory

---

## XP & Rank
<img width="383" height="79" alt="image" src="https://github.com/user-attachments/assets/8ba3e08b-46ac-4ae8-8b2f-5550014a8777" />


XP is earned from kills (`10 XP`) and chests (`25 XP`). Each rank requires progressively more XP:

So Rank 1 costs 1500 XP, Rank 2 costs another 3000 XP, Rank 3 costs another 4500 XP, and so on.

**Rank effects:**
- **Token bonus:** `+10%` per rank (Rank 3 = ×1.3, Rank 5 = ×1.5)
- **Mob HP scaling:** `+5%` per rank
- **Mob damage scaling:** `+2%` per rank

---

## Dungeon Merchant

The dungeon merchant can be found in treasure rooms. Trades dungeon materials for useful supplies, keys, food, healing items, treasure fragments and other rewards. The Merchant will leave after some time, so you'll need to find more treasure rooms to keep trading.

<img width="1024" height="640" alt="image" src="https://github.com/user-attachments/assets/12001d9a-7575-406f-b92b-3c30e66bc76b" />

---

## Useful items to bring in the dungeon

- Spare armor sets and a shield in case your gear breaks during the run.
- A filled estus flask
- A Quiver with plenty of arrows
- A Backpack, or multiple. A crafting upgrade, smithing, and/or anvil upgrade can help fix up your gear during the run.
- A naga fang dagger, useful If you run into ferrous wroughtnaut.
- Bombs, especially the blue bomb.
- Milk Bucket, Milk Bottles, and/or hot cocoa can be helpful to get rid of certain nasty debuffs applied by the dungeon.

Some items have unique uses inside the dungeon. Be sure to bring these on your next trip!

- Monster Drops, like rotten flesh, bones, and fabric to trade with the Dungeon Merchant
- Spare dungeon passes. These can be traded at the Dungeon Merchant for more rusty keys.
- Rusty Keys can be used to force open red skull doors if you get stuck.
- Liquid Acid. You can't mine blocks in the dungeon, but iron bars can still be destroyed using this item. This can grant access to secret treasures you otherwise couldn't get!

---

## Death

Dying inside the dungeon costs `5%` of your **within-rank XP progress** — the XP you've earned since entering your current rank. You can never lose a rank from dying; your XP is floored at the start of your current rank.


---

## Raid Vault
<img width="621" height="107" alt="image" src="https://github.com/user-attachments/assets/7945c30e-c403-4867-a3bd-7364e83bc78f" />

Tokens are stored in a virtual vault in `persistentData`, not in your inventory.

| Command | Description |
|---|---|
| `/raidvault` | Show current token balance |
| `/raidvault withdraw <amount>` | Move tokens to inventory as physical items |
| `/raidvault deposit` | Deposit held Raid Token items back into vault |

---

## Commands
<img width="381" height="238" alt="image" src="https://github.com/user-attachments/assets/9eea1d27-657e-42c5-992f-02f3481d109f" />

| Command | Description |
|---|---|
| `/raidstats` | Your rank, XP, progress bar, and lifetime stats |
| `/raidvault` | Token vault balance and management |
| `/raidhelp` | Quick overview of the system |

---

## Room Events
<img width="611" height="72" alt="image" src="https://github.com/user-attachments/assets/4e9f50f9-2b3c-40e4-8abd-0dd8694fcf64" />

Once per run, between 1 and 3 minutes after entry, a random room event fires. It lasts 1 minute and is announced in chat and the action bar. Only one event can be active at a time. All effects are cleared on exit.

| Event | Effect |
|---|---|
| ☠ Blood Surge | Nearby mobs gain Strength II |
| ❄ Frozen Dungeon | Player gets Slowness III |
| ⚡ Score Frenzy | Normal kill score is doubled |
| 🔥 Inferno | Player gets Fire Resistance; mobs get Speed II |
| 👁 Cursed Sight | Player gets Blindness |
| 💚 Dungeon's Gift | Player gets Regeneration II |
| ⚡ Haste Surge | Player gets Haste II + Speed II |
| 💀 Darkness Falls | Player gets Darkness |
| ❄ Brittle Mobs | Nearby mobs get Weakness II + Take extra damage |
| ★ Elite Surge | All new mob spawns get +50% HP |
| ☀ Desert Curse | Controls are reversed |
| ⚗ Explosive Enemies | All current mobs explode after 4 seconds |

---

## Chests
<img width="1001" height="474" alt="image" src="https://github.com/user-attachments/assets/60d14689-af9f-4dec-be76-a4a7dfb8f4a1" />

- Every chest has a **10% chance** of being cursed. Opening a cursed chest applies a random debuff for **2 minutes**. The chest is still lootable normally.
- Every chest open has a **20% chance** to spawn a named **👁 Chest Guardian** directly on top of the chest. Guardians are randomly drawn from a pool of vanilla mobs (Zombie, Skeleton, Husk, Stray, Vindicator, Pillager).
<img width="148" height="80" alt="image" src="https://github.com/user-attachments/assets/4ffa4d81-149c-4bc3-a426-596b8fdeb721" />

- Four tiers of lootboxes can be found in chests, each requiring its matching key in the **off-hand** to open. Keys can be bought for Raid Tokens.

---

## Rival Raiders

On entry, a **Pillager** with a random rival name may spawn near the player. Spawn chance scales with rank:

| Rank | Spawn Chance |
|---|---|
| 0 | 5% |
| 3 | 20% |
| 5 | 30% |
| 9 | 50% (cap) |

---

## Special Items

### Consumables (dungeon-only)
<img width="607" height="154" alt="image" src="https://github.com/user-attachments/assets/7ae003e0-695e-4308-bfb5-777b7d27c07d" />

<img width="501" height="215" alt="image" src="https://github.com/user-attachments/assets/0187872f-8122-4f83-a137-a46fc0427384" />

All items can be bought in the shop (FTBQuests). Some items can be found in dungeon chests.

| Item | Effect |
|---|---|
| `Dungeon Recall` | Teleports you back to your dungeon entry coordinates |
| `Ice Shard` | Freezes all monsters and prevents monster healing within 8 blocks (Frozen + Grievous Wounds + Glowing) for 12 seconds |
| `Void Hourglass` | Doubles normal kill score for 45 seconds |
| `Boss Smasher` | Right-click a Boss to instantly kill it (single use) |
| `mini-Boss Smasher` | Right-click a Miniboss to instantly kill it (3 charges) |
| `Guard Summon Scroll` | Summons a Guard Villager that fights for you for 1 minute |
| `Four tiers of lootboxes and keys` | Contain random items, including dungeon-only consumables |


## Configuration

All balance values are centralized in `RAID_CONFIG` at the top of `raid.js`. No logic changes are needed to rebalance the system — edit the values and reload scripts.

| Key | Default | Description |
|---|---|---|
| `xpPerKill` | 10 | XP per mob kill |
| `xpPerChest` | 25 | XP per chest opened |
| `xpRequiredPerRank` | 1500 | Base XP cost per rank tier |
| `xpDeathPenalty` | 0.05 | Fraction of within-rank XP lost on death |
| `killScoreWeight` | 1 | Score per normal kill |
| `minibossScoreWeight` | 2 | Score per miniboss kill |
| `bossScoreWeight` | 10 | Score per boss kill |
| `chestScoreWeight` | 4 | Score per chest opened |
| `scorePerToken` | 10 | Score required for 1 token |
| `maxTokensPerRun` | 32 | Hard cap on tokens per run |
| `rankTokenBonus` | 0.1 | Token multiplier bonus per rank |
| `hpScalePerRank` | 0.05 | Mob HP multiplier per rank |
| `dmgScalePerRank` | 0.02 | Mob damage multiplier per rank |
| `killStreakInterval` | 10 | Kills between streak notifications |
| `slownessChance` | 0.15 | Chance for mob hit to apply Slowness |
| `slownessDuration` | 40 | Slowness duration in ticks |
| `freezeRadius` | 8 | Ice Shard effect radius |
| `freezeDuration` | 240 | Ice Shard effect duration in ticks |
| `scalingSearchRadius` | 128 | Mob spawn scaling search radius |
| `guardDurationTicks` | 1200 | Guard lifespan in ticks (1 min) |
| `guardFollowInterval` | 20 | Guard leash check interval in ticks |
| `guardLeashDistance` | 14 | Max distance before guard teleports |
| `guardAggroRange` | 24 | Range guard targets attackers |
| `killMultiplierDuration` | 900 | Kill Multiplier item duration in ticks |
| `killMultiplierAmount` | 2 | Kill score multiplier |
| `chestGuardianChance` | 0.20 | Chance to spawn a chest guardian |
| `rivalBaseChance` | 0.05 | Rival raider base spawn chance |
| `rivalChancePerRank` | 0.05 | Rival raider chance increase per rank |
| `roomEventMinDelay` | 1200 | Minimum delay before room event fires |
| `roomEventMaxDelay` | 3600 | Maximum delay before room event fires |
| `roomEventDuration` | 1200 | Room event duration in ticks |
| `cursedChestChance` | 0.10 | Chance any chest is cursed |
| `cursedDebuffDuration` | 2400 | Cursed debuff duration in ticks (2 min) |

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

# 💀 Spawner Extraction
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/f0fe9bfd-ccd6-4cf6-ad9a-25bba29ab07d" />

The **Echo Extractor** is a high-tier mystical utility designed to siphon residual temporal energy from resonant blocks (Spawners). It serves as the primary gateway to the **Sealed Tome** loot system, allowing players to exchange world-bound assets for themed rewards.

## **Expertise & Progression**
The device tracks the user's proficiency through Extraction Expertise, which directly influences the success and quality of the ritual.

- Expertise Level: Increases by +1.0 for every successful extraction.

- Extraction Tiers: Every 10 Expertise points unlock a new tier, improving loot quality.

- Backfire Risk: Starts at 30%. As Expertise grows, the risk drops toward a minimum of 5%.

- Backfire Consequence: Failure can summon Temporal Remnants (Vexes) or cause blindness and physical recoil.

- Critical Failure: A permanent 5% instability chance exists regardless of level, which may result in the target block being destroyed and replaced with Obsidian or Basalt.
---
**Themed Discoveries**
Successful extractions yield **Sealed Tomes**. There are over 30 unique themes (e.g., Eldritch, Volcanic, Celestial, Void) that can be discovered.

- Discovery Tracking: Unlocked themes are permanently recorded in the Chronicle of Echoes.

- Loot Scaling: Higher tiers increase the quantity and rarity of items found within the tomes, including a 1% "Jackpot" chance at Tier 50+
---
**Loot Quality Scaling**
Higher Expertise tiers modify the Sealed Tome opening logic:

- Tier 1+: Unlocks Uncommon loot rolls within themed pools.

- Tier 3+: Unlocks Rare loot rolls and triggers the Afterglow particle effect.

- Tier 50+: Grants a 1% Jackpot chance for a Nether Star (Chronal Singularity).

- Quantity Bonus: Item counts scale based on bonusTier / 25, increasing bulk rewards as you approach Grandmaster status.
---
**Permanent Instability**
- Regardless of Expertise level, a Fixed 5% Failure Chance remains.

- 30% of this failure is Critical, resulting in the total destruction of the resonant block (e.g., a Spawner becomes Obsidian).

- This ensures that extraction remains a calculated risk even for experts.

# ♻️ Item Recycling
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/52a9a1dd-4517-4a47-a9a5-cc1c2abc58b2" />

The Matter Recycler is a high-tier utility device designed to deconstruct bulk materials into raw experience and rare residue. Unlike standard machines, the Recycler uses a Granular Simulation engine—calculating the success and failure of every single item in a stack individually.

🛠 How It Works
- Place the stack you wish to recycle in your Offhand.

- Hold the Matter Recycler in your Main Hand and Right-Click.

- The machine will instantly process the entire stack.

- Each item has a 50% chance to yield XP.

- If an item fails its "Stability Roll" (based on your rank), it causes a Machine Jam.

- A single jam in a stack triggers a 10-second safety lockout.

- Recycling _some_ "Valuable" materials provides a chance to trigger a Jackpot.
---
## Mastery Ranks & Progression

By using the **Recycling Journal**, you can track your progress. As you process more items, your efficiency improves and your potential for high-tier rewards increases.

| Rank | Items Required | Jam Rate | Jackpot Rate |
| :--- | :--- | :--- | :--- |
| **Novice** | 0 | 10% | 1.0% |
| **Journeyman** | 1,000 | 9% | 1.2% |
| **Craftsman** | 3,000 | 8% | 1.5% |
| **Expert** | 5,000 | 7% | 2.0% |
| **Specialist** | 10,000 | 6% | 2.5% |
| **Professional** | 15,000 | 5% | 3.0% |
| **Master** | 20,000 | 4.5% | 3.5% |
| **Artisan** | 30,000 | 4% | 4.0% |
| **Elite** | 40,000 | 3.5% | 4.5% |
| **Legend** | 50,000 | 3% | 5.0% |
| **Mythic** | 75,000 | 2% | 5.5% |
| **Grandmaster** | 100,000 | **1%** | **6.0%** |

---
The **Recycling Journal** acts as your career tracker. Right-click with the journal to view:
* **Current Mastery Tier:** Your rank and current statistical bonuses.
* **Statistics:** Total items processed and total XP generated.
* **Progression Bar:** Exactly how many items are remaining until your next rank-up.

# ✉️ Mailbox
# 💡 Interactive Items
# ⭐Crafting Masteries

Masteries are a progression system that lets players specialize in one of three crafting disciplines — **Enchanting**, **Alchemy**, and **Scavenging**. Each mastery has its own knowledge currency, portable tool, trade pool, and three tiers of progression, capped by a prestigious **Ascendant** title.

---

## How It Works

### 1. Unlocking a Mastery

To enter a mastery branch, you first need to obtain and consume the corresponding **unlock item** (a one-time quest task):

| Mastery | Unlock Item | Tool | Currency |
|---|---|---|---|
| 🟢 Enchanting | Portable Experience Dissolver | Experience Dust |
| 🟣 Alchemy | Portable Transmutation Device | Alchemical Dust |
| 🔵 Scavenging | Portable Mini Salvager | Scraps |

Unlocking a mastery also grants you the first unit of its currency and applies a **gamestage** (`enchanter` / `alchemist` / `scavenger`) that gates further recipe access.

---

### 2. Leveling Up

Each mastery has **three tiers**: Novice → Apprentice → Master. To advance a tier, you must complete a level-up gate quest requiring:

- A set amount of **XP levels**
- A set amount of **mastery currency** (consumed)
- Ownership of the mastery's **portable tool** (Novice gate only)

### 3. Trade Quests (Repeatable)

Each tier hub branches into **repeatable side quests** — these are the core gameplay loop. You submit specific items and receive loot in return. All trade quests are infinitely repeatable.

**Enchanting trades** (XP + dust → enchant books):
- Novice: 10 XP + 8 dust → Tier I enchant pool
- Apprentice: 20 XP + 16 dust → Tier II enchant pool
- Master: 30 XP + 32 dust → Tier III enchant pool
- Bonus: Submit Experience Scrolls for bonus XP, trade Spawner Cores for XP, or sacrifice Apotheosis Gems for raw experience

**Alchemy trades** (essences → random/choice loot):
- Monster Essence → monster drop loot tables (three tiers unlocked progressively)
- Earth Essence → ore/resource loot tables
- Higher tiers increase quantity required and quality of output

**Scavenging trades** (junk, scraps, gear → loot):
- Junk items → random resource rolls
- Gear items (via `rad3:recycle-t1` / `t2` tags) → equipment recycling
- Artifacts (via `rad3:artifact` tag) → Artifact Fragments
- Coins → choice loot
- Spawner Core + Scraps → random loot

> **Tip:** For bulk recycling, craft a **Task Screen**, place a Hopper + Chest above it, dump your items in, and link the screen to the recycling quest. It processes automatically.

---

### 4. Ascending

After reaching **Master** tier, you can complete the **Ascendant** quest — a one-time prestigious challenge:

**Requirements (same for all three masteries):**
- 1× Nether Star
- 2,045 XP levels
- 256× mastery currency

Completing it grants a **choice reward** from the Ascendant loot table and permanently marks your character as an Ascendant in that discipline.

---

### 5. Grandmaster (Prestige)

Players who achieve **Ascendant rank in all three masteries** can complete the **Grandmaster** quest — the ultimate prestige milestone.

**Requirements:**
- All three Ascendant quests completed
- 3× Nether Stars
- 5,000 XP levels
- 256× Alchemical Dust + 256× Experience Dust + 256× Scraps

Completing this unlocks the `grandmaster` gamestage, a unique choice reward, and exclusive access to Grandmaster-gated content.

---

## Currency Sources

Each currency can be obtained in three ways:

1. **Processing raw materials** in your mastery's portable tool
2. **Found as loot** in chests throughout the world
3. **Traded from the Goblin Trader**

---
# 🌍 Exploration Overhaul
A comprehensive overhaul to world navigation and exploration mechanics, centered around the new Pathfinder Quest Chapter. Players can now utilize specialized quills and map fragments to locate specific biomes and structures through a tiered exchange system.

🏆 **World Exploration & Trading**

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/538b3208-bbf9-44bf-948b-9192d75a1864" />

The reward system now features specialized items designed to reduce the RNG of blind exploration. These are accessible via the Pathfinder quest chapter through the exchange of Unknown Map Scrolls.

<img width="1959" height="750" alt="image" src="https://github.com/user-attachments/assets/a65abd73-ae82-4c6a-8e53-9165d077f574" />

The integration of map-based progression has been expanded across various NPCs and world generation:

- New Wilds Structure: A dedicated outpost featuring Cartographer and Librarian villagers can now be discovered in the wilderness.

- Cartographer Buffs: Villagers now offer a significantly wider variety of structure and biome maps.

- **Goblin Trader** specialty exchanges.

- Wandering Traders: Now serve as a reliable source for exchanging Map Fragments.

- Market Integration: Dimensional loot crates in the Market quest chapter now have a chance to contain Map Fragments.

- **Map Fragments**: Found as rare loot in the world or purchased from traders. Can be exchanged into *unknown map scroll*.

- **Unknown Map Scrolls**: Obtained by exchanging fragments with Librarians, Cartographers, or Goblin Traders. Can be exchanged into specific *Pathfinders* or *Cartographers* quill in Pathfinder quest chapter

- **Quills**: Unknown Map Scrolls are exchanged in the Pathfinder Quest Chapter for the specific Quill of your choice.
# 💰 Coin Vault
<img width="550" height="350" alt="image" src="https://github.com/user-attachments/assets/e9f90425-89cd-4672-a7c8-acbf4915b8cc" />

# 💍 Roguelite Ring
_(the Ring item is not finished yet)_
## **The Loop**
- If a player dies with **Roguelite Ring** in a Curio slot, the ring is consumed (all equipped copies are destroyed).

- The player's main inventory is cleared.

- The player is teleported to random coordinates (±10,000 blocks) and granted Slow Falling and Resistance to safely restart.

- Based on the player's current **Rank**, they receive one of several randomized Starter Kits (Gear/Food/Backpacks).

## Progression & Ranks
- Points are calculated from unlocked Gamestages. Milestones include Dimensions, Boss Kills, and powerful items acquisition.

- The Ring display all the info in tooltip: Rank & Points, Rebirth Count, Last Death Coordinates, Unlocked Milestone List

> **Note:** You can also use `/rank` in-game to see your current point total and progress bar toward the next tier.
## Ranks
Your Rank determines the quality of the randomized kit you receive upon shattering a **Ring of Rebirth**.

| Rank | Required Points |
| :--- | :--- |
| **Legend** | 730+ |
| **Mythic** | 650 |
| **Guardian** | 560 |
| **Sentinel** | 470 |
| **Hero** | 380 |
| **Champion** | 290 |
| **Elite** | 200 |
| **Veteran** | 110 |
| **Adventurer** | 50 |
| **Novice** | 25 |
| **Survivor** | 5 |
| **Wanderer** | 0 |

---
# 📍 Milestones (gamestages)
Milestones are "Stages" bound to the player. Once unlocked, they contribute to your total point pool (in Roguelite Ring) permanently.

### 🌍 Dimension Discovery
| Name | Stage ID | Points |
| :--- | :--- | :--- |
| **The End of All** | `milestone_end` | 25 |
| **The Forsaken Lands** | `milestone_icaria` | 20 |
| **High Above the Clouds** | `milestone_aether` | 15 |
| **The Forgotten Garden** | `milestone_undergarden` | 15 |
| **The Infinite Labyrinth** | `milestone_dimdungeons` | 15 |
| **The Depths of Hell** | `milestone_nether` | 10 |
| **The Great Hive** | `milestone_bumblezone` | 10 |

### ⚔️ Boss Conquest
| Name | Stage ID | Points |
| :--- | :--- | :--- |
| **Slayer of the Undead** | `milestone_wither` | 10 |
| **Bane of the Fire Lord** | `milestone_ignis` | 20 |
| **Giant Slayer** | `milestone_monstrosity` | 20 |
| **Void Guardian** | `milestone_ender_guardian` | 20 |
| **Mechanical Menace** | `milestone_the_harbinger` | 20 |
| **Abyssal Horror** | `milestone_the_leviathan` | 20 |
| **Sands of Time** | `milestone_ancient_remnant` | 20 |
| **Cursed King** | `milestone_maledictus` | 20 |
| **Sea Witch** | `milestone_scylla` | 20 |
| **Twilight Lich** | `milestone_lich` | 20 |
| **Obsidian Construct** | `milestone_obsidilith` | 20 |
| **Hands of Fate** | `milestone_gauntlet` | 20 |
| **Toxic Bloom** | `milestone_void_blossom` | 20 |
| **The Frozen Maw** | `milestone_frostmaw` | 20 |
| **Master of the Grave** | `milestone_grave_lich` | 20 |
| **Chimaera Hunter** | `milestone_wilden` | 20 |

### 🛠️ Items & Specialized Tasks
| Name | Stage ID | Points |
| :--- | :--- | :--- |
| **Entropy Master** | `milestone_chaos_ingot` | 15 |
| **Alchemical Perfection** | `milestone_miracle_ingot` | 15 |
| **Endless Resolve** | `milestone_eternium_ingot` | 15 |
| **Wings of Liberty** | `milestone_elytra` | 10 |
| **The Deepest Dark** | `milestone_deep` | 5 |

### 📜 Quest Chapter Completions
| Name | Stage ID | Points |
| :--- | :--- | :--- |
| **The Long Road** | `milestone_pathfinder` | 50 |
| **Magic Supremacy** | `milestone_arsnouveau` | 50 |
| **The Great Hunt** | `milestone_bestiary` | 50 |
| **Vanquisher of Malice** | `milestone_hostility` | 50 |
| **The Primal Flame** | `milestone_embers` | 50 |

---

> **Note:** Use `/rank` in-game to see your current point total and progress bar toward the next tier.