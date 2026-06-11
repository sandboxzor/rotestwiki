# 🥊 Auto Battle

Auto Battle lets your character fight on its own - hunting monsters, using skills, restoring HP/SP, looting drops, and even teleporting away from danger - all without you having to click. Set it up once, fine-tune your preferences, then sit back while your character grinds for you.

## 🎟️ Auto Battle Pass

Auto Battle requires an **Auto Battle Pass** to activate. When you use the pass, it grants a rental period that varies by your VIP status:

| 🏅 VIP Tier   | ⏰ Duration per Pass |
| ------------- | ------------------- |
| 🔵 No VIP     | 8 hours             |
| 🟡 VIP        | 16 hours            |
| 💎 Deluxe VIP | 24 hours            |

{% hint style="info" %}
The pass is a **rental item** - once used, it ticks down in real time. The timer only counts while you are actively using Auto Battle, not while you are offline.
{% endhint %}

The pass is **account-bound** and cannot be traded, dropped, or stored.

{% hint style="info" %}
Auto Battle Passes are available in the **Vote Rewards Store**. Vote for the server to earn Vote Points, then spend them on passes.
{% endhint %}

## 📋 Commands

| 💬 Command       | Description                                    |
| ---------------- | ---------------------------------------------- |
| `@autobattle`    | Open the Auto Battle configuration menu        |
| `@autobattleoff` | Stop Auto Battle immediately                   |
| `@aboffline`     | Go offline while Auto Battle continues running |

## 🚀 Getting Started

{% stepper %}
{% step %}
## Equip your character and make sure you have potions, fly wings, or any consumables you want Auto Battle to use.
{% endstep %}

{% step %}
## Travel to the map where you want to hunt.
{% endstep %}

{% step %}
## Type `@autobattle` to open the configuration menu.
{% endstep %}

{% step %}
## Go to **Auto Battle** → select the monsters you want to target → choose **\~ Start Battle \~**.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
If you start with no monsters selected, Auto Battle will attack **any monster** in range. Select specific monsters if you only want to hunt certain targets.
{% endhint %}

## 📉 EXP & Drop Penalty

Auto Battle applies a penalty to your EXP and drop rates while active. The penalty is smaller for VIP players:

| 🏅 VIP Tier   | 📊 EXP Rate | 📦 Drop Rate |
| ------------- | ----------- | ------------ |
| 🔵 No VIP     | -50%        | -50%         |
| 🟡 VIP        | -40%        | -40%         |
| 💎 Deluxe VIP | -30%        | -30%         |

## 🔧 Equipment Durability Wear

While Auto Battle is running, your **equipped gear slowly loses durability** over time — even when you are in Offline Mode. Every **2.5 minutes**, all equipped items lose **1 durability point**.

| ⏰ Session Length | 🔩 Durability Lost per Item     |
| ---------------- | ------------------------------- |
| 1 hour           | \~24 points                     |
| 2 hours          | \~48 points                     |
| 4 hours          | \~96 points                     |
| \~4 hr 10 min    | **100 points — fully depleted** |

{% hint style="warning" %}
When an item reaches 0 durability, its stat bonuses — **including card effects** — are fully disabled until repaired. Gear depletes roughly every **4 hours** of continuous Auto Battle — plan your repair trips accordingly.
{% endhint %}

Visit **Hephaestus** in Prontera (150, 180) to repair. Repairs cost **3 Zeny per durability point**. Restoring all 10 equipment slots from zero costs **3,000 Zeny**. See the [Durability Repair](/broken/pages/7c87d5262272c226f1fb67386a192c6a0cfbe41d) page for full details.

## 🚫 Where Auto Battle Cannot Be Used

Auto Battle is **disabled** on the following map types and specific maps:

| 🗺️ Map Type / Name                       | Reason                  |
| ----------------------------------------- | ----------------------- |
| 🏙️ Towns (Prontera, Izlude, Payon, etc.) | Safe zones              |
| ⚔️ PvP Maps                               | Player vs. Player zones |
| 🏰 GvG Maps                               | Guild vs. Guild zones   |

## ⚙️ Configuration Menu

Type `@autobattle` to open the six-section configuration menu. All settings are saved automatically and will still be there the next time you log in.

### 1. ⚔️ Auto Combat - Monster Targets

Choose which monsters on your current map to attack. You can enable multiple monsters at once.

* Toggle individual monsters on or off from the list.
* Use **Clear Selected** to remove all targets at once.
* Press **\~ Start Combat \~** when you're ready to begin.

{% hint style="info" %}
If you move to a different map, re-open the menu and re-select your targets - the list refreshes to show monsters on your new map.
{% endhint %}

### 2. 🗡️ Attack Menu

Control how your character attacks:

| Option                      | Description                                                        |
| --------------------------- | ------------------------------------------------------------------ |
| **Normal Attack**           | Toggle auto-attacking with basic hits                              |
| **Retaliate When Attacked** | Automatically fight back when hit                                  |
| **Attack Skills**           | Select offensive skills to use during combat (set the skill level) |

All your unlocked offensive skills are available to choose from.

### 3. ✨ Support Buffs

Keep your character buffed automatically during combat.

**Skill Buffs** - Choose from your available buff skills and set the level to cast.

**Item Buffs** - Enable consumable buff items that will be used automatically. Available items include:

| 💊 Item              | Effect                    |
| -------------------- | ------------------------- |
| Concentration Potion | ASPD boost (30 min)       |
| Awakening Potion     | ASPD boost (30 min)       |
| Berserk Potion       | ASPD boost (30 min)       |
| LV10 Blessing Scroll | Blessing Lv10 (4 min)     |
| LV10 Agility Scroll  | Increase AGI Lv10 (4 min) |

{% hint style="warning" %}
Items are only used if they are in your inventory. Make sure to stock up before enabling them.
{% endhint %}

### 4. 📦 Item Loot

Set how Auto Battle handles loot that drops from monsters.

| Option                | Description                                                 |
| --------------------- | ----------------------------------------------------------- |
| **Disable Looting**   | Ignore all drops - your character will not pick up anything |
| **Loot Everything**   | Pick up every item that drops                               |
| **Loot Group 1 Only** | Pick up only items you've added to your custom Group 1 list |
| **Loot Group 2 Only** | Pick up only items you've added to your custom Group 2 list |

**Custom Loot Groups** - Groups 1 and 2 let you build a personal whitelist:

1. Select **Loot Group 1** or **Loot Group 2** from the menu.
2. Choose **Add Item** and enter the item's ID number.
3. The item is saved to your list permanently.
4. Select any item in the list to remove it.

{% hint style="info" %}
Use loot groups if you only want specific cards, rare drops, or crafting materials - and don't want your inventory clogged with common drops.
{% endhint %}

### 5. 🌀 Teleport & Misc

Configure escape and survival behavior.

| Option                              | Description                                                                            |
| ----------------------------------- | -------------------------------------------------------------------------------------- |
| **Use Teleport Skill**              | Automatically cast Teleport when needed                                                |
| **Use Fly Wing**                    | Use Fly Wings from your inventory to escape                                            |
| **Teleport from MVP**               | Immediately teleport away when an MVP monster is nearby                                |
| **Emergency Teleport HP Threshold** | Teleport when your HP drops below X% (set 3–90%)                                       |
| **Teleport No-Mob Delay**           | Teleport after X seconds if no monsters are found (set 1–120s)                         |
| **Revive On Death**                 | Automatically revive using a Token of Siegfried when killed                            |
| **When AB Ends**                    | Choose what happens when your pass expires: do nothing, warp to save point, or log out |
| **Reset All Config**                | Wipe all your Auto Battle settings back to defaults                                    |

{% hint style="warning" %}
**Revive On Death** only works if you have a **Token of Siegfried** in your inventory. Auto-revive also only triggers if you are surrounded by 3 or more monsters - it will not trigger in low-traffic areas.
{% endhint %}

{% hint style="info" %}
Setting an **end condition** of "Warp to Save Point" or "Log Out" is recommended so your character doesn't sit idle when your pass runs out.
{% endhint %}

### 6. 💊 Regeneration

Configure how your character heals during combat.

**Heal Skills** - Enable Heal, Potion Pitcher, or Health Conversion (if you have them). Set the skill level and the minimum HP/SP percentage to trigger the skill.

**HP Potions** - Select from a list of HP potions and set the HP threshold that triggers each one.

**SP Potions** - Same as HP potions, but for SP recovery.

**Sit to Regen HP** - Set an HP percentage (5–75%). Your character will sit down to regenerate HP naturally when it falls below this threshold.

**Sit to Regen SP** - Same as above for SP. Set to 0 to disable.

{% hint style="info" %}
Sitting regenerates HP and SP faster than standing. Use this if you want a passive, low-item-consumption setup.
{% endhint %}

## 📡 Offline Mode

Type `@aboffline` while Auto Battle is running to disconnect your client while your character stays on the map and continues fighting.

* Your character fights, loots, and heals exactly as configured.
* You can reconnect at any time and pick up where you left off.
* Offline mode ends if your character dies and cannot revive, or when the Auto Battle Pass expires.

{% hint style="warning" %}
Offline mode is only available while Auto Battle is **already active**. You cannot go offline if your character is dead or has no pass.
{% endhint %}

## ❓ Frequently Asked Questions

<details>

<summary>Do I need a pass every single time I use Auto Battle?</summary>

No - one pass gives you a block of time (8–24 hours depending on VIP). The timer only counts while Auto Battle is actually running.

</details>

<details>

<summary>My pass ran out mid-session. What happens?</summary>

Auto Battle stops automatically. If you set an end condition (warp or logout) in Teleport & Misc, that action triggers. Otherwise your character just stands idle.

</details>

<details>

<summary>Can I use Auto Battle to farm bosses or MVPs?</summary>

The **Teleport from MVP** option is designed to flee MVPs, not hunt them. Auto Battle targets normal field monsters only. It is not designed or intended for MVP hunting.

</details>

<details>

<summary>I changed maps - do I need to reconfigure my monster list?</summary>

Yes. The monster target list is map-specific. When you switch maps, re-open `@autobattle` → **Auto Combat** to select monsters available on the new map.

</details>

<details>

<summary>My character isn't looting items I selected in a group.</summary>

Make sure you have the correct group enabled (Group 1 or Group 2) in the loot mode. Adding items to the list does not automatically activate that group - you need to enable the group mode separately.

</details>

<details>

<summary>Can other players see that I'm in offline/Auto Battle mode?</summary>

Your character appears on the map normally. There is no visible indicator to other players that you are using Auto Battle.

</details>

<details>

<summary>Will Auto Battle use items in my cart?</summary>

No. Auto Battle only accesses items in your main inventory.

</details>

<details>

<summary>My pass says I have 0 seconds remaining, but I haven't used it long.</summary>

The pass duration is based on real time, not just active playtime. Make sure you are using `@autobattleoff` when you're done, or set an end condition so the system stops correctly when you're finished.

</details>
