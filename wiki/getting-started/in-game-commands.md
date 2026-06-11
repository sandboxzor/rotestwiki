# ⌨️ In-Game Commands

A full reference for all at-commands (`@command`) available to players on RO Kaizen. Commands are typed directly in the in-game chat window and work from anywhere unless noted otherwise.

{% hint style="info" %}
All commands start with `@`. Just type them in chat — no Enter key tricks needed.
{% endhint %}

## 🌐 Player Commands

These commands are available to **all players** on the server.

### ℹ️ Server & Info

| Command                 | Description                                                                                                    |
| ----------------------- | -------------------------------------------------------------------------------------------------------------- |
| ⏰ `@servertime`         | Shows the current server time and day/night cycle info.                                                        |
| 📈 `@rates`             | Shows the server's base EXP, job EXP, and drop rate multipliers.                                               |
| 📊 `@exp`               | Displays your current base and job EXP progress toward the next level.                                         |
| ❓ `@help`               | Opens a brief help listing.                                                                                    |
| 📝 `@commands`          | Lists all at-commands available to you.                                                                        |
| 🔄 `@refresh`           | Re-syncs your character position with the server. Use this if you appear stuck or desynced from other players. |
| 📣 `@request <message>` | Sends a message to all online GMs. Use for reports or questions.                                               |

**Examples:**

```
@exp
@servertime
@request Hi, I think I found a bug with the refine NPC.
```

### 🔍 Item & Mob Lookup

| Command                             | Description                                                                |
| ----------------------------------- | -------------------------------------------------------------------------- |
| 📦 `@iteminfo <item name or ID>`    | Shows detailed info about an item: type, weight, description, and price.   |
| 👾 `@mobinfo <monster name or ID>`  | Shows a monster's stats, element, race, drops, and spawn locations.        |
| 🔎 `@idsearch <partial name>`       | Searches for items or monsters by a partial name and returns matching IDs. |
| 🗺️ `@whereis <monster name or ID>` | Lists every map where a monster spawns and the spawn count.                |
| 💧 `@whodrops <item name or ID>`    | Shows which monsters drop a specific item and at what rate.                |

**Examples:**

```
@iteminfo Elunium
@mobinfo Poring
@idsearch elun
@whereis Baphomet
@whodrops Card
```

### 👥 Online Player Search

| Command          | Description                                    |
| ---------------- | ---------------------------------------------- |
| 🧑‍🤝‍🧑 `@who2` | Lists all online players grouped by job class. |
| 🛡️ `@whogm`     | Shows all GMs currently online.                |

**Examples:**

```
@who2
@whogm
```

### ⚔️ Dueling

Challenge another player to a duel anywhere on the map.

| Command                             | Description                                                                                                   |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| ⚔️ `@duel {<count or player name>}` | Creates a duel room. Pass a max participant count or a player name directly: `@duel 2` or `@duel PlayerName`. |
| 📩 `@invite <player name>`          | Invites a specific player to your active duel.                                                                |
| ✅ `@accept`                         | Accepts a duel invitation.                                                                                    |
| ❌ `@reject`                         | Rejects a duel invitation.                                                                                    |

**Examples:**

```
@duel
@duel Rimuru
@invite Rimuru
@accept
@reject
```

{% hint style="info" %}
Duel deaths don't count toward PK/death penalties. It's a safe way to test your build against another player.
{% endhint %}

### 🤝 Trade & Party

| Command         | Description                                                                                                                           |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| 🏪 `@autotrade` | Puts your character into offline vending mode. Your shop stays open after you disconnect until all items sell or the server restarts. |
| 🚫 `@noask`     | Toggles auto-rejection of all incoming trade and invitations. Useful when grinding without interruptions.                             |

**Examples:**

```
@autotrade      ← open your vendor cart first, then type this
@noask          ← toggle off unwanted trade/invite popups
```

{% hint style="warning" %}
Your character stays on the map while in `@autotrade` mode. The slot is freed when all items sell or the server restarts.
{% endhint %}

### 📬 Mail

| Command    | Description                                                         |
| ---------- | ------------------------------------------------------------------- |
| 📬 `@mail` | Opens your in-game mailbox (RoDEX). Same as clicking the mail icon. |

**Example:**

```
@mail
```

### 🛠️ Utility

| Command           | Description                                                                                                           |
| ----------------- | --------------------------------------------------------------------------------------------------------------------- |
| 👔 `@changedress` | Removes all costume-slot items from your character preview. Useful when previewing gear without costume interference. |
| ⏱️ `@jailtime`    | Shows how much jail time you have remaining if you are currently in jail.                                             |

**Examples:**

```
@changedress
@jailtime
```

### 🎭 Custom (RO Kaizen)

These are custom commands unique to RO Kaizen, available to all players.

| Command                          | Description                                                                                                                                          |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| 🛒 `@whobuy <item name or ID>`   | Opens the Search Store showing all players who are **buying** that item in their buy store.                                                          |
| 🏷️ `@whosell <item name or ID>` | Opens the Search Store showing all players who are **selling** that item in a vending shop.                                                          |
| 💀 `@pk`                         | Toggles **Nightmare PK Mode** on your character. In this mode, other players can attack you freely in PK-enabled zones. Can only be toggled in town. |
| 🗑️ `@garbage`                   | Toggles instant floor-item deletion. When active, any item you drop on the ground is immediately removed instead of sitting on the floor.            |
| 👁️ `@seeitems`                  | Toggles whether floor items are visible to you. Turn off to hide item clutter during events or busy maps; turn back on to see loot again.            |
| 📢 `@marketbc`                   | Toggles market listing announcements in chat. Turn off to hide broadcast spam if you're not interested.                                              |
| 📣 `@pvpbc`                      | Toggles PvP kill announcements in chat.                                                                                                              |

**Examples:**

```
@whobuy Elunium
@whosell 985
@pk
@garbage
@seeitems
@marketbc
@pvpbc
```

{% hint style="warning" %}
`@pk` — Nightmare PK mode means players can attack you without restriction in PK maps. Make sure you understand what you're toggling before enabling it.
{% endhint %}

## 💎 VIP Commands

VIP members get everything in the Player tier **plus** these exclusive commands.

{% hint style="info" %}
Become a VIP by donating or purchasing a VIP ticket in the Cash Shop.
{% endhint %}

| Command                      | Description                                                                                                                    |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| 🔢 `@showexp`                | Toggles the EXP gain message that appears after killing monsters.                                                              |
| 💲 `@showzeny`               | Toggles the Zeny gain message that appears when you pick up Zeny.                                                              |
| 📡 `@showrate`               | Toggles the server rate popup that appears when you change maps. Turn it off to stop seeing it every time you warp.            |
| 📊 `@stats`                  | Displays your character's full stat breakdown in the chat window.                                                              |
| 🗣️ `@me <message>`          | Sends a roleplay-style emote in chat. Displays as `*YourName message*` instead of the normal `Name: message` format.           |
| 🤝 `@noks`                   | Toggles Kill Steal Protection. When on, monsters you are actively fighting cannot be tagged by other players.                  |
| 🐱 `@pettalk <message>`      | Makes your Pet say something in chat.                                                                                          |
| 🛒 `@stockall {<item type>}` | Transfers all items from your cart to your inventory. Pass a type number to transfer only that category (see type list below). |
| 🔤 `@font <0-9>`             | Changes your in-game chat font. Type `@font 0` to reset to default.                                                            |
| ⏱️ `@showdelay`              | Toggles the "Cannot use the skill" delay notification. Helpful for knowing exactly when a skill is off cooldown.               |
| 👥 `@who`                    | Lists all currently online players with their names, map, and job class.                                                       |

**`@stockall` item type numbers:**

| Type         | Category      |
| ------------ | ------------- |
| -1 (default) | All items     |
| 0            | Healing items |
| 2            | Usable items  |
| 3            | Etc. items    |
| 4            | Weapons       |
| 5            | Armor         |
| 6            | Cards         |
| 10           | Ammo          |

**Examples:**

```
@showexp
@showzeny
@showrate
@stats
@me waves hello!
@noks
@pettalk Feed me!
@stockall          ← move everything from cart to inventory
@stockall 5        ← move only armor from cart to inventory
@font 3
@font 0            ← reset font
@showdelay
@who
```

## 🤖 Custom System Commands

These commands open the server's custom systems. Available to **all players** unless noted otherwise.

### ⚔️ Auto Battle

Auto Battle lets your character fight, buff, loot, heal, and teleport automatically — great for farming while AFK.

| Command             | Description                                                                                                                                               |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 🤖 `@autobattle`    | Opens the Auto Combat configuration menu. Set your mob targets, attack/buff skills, loot preferences, teleport rules, and HP/SP recovery before starting. |
| 🛑 `@autobattleoff` | Immediately stops Auto Combat.                                                                                                                            |
| 🌙 `@aboffline`     | Toggles **Offline Mode** — Auto Combat continues running after you disconnect.                                                                            |

{% stepper %}
{% step %}
## Go to the map where you want to farm.
{% endstep %}

{% step %}
## Type `@autobattle` to open the menu.
{% endstep %}

{% step %}
## Configure Auto Combat.

* **Auto Combat** — Select which monsters on your current map to attack.
* **Attack Menu** — Choose normal attack, retaliation mode, and attack skills with their levels.
* **Support Buffs** — Pick self-buff skills and buff items to automatically use.
* **Item Loot** — Set loot mode: disable looting, loot everything, or set up custom loot groups (Group 1 and Group 2) with specific item IDs.
* **Teleport & Misc** — Configure teleport-on-low-HP, Fly Wing usage, escape from MVPs, and what happens when Auto Combat ends.
* **Regeneration** — Configure heal skills (Heal, Sanctuary, Potion Pitcher), HP/SP potions with thresholds, and sitting to regenerate.
{% endstep %}

{% step %}
## Go back to **Auto Combat** and choose **\~ Start Combat \~**.
{% endstep %}

{% step %}
## Type `@autobattleoff` to stop at any time.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
Auto Combat is **not allowed** in: PvP maps, GvG maps, Battlegrounds, and certain towns (Prontera, Izlude, Payon). Attempting to start it there will show an error.
{% endhint %}

{% hint style="info" %}
Auto Combat has a daily **time limit** (shown in seconds when you open the menu). The limit resets at midnight server time. VIP players have a higher daily limit.
{% endhint %}

### 💰 Point Balance

Quickly check all your point balances without visiting an NPC.

| Command      | Description                                               |
| ------------ | --------------------------------------------------------- |
| 💰 `@points` | Shows all your current point balances in the chat window. |
| 💰 `@pts`    | Shortcut for `@points` — same result.                     |

**Output includes:**

| Point Type         | Where to Spend             |
| ------------------ | -------------------------- |
| 💙 Donation Points | Button beside the mini-map |
| 💜 Bonus Points    | `@gonpc 30`                |
| 🔴 RMT Points      | `@gonpc 30`                |
| 🟡 Activity Points | `@gonpc 29`                |
| 🗳️ Vote Points    | `@gonpc 31`                |
| 🤝 Referral Points | `@gonpc 40`                |
| ⚔️ PvP Points      | `@gonpc 6`                 |

**Example:**

```
@pts
```

### 🔒 Account Security

Protect your account with a custom numeric PIN that restricts sensitive actions even if someone else logs in.

| Command        | Description                                                |
| -------------- | ---------------------------------------------------------- |
| 🔒 `@security` | Opens the Account Security menu to set or manage your PIN. |

**First-time setup:**

{% stepper %}
{% step %}
## Type `@security`.
{% endstep %}

{% step %}
## Enter a new PIN.

Use 4–8 digits, numbers only.
{% endstep %}

{% step %}
## Confirm the PIN by entering it again.
{% endstep %}

{% step %}
## Your security system is now active.
{% endstep %}
{% endstepper %}

**What Security protects (each toggle individually):**

| 🚫 Restriction                     | Description                           |
| ---------------------------------- | ------------------------------------- |
| Can't Drop Items                   | Prevents accidental drops             |
| Can't receive Trade Requests       | Blocks incoming trade invites         |
| Can't send Trade Request           | Blocks you from initiating trades     |
| Can't open Guild Storage           | Blocks guild storage access           |
| Can't take item from Guild Storage | Blocks withdrawing from guild storage |
| Can't add item to Guild Storage    | Blocks depositing into guild storage  |
| Can't sell items                   | Blocks NPC selling                    |
| Can't use Vending                  | Blocks opening a vendor shop          |
| Can't delete items                 | Blocks all item deletion              |
| Can't buy items                    | Blocks NPC purchasing                 |
| Can't send Guild Invite            | Blocks sending guild invites          |
| Can't receive Guild Invite         | Blocks receiving guild invites        |
| Can't leave the Guild              | Prevents accidental guild departure   |
| Can't send RoDEX Mail              | Blocks sending in-game mail           |

{% hint style="info" %}
Each security option can be toggled on/off individually after entering your PIN. You only need to re-enter your PIN once every 60 seconds while in the menu.
{% endhint %}

{% hint style="warning" %}
**3 wrong PIN attempts within 60 seconds = automatic 3-hour ban.** Don't forget your PIN.
{% endhint %}

### 📍 Reset Character Position

Unstick an offline character on your account by resetting their position to their savepoint.

| Command         | Description                                                                                             |
| --------------- | ------------------------------------------------------------------------------------------------------- |
| 📍 `@resetchar` | Opens a menu listing your other characters. Select one to reset their position to their last savepoint. |

**How to use:**

{% stepper %}
{% step %}
## Type `@resetchar` on any character.
{% endstep %}

{% step %}
## A list of your other characters appears, showing their current map.
{% endstep %}

{% step %}
## Select the character you want to reset.
{% endstep %}

{% step %}
## Confirm — their position is updated to their savepoint map.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
Can only reset **other** characters on your account, not the one you are currently playing.
{% endhint %}

{% hint style="warning" %}
Characters currently in jail cannot be reset.
{% endhint %}

{% hint style="warning" %}
This command has a **1-hour cooldown** per use.
{% endhint %}

### 🪞 Market Clone

Spawn a look-alike NPC of your character with a chatroom so buyers can find your listings even when you are away.

| Command           | Description                                                                                                    |
| ----------------- | -------------------------------------------------------------------------------------------------------------- |
| 🪞 `@marketclone` | Opens the Market Clone setup menu. Configure your chatroom name and a response message, then spawn your clone. |

**How to use:**

{% stepper %}
{% step %}
## Go to **Prontera** or **Payon**.

These are the only allowed maps.
{% endstep %}

{% step %}
## Type `@marketclone`.
{% endstep %}

{% step %}
## Set a **Chatroom Name**.

For example: "Buying Eluniums!"
{% endstep %}

{% step %}
## Optionally set a **Response Message** shown to players who enter your chatroom.
{% endstep %}

{% step %}
## Choose **Spawn Clone** and confirm.
{% endstep %}

{% step %}
## Your character's clone appears at your location with an open chatroom.
{% endstep %}
{% endstepper %}

**Managing your clone:**

* To update the chatroom name while the clone is active, use `@marketclone` → Edit Chatroom Name.
* To remove the clone, use `@marketclone` → Remove Existing Clone.
* The clone is automatically removed when you **log out**.

{% hint style="warning" %}
Market Clone is not allowed in PvP maps, GvG maps, Battlegrounds, or next to other NPCs/players.
{% endhint %}

## ❓ Frequently Asked Questions

<details>

<summary><code>@autotrade</code> closed my shop — what happened?</summary>

Autotrade ends if: you log back in to the same account, all items sell out, or the server restarts. Re-open your cart and use `@autotrade` again.

</details>

<details>

<summary>My <code>@security</code> PIN stopped working after 3 wrong tries — what do I do?</summary>

You will be temporarily banned for 3 hours. Wait it out, then contact a GM via `@request` if you've forgotten your PIN entirely.

</details>

<details>

<summary><code>@resetchar</code> isn't showing my other characters.</summary>

This command only works if you have 2 or more characters on your account. If you only have one, there is nothing to reset.

</details>

<details>

<summary><code>@marketclone</code> says the map isn't allowed — where can I use it?</summary>

Market Clone is currently restricted to **Prontera** and **Payon** only.

</details>

<details>

<summary><code>@autobattle</code> says "Auto Combat is not allowed in this map."</summary>

Auto Combat is disabled in towns (Prontera, Izlude, Payon), PvP, GvG, and Battleground maps. Move to a regular field or dungeon map.

</details>

<details>

<summary>I've run out of Auto Combat time — how do I get more?</summary>

Auto Combat time resets at **midnight server time** each day. VIP players receive a higher daily allowance.

</details>

<details>

<summary>What does <code>@noks</code> actually do?</summary>

Kill Steal Protection tags monsters as "yours" when you start attacking them, preventing other players from receiving credit or loot from those kills. Toggle it on when farming in crowded maps.

</details>
