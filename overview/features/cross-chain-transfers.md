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

# Cross-Chain Transfers

Move BZE and the tokens created on BeeZee to and from other connected blockchains, without asking anyone's permission. We are continuously working on new cross-chain connections, so the list of chains you can reach will keep expanding well beyond what is available today.

A token brought in from another chain is treated as a first-class asset here — once it has a liquidity pool with BZE, it can serve as a fee token just like one created natively.

{% hint style="info" %}
**For example.** Bring a token in from another chain, trade it on the BeeZee DEX, then send it back out when you're done, just as you would with BZE.
{% endhint %}

## Safety limits

Moving tokens between chains is open to everyone, but it isn't unlimited. A few safety nets protect everyone's coins if a connected chain runs into trouble:

* **Daily limits.** BZE can only cross each route up to a daily limit, in each direction. It is far above everyday use; a transfer over it is refused and you can retry after the reset or split it. Other tokens have no limit at the time of writing, but governance can add one. See [Transfer limits](../../using-the-apps/transfer-limits.md).
* **Stopped routes and blocked tokens.** In an emergency the [guardian](guardian.md) can close a route to one chain, or block a token from crossing chains at all. Inside BeeZee the token keeps working as usual, and only a governance vote can reopen the route or unblock the token.

Your coins are never stuck in between. A transfer out of BeeZee that isn't allowed is refused before anything leaves your wallet, and a transfer in is refunded to your address on the chain you sent from. Transfers already on their way when a route closes still finish or are refunded. The wallet's Deposit and Withdraw forms show the room left today and mark stopped routes before you sign; see [Deposits & Withdrawals](../../using-the-apps/deposits-and-withdrawals.md).

{% content-ref url="guardian.md" %}
[guardian.md](guardian.md)
{% endcontent-ref %}

## When a token is retired

Occasionally a token is wound down on the chain it comes from, as happened with **USDC.n** from Noble. BeeZee can then close new deposits of that token, while still letting you send it back out. If a transfer is refused, the tokens return to your address on the sending chain.

{% content-ref url="usdc-and-retired-tokens.md" %}
[usdc-and-retired-tokens.md](usdc-and-retired-tokens.md)
{% endcontent-ref %}
