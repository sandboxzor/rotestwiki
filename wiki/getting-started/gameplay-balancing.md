# ⚖️ Gameplay Balancing

RO Kaizen fine-tunes several mechanics to create a healthier economy and more balanced gameplay. This page covers the settings that work differently from official servers — so you know exactly what to expect.

***

## 💰 Economy

### 🏪 NPC Shop Rates

Official RO favors NPCs over players when it comes to buying and selling. Here, the gap is narrower:

| Transaction              | Rate                              |
| ------------------------ | --------------------------------- |
| 💸 Selling items to NPC  | **−50%** of the item's base value |
| 🛒 Buying items from NPC | **+50%** of the base price        |

{% hint style="info" %}
Always check player vendors and the RMT Marketplace before selling to an NPC — you'll almost always get a better deal from another player.
{% endhint %}

### 🏷️ Player Vending Tax

A **10% tax** is applied to all player-to-player vending transactions. This is automatically deducted from the sale when a buyer purchases from your vendor.

| Setting           | Value              |
| ----------------- | ------------------ |
| 💰 Vending tax    | 10% of sale price  |
| 💵 Max vend price | 1,000,000,000 zeny |

{% hint style="warning" %}
Factor the 10% tax into your pricing — buyers pay your listed price, but you receive 90% of it.
{% endhint %}

{% hint style="info" %}
**Autotrade is persistent.** If the server restarts while your vendor is open, it comes back online automatically. You don't have to log back in to keep selling.
{% endhint %}

### 📬 Mail (RODEX) Fees

Sending zeny or items through the mail system is not free on RO Kaizen:

| Fee                    | Amount                    |
| ---------------------- | ------------------------- |
| 💸 Zeny transfer fee   | 5% of the amount sent     |
| 📦 Item attachment fee | 10,000z per item attached |

{% hint style="warning" %}
Fees are deducted from the **sender**. A mail with 1,000,000z enclosed costs 50,000z in fees on top of the transfer. An attachment with 3 items costs an extra 30,000z.
{% endhint %}

***

## ⚖️ Weight & Overweight

The overweight thresholds are standard, but VIP players get a significant bypass:

| Threshold           | Effect                             | VIP Bypass                                 |
| ------------------- | ---------------------------------- | ------------------------------------------ |
| ⚠️ Above 50% weight | Natural HP/SP regeneration stops   | 🥈 Character VIP: regen still works        |
| 🚫 Above 90% weight | Cannot attack, use skills, or heal | 🥇 Account VIP (Deluxe): regen still works |

{% hint style="info" %}
VIP overweight bypass only affects natural regeneration — the attack/skill restriction at 90% is still enforced even for VIP players. See the [VIP System](/broken/pages/4f5b2863746690af4e71e554c631e6baa5846614) page for full benefit details.
{% endhint %}

***

## 🔩 Equipment Durability on Death

This is a custom system unique to RO Kaizen. When your character dies, equipped gear has a chance to lose durability:

| Event    | Effect                                         |
| -------- | ---------------------------------------------- |
| 💀 Death | 30% chance of −1 durability per equipped piece |
| 💀 Death | 20% chance of −2 durability per equipped piece |

When an item's durability hits **0**, its stat bonuses — including card effects — are reduced or disabled until it is repaired.

{% hint style="info" %}
Repair your gear at **Hephaestus** in Prontera (150, 180). See the [Durability Repair](/broken/pages/788ba217b73278f10b9e5c72caebb0b6e685c03f) page for full details on costs and the repair process.
{% endhint %}

***

## 🎉 Party EXP Bonus

Even-share parties receive a flat EXP bonus for every additional member in the party:

| Setting                             | Value                         |
| ----------------------------------- | ----------------------------- |
| 📊 EXP bonus per additional member  | +5% (even-share parties only) |
| 👥 Level range for EXP / drop share | ±15 levels                    |

**Example:** A 5-person even-share party receives a +20% EXP bonus on top of the base split. Each member ends up with 28% (140% ÷ 5) instead of the flat 20%.

***

## ❓ Frequently Asked Questions

<details>

<summary>Why is there a vending tax?</summary>

The 10% tax acts as a zeny sink to keep the economy healthy — it steadily removes currency from circulation, which helps stabilize item prices over time.

</details>

<details>

<summary>Why do RODEX fees exist?</summary>

Fees serve the same purpose as the vending tax — keeping zeny circulation healthy and the economy balanced for everyone.

</details>

<details>

<summary>Does durability loss only happen on death?</summary>

Durability also drains slowly during Auto Battle (−1 per minute of active Auto Battle). Death applies an immediate random hit on top of that. See [Durability Repair](/broken/pages/788ba217b73278f10b9e5c72caebb0b6e685c03f) for the full breakdown.

</details>

<details>

<summary>Can I lose card effects from dying too much?</summary>

Yes. If your equipped item reaches 0 durability, all of its bonuses (including socketed cards) are suspended until you repair it. Keep your gear in good shape after long sessions!

</details>
