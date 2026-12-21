---
layout:
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
---

# Coin Pages

Every coin has its own page in the Burner app, with everything about that coin's burns in one place. To open one, click a coin anywhere in the app (a **Ready to Burn** card, a row in the burn history or the locked list, a raffle), or use **Search Coin** in the top menu and type a name or ticker. Verified coins are listed first in the search.

## The top of the page

The page opens with the coin's logo, ticker and name, plus its coin ID. A green **Verified** badge appears when the coin has been checked, which helps you tell a well-known token from a look-alike.

Next to it is the coin's action button:

* **Burn** followed by the ticker, for BZE and community tokens made with Token Factory.
* **Lock** followed by the ticker, for every other coin, such as liquidity pool (LP) tokens and bridged tokens, which are locked forever instead of burned.

The button opens the same burn form as the home page, with this coin already picked. See [Burning Tokens](burning-tokens.md) for how the form works.

{% hint style="info" %}
**While a coin has a raffle running, its Burn button disappears.** Instead, you'll see the raffle section with a **Join raffle** button, so your coins go into the raffle's pot. See [Burning Raffles](burning-raffles.md).
{% endhint %}

## What each kind of coin shows

The rest of the page depends on the kind of coin.

**LP tokens** show **About locking LP coins**, a short note explaining that these coins are locked forever in a secure address rather than burned, and a **Forever locked** card with how much of this coin is already locked and its approximate value.

**Bridged (IBC) tokens** show **About IBC coins**: they come from other blockchains, so BeeZee can't burn them, and they're locked forever instead, where no one can take them back. If the coin has a pool with BZE, small parts of it can be added to that pool as liquidity, which stays locked too. Like LP tokens, they show a **Forever locked** card with how much is already locked.

**BZE and community tokens** show:

* **Total burned** (for example **Total BZE burned**): everything of this coin burned so far, labelled **All time**, with its approximate value in US dollars.
* **Recent burns**: a table of this coin's burns with **Amount burned**, **USD value**, **Block height** and **Time**. If the coin has never been burned, you'll see **No Burns Yet** and a button to be the first.

{% hint style="info" %}
**Dollar values use today's prices.** The USD amounts on this page, including the value of past burns, are worked out from the coin's current price, not its price on the day it was burned.
{% endhint %}

## The next burn or lock

When some of this coin is waiting in the pot, a **Next burning** card (or **Next locking**, for coins that are locked) shows how much will go on the next scheduled burn, its approximate value, and the date and time it happens in your local time.

While burning is paused, the card shows **Paused** instead of the date. Hover over it to read why: the coins wait in the burner and are burned right after it resumes. See [When burning is paused](burning-tokens.md#when-burning-is-paused).

## The raffle section

When the coin has a burning raffle running, a **Burning raffle** section appears near the top with:

* The raffle's name, the **time left** and your **chance** of winning with each contribution, written as "1 in N".
* **Prize**: what a winning contribution receives right now.
* **Contribution**: the price of one contribution.
* **Total won**: how much winners have taken from the pot so far, and by how many winners.
* A list of the **last winners**, with your own wins tagged **YOU**.

The **Info** button explains how burning raffles work, and **Join raffle** opens the form to take part. [Burning Raffles](burning-raffles.md) covers it all step by step.

{% hint style="success" %}
**For example.** A $GUILD member wants to see how much the guild has burned this season. They open **Search Coin**, type *GUILD* and pick the verified **$GUILD**. Its page shows **Total GUILD burned** for all time, the **Recent burns** table, and a **Next burning** card for the $GUILD sitting in the pot right now. A raffle is running too, so instead of a Burn button there's **Join raffle**.
{% endhint %}

{% content-ref url="burning-tokens.md" %}
[burning-tokens.md](burning-tokens.md)
{% endcontent-ref %}

{% content-ref url="burning-raffles.md" %}
[burning-raffles.md](burning-raffles.md)
{% endcontent-ref %}
