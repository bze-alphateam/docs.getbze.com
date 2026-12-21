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

# Proposals and Voting

Everything a DAO does starts as a proposal that its voters decide on. This page shows you how to follow a proposal in BeeZee DAO, vote on it, change your vote, and take it to the end: settling it, retrying it if its actions failed, cancelling it if it's yours, and cleaning it up once it's over. For the rules behind all of this (turnout, the yes share, expedited proposals, how stake and members count), see [DAOs](../../overview/features/daos.md).

{% hint style="info" %}
DAO transactions are signed in a way a **Ledger** can't approve yet. To vote, settle or cancel, use a software wallet. You also need a little BZE (or your fee token) for the network fee.
{% endhint %}

## The Proposals tab

Open a DAO's page (see [Finding and Joining DAOs](finding-daos.md)) and select the **Proposals** tab. It lists every proposal of the DAO, newest first, with the ones still open at the top. Filter them by status:

* **All**: every proposal.
* **Active**: proposals being voted on, and proposals that passed but whose actions failed and can still be retried.
* **Passed**: proposals that passed and whose actions ran.
* **Rejected**, **Expired** and **Cancelled**: proposals that ended that way.

Each row shows the proposal's title, number and who proposed it, its status (with an **Expedited** tag when it can be settled early), how much of the vote is **Yes** and the **turnout** so far, and when voting ends or ended. Select a row to open the proposal.

If BZE Scan, the service behind the explorer, isn't answering, the tab can only show the **Active** proposals, read straight from the network. **Retry** tries BZE Scan again.

The **New proposal** button on this tab opens the composer: see [Making a Proposal](making-a-proposal.md).

## A proposal's page

At the top of a proposal's page you'll find its number, its **status**, an **Expedited** tag if it is one, its title, the DAO it belongs to, who proposed it and, while voting is open, how long is left ("Voting ends in 3 days 4 hours"). **Explorer** opens the same proposal in the BZE Explorer.

### Statuses

| Status | What it means |
| --- | --- |
| **Voting** | Voters can vote. |
| **Can settle early** | An expedited proposal that already has enough votes to pass early. Anyone can settle it now. |
| **Ready to settle** | Voting has ended. The result is decided from the tally as soon as someone settles it. |
| **Passed · executed** | It passed and its actions ran. |
| **Passed · execution failed** | It passed, but its actions failed (for example, the treasury was short), so none of them happened. Anyone can retry until the retry deadline. |
| **Rejected** | It didn't get enough turnout, or enough Yes. Nothing ran. |
| **Expired** | It passed, but its actions kept failing until the retry deadline. Nothing ran. |
| **Cancelled** | Its proposer withdrew it before voting ended. Nothing ran. |

The **Proposals** tab uses the same words, except that it shows an expedited proposal that can settle early as **Voting**. The BZE Explorer calls a passed proposal **Passed (executed)** and a failed one **Failed to execute** (see [DAOs in the explorer](../explorer/daos.md)).

A proposal that has been cleaned up also carries an **Archived** tag: see [Clean up](#clean-up) below.

### What happens next

Right under the header, a card tells you what the proposal is waiting for, with a button when there's something to do:

* **Waiting to be settled**: voting has ended, and the card says whether it passes or is rejected, with its turnout and yes share. **Settle now** settles it.
* **Can settle early**: an expedited proposal over its early-settle bars. **Settle now** settles it as passed.
* **Passed · execution failed**: why the actions failed and until when anyone can retry. **Retry** tries again.
* **Too late to retry**: the retry window closed. **Mark expired** closes the proposal for good.

Once a proposal is finished, the card sums up how it ended (when it was settled, the turnout and yes share, whether its actions ran) and what happened to the deposit.

### Tally

The **Tally** card shows the **Yes**, **No** and **Abstain** votes, and two bars measured against the DAO's rules as they were when the proposal was submitted:

* **Turnout**: how much of the voting power has voted, Abstain included. It needs **at least** the DAO's turnout.
* **Yes**: Yes as a share of Yes and No. Abstain doesn't count here. It needs **more than** the DAO's yes share.

Each bar says **Met**, **Not met yet** while voting is open, or **Not met** when it's over. While voting is open, a line tells you how the proposal would end if voting ended now. The card is updated every 60 seconds while voting.

An expedited proposal shows a second pair of bars, **To settle early**, measured against **all** the voting power, not just the votes cast: the turnout, and **Yes of all members** (in a member list) or **Yes of all voting power** (in a stakers DAO).

### What it does

The actions card says, in plain words, what the DAO will do if the proposal passes, in the order the actions run: for example, "Pay from the treasury" with the amount and the recipient. Its title changes with the outcome: **What it does if it passes**, **What it did**, **What it tried to do** or **What it would have done**. A proposal with no actions is a text proposal: the vote itself is the decision. **Raw messages (JSON)** shows exactly what the DAO will sign, for anyone who wants to check.

### Summary, votes, timeline, deposit

* **Summary**: the proposer's explanation.
* **Votes**: who voted, how and with what weight. Filter it by **All**, **Yes**, **No** or **Abstain**.
* **Timeline**: when it was submitted, when voting ends or ended, when it can be settled early, when it was settled, the retry deadline and, later, when it was cleaned up.
* **Deposit and cost**: what the proposer paid, and what happens or happened to the deposit: back to the proposer, or kept by the DAO's rules and burned or sent to its treasury.

## Voting

The **Your vote** card next to the tally shows what you can do on this proposal. Connect a wallet to see it.

* While you haven't voted, it shows **Not voted** and **Your vote counts for**: your weight on this proposal (one vote as a member, your counted stake as a staker).
* Select **Yes**, **No** or **Abstain**. A short window opens with your weight and what each choice means (**Yes** runs the actions, **No** doesn't, **Abstain** counts your vote for the turnout only). Confirm with **Vote yes**, **Vote no** or **Vote abstain**, then approve in your wallet. On a phone, select **Vote** and pick there.

If you can't vote, the card says why:

* **Not a member**: in a member list, only members vote. You can still settle a proposal when it's ready.
* **Joined after it started**: you became a member after this proposal was submitted. You can vote on every proposal submitted from now on.
* **Can't vote**: in a stakers DAO, you had no counted stake when this proposal was submitted. Your stake counts on every proposal submitted from now on.

When only part of your stake counts, the card says so: "Your … in … doesn't count here: it was added after this proposal started." Stake you already had when the proposal was submitted keeps counting; stake you add later counts only on the next proposals. If you unstake while a vote is open, your vote on it loses the stake you removed.

### Changing your vote

Until voting ends you can change your mind. Once you've voted, the card shows **Voted yes** (or no, or abstain) with your weight, and a **Change vote** button. The window marks your current choice as **Current** and doesn't let you pick it again: choose another option and confirm with **Change to …**. Your new vote replaces the old one. In a stakers DAO, stake you've added since the proposal was submitted still doesn't count on it.

### Vote yes and settle now

On an expedited proposal, your Yes may be the one that lifts it over its early-settle bars. When it is, the card says so ("Your yes … meets the expedite bars, so this proposal can pass right now") and offers **Vote yes and settle now**: one transaction that records your vote and then settles the proposal, so its actions run straight away. The window shows the bars as they'll be with your Yes.

You don't have to: **Only vote yes** (or **Just vote yes** on the card) just votes, and someone can settle it later. If someone else settles the proposal while you're confirming, the app catches it before anything is sent.

In a stakers DAO, an expedited proposal can't settle early in its first **24 hours** (at the time of writing), so the offer appears only after that. A member list has no such wait.

## Settle

A proposal doesn't end on its own: when voting is over, someone has to **settle** it. Settling counts the votes for good and, if the proposal passed, runs its actions in the same transaction, all or nothing. **Anyone** can do it, member or not, and it costs only the network fee.

Select **Settle now** on the card at the top. The window tells you whether it **passes** or is **rejected**, with the turnout and yes share, and warns you if the treasury doesn't hold enough for what the actions pay out. Confirm with **Settle and run** (or **Settle** when nothing will run).

An expedited proposal that shows **Can settle early** can be settled the same way before its voting time is over.

When a proposal is settled, its deposit is released by the DAO's rules: a passed proposal gets it back unless the DAO never refunds deposits (even when its actions fail), a rejected one only if the DAO always refunds them. A kept deposit is burned or sent to the DAO's treasury. The proposal cost is never refunded.

## Retry

If a passed proposal's actions fail, none of them happen, and the proposal shows **Passed · execution failed**. The usual reason is a treasury that's short of what the proposal pays. Anyone can fix the cause (for example, send the missing tokens with **Send to treasury** on the DAO's page) and then retry.

Select **Retry** on the card. The window shows why it failed last time and until when retrying is open. **Retry now** runs the actions again. If they fail again, the proposal stays failed and you can retry later.

Retrying is open for **14 days** after voting ended, at the time of writing. After that the card says **Too late to retry**, and **Mark expired** closes the proposal as **Expired** without running anything.

## Cancel

If you made a proposal, you can withdraw it while voting is open. Select **Cancel this proposal** in the **Your vote** card. The window tells you what happens to your deposit: it comes back only if the DAO always refunds deposits; otherwise it's kept and burned or sent to the treasury. The proposal cost is never refunded. Confirm with **Cancel proposal**, or **Keep it** to change your mind. Cancelling can't be undone.

Once voting has ended, a proposal can't be cancelled any more: it can only be settled.

## Clean up

A finished proposal (executed, rejected, expired or cancelled) still takes up storage on the network with all its votes. With a wallet connected, the card at the top of a finished proposal offers **Clean up**, which anyone can do. It removes the proposal's votes and records from the network. It can take a few transactions: confirm each batch in your wallet, or stop any time and continue later.

Nothing is lost for you: BZE Scan keeps the full history, and the proposal's page then shows it from there with an **Archived** tag. A proposal whose actions failed can't be cleaned up while it can still be retried.

{% hint style="success" %}
**For example.** The book club's DAO votes on "Buy next month's books": one action that pays 120 $PAGE from the treasury to the bookshop. On Monday, Maria opens the proposal from the **Proposals** tab, reads the summary and **What it does if it passes**, and votes **Yes**. Voting ends on Wednesday evening with five of the seven members voting, four of them Yes. On Thursday morning she opens it again: it says **Ready to settle**. She selects **Settle now**, sees that it passes, and confirms **Settle and run**. The bookshop is paid in the same transaction, Maria's deposit comes back, and the proposal reads **Passed · executed**. Had the treasury held only 100 $PAGE, it would read **Passed · execution failed**: after someone sends the missing $PAGE to the treasury, anyone can **Retry** it.
{% endhint %}

{% content-ref url="making-a-proposal.md" %}
[making-a-proposal.md](making-a-proposal.md)
{% endcontent-ref %}
