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

# DEX Parameters

These settings cover the DEX: opening markets and pools, the fees on order-book trades, and the extra gas that keeps the order book fast. On the BZE Explorer they're under [DEX](https://explorer.getbze.com/parameters#dex).

{% hint style="info" %}
Values are shown **at the time of writing**. Governance can change them, so check the [Chain parameters](https://explorer.getbze.com/parameters) page or a block explorer for the current ones. The apps always read the current values before you sign.
{% endhint %}

## Creating a market or a pool

**What it does.** A flat fee for opening a new **order-book market** or a new **liquidity pool**. Both cost the same.

**Who it affects.** Anyone creating a market or pool, usually a project launching its token. Trading on a market or pool afterwards doesn't pay it.

**At the time of writing:** **25,000 BZE**, or the same value in your preferred fee token.

**Where it goes.** The community pool.

**Why it exists.** Every market and pool lives on the network forever. The fee keeps the DEX free of empty, throwaway pairs and funds the community.

## Maker fee and taker fee

**What they do.** Flat fees on order-book trades. Which one you pay depends on whether your order waits in the book or fills straight away:

* A **maker** order rests in the book and gives others something to trade against. It pays the **maker fee**.
* A **taker** order fills immediately against an order that's already there. It pays the **taker fee**. Filling existing orders by picking them from the book always counts as taking, and pays the taker fee once per transaction.

**Who they affect.** Everyone placing orders on an order-book market. Swapping through a liquidity pool doesn't pay them; pools charge their own swap fee instead (see below).

**At the time of writing:** maker fee **0.001 BZE**, taker fee **0.1 BZE** per order. If you pay fees in another token, you pay the same value in it.

**Where they go.** Two separate settings decide the destination of each fee, either the **burner** or the **community pool**. At the time of writing both go to the **burner**, so every order-book trade burns a little BZE.

{% content-ref url="../../apps/dex/order-book-markets.md" %}
[order-book-markets.md](../../apps/dex/order-book-markets.md)
{% endcontent-ref %}

## Extra gas for orders

An order is matched **the moment you send it**, inside your own transaction: what fills, fills straight away, and anything left over rests in the book or comes back to you before the transaction ends. These settings add extra gas, and so a slightly larger network fee, only where an order asks the network for unusual work.

| Setting                         | What it does                                                                                                                                                                                                 | At the time of writing                    |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------- |
| **Price level crowding**        | How many different people can have orders waiting at one price, on one side of a market, before someone **new** joining that price pays extra.                                                             | 500 people                                |
| **Extra gas per extra trader**  | Extra gas for that new order, for every trader at that price above the limit. Adding to your own order at a price where you already wait never pays it, and no order is ever refused.                       | 25,000 gas per trader over the limit      |
| **Most fills per order**        | The most waiting orders one order can match. If yours would match more, it stops there and the rest of your coins come straight back to you in the same transaction. You can simply send it again.          | 500 orders                                |
| **Filling orders**              | Extra gas when you fill orders from the book, once to start and again for each order you fill, growing with every order in the batch.                                                                       | 5,000 gas, then more per order            |

**Who they affect.** On a normal day, almost nobody: a price with hundreds of different traders waiting on it is rare, and a regular order fills well within the fill limit. They matter when someone floods one price with orders from many addresses: each newcomer pays more, so spamming gets expensive fast while everyday traders stay unaffected.

**What it costs.** At the minimum gas price, 25,000 gas is about 0.00025 BZE. Even an order joining a price 40 traders over the limit pays only about 0.01 BZE extra.

{% hint style="success" %}
**For example.** A bot spreads tiny $GUILD buy orders over hundreds of new addresses, all at the same price. Once more than 500 of them wait there, every new address joining that price pays more gas than the one before it, so the flood soon costs the bot real money. A guild member who already has an order at that price can add to it for the normal fee, and anyone placing an order at a different price isn't affected at all.
{% endhint %}

## Pool swap fees are set per pool

A liquidity pool's **swap fee**, and how it's split between liquidity providers, the burner and the community treasury, isn't a network setting. Whoever creates the pool picks both, and you'll see them on every pool's page.

After that, only a **governance vote** can change them. A proposal can set a pool's swap fee anywhere from **0.1% to 5%** and change its split, and the new values apply from the next swap. Nothing else about the pool changes: its reserves and your share of it stay exactly as they were.

{% content-ref url="../../apps/dex/liquidity-pools.md" %}
[liquidity-pools.md](../../apps/dex/liquidity-pools.md)
{% endcontent-ref %}

## Price-jump protection

The network keeps a short **moving average** of every pool's price, so it always knows roughly where a price has been over the last few blocks. When a pool's price suddenly jumps far away from that average, the network stops trusting it for its own conversions until it settles.

| Setting                         | What it does                                                                                                                                                                  | At the time of writing |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| **Pool price average**          | How quickly the average follows the price, given as a half-life in blocks. A shorter half-life follows faster.                                                                | 20 blocks              |
| **Fee price guard**             | How far a token's BZE pool can move from its average before a creation fee you'd pay in that token (for a token, market, pool, reward or DAO) is taken in **BZE** instead.     | 10%                    |
| **Automatic swap price guard**  | How far a pool can move from its average before the network's own automatic swaps through it, such as converting collected fees, wait and try again later.                     | 3%                     |

**Who it affects.** Almost nobody, almost never. If you pay fees in your own token and its pool has just jumped, your next creation fee is simply taken in BZE, the same way as when the pool is too small. Once the price settles, fees are taken in your token again. It keeps everyone's fees fair when a price swings sharply.

## Other DEX settings

* **Minimum BZE liquidity for fee tokens** (100,000 BZE at the time of writing) also lives here. It decides which tokens can pay fees, so it's explained on the [Network Fees](network-fees.md) page.
* **The network's own coin** is set to BZE: the coin that fees are converted into. It doesn't change.

{% hint style="info" %}
**Halted tokens aren't a parameter.** Governance can pause trading in a specific token through a proposal of its own, and in an emergency so can the network's [guardian](../features/guardian.md). Only governance lifts a pause. Paused tokens are listed under [Halted denoms](https://explorer.getbze.com/parameters#halted) on the same explorer page.
{% endhint %}
