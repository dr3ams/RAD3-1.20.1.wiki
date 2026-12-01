# ⭐ Crafting Masteries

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
