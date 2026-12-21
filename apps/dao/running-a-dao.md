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

# Running a DAO

Once a DAO exists, everything about it can change except its address and its type: its name, its rules, who votes and who's in charge. This page shows how, in BeeZee DAO.

There are two ways a change happens:

* **By proposal.** The voters pass a proposal that carries the change. Every DAO can do this, with or without an admin.
* **By its admin.** If the DAO has an admin, the admin makes the change at once from the **Admin console** tab, without a vote.

Which one your DAO uses is shown in the **Who controls it** card on its page (see [Finding and Joining DAOs](finding-daos.md#who-controls-it)). For how DAOs, votes and admins work in general, see [DAOs](../../overview/features/daos.md).

## Changing the DAO by proposal

On the DAO's page, open the **Proposals** tab and select **New proposal**. In the proposal, **+ Add an action** opens the list of things the DAO can do. Those about the DAO itself are under **This DAO** (how proposals work in general is on [Proposals and Voting](proposals-and-voting.md) and [Making a Proposal](making-a-proposal.md)):

| Action                                         | What it does                                                                                     |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| **Edit DAO**                                   | Replaces the name and the description shown on the DAO's page.                                   |
| **Change the voting rules**                    | Changes the turnout, the yes share, the voting time, expedited proposals, who may propose, and the proposal cost and deposit. |
| **Change the members**                         | Adds or removes members of a member list. Paste addresses, or add them from a CSV file.          |
| **Change who votes**                           | Changes which staking rewards a stakers DAO counts votes in.                                     |
| **Change admin**                               | Nominates a person or another DAO to become the DAO's admin. Only for a DAO with no admin.       |
| **Withdraw the pending admin nomination**      | Cancels that nomination before the nominee accepts.                                              |

Only the actions that fit the DAO are offered: a member list has no **Change who votes**, a stakers DAO has no **Change the members**. One proposal can carry several actions, and when it passes they run together, all or nothing.

Writing, submitting, voting on and settling it works as for any other proposal: see [Making a Proposal](making-a-proposal.md) and [Proposals and Voting](proposals-and-voting.md).

### Open proposals keep their rules

A change of rules never touches a vote that's already open: proposals already open are decided by the rules they started with, and only proposals submitted afterwards use the new ones. The same goes for a stakers DAO's rewards: open proposals keep counting the rewards they started with.

Member changes work differently:

* **An added member** votes only on proposals submitted after they're added.
* **A removed member's** votes on proposals still being voted on drop to zero at once.

### Changing the members

**Change the members** works on a member list. The proposal warns you about the two things to know:

* **Removed members stop counting at once.** Their votes on proposals still being voted on drop to zero, and they can't vote on those again, even if they're added back.
* **Added members vote only on proposals submitted after they're added**, not on the ones already open.

A member list always keeps at least one member, and holds up to **128** at the time of writing.

Members can also ask for a change themselves. **Request to join** (on the DAO's **Who votes** card and on the new-proposal page) fills in a proposal that adds your address. It shows only on a member list that lets anyone propose, when you're not a member yet, and only while the DAO can take a new proposal: it has voters and isn't at its limit of open proposals (**10** at the time of writing). **Leave**, on the new-proposal page for a member, fills in one that removes you. It isn't offered to the last member, since a DAO needs at least one.

{% hint style="success" %}
**For example.** A new reader joins the book club. One of the seven members proposes **Change the members** with the new address; once it passes, the club has eight members, and the newcomer votes from the next proposal on.
{% endhint %}

### Changing who votes in a stakers DAO

**Change who votes** works on a stakers DAO. Pick the rewards it should count, as when it was created: one compounded reward (the token's [holders pool](../communities/holders-pool.md)) and up to **5** simple rewards at the time of writing, all staking the same token. A reward you add must unlock no sooner than **5 days** after unstaking; rewards the DAO already uses stay valid whatever their lock.

Tokens the DAO stakes from its own treasury never count as votes. A DAO with no admin must keep voters: at least one reward that someone other than the DAO itself has staked in.

## SubDAOs

A **SubDAO** is a DAO that another DAO runs as its admin: a guild's council that runs a tournament fund, say. In the proposal's action list they're under **SubDAOs**:

* **Create a SubDAO** opens the creation form in a window over the proposal: type, name, voters, rules and review, with no admin step, since the parent DAO is its admin. The creation fee comes from the parent's treasury, and the SubDAO is created when the proposal passes. A stakers SubDAO can start with **None yet** as its voters and get them later; a member list needs at least one member.
* **Manage** *its name* **(SubDAO)** appears for each SubDAO the DAO runs, with two actions:
  * **Run actions as a SubDAO**: pay from the SubDAO's treasury, change its rules or members, and most other things, without a vote in the SubDAO. It acts as the SubDAO's admin, so the same few things the [Admin console](#run-actions-as-the-dao) refuses are refused here too; only a proposal the SubDAO's own voters pass can do them.
  * **Change the admin of a SubDAO**: nominate a new admin for it, withdraw that nomination, or **hand it to its own voters**, after which the parent no longer runs it.

DAOs can nest like this, but a DAO can run actions through at most 5 levels of DAOs, counting itself. The **Who controls it** card on a SubDAO's page shows the whole chain up to whoever decides in the end.

You can also make a SubDAO when you create a DAO in [Token Factory](creating-a-dao.md#admin-who-can-change-the-dao-without-a-vote), by choosing another DAO as its admin.

## The Admin console

A DAO with an admin has an **Admin console** tab, shown only to the admin and to an account nominated to take over. A DAO governed by its voters has no admin, so it has no console.

{% hint style="warning" %}
**An admin can do almost anything as the DAO, at once and without a vote.** That includes spending the whole treasury and changing its rules and members. The voters can't remove an admin: only the admin can hand the DAO over. If you're the admin, keep that wallet safe: if it's lost or stolen, so is control of the DAO.
{% endhint %}

The console opens with **You are the admin of** the DAO, and three cards.

### Run actions as the DAO

Build a list of actions from the same list as proposals (**+ Add an action**), check the summary under **Review**, then select the run button (**Run the action now**, or **Run 3 actions now** for three). The actions run straight away, in order, all or nothing: if one fails, none of them happens. You can do this as often as you like; the voters' proposals keep working alongside.

A few things only a proposal the voters pass can do. The console refuses them:

* giving another account permission to act for the DAO,
* paying another account's network fees,
* using a permission another account gave the DAO.

This is also where an admin creates a SubDAO (**Create a SubDAO**): the creation fee comes from the treasury straight away, so the treasury must hold enough before you run it.

### Change admin

Handing the DAO to someone else takes two steps:

1. **Nominate.** Enter the **New admin**, a person or a DAO, and select **Nominate**. You stay the admin until they accept. One nomination can be pending at a time.
2. **Accept.** The nominee accepts, and becomes the admin at once. You lose every admin power the moment they do.

While a nomination is pending, the card shows who was nominated, and **Withdraw the pending admin nomination** cancels it.

### Change admin to its own voters

This hands the DAO to its voters at once, with no accept step, and you can't take it back: from then on, only proposals its voters pass can change it. It needs voters who can vote right now (at least one member, or for stakers, someone staking in its rewards) and no pending nomination. Tick **I understand I lose every admin power over** the DAO, type **confirm**, and select **Hand to its voters**.

{% hint style="danger" %}
**You can't take it back.** Once you've handed the DAO to its voters, you're no longer its admin, and nothing you do can change that. From then on the DAO has no admin, unless its voters later pass a **Change admin** proposal that nominates one and the nominee accepts.
{% endhint %}

{% hint style="success" %}
**For example.** The guild's founder created its $GUILD DAO with **Me, for now** as admin, before anyone staked. A month later, with plenty of $GUILD staked in the holders pool, the founder opens the **Admin console**, hands the DAO to its voters, and from then on the guild decides everything by vote.
{% endhint %}

## Accepting a nomination

**When you're nominated as a person**, the DAO shows up under **My DAOs** with the **Nominated** role, and its **Admin console** tab shows **You're nominated to run** the DAO. Read the note on what being the admin means, tick it, and select **Accept and become admin**.

**When a DAO is nominated**, its page shows a notice that another DAO nominated it, and its voters accept with a proposal: **Propose accepting** opens one with the **Accept: become the admin of** action filled in. If the nominated DAO has an admin of its own, that admin can accept from its console instead. Until the nominee accepts, the nominating DAO's **Who controls it** card says who is waiting to take over.

A nomination goes **out of date** when a DAO above the nominating DAO (the DAO that runs it, or one further up its chain of control) changes its admin before the nominee accepts. It can no longer be accepted; the card says **Stale**, and whoever is in charge now has to nominate again.

{% hint style="info" %}
DAO transactions are signed in a way a **Ledger** can't approve yet. To run actions, nominate, accept or hand a DAO over, use a software wallet.
{% endhint %}
