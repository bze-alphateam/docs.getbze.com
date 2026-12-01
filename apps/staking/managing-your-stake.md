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

# Managing Your Stake

Once your BZE is staked, the [Staking app](https://staking.getbze.com) becomes your home for keeping an eye on it: collecting your rewards, moving your stake around, and unstaking when the time comes. Here is how each part works.

{% hint style="info" %}
**Keep a little BZE in your wallet.** Claiming, unstaking and moving stake each cost a small network fee, paid from your wallet rather than from your stake or rewards. If your wallet cannot cover it, the app tells you before you send anything.
{% endhint %}

## My Validators

**My Validators** lists every validator you have staked with, biggest stake first. Each card shows the validator's commission, how much you have **Staked** (with its approximate US dollar value), and the **Rewards** waiting for you to claim. Three buttons sit at the bottom of each card:

* **Stake**: stake more BZE with this validator. The new amount is added to your existing stake.
* **Unstake**: start getting your coins back (see [Unstaking](#unstaking) below).
* **Move**: move your stake to another validator (see [Moving your stake](#moving-your-stake) below).

This is also the only place where validators that have **stopped earning** show up. The main validator list only shows active validators, but My Validators keeps every validator you still have stake with, so you can always act on it. If one of them is **jailed** (penalised and switched off for misbehaving or being offline) or otherwise inactive, its card is outlined in red, a **Jailed** badge appears when it applies, and a **Not Earning Rewards** box explains what is wrong. Right inside that box, **Move stake** lets you move it to a healthy validator in one step.

To catch trouble even earlier, the [BZE Explorer](../explorer/validator-pages.md) shows a red **Offline** dot as soon as a validator stops signing blocks, before it gets jailed.

{% hint style="warning" %}
**Act quickly when you see "Not Earning Rewards".** Stake with a jailed or inactive validator earns nothing until you move it. Moving it fixes that right away, unless you recently moved stake *into* that validator (see [Redelegation to this validator already in progress](#redelegation-to-this-validator-already-in-progress)).
{% endhint %}

## Claiming rewards

Your rewards build up automatically from the moment you stake, but they do not land in your wallet on their own: you **claim** them yourself. There is no auto-compound on the network, so nothing moves until you say so.

Select **Claim All** next to the My Validators heading (it shows your total pending rewards). The **Claim Staking Rewards** window opens with every validator that has rewards for you, all selected by default. Pick some or all of them (**Select All** and **Deselect All** help), then select **Claim** to collect them in a single transaction.

{% hint style="info" %}
**Want to compound?** Since rewards do not reinvest themselves, compounding is a two-step move: **claim** your rewards, then **stake** them again on top of your existing stake. Do that regularly and your stake, and your future rewards, keep growing.
{% endhint %}

## Unstaking

When you want your coins back, select **Unstake** on the validator's card. In the **Unstake from …** window, enter an amount (the **25%**, **50%**, **75%** and **Max** shortcuts are based on what you have **Staked** with that validator), then select **Unstake** and confirm. This does not return your BZE straight away. It starts the **unbonding period**, a waiting time during which the coins are locked and earn nothing, before they arrive back in your wallet.

{% hint style="warning" %}
**Unstaking is not instant.** The unbonding period is set by the network and can change through governance. The **Unstake** window tells you its current length before you confirm, and once you have a stake the **Your Stake** card on the dashboard shows it too. During that time your coins are locked and earn no rewards. Changed your mind? You can [cancel the unbonding](#cancelling-an-unbonding) before it completes. If you only want to switch validators, **moving your stake** avoids this wait entirely.
{% endhint %}

Everything you are unstaking appears under **Unbonding Delegations**, soonest first. Each entry shows the amount, the time left (for example **5d left**) and the date it **Completes**. Once the wait is over, it is marked **Ready** and the coins are back in your wallet.

### Cancelling an unbonding

Changed your mind while you wait? Select **Cancel unbonding** on an entry under **Unbonding Delegations**, or **Cancel all** to cancel several at once. The **Cancel unbonding** window lists the entries and their total. Confirm, and the coins go back to staking with the **same validator** and start earning rewards again. Select **Keep unbonding** to close the window without changing anything.

* **The whole entry is cancelled.** The app puts back the full amount of each entry you pick, not a part of it.
* **Not while the validator is jailed.** The network refuses to cancel an unbonding from a jailed validator until it is unjailed, so the app disables that entry's button and explains why. **Cancel all** leaves such entries out.
* **Not once it has completed.** An entry marked **Ready**, or about to finish, can no longer be cancelled: the coins are already back, or about to be back, in your wallet.
* **Unstaking again starts over.** If you unstake those coins later, a new, full unbonding period begins.

## Moving your stake

**Moving** your stake (also called **redelegating**) shifts it from one validator to another **without** the unbonding wait: your coins keep earning the whole time. It is the go-to fix when a validator you back goes offline or gets jailed. Select **Move** (or **Move stake**), pick the **Destination Validator** from the list (you can search it by name), enter an amount, then select **Move** and confirm.

The network puts two limits on moving stake. When you hit one, the transaction is refused, nothing is moved, and the app shows a **Transaction Failed** message with the network's explanation:

* **Stake that just arrived has to settle first.** While a move *into* a validator is still settling, you cannot move any stake *out of* that validator. See [below](#redelegation-to-this-validator-already-in-progress) for the details.
* **Only a limited number of moves can be pending at once** between the same two validators. The limit is set by the network. Wait for an earlier move to finish settling, or move a bigger amount in one go.

### "Redelegation to this validator already in progress"

People often run into this message when moving stake. The full text reads:

> redelegation to this validator already in progress; first redelegation to this validator must complete before next redelegation

**What it means, in plain words:** you recently moved stake *into* the validator you are now trying to move stake *out of*, and that earlier move has not finished settling yet. Until it has, the network does not let you move anything away from that validator.

**When you get it:**

* You moved stake from Validator A to Validator B, and now you try to move stake from B to Validator C (or back to A).
* It applies to **all** your stake with B, not only the part you moved there. Even BZE you staked with B directly, long before, cannot be moved away while a move into B is settling.
* It only looks at your own wallet. Moves made by other people never block you.

**Why the network does this:** a validator that breaks the network's rules is penalised (slashed), and the penalty also reaches stake that moved away from it after the offence. So when you move stake from A to B, that stake still answers for anything A did before the move, until the move has settled. If the stake could hop straight on from B to C, it would escape that check. Because the network cannot tell your moved BZE apart from the rest of your stake with B, it holds back every move out of B until it is safe.

**How long it lasts:** a move settles **at most one unbonding period** after you made it. It can be shorter, or even immediate, if the validator you moved away from had already stopped earning (jailed or inactive) at the time. If you made several moves into the same validator, the block lasts until the **last** of them has settled, so each new move into it starts the wait again. The [Unstake](#unstaking) window shows the current length of the unbonding period.

**What you can still do while you wait:**

* **Stake more** with that validator.
* **Unstake** from it. That starts the normal unbonding period, the same as unstaking any other stake.
* **Move more stake into it**, or move stake between your other validators, as long as the validator you move *from* has no move of yours into it still settling.

**What to do:**

1. **Wait** until the earlier move has settled, then try again. Nothing is lost while you wait: your stake keeps earning with the validator it is on, as long as that validator is active.
2. If that validator has been jailed and you do not want to wait, your only other option is to **unstake** from it, which comes with the full unbonding period.

To find out when your move settles, open your address in the [BZE Explorer](../explorer/accounts.md). Its **Activity** shows the move as **Moved stake to …** with its date, and adds **Stake move completed** once it has settled.

{% hint style="success" %}
**Example:** you have had 1,000 BZE staked with Validator B for months. Today you move another 500 BZE to B from Validator A. A few days later you try to move stake from B to Validator C, and the app shows "redelegation to this validator already in progress". That covers all 1,500 BZE, including the 1,000 you staked with B long ago. You can still stake more with B or unstake from it, but no stake can leave B for another validator until the move from A has settled.
{% endhint %}

{% hint style="info" %}
**Planning a move?** Pick your destination carefully: once stake lands on a validator, it stays there for up to one unbonding period before it can move on. If you are moving stake because a validator went offline, move it straight to the validator you really want, not to a stop in between.
{% endhint %}

## A couple of honest notes

{% hint style="info" %}
**This app is for native BZE staking only.** Reward programs for *other* tokens (staking your BZE or project tokens to earn a mix of coins) live in the DEX and Communities apps instead.
{% endhint %}

{% hint style="info" %}
**Your stake is also your vote.** The BZE you have staked gives you a say on network proposals, right here in the app's **Governance** section.
{% endhint %}

{% content-ref url="governance-voting.md" %}
[governance-voting.md](governance-voting.md)
{% endcontent-ref %}

{% content-ref url="../communities/staking-programs.md" %}
[staking-programs.md](../communities/staking-programs.md)
{% endcontent-ref %}

{% content-ref url="staking-your-bze.md" %}
[staking-your-bze.md](staking-your-bze.md)
{% endcontent-ref %}
