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

# The Guardian

Most decisions on BeeZee are made by **governance**: someone puts forward a proposal, BZE stakers vote, and the change happens only if the vote passes. That is slow on purpose, because a vote takes days. In an emergency, though, such as a bug being exploited or a bridged token whose home chain has been hacked, days are too long.

The **guardian** covers that gap. It is one address that can pull a few emergency brakes straight away, without waiting for a vote. It can only **stop** things. Switching them back on is left to a governance vote (or, after a full chain halt, to the validators).

{% hint style="info" %}
The [BZE Explorer](https://explorer.getbze.com/guardian) has a **Guardian** page of its own. On its Parameters page the same address is listed as the **Emergency key holder**.
{% endhint %}

## Who the guardian is

The guardian is a single address, chosen by **governance**. It can be:

* **a single wallet**,
* **a multisig**, a shared wallet where several people have to sign together, or
* **a DAO**, so that a group of members votes on every emergency action.

Governance can replace the guardian, or remove it so that only a vote can pull the brakes, at any time, with a proposal like any other. The guardian can't change itself or appoint someone else.

{% hint style="info" %}
The guardian is a network setting that governance can change. To see who holds it right now, check the **Guardian** page of a block explorer such as the [BZE Explorer](https://explorer.getbze.com/guardian).
{% endhint %}

## What the guardian can do

Every action below can also be taken by a governance vote. Each one applies to **everyone** in the same way: none of them can single out your account.

* **Halt trading in a token.** No new orders, swaps, pools or added liquidity with that token, and it can no longer pay fees. You can still cancel your orders, remove your liquidity, and send or withdraw the token. BZE itself can never be halted. See [Halted tokens](usdc-and-retired-tokens.md#halted-tokens).
* **Lower a transfer limit.** It can reduce how much of a token may cross between BeeZee and another chain in a given period, down to nothing. Transfers above the new limit are refused until it resets or governance raises it.
* **Block a token from crossing chains.** That token can't be sent to or received from any other chain. Inside BeeZee it keeps working as usual.
* **Close a route to another chain.** Nothing can be sent or received through that connection. Transfers already on their way are still completed or refunded, and tokens someone tries to send in are refunded on the other chain.
* **Switch off a kind of action.** For example swaps on the DEX, or sending tokens. Any transaction of that kind fails until governance switches it back on.
* **Pause fee conversion and burning.** The network stops converting the fees it collects and stops the automatic burn. Nothing is lost: the coins wait where they are and are handled as soon as the pause is lifted.
* **Halt the whole chain.** The last resort: the chain stops at the next block, so nothing at all can be sent or traded until validators restart it. See [When the chain is halted](#when-the-chain-is-halted).

{% hint style="warning" %}
Some of these brakes can stop you from moving coins for a while, for example closing a route stops withdrawals to that chain, and switching off sending stops transfers. They never take anything from you: when governance lifts them, your coins are exactly where you left them.
{% endhint %}

## What you'll see in the apps

The apps check for these brakes before you sign anything, so you find out on the form itself instead of from a failed transaction:

* **A switched-off action.** The form shows a **"This action is paused on BeeZee for now."** notice and its button is disabled. If the action gets paused while the form is already open, sending it ends with the same message.
* **A closed route or a blocked token.** In the **Deposit** form, a small **stopped** tag marks each closed route, and any token that is blocked or whose routes are all closed. In the **Withdraw** form, the tag marks each destination whose route is closed. When the route or token you picked is stopped, you see **"Transfers on this route are stopped for now."** or **"Transfers of this token to and from other chains are stopped for now."**, and the form can't be sent. A transfer limit lowered to nothing reads **"Transfers out on this route are stopped for now."** or **"Deposits on this route are stopped for now."** (see [Transfer limits](../../using-the-apps/transfer-limits.md)).
* **Halted trading.** The DEX marks the token with a red **Trading halted** badge (see [Halted tokens](usdc-and-retired-tokens.md#halted-tokens)).
* **Paused burning.** On the Burner, the countdown to the next burn is replaced by **"Burning is paused for now"**: coins wait in the burner and are burned right after it resumes, and raffles keep running.

{% hint style="success" %}
**For example.** A gaming guild's **$GUILD** token comes to BeeZee from another chain, and that chain runs into trouble. The guardian closes the route straight away. For the guild's members, $GUILD is tagged **stopped** in the Deposit form and its route in the Withdraw form, but it keeps working inside BeeZee: they can still trade it and send it to each other. Once the other chain is fixed, someone puts forward a proposal to reopen the route, stakers vote it through, and transfers work again.
{% endhint %}

## What the guardian can never do

* **Take, move or spend anyone's coins.** It has no access to any wallet, pool or order, and it can't create new coins.
* **Single out one person.** Every brake works for everyone at once, so it can't freeze your account specifically.
* **Switch anything back on.** It can't lift a trading halt, reopen a route, unblock a token, switch an action back on or resume the burn. Only a governance vote can.
* **Raise a limit.** It can lower a transfer limit, never raise it or create a new one.
* **Stop governance.** Voting, proposals and upgrades can't be switched off, and neither can the votes a DAO needs to act. So governance can always overrule it.
* **Keep its role.** It can't stop governance from replacing or removing it.
* **Halt BZE trading.** BZE can never be halted on the DEX.

## How governance overrides it

Whatever the guardian stops, a governance proposal can undo. Anyone can put one forward, and once BZE stakers vote it through, trading resumes, the route reopens, the action works again, and so on. You can vote on these proposals yourself from the [Staking app](../../apps/staking/governance-voting.md), and follow them on the [BZE Explorer](../../apps/explorer/governance-and-upgrades.md).

If governance disagrees with the guardian itself, it can replace it or remove it in the same way.

## When the chain is halted

Halting the whole chain works like a software upgrade: the network stops at the next block, every wallet and app waits, and **your coins are safe**. Restarting it isn't a vote, because no votes can happen while the chain is stopped. Instead, the **validators** restart it together, usually with a new version that fixes the problem, once validators holding more than two-thirds of the staked BZE are back. The explorer follows the restart live, as it does for an upgrade (see [Governance & Upgrades](../../apps/explorer/governance-and-upgrades.md)).

{% hint style="danger" %}
A chain halt can't be called off once it is sent, not even by the guardian. That is why it is only meant for the case where a running chain would do more harm than a stopped one.
{% endhint %}

## Where to check

The **Guardian** page of the [BZE Explorer](https://explorer.getbze.com/guardian) shows who the guardian is, every brake that is in force right now, what it means for you, and the history of every brake pulled and lifted. Tokens with halted trading are also listed under **Halted denoms** on the explorer's [Parameters page](../../apps/explorer/parameters.md#halted-denoms).

{% content-ref url="usdc-and-retired-tokens.md" %}
[usdc-and-retired-tokens.md](usdc-and-retired-tokens.md)
{% endcontent-ref %}

{% content-ref url="../../apps/staking/governance-voting.md" %}
[governance-voting.md](../../apps/staking/governance-voting.md)
{% endcontent-ref %}
