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

# Making a Proposal

A proposal asks a DAO's voters to decide something: a title, a summary and, if you like, the actions the DAO should carry out when it passes. This page walks you through the composer in BeeZee DAO. For how a proposal is decided once it's submitted, see [Proposals and Voting](proposals-and-voting.md).

## Who can propose

Each DAO decides who may submit proposals. You'll find it under **See governance rules** on the DAO's page, as **Who can propose**:

* **Anyone**: every account can propose.
* **Members only**: in a member list, only its members.
* **Stakers in the sources below**: in a stakers DAO, only accounts with stake in one of its rewards.

Open the DAO's **Proposals** tab and select **New proposal**. If you certainly can't propose right now, the button is greyed out and says why:

* **Only members can propose**: ask a member to propose it for you.
* **Only stakers can propose**: stake the DAO's token in one of its rewards on the DEX first.
* **Nobody can vote here yet**: the DAO has no voters, so it can't take proposals until it has some.
* **Every proposal slot is in use**: a DAO can have only so many proposals in voting at once (**10** at the time of writing). Wait for one to be settled.

{% hint style="info" %}
DAO transactions are signed in a way a **Ledger** can't approve yet. Use a software wallet to submit a proposal.
{% endhint %}

## Title, summary and expedited

The composer opens with **The proposal**:

* **Title**: what you're proposing, in a line. A counter shows how much room is left (about **140** characters at the time of writing).
* **Summary**: why, and what happens next. **Preview** shows how it will read. Its limit is about **5,000** characters at the time of writing. Letters outside the Latin alphabet and emoji take up more room, so the counters hold fewer of them.
* **Expedited**: shown only when the DAO allows expedited proposals. Turn it on for something urgent: the vote is usually shorter, and it can be settled before its voting time is over once enough of **all** the DAO's voting power has voted and said Yes. The text next to the switch gives this DAO's own numbers. In a stakers DAO, an expedited proposal can't settle early in its first **24 hours** at the time of writing, so a shorter vote than that is simply decided by the normal turnout and yes share when it ends. If the DAO doesn't allow expedited proposals, the composer says so instead.

## Actions

Under **Actions** you list what the DAO does if the proposal passes, in order. They run together when the proposal is settled, all or nothing: if one fails, none of them happen.

Leave the list empty for a **text-only proposal**. Nothing runs when it passes; the vote itself records the DAO's decision, like the book club agreeing which book to read next.

Select **Add an action** to choose one. The **Basics** are:

* **Pay from the treasury**: send tokens the DAO holds to an address. Enter the **Amount** (or **Max** for all of it), pick one of the tokens in the treasury, and the address it goes **To** (it starts with `bze1`). If the treasury holds less than that today, you can still submit, and the composer warns you: if the treasury is still short when the proposal is settled, the payment fails, and the proposal can be retried once the money is there. To pay several people or tokens, add one payment for each.
* **Custom message (advanced)**: any other action, written as JSON. It runs as the DAO, so the DAO must be the one that signs it: put the DAO's address wherever the message names who sends or signs it, and the composer refuses anything else. The composer accepts only the kinds of actions the BZE apps use (a limit of the app, not of the DAO), and a DAO can never settle a proposal itself.

The other groups in the list are for running the DAO itself: **This DAO** (its name and description, its voting rules, its members or the stakers who vote, its admin), **SubDAOs** (creating a DAO it runs, and acting for one), and **Other DAOs** (accepting a nomination to run another DAO). They're described on the [Running a DAO](running-a-dao.md) page.

Fill in an action and select **Add to proposal**. Each action becomes a card saying in plain words what it will do, like "**120 PAGE** to bze1mm…d3sk". You can move cards up and down, edit them, remove them, or **Clear all**. A card that can't be read back says so, and the proposal can't be sent until it's fixed: the app only sends what it can show you.

A proposal can carry up to **16** actions at the time of writing, and it has a size limit too. When your actions near it, a line under the list tells you ("Actions are near the size limit"), and once over, it asks you to remove an action or make one smaller.

## Before you submit

The **Before you submit** card shows what submitting costs, by the DAO's own rules:

* **Deposit**: an amount held while the proposal is open, or **None**.
* **Back to you**: when you get the deposit back: **Always, whatever the result**, **Only if it passes** or **Never**. A deposit that isn't returned is burned or goes to the DAO's treasury, and the card says which. Cancelling your own proposal counts as not passing.
* **Cost**: a fee paid now and never refunded, burned or sent to the treasury, or **None**.

Each is paid in the coin the DAO chose for it, exactly as shown: it is never swapped from your fee token, and the network fee comes on top. **You hold** checks your balance against them. The card also says whether you can propose here and how many proposal slots are in use.

Select **Submit proposal** and approve in your wallet. Before anything is signed, the network checks the proposal: if it would be refused, you see why and nothing is sent. Once it's created, the app opens your new proposal's page, where voting has already begun.

{% hint style="success" %}
**For example.** Maria, a member of the book club's DAO, wants to buy next month's books. She opens **Proposals**, selects **New proposal** and writes the title "Buy next month's books" and a summary with the titles and the bookshop's quote. Under **Actions** she adds **Pay from the treasury**: 120 $PAGE to the bookshop's address. **Before you submit** shows the club's deposit of 10 $PAGE, back to her only if it passes, and no cost. She selects **Submit proposal**, approves in her wallet, and the members can vote.
{% endhint %}

{% hint style="info" %}
**The numbers here can change.** The proposal slots, the action and length limits and the 24-hour wait are network settings that governance can change. See [DAO Parameters](../../overview/parameters/dao.md) for what they do, and the BZE Explorer's [Chain parameters](https://explorer.getbze.com/parameters) page for the current values. Each DAO's own deposit, cost and voting rules are on its page under **See governance rules**.
{% endhint %}

{% content-ref url="proposals-and-voting.md" %}
[proposals-and-voting.md](proposals-and-voting.md)
{% endcontent-ref %}
