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

# Burning Tokens

Burning means permanently destroying coins so they can never be used again. Every coin burned is gone for good, which lowers the amount in circulation. The Burner app is where BeeZee does this in the open, for anyone to see and take part in.

## Burning coins you hold

1. On the home page, click **Burn coins**.
2. **Pick a token** under **Select Token to Burn**. The list shows every token in your wallet with its balance, and once you pick one you see your **Available Balance**.
3. **Enter an amount**, or click **MAX** to fill in all of it. When the token is the one you pay network fees with (normally BZE), MAX leaves just enough behind to cover the fee.
4. Check the **You're about to burn** preview, then click **Burn it!** and approve in your wallet. For a coin that's locked instead of burned (see below), the form says **Lock** throughout: **You're about to lock**, then **Lock it!**.

You can also burn from a coin's own page, where the coin is already picked for you. See [Coin Pages](coin-pages.md).

{% hint style="danger" %}
**Burning is permanent: no take-backs.** Once you confirm, those coins are gone forever. Nobody, including you, can recover them or undo the burn. Only burn what you truly mean to destroy.
{% endhint %}

## When the burn actually happens

Burning isn't instant. When you burn coins, they go into **the pot** and wait there until the next **scheduled burn**. The network runs that burn automatically every few weeks (how often is set by the network, currently every 4 weeks), and everything in the pot goes together: burned, or locked forever for coins that can't be burned (see below).

The home page shows what is waiting and when it goes:

* **Next burn in**: a live countdown to the next scheduled burn, in days, hours, minutes and seconds. When the pot is empty, it reads **No burning scheduled**.
* **Coins in the pot**: how many different coins are waiting to be burned. When some coins are waiting to be locked instead, it adds how many, for example "plus 2 coins to lock".
* **Ready to Burn**: a card for every coin waiting to be burned, with the amount and its approximate value in US dollars. Click a card to open that coin's page.
* **Will Be Locked**: the same kind of cards for coins waiting to be locked forever on the next scheduled burn (see below).

## When burning is paused

In an emergency, BeeZee's guardian can pause the automatic burn. The countdown is then replaced by a notice, **Burning is paused for now**: coins wait in the burner and are burned right after it resumes, and raffles keep running. On a coin's page, the **Next burning** card shows **Paused** instead of a date.

Nothing is lost during a pause. You can still send coins to the pot, and once burning resumes, everything waiting is burned or locked as usual, including what arrived in the meantime. Only a governance vote can resume the burn. See [The Guardian](../../overview/features/guardian.md).

{% hint style="info" %}
**If the burn form itself is paused,** it shows **This action is paused on BeeZee for now.** and the burn button stays disabled until the action is switched back on.
{% endhint %}

## Not every coin burns the same way

This part surprises people, so here it is plainly. Depending on the kind of coin, the pot does one of two things:

* **BZE and community tokens made with Token Factory are burned.** They're destroyed, as they are, on the next scheduled burn.
* **Every other coin is locked forever, not burned.** That covers liquidity pool (LP) tokens and bridged (IBC) tokens. An LP token is a receipt for a share of a trading pool, and a bridged token came from another blockchain, so BeeZee can't destroy either of them. Instead, they're **locked forever**: nobody can take them back. The effect is the same: those coins are out of circulation for good.

A bridged coin is never sold for BZE. If it has a liquidity pool with BZE, small parts of the locked coins can be added to that pool as liquidity, which stays locked too. How much and how often is capped by network settings: see [Burner Parameters](../../overview/parameters/burner.md).

{% hint style="warning" %}
**Locking is just as final as burning.** For a coin that's locked, the button and the form say **Lock** instead of **Burn**, and the form warns **Warning: locked forever**. Coins you lock can never be recovered.
{% endhint %}

## What the home page shows

Below the countdown, the home page is a live picture of everything taken out of supply:

* **Total BZE incinerated**: all the BZE burned so far, with its approximate value in US dollars.
* **Total value locked forever**: the US dollar value of the LP tokens, bridged coins and other coins locked away for good. The **Forever Locked** table lists them, with **Coin**, **Name**, **Amount locked** and **USD value**.
* **Burn History Book**: the most recent burns, one row per coin, with the columns **Coin**, **Name**, **Amount burned** and **Block height**. Under each amount you'll see its approximate value, and under each block number the date of the burn.

Click any coin in these lists to open its page.

{% hint style="info" %}
**Dollar values use today's prices.** The US dollar amounts in the burn history (and everywhere else in the app) are worked out from each coin's current price, not the price on the day it was burned.
{% endhint %}

## Where do burned coins come from?

Not all burning is manual. Part of the fees collected across the whole BeeZee ecosystem is routed to the pot automatically, and the scheduled burn burns or locks it along with everything else. So supply keeps gently shrinking in the background, even when nobody is burning coins by hand. Your own burns simply add to that steady drip, and so do [burning raffles](burning-raffles.md), whose leftover pots are burned when they end.

How often the scheduled burn runs is a network setting: see [Burner Parameters](../../overview/parameters/burner.md).

{% hint style="success" %}
**For example.** The book club wraps up its reading year and decides to burn a stack of unused **$PAGE** from its treasury. A member clicks **Burn coins**, picks $PAGE, enters the amount and confirms. The $PAGE shows up under **Ready to Burn**, and when the countdown hits zero it's destroyed together with everything else in the pot, then appears in the **Burn History Book** for every member to see.
{% endhint %}

{% hint style="info" %}
You'll need a connected wallet before you can burn anything. Connecting your wallet is shared across all the apps; see [Connecting a Wallet](../../using-the-apps/connecting-a-wallet.md).
{% endhint %}

{% content-ref url="coin-pages.md" %}
[coin-pages.md](coin-pages.md)
{% endcontent-ref %}

{% content-ref url="../../overview/features/token-burning.md" %}
[token-burning.md](../../overview/features/token-burning.md)
{% endcontent-ref %}
