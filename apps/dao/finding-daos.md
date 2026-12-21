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

# Finding and Joining DAOs

This page walks you through the DAOs list, the **My DAOs** switch and everything a DAO's page tells you, ending with how to join one.

## The DAOs list

The app opens on the **DAOs** list, every DAO on BeeZee. On a computer it's a table; on a phone each DAO is a card. Either way you'll see:

* **DAO**: its name. Select it to open the DAO's page.
* **Governed by**: **A member list** or **Stakers** (on a phone, "Governed by a member list" or "Governed by stakers").
* **Open proposals**: how many proposals are being voted on right now.
* **Created**: the day it was made.

Above the list you can narrow it down:

* **All**, **Member list** or **Stakers** shows only the kind of DAO you pick.
* **Search by name** finds a DAO by its name. Looking for the book club's DAO? Type part of its name and the list updates as you type. The search looks at names only, so if nothing matches you'll see **No results**.

The list is split into numbered pages, with a line under it like "1–20 of 24 DAOs".

{% hint style="info" %}
**Reduced list.** The list normally comes from BZE Scan, the service behind the explorer. If BZE Scan isn't answering, the app falls back to reading the list straight from the network and tells you so: until it's back there's no search, no type filter and no open-proposal counts, you move through pages with **‹ Prev** and **Next ›**, and **My DAOs** lists only the DAOs you run. **Retry** tries BZE Scan again.
{% endhint %}

## My DAOs

With a wallet connected, a **My DAOs** switch appears above the list, and the table gets a **You** column with your role in each DAO (on a phone, the roles show as pills on each card):

* **Member**: you're on the DAO's member list.
* **Staker**: you stake in one of the rewards the DAO counts votes in.
* **Admin**: you're the DAO's admin.
* **Nominated**: you've been nominated as the DAO's next admin and haven't accepted yet.

Turn **My DAOs** on and the list shows only those DAOs. The type filter and the search still work on it. If you're in none yet, the app says **You're not in any DAO yet**, with a button to turn the switch back off.

## A DAO's page

Select a DAO to open its page. At the top you'll find:

* **All DAOs**, to go back to the list.
* Who governs it: **Governed by a member list** or **Governed by stakers**.
* Its **name**, the day it was **created** and its **description**. A long description is cut short: **View all** opens the whole text.
* The **DAO address**: the DAO's own account, which holds its treasury. Copy it, or open it in the explorer with **Explorer**.

{% hint style="warning" %}
**Names and descriptions are written by each DAO.** Anyone can create a DAO and call it anything, so a name alone doesn't prove who's behind it. Before you send tokens to a DAO or join one, check its **DAO address** against one the group itself has published.
{% endhint %}

Under the header, the page has its tabs:

* **Overview**: who controls the DAO, who votes, your voting power and the treasury. It's described below.
* **Proposals**: the DAO's proposals. The pill on the tab shows how many are being voted on now, out of all it has had (like **1/9**).
* **History**: everything the DAO has done, newest first.
* **Treasury**: the money that moved in and out of the DAO's account.
* **Admin console**: shown only to the DAO's admin, and to an account nominated to take over.

### Who controls it

The **Who controls it** card answers the most important question about any DAO: who can act in its name. It has two boxes.

**Admin** says whether someone can act for the DAO without a vote:

* **No admin**: the DAO belongs to its voters. Nobody can act for it on their own, and every change, payment or rule needs a passed proposal.
* **An account**: one account can run any action as the DAO and change its rules without a vote. That includes spending its treasury, so the box is highlighted as a warning. If that account is yours, it says **You** and points you to the **Admin console** tab.
* **Another DAO**: a parent DAO runs this one. Its proposals can act for this DAO and change its rules, with no vote here. When the parent is itself run by another DAO, the box shows the whole chain of control, like "Guild Treasury → Guild Council → voters of Guild Council", so you can see who decides in the end. If the chain ends at a single account, the box warns you that this account can spend the treasury.

If the DAO has nominated a new admin who hasn't accepted yet, the box says so: the current admin stays in charge until the nominee accepts.

**Voters** says who votes:

* For a member list, the number of members, one vote each.
* For stakers, which token's stakers vote, and that voting power equals stake.

When the DAO has an admin, the voters' passed proposals act as the DAO too, next to the admin. When it has no admin, their proposals are the only way the DAO acts.

If the DAO runs DAOs of its own, they're listed under **SubDAOs**, each with how it's governed and how many proposals it has open.

#### The governance rules

Select **See governance rules** to open the DAO's voting rules:

* **Turnout**: how much must vote for a proposal to count. For a member list it's a share of all members; for stakers, a share of all voting power.
* **Yes**: the share of yes and no votes a proposal needs to pass (abstaining doesn't count either way).
* **Voting time**: how long voting lasts.
* **Expedited**: whether a proposal can ask for a shorter vote that settles early when enough voters say yes, and on what terms. **Not allowed** means every proposal runs its full voting time.
* **Who can propose**: **Anyone**, **Members only**, or (for stakers) **Stakers in the sources below**.
* **Proposal cost**: a fee paid when a proposal is submitted. It's never refunded; the rules say whether it goes to the treasury or is burned. **None** means proposals are free.
* **Deposit**: an amount held while a proposal is open. The rules say whether it's always given back, given back only if the proposal passes, or never given back, and whether a deposit that's kept goes to the treasury or is burned.

The rules change only through a passed proposal or the admin, and open proposals keep the rules they started with.

### Who votes

The **Who votes** card lists the voters themselves.

For a **member list**, you see every member's address, with a **You** pill next to yours. **Show all** opens the full list when it's long.

For **stakers**, you see each staking reward the DAO counts votes in, named as on the DEX: a **Simple reward** with its number, or the token's **Compounded reward** (the one the Communities app calls its [holders pool](../communities/holders-pool.md)). Each row shows the token, how long unstaking takes, how much is staked and a **Stake on DEX** link. Under them, **Total voting power** adds it all up. Tokens the DAO stakes from its own treasury never count.

If nobody can vote yet, the card says **Empty electorate**: the member list is empty, or nobody has staked in the DAO's rewards.

### Your voting power

With a wallet connected, the **Your voting power** card shows where you stand:

* Your role: **Member** or **Not a member** in a member list, **Staker** or **No stake** in a stakers DAO.
* Your vote: **1 vote** as a member, your staked amount as a staker, or **No vote**.
* **On open proposals**: each proposal being voted on, with what your vote counts for on it. As a staker you see your weight on it, and how you voted once you have. As a member you see how you voted (**Yes**, **No** or **Abstain**), **Not voted** if you haven't voted on it yet, or **Can vote** when the app couldn't read your past votes and so can't tell whether you've voted.
* **Your votes here**: your votes on this DAO's earlier proposals.

{% hint style="info" %}
**New stake doesn't count on proposals already open.** Stake you held when a proposal was submitted keeps counting on it; only what you add afterwards waits for the next proposal. When a proposal starts, it takes a snapshot of who can vote and how much each vote weighs, so stake you add afterwards counts on every proposal submitted from then on, but not on the ones already open: the card tells you when only part of your stake counts on a proposal, or none of it. The same goes for members: if you were added after a proposal started, you can't vote on that one.
{% endhint %}

### Treasury

The **Treasury** card lists the tokens the DAO holds, with a total in dollars for the tokens that have a price. With a wallet connected, **Send to treasury** opens a send form already addressed to the DAO, so you can give it tokens.

The **Treasury** tab goes further: every payment in and out of the DAO's account, newest first, with what each one was and a link to it in the explorer. Filter it by kind and by token, or tick **Money in only**.

### History

The **History** tab is the DAO's record, newest first: when it was created and by whom, each proposal that was settled (passed and carried out, rejected, failed or expired), rule changes, name and description changes, member and voter changes, admin nominations and handovers, and every action an admin ran as the DAO. Each entry links to the explorer, and to the proposal behind it when there is one.

## How to join

How you join depends on how the DAO votes.

### A member list

Members are added by a passed proposal, so joining means getting a proposal to add you voted through:

* If the DAO lets **Anyone** propose, its **Who votes** card shows **Request to join**. You see it when your wallet is connected, you're not on the member list yet, and the DAO can take a new proposal right now (it can't while it has no voters, or while it already has as many proposals in voting as it allows). It opens a new proposal that adds you as a member, already filled in. Submit it, and the members vote on it.
* If only members can propose, ask a member to propose adding you. Share your address with them; the proposal they make adds it to the list.

Say you want to join the book club's DAO: search for it by name, open its page and read its rules under **See governance rules**. If anyone can propose, use **Request to join**; otherwise ask one of the members to propose you.

### Stakers

There's nothing to ask: stake the DAO's token in one of the rewards listed under **Who votes**, and you can vote. For the $GUILD DAO, the card lists the guild's compounded reward (its holders pool) and maybe a simple reward or two; **Stake on DEX** opens that reward on the DEX, where you stake. Your stake counts on every proposal submitted after you stake.
