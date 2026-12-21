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

# DAOs

A **DAO** is a group that owns money together and decides by vote. On BeeZee every DAO has its own **treasury**, a shared wallet that nobody holds the keys to. When the group passes a decision, the network carries it out by itself: it pays from the treasury, changes the DAO's rules or members, or acts for a token the DAO runs. No treasurer has to press "send", and nobody can run off with the funds.

You can browse every DAO, vote and make proposals in the [DAO app](https://dao.getbze.com), and create a DAO of your own in the [Token Factory](https://factory.getbze.com/dao/new). The [BeeZee DAO guide](../../apps/dao/overview.md) walks you through the app.

{% hint style="success" %}
**For example.** A book club sets up a DAO for its seven members. Members chip in to its treasury, and when someone proposes "buy next month's books", the others vote. Once the vote passes, the treasury pays the bookshop. Nobody has to trust one person with the club's money.
{% endhint %}

## Two kinds of DAO

When a DAO is created, it picks **who votes**. This can't change later.

* **A member list.** A fixed list of addresses, one vote each: a team, a council, a club. It can have up to **128 members** at the time of writing. Members join and leave through the DAO's own decisions: someone proposes adding or removing them, and the members vote. If a DAO lets anyone propose, the DAO app shows a **Request to join** button to people who aren't members yet.
* **Stakers.** Everyone who stakes in the reward programs the DAO picked, with voting power equal to their stake. A stakers DAO can use up to **5 [staking programs](../../apps/communities/staking-programs.md)** and/or **one [holders pool](../../apps/communities/holders-pool.md)** (called a compounded reward on the DEX and in Token Factory), all staking the same token, each with an unstaking time of at least **5 days** at the time of writing. You join by staking in one of them, on the DEX or in the Communities app, and you leave by unstaking. The DAO's page in the DAO app lists its programs under **Who votes**.

{% hint style="success" %}
**For example.** A gaming guild runs a stakers DAO for **$GUILD**. Members who stake $GUILD in the guild's holders pool vote on the tournament prizes, and the more $GUILD you stake, the more your vote counts.
{% endhint %}

## Proposals and votes

Everything a DAO does starts as a **proposal**: a title, a summary and the actions it will run if it passes, such as paying someone, adding a member or changing the rules. A proposal with no actions is just a text the DAO votes on.

* **Who can propose** is one of the DAO's rules: only its voters, or anyone.
* **Proposing can cost something.** A DAO may ask a **proposal cost**, which you never get back, and/or a **deposit**, which you get back or lose depending on the DAO's rules (for example, kept if the proposal is rejected). The DAO app shows both before you submit.
* **Voting.** Voters pick **Yes**, **No** or **Abstain** until the voting time ends, and they can change their vote to another option until then.
* **The rules are fixed when a proposal opens.** If the DAO later changes its rules or its staking programs, proposals already open are still decided by the rules they started with.

A proposal **passes** when enough voters took part (the **turnout**) and **Yes** got more than the DAO's yes share of the Yes and No votes. Abstain counts for the turnout, not for either side. Yes has to be strictly **more than** that share, so with the usual 50% a tie fails.

### How stake counts in a stakers DAO

* **Stake only counts on proposals opened after it joined.** If you start staking today, you can vote on proposals opened from now on, not on the ones already open.
* **Topping up** doesn't help on open proposals: they count what you had staked when they opened. The extra counts on the next ones.
* **Unstaking during a vote takes your share out.** Your vote on every open proposal loses the stake you removed, and staking again doesn't bring it back on those proposals.

The unstaking time of at least 5 days is what keeps this fair: nobody can vote, unstake and vote again from another wallet during the same vote.

### How members count in a member list

* **New members vote on proposals opened after they joined**, not on the ones already open.
* **A removed member's votes stop counting at once** on every proposal still being voted on, and they don't come back even if the member is added again.

## After the vote

When the voting time is over, the proposal has to be **settled**: one transaction that counts the votes and, if it passed, runs its actions. **Anyone** can settle it, not only members. In the DAO app it shows as **Ready to settle**.

* **All or nothing.** A passed proposal runs all of its actions together. If one of them fails, for example because the treasury is short, none of them happens and the proposal shows **Passed · execution failed**.
* **Retry.** A failed proposal can be retried by anyone for **14 days** after its voting ended, at the time of writing, for example once someone has topped up the treasury. After that it **expires** and never runs.

### Expedited proposals

A DAO can allow **expedited** proposals for decisions that can't wait. They have a shorter voting time, and they can be settled **early**, before the voting time is over, once enough of **all** the DAO's voting power has voted, and enough of it has voted Yes. That's a higher bar than a normal vote, because both are measured against everyone who could vote, not just the people who did.

A stakers DAO's expedited proposal can only settle early **24 hours** after it opened, at the time of writing, so stakers always get time to react. A member list has no such wait: its members are a fixed list with one vote each.

## Who is in charge

A DAO is run in one of two ways:

* **By its voters.** It has **no admin**: every change, every payment, goes through a proposal and a vote.
* **By an admin.** A person, or another DAO, can act for the DAO at once, without a vote. An admin can do **almost anything** the DAO can, including **spending its treasury** and changing its rules and members. What it can't do as the DAO is give another account permission to act for the DAO, pay another account's fees, or use a permission another account gave the DAO: only a proposal the voters pass can do those. The voters can't remove an admin.

An admin hands the DAO over in two steps: it **nominates** a new admin, and the nominee **accepts**. An admin can also hand the DAO **to its voters**, and can't undo it: from then on the DAO has no admin, unless its voters later pass a proposal that nominates one and the nominee accepts. A DAO that is run by another DAO is called its **SubDAO**.

{% hint style="warning" %}
**Check who's in charge before you put money in.** On every DAO's page in the DAO app, the **Who controls it** box shows whether the DAO has an admin and who it is. If it says **No admin**, only its voters decide. If it has an admin, that admin can spend the treasury without asking anyone.
{% endhint %}

## Creating a DAO

Anyone can create a DAO in the [Token Factory](https://factory.getbze.com/dao/new). A short guided form ([Creating a DAO](../../apps/dao/creating-a-dao.md) walks you through it) asks who votes, the DAO's name, who can change it without a vote (nobody, you for now, or another address or DAO) and how decisions are made. Ready-made rule sets get you started, and you can adjust every number.

Creating a DAO costs a one-time **creation fee**: **50,000 BZE**, sent to be burned, at the time of writing (both the amount and where it goes are network settings). Like other feature fees, it can be paid in your preferred fee token (see [Any Token as a Fee Token](fee-token.md)).

A token's page in the Token Factory also offers **Create a DAO for** that token (see [A DAO for Your Token](../../apps/token-factory/dao-for-your-token.md)): a stakers DAO that the token's stakers vote in. Anyone can start one, as long as the token has a reward people stake it in with an unstaking time of at least 5 days; if it doesn't, the page says why and links to creating one.

{% hint style="info" %}
DAO transactions are signed in a way a **Ledger** can't approve yet. To vote, propose or create a DAO, use a software wallet.
{% endhint %}

{% hint style="info" %}
**The numbers here can change.** The member and program limits, the unstaking time, the retry window, the expedited wait and the creation fee are network settings that governance can change. To see what's set right now, open the **DAOs** group on the [Chain parameters](https://explorer.getbze.com/parameters?group=dao) page of the BZE Explorer. [DAO Parameters](../parameters/dao.md) explains each one.
{% endhint %}

## Where to find DAOs

* The [DAO app](https://dao.getbze.com) lists every DAO, with **My DAOs** for the ones you're in. Each DAO has its own page with its treasury, who controls it, who votes, its proposals and its history. See [Finding and Joining DAOs](../../apps/dao/finding-daos.md).
* The [BZE Explorer](https://explorer.getbze.com/daos) shows every DAO and its proposals too. See [DAOs in the explorer](../../apps/explorer/daos.md).

A DAO is also how a community can run itself on BeeZee:

{% content-ref url="building-communities.md" %}
[building-communities.md](building-communities.md)
{% endcontent-ref %}
