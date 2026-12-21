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

# Voting on Proposals

BeeZee is run by its community. Changes to the network, such as a software upgrade, a new setting, a payment from the community pool or lifting an emergency stop, are put to a vote as **proposals**, and the people who stake BZE decide. Your staked BZE is your voting power, and the Staking app is where you use it.

## Finding proposals

Open **Governance** in the Staking app's top menu. When proposals are waiting, a small badge next to it shows how many need your vote (or, without a wallet connected, how many are open). The dashboard also flags them: a card next to the staking APR tells you how many proposals are open or need your vote, with **Vote now** and **All proposals** buttons.

The Governance page has two lists:

* **Open for voting**: proposals you can vote on right now. Each card shows how long is left (**Ends in …**), the current tally, the turnout so far and whether the **quorum** (the minimum turnout) has been **reached**, plus your own vote. Select **View proposal** to read it in full.
* **Finished**: past proposals with their result (**Passed**, **Rejected** or **Failed**), when they ended and their final tally. Select **Show older proposals** to go further back.

A short note at the top of the page explains the rules: how long voting lasts, the turnout a proposal needs, the share of **Yes** it needs to pass, and the **No with veto** limit. These values are set by the network and can change through governance, so the app always shows the current ones (on a phone, tap **How voting works**). You can also check them on a block explorer.

## Reading a proposal

A proposal's page starts with its number, its status (for example **Voting** or **Passed**), its type and its title, along with when voting ends. Below that you will find:

* **What it does if it passes**: a plain-language summary of the change, such as which software version it upgrades to or how many coins it sends from the community pool and to whom. A proposal can make several changes at once, and each one gets its own box with a heading such as **Software upgrade**, **Community pool spend**, **Parameter change** or **Chain change**. Emergency stops are marked **Emergency action**, with a warning sign. **Show technical details** reveals the exact content.
* **Description**: the proposer's own explanation. Select **Show full description** to read all of it.
* **Your vote**: your voting power and your current vote, with buttons to vote.
* **Current tally**: how the votes split so far, and whether the proposal would pass **if voting ended now**, checked against each rule. Once voting is over, it becomes the **Final tally**.
* **Your validators' votes**: how each validator you stake with has voted (shown when your wallet is connected).
* **Timeline**: when the proposal was submitted and when voting started and ends, who proposed it and the deposit behind it.

Select **All proposals** to go back to the list.

## Kinds of proposals you'll see

Besides upgrades, new settings and community pool payments, these are among the changes you'll be asked to vote on. The type at the top of such a proposal may simply read **Other**, so the **What it does if it passes** box is where you see what it is. A **Yes** vote means you want the change to happen.

### Bridge daily limits

Shown under **Chain change**, starting with **Add an IBC limit for…**, **Change the IBC limit of…**, **Remove the IBC limit of…** or **Reset today's counted flow of…**. These set how much of a token can move between BeeZee and another chain over one route to another chain, in each direction, for example "2% out / 2% in per 24 h". Voting **Yes** adds, changes or removes that limit, or clears what has already been counted today so transfers can go through again. See [Transfer limits](../../using-the-apps/transfer-limits.md).

### Lifting an emergency stop

The [guardian](../../overview/features/guardian.md) can pull emergency brakes straight away, but it can never switch them back on: only a vote can. These proposals appear under **Chain change**, and a single proposal often lifts several brakes at once:

* **Allow … to cross chains again**: the token can be sent to and received from other chains again.
* **Reopen transfers on …**: a closed route to another chain opens again.
* **Resume trading of …**: orders, swaps and pools with that token work again.
* **Switch these actions back on: …** (or **Switch every paused action back on**): actions that were switched off, for example swaps or sending tokens, work again.
* **Resume fee conversion and burning**: the network goes back to converting the fees it collects and to its automatic burn.

Voting **Yes** means you think the danger has passed and things can go back to normal.

### Emergency stops by vote

Every brake the guardian can pull can also be pulled by a vote. These proposals are marked **Emergency action** with a warning sign, for example **Halt trading of …**, **Stop … from crossing chains**, **Close transfers on …**, **Lower the IBC limit of …**, **Switch off these actions: …** or **Pause fee conversion and burning**. Voting **Yes** pulls that brake for everyone until another vote lifts it. (A proposal can even stop the whole chain, **Stop the chain at the next block**; the validators restart it, not a vote.) Trading in a token can also be halted by an ordinary proposal, shown under **Chain change** as **Halt trading of …**; it has the same effect.

{% hint style="warning" %}
**These changes happen the moment the proposal passes.** A software upgrade waits for the block it names, but a limit, a brake or its removal takes effect as soon as the proposal passes.
{% endhint %}

### Changing the guardian

Shown as a **Parameter change** of the guardian, with the new address in the table. Voting **Yes** hands the emergency brakes to that address (a single wallet, a multisig or a DAO). An empty value removes the guardian, so that only a vote can pull the brakes. To see who holds it today, check the **Guardian** page of the [BZE Explorer](https://explorer.getbze.com/guardian) (see [Guardian](../explorer/guardian.md)).

### Changing pool fees

Shown under **Chain change** as **Change the fees of … pools**, with one line per pool: its new fee and how that fee is split between **LP Rewards**, **Protocol** and **Buyback & Burn**. A pool's fee is always between 0.1% and 5%. Voting **Yes** applies the new fees and split to those existing pools. See [Liquidity Pools](../dex/liquidity-pools.md).

### Giving a token a new admin

Shown under **Chain change** as **Give control of … to …**, with the token and the new address. Voting **Yes** makes that address the admin of that Token Factory token, even one whose admin was renounced: it can then edit the token's name, logo, description, brand kit and fees, and transfer or renounce admin. If minting was turned off for good, for example because the admin renounced, it stays off: the new admin can never mint.

{% hint style="warning" %}
**This is an emergency path, not a service.** It exists to recover a token's admin when something has gone badly wrong, and the network avoids using it. It is meant only for a token run by a trusted party. Expect such proposals to be rare, and expect any other one to fail.
{% endhint %}

{% content-ref url="../../overview/features/guardian.md" %}
[guardian.md](../../overview/features/guardian.md)
{% endcontent-ref %}

## Who can vote

Anyone who **stakes BZE** can vote. Connect your wallet and the Governance page shows **Your voting power**: the BZE you have staked, and with how many validators.

* **Only active stake counts.** BZE staked with a validator that is jailed or otherwise inactive does not count towards your voting power, and the app tells you how much is left out. Moving that stake to an active validator brings it back (see [Managing Your Stake](managing-your-stake.md)).
* **Votes are counted when voting ends.** Your vote counts with the BZE you have staked at that moment. With nothing staked you can still vote, but your vote has **0 voting power** until you stake.

{% content-ref url="staking-your-bze.md" %}
[staking-your-bze.md](staking-your-bze.md)
{% endcontent-ref %}

## Casting your vote

1. Select **Vote** on an open proposal's card, or pick an option straight from **Your vote** on the proposal's page.
2. Under **How do you vote?**, choose one option:
   * **Yes**: you support the proposal.
   * **No**: you are against it.
   * **No with veto**: you are against it, and you think it is spam or harmful. If enough of the votes are vetoes, the proposal fails, and the app warns you that the proposer's deposit can be burned.
   * **Abstain**: you take no side, but your vote still counts towards the turnout.
3. Select **Continue**. The **Confirm your vote** step shows your choice, your voting power, which vote it replaces and the small network fee.
4. Select **Sign and vote** and approve the transaction in your wallet. Nothing is sent until you approve.

When the vote goes through, a **Vote recorded** message confirms it, along with the time until which you can still change it.

{% hint style="info" %}
**If your vote is not sent**, for example because you rejected it in your wallet, the app says so and nothing changes. Select **Try again** whenever you are ready.
{% endhint %}

{% hint style="success" %}
**Example:** the book club behind $PAGE stakes 2,000 BZE. A proposal to fund a new feature from the community pool opens, and the club agrees with it. They open the proposal, read **What it does if it passes**, select **Yes**, then **Continue** and **Sign and vote**. Their vote counts for all 2,000 BZE they have staked.
{% endhint %}

## Changing your vote

You can change your mind as long as voting is open. Select **Change vote**, pick a different option and confirm it the same way. Your new vote replaces the old one, and the last vote you cast is the one that counts.

Once voting has ended, the network clears individual votes, so the app can no longer show how you voted. A block explorer keeps the full record.

## If you don't vote

You don't have to vote on every proposal. Until you do, **your validator's vote counts for the BZE you staked with them**. If you stake with several validators, each one's vote counts for your stake with it, and stake with a validator that has not voted is not counted. The proposal page shows all of this under **Your validators' votes**.

As soon as you vote yourself, your vote replaces your validators' votes for **all** of your staked BZE.

{% hint style="warning" %}
**Your validator might not vote the way you would.** If a proposal matters to you, cast your own vote: it is the only way to make sure your stake says what you think.
{% endhint %}

{% content-ref url="managing-your-stake.md" %}
[managing-your-stake.md](managing-your-stake.md)
{% endcontent-ref %}
