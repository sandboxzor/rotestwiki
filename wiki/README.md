---
description: >-
  ⚠️ DISCLAIMER: The game is still in beta phase, all information here will be
  constantly updated within the next 2 months. Make sure to visit regularly.
---

# 👋 Welcome to RO Kaizen

New here and want to know what you're getting into? This page covers the core specs of the server — limits, systems, and rules. For rates and custom mechanics, see the dedicated pages linked throughout.

***

## 🖥️ Overview

RO Kaizen is a Revo-Classic server. We mixed classic Pre-Renewal gameplay with select Renewal mechanics to give you the ultimate Ragnarok experience.

All renewal mechanics are active: renewal casting time (fixed + variable), renewal drop level factor, renewal EXP level factor, renewal ASPD formula, and renewal stat calculations.

|                    |                             |
| ------------------ | --------------------------- |
| 📋 Current Episode | 4 - War of Emperium         |
| 📍 Server Location | Singapore + Global Proxy    |
| 🕗 Server Time     | GMT+8                       |
| 💬 Discord         | https://rokaize.com/discord |

***

### Death Penalty

| Penalty                          | Amount                                                     |
| -------------------------------- | ---------------------------------------------------------- |
| 💀 Base EXP lost on death        | 1% of current level's EXP                                  |
| 💼 Job EXP lost on death         | 1% of current level's EXP                                  |
| 💰 Zeny lost on PvP death        | None                                                       |
| 🔧 Equipment durability on death | 30% chance −1 durability, 20% chance −2 per equipped piece |
| 💀 Skull drop on PvP death       | Drops 1 Skull on PvP maps                                  |
| ⏫ Respawn                        | Warped to Save Point with 1 HP                             |

> Penalty is calculated against your **current level's bar**, not your total EXP. Characters at max base or job level do not lose EXP on death.

***

## 🧑‍💻 Character System

### Character Slots

| Account Type         | Slots         |
| -------------------- | ------------- |
| 👤 Standard          | 9 characters  |
| ⭐ VIP                | 15 characters |
| 🖥️ Max game clients | 2 per device  |

### Available Classes

Only the classic class path is available: **Novice → 1st Class → 2nd Class**.

> 2-2 Classes are not yet available, and will be released in future updates.

### Starting Conditions

| Property                  | Value                |
| ------------------------- | -------------------- |
| ⚔️ Starting equipment     | Knife + Cotton Shirt |
| 💰 Starting zeny          | 0                    |
| 📊 Starting status points | 48                   |

### Character Name Rules

* Minimum length: **4 characters**
* Allowed characters: **A–Z, a–z, 0–9, and spaces**
* Identical names with different cases are **not** allowed

### Character Deletion

* Deletion is delayed by **24 hours** after confirming
* Characters in a **party or guild cannot be deleted** until they leave

***

## ⚔️ Stats & Combat

### Level Cap

| Class Type   | Base Level Cap | Job Level Cap |
| ------------ | -------------- | ------------- |
| 🧝 1st Class | 99             | 50            |
| ⚔️ 2nd Class | 99             | 50            |
| 👶 Baby      | 99             | 50            |

### Base Stat Caps

| Class                       | Per-Stat Cap |
| --------------------------- | ------------ |
| 🧝 Novice / 1st / 2nd Class | 99           |
| 👶 Baby                     | 80           |

### Combat Caps

| Cap          | Value     |
| ------------ | --------- |
| 🍃 Max ASPD  | 190       |
| ❤️‍🩹 Max HP | 330,000   |
| 🧿 Max SP    | 1,000,000 |

### Weight & Overweight

| Threshold        | Effect                             | Remarks                                                  |
| ---------------- | ---------------------------------- | -------------------------------------------------------- |
| Above 50% weight | Natural HP/SP regeneration stops   | VIPs still regenerate even if they are 50% overweight.   |
| Above 90% weight | Cannot attack, use skills, or heal | Deluxe VIPs still regen even if they are 90% overweight. |

### Casting

| Setting             | Value                  |
| ------------------- | ---------------------- |
| Cast rate           | 100% (standard)        |
| After-cast delay    | 100% (standard)        |
| Fixed cast time     | 20% of total cast time |
| Variable cast time  | 80% of total cast time |
| Minimum skill delay | 100ms                  |

> Fixed cast time is **not reduced by stats** — only equipment and buffs reduce it. Variable cast time scales with DEX×2 + INT (instacast at 530 total).

***

## 🎒 Inventory, Storage & Cart

| Container            | Capacity           |
| -------------------- | ------------------ |
| 🎒 Inventory         | 100 item slots     |
| 🏦 Storage (non-VIP) | 300 item slots     |
| 🏦 Storage (VIP)     | 600 item slots     |
| 🏰 Guild Storage     | 600 item slots     |
| 🗃️ Max item stack   | 30,000 per item    |
| 🛒 Cart              | 100 item slots     |
| 🛒 Cart weight limit | 8,000 weight units |

***

## 🤝 Party System

| Setting                         | Value                               |
| ------------------------------- | ----------------------------------- |
| Max party members               | 12                                  |
| Level range for EXP/drop share  | ±15 levels                          |
| EXP bonus per additional member | +5% per member (even-share parties) |

> **Example:** A 5-person even-share party receives a +20% EXP bonus on top of the split, so each member ends up with 28% (140% ÷ 5) instead of 20%.

Multiple characters from the same account cannot join the same party.

***

## 🏰 Guild System

| Setting                      | Value      |
| ---------------------------- | ---------- |
| Max guild members            | 50         |
| Max guild level              | 50         |
| Max guild alliances          | 1          |
| Guild EXP tax cap            | 50%        |
| Max castles per guild        | 2          |
| Guild leader change cooldown | 15 minutes |
| Creating a guild costs       | 1 Emperium |

> Guild skills save their cooldowns on relog — you do not lose cooldown progress by logging out.

***

## 💰 Economy & Trading

### Zeny

| Property                | Value                          |
| ----------------------- | ------------------------------ |
| Max zeny (on character) | 2,000,000,000z                 |
| Max bank balance        | 2,147,483,647z (\~2.1 billion) |

### Mail (RODEX)

| Setting                           | Value                |
| --------------------------------- | -------------------- |
| Inbox capacity                    | 30 messages          |
| Max items per mail                | 5                    |
| Max body length                   | 500 characters       |
| Mail return (unclaimed)           | After 15 days        |
| Mail deletion (returned)          | 15 days after return |
| Unread mail notification on login | ✅ Yes                |

> RODEX has a zeny transfer fee and a per-item attachment fee. See [**Customized Features**](/broken/pages/3666a38a7288eea67ce40c6b654a6bf8cf72cae9) for the exact amounts.

***

## 🎮 Game Features

The following optional systems are **enabled** on this server:

| Feature                        | Status                 |
| ------------------------------ | ---------------------- |
| 🏦 Banking system              | ✅ Enabled              |
| 🛒 Buying stores               | ✅ Enabled              |
| 🔍 Store search                | ✅ Enabled              |
| 🏆 Achievement system          | ✅ Enabled              |
| 🎰 Roulette                    | ✅ Enabled              |
| ✨ Refine UI                    | ✅ Enabled              |
| 🔄 Equipment switch            | ✅ Enabled              |
| 🥚 Pet auto-feed               | ✅ Enabled              |
| 📅 Attendance rewards          | ✅ Enabled              |
| 💬 Autotrade (offline vendors) | ✅ Designated maps only |
| ⚔️ PvP                         | ⚠️ Enabled on MVP maps |
| 🛡️ Anti-cheat                 | Gepard Shield 3.0      |

***

## 🚫 What's Not Here

Coming from a high-rate or custom server? Here's what RO Kaizen deliberately does not have:

* **No job changer NPC** — class advancement follows the official quest path
* **No free healer NPC** — bring potions or find a Priest
* **No free buffer NPC** — party up or self-buff
* **No Doram (Summoner)** — only the classic class paths are available

***

## ❓ Frequently Asked Questions

<details>

<summary>Is this Pre-Renewal or Renewal?</summary>

The server is in "Revo-Classic" mode. All renewal systems are active including the fixed/variable cast split, renewal ASPD formula, and level-factor drop/EXP modifiers. These features are enabled to provide a well balanced gameplay. The only features that remained in pre-renewal mode are the mobs and all NPCs.

</details>

<details>

<summary>Can I have multiple accounts?</summary>

Account registration is open. However, multiple characters from the same account cannot be in the same party, and the RMT Marketplace blocks purchases between characters on the same account.

</details>

<details>

<summary>What happens if I die?</summary>

You lose 1% of your current level's base and job EXP, your equipped items take a durability hit, and you respawn at your Save Point with 1 HP. On PvP maps you also drop a Skull. At max base/job level, no EXP is lost. See the Death Penalty table above and the [Server Rates](/broken/pages/6fa9603eba7100f696a9c2c1187b56ee5e46629e) page for the full breakdown.

</details>

<details>

<summary>Does VIP require payment?</summary>

VIP status is tied to the server's donation system. See the server website for current donation packages and VIP duration details.

</details>
