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
