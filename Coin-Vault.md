# 💰 Coin Vault
<img width="1261" height="700" alt="image" src="https://github.com/user-attachments/assets/f6ec2564-c356-4363-8bcf-3c68cbd05bbd" />


A native, lag-free coin banking module built into **RAD Companion** for **Minecraft 1.20.1 (Forge)**. Keep your inventory clean and your currency safe across every dimension with a custom animated vault interface—no chest-GUI conflicts or item desyncs.

### ✨ Key Features

* **Custom Vault GUI:** Gold-trimmed interface grouping all 14 currencies into **Standard**, **Dimensional**, and **Activity** tiers, complete with live **Total Net Worth** calculation, a Totem-style chest opening animation, ambient border particles, and an **in-GUI status banner** for instant transaction feedback.
* **Quick Banking Controls:** Withdraw `1` (Left-Click), `16` (Right-Click), or `64` (Shift + Left-Click) directly from any coin slot, deposit a single coin type with Shift + Right-Click, or sweep everything at once with **Deposit All** and **Withdraw All**.
* **Loss-Proof Safety Checks:** Calculates exact free inventory slots before withdrawing and enforces a configurable withdrawal cap (default `500` coins) so currency never spills onto the ground.
* **Instant Access Anywhere:** Open the vault via the **FTB Library sidebar button** (right next to the Quest Book), by right-clicking your **Magic Key**, or with `/vault`.
* **Persistent Storage:** Balances persist safely across deaths and End portal returns, with automatic one-time migration for legacy Raid Vault tokens.

### 🛠️ Commands & Configuration

| Command | Description |
| :--- | :--- |
| `/vault` *(or `/rad vault`)* | Opens the Cloud Vault GUI |
| `/vault balance` | Prints your current coin balances and net worth in chat |
| `/vault deposit [all]` | Deposits the held coin or all valid coins in your inventory |
| `/vault withdraw <coin> <amount> \| all` | Safely withdraws specific coins or your full balance (up to the cap) |

Coin lists, colors, net worth values, trigger item, and withdrawal limits are fully configurable in `config/rad_companion/vault.toml` (and the module can be toggled in `config/rad_companion/modules.toml`).
