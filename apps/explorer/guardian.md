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

# Guardian

BeeZee has a set of emergency brakes, the **safety switches**, that the network's guardian (or a governance vote) can pull when something goes wrong. The explorer's [Guardian page](https://explorer.getbze.com/guardian) shows you which of them are on right now, what that means for you, and every time one was pulled or undone. Open it from the **Guardian** link in the page footer.

Why the guardian exists, what it can and can't do, and how governance overrules it is explained in [The Guardian](../../overview/features/guardian.md).

## Status

The **Status** tab starts with a box that answers the main question at a glance: **No safety switch is on** in green, or, for example, **2 safety switches are on** in orange. The same box names the **Guardian**: an account, a DAO (with a **DAO** tag and a link to its page), or **governance** when nobody holds the role and only a vote can pull the switches. It also says at which block the explorer last read them.

Below it, every switch that is on gets its own section, in plain words:

* **Blocked from crossing chains**: the tokens that can't be sent to or received from other chains right now. Inside BeeZee they keep working.
* **Channels closed**: the routes to other chains that are shut, for example "channel-0 to Osmosis". Transfers are refused in both directions, and tokens someone tries to send in are refunded by the sending chain.
* **Actions switched off**: the kinds of action that are turned off, for example swaps. Any transaction with one of them fails.
* **Fee conversion and burning paused**: the network stops converting the fees it collects and stops the automatic burn until governance resumes it. Nothing else is affected.
* **Chain halt scheduled at block …**: an emergency stop of the whole chain, with its reason and roughly how long until that block. Once the chain has stopped, the section says **The chain is stopped at block …** until validators restart it.

Whatever is not switched off is listed in one line at the end, for example **Everything else is normal: Cross-chain channels, Every kind of action, Fee conversion and burning, The chain.** On a quiet day the page simply says **Everything is normal**.

{% hint style="info" %}
**Halted tokens are not a safety switch.** Tokens with trading halted on the DEX, most of them delisted for good, don't count as a switch that is on. The page mentions how many there are and links to **Halted denoms** on the [Parameters page](parameters.md#halted-denoms).
{% endhint %}

## History

The **History** tab lists every time a switch was pulled or undone, newest first. Each row says what happened in plain words, for example that a route was closed, a token was blocked or a transfer limit was lowered, and who did it: **by guardian** or **by governance**. When the guardian acted through a DAO, the row says **via DAO #…** and links to the DAO's proposal that did it.

Each row links to where it happened: the **Proposal** for a governance vote, the **Transaction** for the guardian's own action, or the block. **Details** shows the full action, and **Show older** loads more. If nothing was ever switched off, the tab says **The guardian has not acted yet**.

## Where else you see it

You don't have to open the Guardian page to notice a switch that affects you:

* A token that is blocked from crossing chains carries an orange box on its [token page](tokens.md): **… is blocked from crossing chains**.
* A closed route shows **Closed by an emergency switch** on the [Cross-chain page](cross-chain.md).
* A lowered transfer limit shows on the Cross-chain page as a smaller limit, or as **Incoming transfers of this token are not allowed on this route** (or **Outgoing …**) when it was lowered to nothing.
* During an emergency halt of the whole chain, an orange strip at the top of every page says so and follows the restart live (see [Governance & Upgrades](governance-and-upgrades.md#emergency-halts)).

The person or account holding the guardian role is also listed as the **Emergency key holder** under **Emergency** on the [Parameters page](parameters.md).

{% content-ref url="../../overview/features/guardian.md" %}
[guardian.md](../../overview/features/guardian.md)
{% endcontent-ref %}

{% content-ref url="cross-chain.md" %}
[cross-chain.md](cross-chain.md)
{% endcontent-ref %}
