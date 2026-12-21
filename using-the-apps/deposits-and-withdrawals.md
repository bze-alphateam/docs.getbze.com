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

# Deposits & Withdrawals

BeeZee connects to other blockchains, so you can move assets in and out without asking anyone's permission, within a few safety limits explained below. Tap **Deposit / Withdraw** in the wallet panel:

* **Deposit** brings assets *into* BeeZee from another connected chain. That includes BZE and tokens created on BeeZee that you hold elsewhere, say on Osmosis: pick the coin, then the **Source** network it's on, and connect your wallet there when asked.
* **Withdraw** sends assets *out* to a destination chain and recipient of your choice. Only coins that a connected chain can receive are listed.

Either way, before you confirm you'll see the **estimated amount** you'll receive and an **estimated time** for the transfer to complete.

## Assets that can't be deposited

Now and then an asset is wound down and BeeZee stops accepting new deposits of it. When that happens it simply disappears from the **Deposit** list, and the form shows a short notice explaining why.

Right now that applies to **USDC.n**. On the Deposit form, and on its asset page in the DEX, you'll see the notice **"USDC.n is being retired"**: it's USDC issued on the Noble chain, which Circle is retiring, so new deposits to BeeZee are closed. You can still withdraw it to Noble, trade it and send it.

If you send a closed asset to BeeZee anyway, for example straight from a wallet on Noble, BeeZee refuses the transfer and the tokens are returned to your address on the sending chain. The refund is automatic but, like any cross-chain transfer, can take a few minutes. Closing deposits doesn't touch withdrawals: you can still send the asset back out, as long as its route isn't stopped (see below). The [USDC and Retired Tokens](../overview/features/usdc-and-retired-tokens.md) page explains the move from USDC.n to USDC.inj and what to do if you still hold USDC.n.

## Transfer limits

Moving BZE between BeeZee and another chain has a daily limit per route, a safety net you will rarely notice. When the token and route you picked have a limit, the form shows how much more fits today, for example **"Daily limit on this route: up to … BZE more until 00:00 UTC"**, with the reset time read from the limit itself (on the Deposit form: **"Daily limit for deposits on this route: …"**). If you type more than that, the amount is marked **"Over today's limit for this route: at most … until …"**, and once the day's room is gone it reads **"Today's limit for this route is used up. It resets at …"**, with the same reset time. The button stays disabled until the amount fits.

A transfer over the limit is never lost: a withdrawal is refused before anything leaves your wallet, and a deposit is refunded on the chain you sent from. When there is no daily figure to show, the Deposit form shows a short reminder instead: a deposit over the remaining limit is refunded to you on the source chain.

{% hint style="success" %}
**For example.** A gaming guild's treasurer wants to send a large amount of BZE to Osmosis on a busy day. The Withdraw form says how much more fits on that route today, so they send that part now and the rest after the reset.
{% endhint %}

{% content-ref url="transfer-limits.md" %}
[transfer-limits.md](transfer-limits.md)
{% endcontent-ref %}

## Stopped routes and blocked tokens

In an emergency, the [guardian](../overview/features/guardian.md) (or a governance vote) can **close a route** to another chain or **block a token** from crossing chains. Only a governance vote can open them again. The forms check this before you sign anything:

* In the **Deposit** form, a small **stopped** tag marks each closed **Source** network, and any coin that is blocked or whose routes are all closed. Stopped coins stay in the list, so you can see why they can't be moved, unlike retired assets, which disappear from it.
* In the **Withdraw** form, the tag marks each closed destination. A blocked coin has no tag in the coin list, but the notice appears as soon as you pick it.
* When the route or coin you picked is stopped, the form shows **"Transfers on this route are stopped for now."** or **"Transfers of this token to and from other chains are stopped for now."**, and its button is disabled. A route whose limit has been lowered to nothing reads **"Transfers out on this route are stopped for now."** (Withdraw) or **"Deposits on this route are stopped for now."** (Deposit).
* If a route is stopped while your form is open, the app checks again when you press the button, and nothing is signed.

What happens to your coins:

* **Withdrawals** on a stopped route or of a blocked coin are refused before anything leaves your wallet.
* **Deposits** sent anyway, for example straight from a wallet on the other chain, are refused by BeeZee and refunded to your address on the sending chain, automatically, usually within a few minutes.
* **Transfers already on their way** when a route is closed or a coin is blocked still finish, or are refunded, as usual.

Inside BeeZee a stopped coin keeps working: you can still trade it, send it to other BeeZee addresses and use it in the apps. The explorer's [Cross-chain page](../apps/explorer/cross-chain.md) shows which routes are open right now and which tokens are blocked.

## Routes beyond the built-in connections

The wallet panel handles the chains that connect to BeeZee directly. For routes beyond those, the **Use Skip.go** button opens Skip.go, an external bridging tool that can find a path — you carry on there, then come back to BeeZee when you're done.

## Tracking a transfer

Cross-chain transfers aren't instant — they can take a few minutes to settle. Once your wallet has signed, a confirmation pops up; for a withdrawal it has a **View on Explorer** button so you can look the transaction up. The coins show up in your balances, or on the other chain, once the transfer completes on the other side.

Purchases made with **Buy BZE** get a little more: your latest one appears under **Latest Buy** in the wallet panel. Tap it to open its **Transaction Details** and follow each hop across the networks; **View on chain explorer** opens the transaction on the explorer of the network you paid from.

{% hint style="info" %}
**Only when there's something to move.** The **Deposit / Withdraw** button appears only when you can actually use it: when there's a coin you could deposit, or you hold one that can leave BeeZee. If only one direction is possible, the form shows just that one. Deposits and withdrawals can also be turned off depending on the app and the network you're using.
{% endhint %}

Want the bigger picture on how BeeZee links up with other networks?

{% content-ref url="../overview/features/cross-chain-transfers.md" %}
[cross-chain-transfers.md](../overview/features/cross-chain-transfers.md)
{% endcontent-ref %}
