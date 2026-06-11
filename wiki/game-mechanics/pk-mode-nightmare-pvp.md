# ⚔️ PK Mode (Nightmare PvP)

Certain end-game maps on RO Kaizen are **Nightmare PK zones** — maps where players can freely attack each other and, if killed, risk losing equipped gear. By default, every player entering these maps is in **PK Mode ON**, meaning you are a valid target and can attack others. Use the `@pk` command in a town to toggle into **Safe Mode** and opt out of player combat — but be aware there's a trade-off.

## 🗺️ Which Maps Are PK Zones?

All major MVP-level dungeons and fields are Nightmare PK zones. If you're heading into any of these areas, expect other players to be hostile:

| Map ID           | Map Name              |
| ---------------- | --------------------- |
| ⚔️ `gl_cas02`    | Glast Heim St. Abbey  |
| ⚔️ `gl_chyard`   | Glast Heim Churchyard |
| 🏛️ `moc_pryd04` | Morroc Pyramid B4     |
| 🏛️ `moc_pryd06` | Morroc Pyramid B6     |
| 🏛️ `moc_fild17` | Morroc Field 17       |
| 🏛️ `moc_fild22` | Morroc Field 22       |
| 🌿 `pay_dun04`   | Payon Cave 4          |
| 🌿 `pay_fild11`  | Payon Field 11        |
| 👾 `gef_dun01`   | Geffen Dungeon 1      |
| 👾 `gef_dun02`   | Geffen Dungeon 2      |
| 👾 `gef_fild02`  | Geffen Field 2        |
| 👾 `gef_fild10`  | Geffen Field 10       |
| 👾 `gef_fild14`  | Geffen Field 14       |
| 🌊 `beach_dun`   | Kokomo Beach Dungeon  |
| 🕍 `in_sphinx5`  | Inside Sphinx 5       |
| 🐢 `tur_dun04`   | Turtle Dungeon 4      |
| 🏯 `ama_dun03`   | Amatsu Dungeon 3      |
| 🎅 `xmas_fild01` | Lutie Field           |
| 🎅 `xmas_dun02`  | Toy Factory 2         |
| 🌲 `prt_maze03`  | Labyrinth Forest 3    |
| 🚰 `prt_sewb4`   | Prontera Culvert B4   |
| 🌿 `anthell02`   | Ant Hell 2            |
| ⛰️ `mjolnir_04`  | Mt. Mjolnir 4         |

## 💀 Nightmare Drop — The Real Risk

When you are **killed by another player** on a Nightmare PK map, there is a chance to drop one of your currently equipped items. The item is chosen at random from your equipped gear and falls to the ground for anyone to pick up.

The base drop chance is 15%, but VIP players have a lower risk:

| Player Type   | Equipped Item Drop Chance |
| ------------- | ------------------------- |
| 👤 Regular    | 15%                       |
| 💎 VIP        | 10%                       |
| 🏆 Deluxe VIP | 5%                        |

> ⚠️ **This means you can permanently lose a weapon, armor, accessory, or any other equipped item** to a player who kills you. Always be prepared before entering these zones.

## 🛡️ PK Mode Toggle — `@pk`

The `@pk` command lets you choose whether to participate in player combat on these maps.

| Mode                       | Status                 | Who can attack you? | Nightmare Drop risk?                   |
| -------------------------- | ---------------------- | ------------------- | -------------------------------------- |
| ⚔️ **PK ON** (default)     | No icon                | Other PK-ON players | ✅ Yes — 5–15% on death (varies by VIP) |
| 🛡️ **PK OFF** (safe mode) | Casting circle visible | Nobody              | 🚫 No                                  |

### How to toggle

1. Go to any **town** (you cannot toggle while in the field).
2. Type `@pk` in chat.
3. The server will confirm: _"Nightmare PK has been turned OFF."_ or _"Nightmare PK has been turned ON."_

> 💡 Your PK state is **visible to other players** — when you are in PK OFF (safe mode), a casting circle effect appears below your character. Everyone around you can see that you are not participating in PK.

## 📉 Safe Mode Penalty

Opting out of PK is not free. While PK Mode is **OFF**, you earn reduced EXP and drop rates **on Nightmare PK maps**:

| Player Type      | EXP Penalty | Drop Rate Penalty |
| ---------------- | ----------- | ----------------- |
| 👤 Regular       | −30%        | −30%              |
| 💜 VIP Character | −20%        | −20%              |
| 👑 VIP Account   | −10%        | −10%              |

VIP players partially offset the penalty, but it still applies. If you want to farm at full efficiency, you need to participate in PK.

> 📌 The penalty **only applies on Nightmare PK maps**. Farming in regular maps, cities, or other non-PK zones is completely unaffected by your `@pk` setting.

## 🚫 Cross-Mode Protection

When players have **mismatched PK modes** (one ON, one OFF), they are completely isolated from each other:

* Neither can **deal damage** to the other
* Neither can **use skills** on the other (offensive or otherwise)
* Neither can apply **status effects** on the other

> 🛡️ This is a complete mutual protection — a PK-ON player cannot find any loophole to harm a PK-OFF player, and vice versa.

## ❓ Frequently Asked Questions

<details>

<summary>Can I switch PK mode in the dungeon?</summary>

No. You can only use `@pk` while standing in a **town**. Plan your mode before heading into PK zones.

</details>

<details>

<summary>What happens if two PK-OFF players fight each other?</summary>

They can't. Both players are in safe mode, and the cross-mode protection applies — neither can damage the other even if both are PK-OFF.

</details>

<details>

<summary>Do I drop items if I die to a monster, not a player?</summary>

No. The nightmare drop only triggers on **player kills**. Dying to monsters carries no item drop risk.

</details>

<details>

<summary>Does the penalty affect my drops from MVPs?</summary>

Yes. If you are in PK OFF (safe mode) and farming on a Nightmare PK map, your item drop rate from all monsters — including MVPs — is reduced by 30% (or less with VIP).

</details>

<details>

<summary>Can I see other players' PK mode?</summary>

Yes. PK-OFF players have a casting circle below their character. No effect means they are in PK ON and can be engaged.

</details>

<details>

<summary>Is PK mode saved between log-outs?</summary>

No. Your PK mode resets to **ON** (the default) each time you log in. If you prefer to play in safe mode, remember to type `@pk` each session after arriving in a town near your farming area.

</details>
