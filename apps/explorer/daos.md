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

A DAO is a group with a shared treasury. Its members vote on what the DAO does, either as a fixed list of members or by the stake they hold. The explorer's **DAOs** page, in the menu at the top, shows every DAO on BeeZee: who runs it, what it holds, its rules and every vote it ever held.

[**Open the DAOs list →**](https://explorer.getbze.com/daos)

## The explorer and the DAO app

The explorer only shows. To create a DAO, propose, vote or settle a proposal, you use the DAO app: every DAO and proposal page on the explorer has an **Open in the DAO app** link that takes you there.

The explorer also remembers more. Once a DAO proposal is finished, anyone can clean it up, which removes it and its votes from the chain to keep the chain light. The DAO app can then no longer show it, but the explorer keeps it: every proposal, every vote and every change to a DAO stays on its pages for good.

{% hint style="info" %}
**Looking for a DAO by name?** Type part of its name in the search box at the top: DAOs show up in the results next to validators and well-known accounts.
{% endhint %}

## The DAOs list

Each row shows the DAO's name and number (for example **CTL Council** #1), a badge when it has proposals open for voting, and:

* **Type**: **Member list** (a fixed list of members, one vote each) or **Stakers** (voting power is the stake in the DAO's reward programs). Hover the tag for a one-line explanation.
* **Admin**: who runs the DAO. **Self-governed** means nobody does: only the DAO's own proposals can change it. Otherwise you see the admin's account, or another DAO when a DAO runs a DAO.
* **Created**: how long ago it was created.

Narrow the list with **All**, **Member list** and **Stakers**.

## A DAO's page

At the top you see the DAO's name, its number, its type and who controls it:

* **Self-governed**, or **Run by** followed by the admin. When the admin is itself a DAO, the explorer follows the chain upwards ("Run by DAO #2, which is run by …") so you see who has the final say.
* **Admin handover pending to** someone, when the admin has offered the role to another account that hasn't accepted it yet.
* The DAO's address, with a copy button, and when it was created.

Four tiles sum it up:

* **Treasury**: what the treasury is worth in US dollars at DEX prices, and how many tokens it holds.
* **Members** (one vote each) for a member-list DAO, or **Voting stake** and in how many programs for a stakers DAO.
* **Proposal cost**: what it costs to put a proposal forward, or **free**, and the deposit asked on top, if any.
* **Voting period**: how long a vote lasts, and whether expedited voting is allowed.

### Treasury

Every token the DAO holds, with its value. **Open the account page** takes you to the treasury's own account page, with all its activity.

### Members or Electorate

For a member-list DAO, the **Members** tab lists every member. For a stakers DAO, the **Electorate** tab lists the reward programs whose stakers vote, with the token staked in each and how much is **Staked now**. For each proposal, the stake that was already in place when it was submitted counts. Stake added afterwards, including top-ups, counts only on later proposals.

### Proposals

Every proposal of the DAO, newest first, with its status and when voting ends or ended. Proposals still in voting carry a live vote bar. Narrow the list with **All** or one of these statuses:

* **Voting**: open for votes.
* **Passed**: it passed and what it asked for was carried out. On the proposal itself the tag reads **Passed (executed)**.
* **Failed to execute**: it passed, but carrying it out failed. Anyone can retry it for a while.
* **Rejected**: it did not get enough votes.
* **Expired**: it passed, carrying it out failed, and nobody retried in time.
* **Cancelled**: the proposer withdrew it.

### Rules

The DAO's voting rules in plain words: the **Quorum** (how much of the voting power must vote), the **Threshold** (how much of the Yes and No votes must be Yes), the **Voting period**, whether **Expedited voting** is allowed and on what terms, **Who can propose** (anyone, or only the DAO's voters), the **Proposal cost** and where it goes, and the **Proposal deposit** and when it is refunded. The DAO's description follows.

### History

Everything that changed in the DAO, newest first: its creation, admin handovers, rule changes, new or departed members, a new name or description, and each time the admin ran actions in the DAO's name. Each line links the transaction that made the change.

{% hint style="success" %}
**Example:** your book club runs its **$PAGE** treasury as a member-list DAO. Before you join, open its page: **Rules** tells you how many members must vote for a payment to pass, and **History** shows who was added or removed, and when.
{% endhint %}

## A DAO proposal

Open a proposal from the DAO's **Proposals** tab. At the top: the status, an **Expedited** tag if it can be settled early, the DAO it belongs to, who proposed it and when.

The tiles show the **Yes**, **No** and **Abstain** votes and the **Turnout**, each as a share of the voting power (while voting is open, "so far"), and when voting ends, ended or the proposal was settled.

The **Overview** tab has:

* **Result**: the checks the proposal is measured against, ticked or not. **Enough turnout** compares the turnout to the quorum; **Yes above the threshold** compares the share of Yes among the Yes and No votes to the threshold. Yes has to be above the threshold, so with a threshold of 50% or more a tie fails. An expedited proposal also shows the bars it needs to be settled early. When voting is over, a note says that anyone can now settle it.
* **Outcome**: how it ended, with the transaction that settled it, and what happened to the deposit: refunded to the proposer, or kept and where it went.
* **What this proposal does**: the actions it runs, in plain words, carried out from the DAO's treasury account. A proposal without actions is a text proposal: it changes nothing on the chain by itself. **From the proposer** opens the text the proposer wrote.

The **Votes** tab lists every vote, with the voter, their choice and its weight, and when they voted. Filter it with **All**, **Yes**, **No** and **Abstain**. If a member left the DAO, or part of a voter's stake left the program, after the vote was cast, the row says how much the vote still counts.

{% hint style="info" %}
**Settling** a proposal is the step that counts the votes once voting is over and, if it passed, carries it out. Anyone can do it in the DAO app.
{% endhint %}

## DAOs elsewhere in the explorer

* **On account pages**, a DAO's treasury is shown as a DAO, not as a person's wallet, with a link to the DAO page. An account that runs DAOs lists them under its name. See [Accounts](accounts.md).
* **In transactions**, everything a DAO does reads in plain words, for example "Proposed a change in DAO #1" or "Ran 2 actions as DAO #1", with the actions it ran listed underneath.
* **On token, validator and governance pages**, an action a DAO took, such as changing a token's admin or voting on a network proposal, shows under the DAO, just as if a person had done it.

{% content-ref url="accounts.md" %}
[accounts.md](accounts.md)
{% endcontent-ref %}
