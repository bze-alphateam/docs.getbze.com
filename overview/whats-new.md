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

# What's New

The December 2026 network upgrade (version 8.3) brings **DAOs** to BeeZee: groups that share a treasury and decide by vote, with an app of their own. Orders on the DEX now fill the moment you send them, token creators get their own fee rules, and bridges get daily limits and emergency brakes. Here's what it brings you, with links to the guides.

## DAOs

A **DAO** is a group that owns money together and decides by vote. Every DAO has its own **treasury**, and when a vote passes, the network carries out the decision by itself: it pays from the treasury, changes the DAO's rules or members, or acts for a token the DAO runs. Nobody has to be trusted with the group's money.

* **Two kinds.** A DAO is voted by **a member list**, one vote each, or by **stakers**, where your vote weighs as much as your stake in the rewards the DAO picked.
* **The new DAO app.** [BeeZee DAO](https://dao.getbze.com) lists every DAO, with a page for each: who controls it, who votes, its rules, its treasury and its proposals. Connect a wallet to see the DAOs you're in, vote and make proposals. The BZE Explorer has a new [DAOs page](../apps/explorer/daos.md) too.
* **Creating one.** New DAOs are created in Token Factory, for a one-time fee; a SubDAO of a DAO you run is created in the DAO app.
* **A DAO for your token.** Any token's page in Token Factory offers **Create a DAO for** that token, voted by its stakers, and a token's admin can hand the token to a DAO so that changes to it need the DAO's say.

{% hint style="success" %}
**For example.** The book club sets up a DAO for its seven members. Members chip in to its treasury, someone proposes "buy next month's books", and once the vote passes, the treasury pays the bookshop. The gaming guild does the same for **$GUILD** with a stakers DAO, so the more $GUILD you stake, the more your vote counts.
{% endhint %}

{% content-ref url="features/daos.md" %}
[daos.md](features/daos.md)
{% endcontent-ref %}

{% content-ref url="../apps/dao/README.md" %}
[dao](../apps/dao/README.md)
{% endcontent-ref %}

{% content-ref url="../apps/token-factory/dao-for-your-token.md" %}
[dao-for-your-token.md](../apps/token-factory/dao-for-your-token.md)
{% endcontent-ref %}

## Orders fill the moment you send them

Orders no longer wait to be matched at the next block. Your order is matched inside the very transaction that sends it, so by the time the DEX confirms it, the trades are done and an **Order result** message tells you exactly what happened.

* **One order per price.** A new order at a price where you already have one is added to it, and the combined order moves to the back of the line at that price.
* **Orders from before the upgrade.** Any orders still waiting to be matched when the upgrade ran were returned to their owners.

{% content-ref url="../apps/dex/order-book-markets.md" %}
[order-book-markets.md](../apps/dex/order-book-markets.md)
{% endcontent-ref %}

## Your token, your fee rules

* **Turn off minting for good, and keep your admin.** You can promise your holders the supply will never grow while you keep looking after your token's page, brand kit and fees. You can still renounce admin instead, but then you can no longer change anything else on the token either.
* **Fee settings of your own.** A token created on BeeZee can have a **community pool**, a **transfer fee** on top of app fees paid in the token, and a **network fee surcharge** (called **Gas surcharge** in Token Factory) when the network fee is paid in it. Both fees go to the community pool, or are burned when there is none. Plain sends between wallets are never charged.
* **Nobody is caught by surprise.** The fee token picker and the token's page in the Communities app show these extras before anyone pays with the token.

{% content-ref url="../apps/token-factory/managing-your-token.md" %}
[managing-your-token.md](../apps/token-factory/managing-your-token.md)
{% endcontent-ref %}

{% content-ref url="features/fee-token.md" %}
[fee-token.md](features/fee-token.md)
{% endcontent-ref %}

{% content-ref url="../apps/communities/token-pages.md" %}
[token-pages.md](../apps/communities/token-pages.md)
{% endcontent-ref %}

## Safer bridges and emergency brakes

* **Daily transfer limits.** BZE can cross each route to another chain only up to a daily limit, in each direction, far above everyday use. The Deposit and Withdraw forms show how much more fits today, and a withdrawal over the limit is stopped by the form before you sign. Other tokens have no limit at the time of writing; governance can add one.
* **The guardian.** One address chosen by governance can pull a few emergency brakes straight away, for example halting trading in a token, closing a route to another chain or pausing the automatic burn. It can only **stop** things: switching them back on takes a governance vote, and it can never touch anyone's coins.
* **See it in the apps and the explorer.** The forms check for these brakes before you sign, and the BZE Explorer has new [Guardian](../apps/explorer/guardian.md) and [Cross-chain](../apps/explorer/cross-chain.md) pages that show what's switched off, which routes are open and how much room each limit has left.

{% content-ref url="../using-the-apps/transfer-limits.md" %}
[transfer-limits.md](../using-the-apps/transfer-limits.md)
{% endcontent-ref %}

{% content-ref url="features/guardian.md" %}
[guardian.md](features/guardian.md)
{% endcontent-ref %}

{% content-ref url="../using-the-apps/deposits-and-withdrawals.md" %}
[deposits-and-withdrawals.md](../using-the-apps/deposits-and-withdrawals.md)
{% endcontent-ref %}

## Burning bridged coins

Coins bridged in from other chains are now **locked** instead of being swapped to BZE, just like liquidity pool tokens. They're out of circulation for good all the same; [Burning Tokens](../apps/burner/burning-tokens.md#not-every-coin-burns-the-same-way) has the detail. BZE and Token Factory tokens are still burned as they are, and the Burner's form says **Lock** for coins that get locked.

{% content-ref url="../apps/burner/burning-tokens.md" %}
[burning-tokens.md](../apps/burner/burning-tokens.md)
{% endcontent-ref %}

## New kinds of proposals

Stakers now vote on a few new kinds of changes: setting the daily bridge limits, lifting (or pulling) emergency brakes, changing the guardian, and **changing the fees of existing liquidity pools**, which used to be fixed once a pool was created. The Staking app describes each one in plain words before you vote.

{% content-ref url="../apps/staking/governance-voting.md" %}
[governance-voting.md](../apps/staking/governance-voting.md)
{% endcontent-ref %}

{% hint style="info" %}
Several numbers on this page, such as the DAO creation fee or the daily limits, are network settings that governance can change. The [Network Parameters](parameters/README.md) pages show the values at the time of writing.
{% endhint %}

## Earlier: the 8.2 upgrade

The October 2026 upgrade (version 8.2) was mostly about communities:

* **Any token can be stakable, for good.** Every token can have a **compounded reward** (its **Holders pool** in the Communities app) with daily prizes and airdrops in several tokens at once, funded by anyone. See [Earn Rewards](features/earning-rewards.md).
* **Reach another community.** A project can gift its token to the people who stake a different token. See [Growing Your Community](../apps/token-factory/growing-your-community.md).
* **Give your token its own look.** A token's admin can attach a **brand kit** of a font and colours that the apps pick up. See [Making It Official](../apps/token-factory/making-it-official.md).
* **Renounce admin.** A token's admin can give up control for good, fixing its supply. See [Managing Your Token](../apps/token-factory/managing-your-token.md).
* **Tidier reward lists.** Finished simple rewards that everyone has left can be deleted from Token Factory's **Rewards** directory.
