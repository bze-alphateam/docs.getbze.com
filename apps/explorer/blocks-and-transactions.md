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

# Blocks & Transactions

Every few seconds the network adds a new **block**: a page in BeeZee's shared record book, holding the **transactions** people sent in that moment. The explorer lets you read both, in plain words.

## Blocks

The [Blocks page](https://explorer.getbze.com/blocks) lists the latest blocks, newest first, with each block's height (its number), time, the validator that proposed it, and how many transactions it holds.

Open a block to see its **Overview** (time, proposer, fees collected, how long it took since the previous block) and the **Transactions in this block**. Use the arrows to step to the previous or next block.

### Where the funds went in this block

Not everything that moves coins is a transaction. Every block, the network also pays out staking rewards, collects fees, runs scheduled payouts from reward programs, burns coins in the Burner and settles cross-chain transfers. Most explorers hide this. The BZE Explorer shows it in a **Where the funds went in this block** panel, grouped as **Fees**, **DEX**, **Staking**, **Rewards programs**, **Burner**, **Cross-chain**, **Governance**, **Payments** and **Other**. Select **Show all transfers, one by one** for the full list.

**Example:** the Burner burns the coins it collected. You won't find a transaction for it, but the block where it happens shows the burn under **Burner**.

### Future block

Want to know when a block in the future will arrive, say the height a network upgrade is scheduled for? Open **Future block** (linked in the page footer). Type a **block height** to get an estimated date and time, or type a **date and time** to get the block height expected then. The page explains its estimate, which uses the recent average block time, so the further away the block, the rougher the guess.

**Planned blocks** on the same page lists the upgrades that are scheduled, and an emergency halt while the chain waits for one (see [Governance & Upgrades](governance-and-upgrades.md#emergency-halts)).

If you open a block that hasn't been produced yet, the explorer says so and shows the block as soon as it appears.

## Transactions

The [Transactions page](https://explorer.getbze.com/txs) is "everything people did on the chain, newest first, each in one line". Switch between **All**, **Success** and **Failed**; the last one helps when you are hunting for a problem.

Each line says **what happened** in words rather than codes, for example:

* **Swap 50 USDC → BZE**
* **Buy order · 1,000 BZE at 0.0125 USDC**
* **Add liquidity to the USDC/BZE pool**
* **Join the PAGE raffle · 2 tickets**
* **Mint 1,000,000 GUILD to …**
* **Cross-chain transfer received: 320 USDC to …**
* **Vote No on proposal #14**

## A transaction's page

Paste a transaction hash into the search box (or follow a **View on Explorer** link from any BZE app) to open it. You will find:

* **What happened**: each action in the transaction, explained, with the accounts, tokens and amounts involved.
* **Where the funds went**: the coins that actually moved, step by step, including fees, DEX trades and rewards. Select **Show steps** to expand it.
* **Overview**: the block, time, the **Fee** and who paid it, the **Memo** and who signed.
* **Why it failed**: for a failed transaction, the reason in plain words. A failed transaction changes nothing except the fee it paid.

When the action is something you can do yourself, a link takes you to the right app, for example **Vote on Staking** on a governance vote.

{% hint style="info" %}
**Just sent something?** If you open a transaction the moment you sent it, the page says **Looking for this transaction…** and fills in on its own as soon as it is in a block, usually within a few seconds.
{% endhint %}

For traders, transaction pages are the receipts of the DEX: every order, fill, swap and liquidity change is spelled out with the market, the price and the amounts.

### What happened to your order

Under an order, the transaction page tells you what the order book did with it, in lines like these:

* **Filled right away: 600 BZE for 7.5 USDC with …**: the part that matched waiting orders at once, and whose orders it matched.
* **… still waiting on the order book · order #…**: the rest became an order of its own. Later the line says whether it has **since filled** or was **since cancelled**.
* **Added 400 BZE to your order at this price; it now rests as order #… (total 1,000 BZE), at the back of the queue**: you already had an order at exactly this price, so the new amount joined it instead of opening a second one. "At the back of the queue" means your combined order now waits behind the other orders at that price.
* **Stopped after the most fills one order can take (…); … was not filled and … was sent back. Send another order for the rest.**: one order can only match a limited number of waiting orders (see **Most fills per order** on the [Parameters page](parameters.md)). The rest came straight back to your wallet in the same transaction.
* **The rest was below the minimum order: … sent back.**: the leftover was too small to wait on the order book, so it came back to you.

Orders are matched inside their own transaction, so the outcome is known as soon as the transaction is in a block. If you open the page before the explorer has caught up with it, you may briefly see **The order book processes this at the end of the block; the outcome will appear here.** That only means the explorer has not read the outcome yet: the page fills it in by itself a moment later. To see everything one account did, open the account instead: see [Accounts](accounts.md).

{% content-ref url="accounts.md" %}
[accounts.md](accounts.md)
{% endcontent-ref %}
