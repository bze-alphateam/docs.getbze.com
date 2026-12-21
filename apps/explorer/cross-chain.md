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

# Cross-chain

BeeZee is connected to other networks, such as Osmosis, Noble and the Cosmos Hub, through **channels**: the routes tokens take when you move them between chains. Most routes have a daily **transfer limit**. The explorer's [Cross-chain page](https://explorer.getbze.com/ibc), in the top menu, shows every route, whether it is open, and how much of each token may still cross it today.

How the limits work, and what happens to a transfer that goes over one, is explained in [Transfer limits](../../using-the-apps/transfer-limits.md).

## The routes

Each route has its own card with the chain on the other side and the channel's name (for example `channel-0` for Osmosis). Tags tell you its state:

* **Open** or **Closed**: whether tokens can travel the route at all.
* **Closed by an emergency switch**: the guardian (or governance) shut this route. The **?** next to it explains that only a governance vote can reopen it, and links to the [Guardian page](guardian.md).
* **Client active**, **Client expired** or **Client frozen**: whether BeeZee can still verify the other chain. An expired or frozen client means the route can't be used until it is repaired.

## The limits on a route

Under each route, every token with a limit there gets a row with two directions: **Out** (leaving BeeZee) and **In** (arriving on BeeZee). Each direction says one of these:

* **… of … used (…%)**, with a bar: how much of today's limit is already used. The bar turns orange from 75% and red from 90%. If more of the token came in than went out, a note says so: that inflow gives extra room above the limit.
* **No practical limit**: this direction is not limited.
* **Incoming transfers of this token are not allowed on this route** (or **Outgoing …**): the limit is zero, so nothing can cross this way.
* **Not enforced yet: the token has no supply to measure against**.

Below the two directions, a line says when the limit **resets**, for example *resets in 5 h 12 m (00:00 UTC)*. A route without any limit says **No limits on this route**, and **How the limits work** at the top of the page opens a short explanation.

{% hint style="success" %}
**Example:** you want to move a large amount of BZE to Osmosis. Open **Cross-chain**, find the Osmosis card and look at BZE's **Out** bar. If it is close to full, your transfer may be refused today: wait for the reset, or split it into smaller transfers.
{% endhint %}

The limits are set by governance, and the guardian can lower them in an emergency, so they can change. What you see on this page is always the current state, read from the chain.

## Blocked tokens

If a token is blocked from crossing chains, a **Blocked from crossing chains** box at the bottom of the page lists it: it can't be sent to or received from any other chain. The same token's page shows an orange **… is blocked from crossing chains** box.

## On a token's page

A token with limits also shows them on its own page, in a **Cross-chain limits** card with the same bars for each route, and an **All cross-chain limits** link back to this page. See [Tokens](tokens.md).

{% content-ref url="../../using-the-apps/transfer-limits.md" %}
[transfer-limits.md](../../using-the-apps/transfer-limits.md)
{% endcontent-ref %}

{% content-ref url="guardian.md" %}
[guardian.md](guardian.md)
{% endcontent-ref %}
