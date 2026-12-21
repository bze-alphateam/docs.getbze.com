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

# Creating a DAO

You create a DAO in [Token Factory](https://factory.getbze.com/dao/new), not in the DAO app: open **Create a DAO** from the Factory's create page, answer a short guided form, pay a one-time fee and sign. Once it exists, you follow it and run it in BeeZee DAO. Want a DAO for your own token, voted by its stakers? Start from the token's page instead: see [A DAO for Your Token](../token-factory/dao-for-your-token.md).

New to DAOs? [DAOs](../../overview/features/daos.md) explains what they are, the two kinds and how votes work. This page walks you through the form.

{% hint style="info" %}
**Before you start.** Connect a software wallet: DAO transactions are signed in a way a **Ledger** can't approve yet. The form keeps a **draft saved in this browser**, so you can leave and come back to it.
{% endhint %}

## The steps at a glance

The form is one numbered list of steps. Each finished step folds into a one-line summary you can reopen with its edit button, and a **Your DAO** panel next to the form keeps your answers and what you'll pay in view.

1. **Type**: who votes in your DAO.
2. **Token** (stakers only): whose stakers vote.
3. **Name**: what it's called.
4. **Members** or **Voters**: the member list, or the staking rewards whose stakers vote.
5. **Admin**: who can change the DAO without a vote.
6. **Rules**: how decisions are made.
7. **Review**: check everything, then create it.

## Type: who votes in your DAO?

Pick one:

* **A member list**: a fixed list of addresses, one vote each. For a team or a council.
* **Stakers**: everyone who stakes in the rewards you pick, with voting power equal to their stake.

This can't change later, so pick the one that fits how your group works.

## Token: whose stakers will vote?

For a stakers DAO, pick the token its voters stake. The list shows the tokens made in Token Factory, each with how much of it is staked. A token nobody stakes yet is marked so: you can still pick it, but the DAO will need an admin until people stake (see the Admin step). A token with no reward that locks for at least **5 days** (at the time of writing) is greyed out with **No reward with a 5+ day lock** and can't be picked.

The form then ticks the token's rewards that can vote for you: its compounded reward (the one the Communities app calls its [holders pool](../communities/holders-pool.md)) and its simple rewards, up to the limit, with the most staked first. If the token has more qualifying simple rewards than a DAO can use, a line under the question says only the ones with the most stake count.

If you arrive from a token's own page (its **Create a DAO for** link) and none of its rewards can vote yet, the form says so and offers two ways forward (shown here for $GUILD): **Make $GUILD stakable**, which creates its holders pool, or **Create a simple reward with at least 5 days of lock**. Come back once one exists.

## Name: what is it called?

Give the DAO a **Name** (like "Page Turners Book Club") and, if you like, a **Description**. A counter under each field shows how much room is left. Both can change later by proposal.

## Members

For a member list, type or paste one address per line. You're added first; remove yourself if you're only setting it up for others. Have the addresses in a spreadsheet? **Import CSV** adds them all. A line under the box counts how many are valid and how many need fixing, and points to each line with a problem, such as an address listed twice.

A member list holds up to **128 members** at the time of writing. Every member gets one vote, and a member added later votes only on proposals submitted after they joined.

{% hint style="success" %}
**For example.** The book club's organiser pastes the seven members' addresses, keeps their own at the top, and moves on.
{% endhint %}

## Voters

For a stakers DAO, this step lists the token's rewards: the **Compounded reward** first, then each **Simple reward** with its number, how long unstaking takes and how much is staked. Tick the ones whose stakers vote. At the time of writing a DAO can use one compounded reward plus up to **5** simple rewards, all staking the same token.

A reward that can't be picked stays in the list, greyed out, with the reason:

* its unstaking takes less than **5 days** (at the time of writing), so stake could leave and vote again from another wallet;
* you've already picked as many simple rewards as a DAO can use.

{% hint style="success" %}
**For example.** The gaming guild picks **$GUILD**. The form ticks the guild's compounded reward, its holders pool, which unlocks after 7 days. A 3-day simple reward the guild once ran for a giveaway is greyed out: its lock is too short to vote.
{% endhint %}

## Admin: who can change the DAO without a vote?

* **Nobody: its voters decide.** Every change goes through a proposal and a vote. This is what most DAOs pick.
* **Me, for now.** You can run anything as the DAO while you set it up, and hand it to its voters later.
* **Another address or DAO.** A person, or a DAO that oversees this one. Search for the DAO by name, or paste an address. A DAO picked here runs your new DAO through its own proposals, and your DAO becomes its **SubDAO**.

**Nobody** needs voters who can vote from day one: at least one member, or for stakers, a picked reward that someone has already staked in. If nobody stakes the token yet, the choice is greyed out with the reason; pick yourself or someone else as admin, and hand the DAO to its voters once people stake.

{% hint style="warning" %}
**An admin can run anything as the DAO, including spending the treasury.** Voters can't remove an admin: only the admin can hand the DAO over. Pick **Nobody** unless the DAO really needs someone in charge. See [Running a DAO](running-a-dao.md) for what an admin can do.
{% endhint %}

## Rules: how are decisions made?

Start from a preset, which fills in every field, then change anything you like. A changed field is marked **Edited** with what it was, and you can reset to the preset.

| Preset              | For                            | In short                                                                                                    |
| ------------------- | ------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| **Small council**   | 3–15 people who act fast       | 3-day vote, 50% turnout, more than half yes; expedited proposals settle once more than half of all members say yes |
| **Simple majority** | Any DAO, calm and predictable  | 7-day vote, 40% turnout, more than half yes, no expedited proposals                                         |
| **Token community** | Stakers DAOs with many voters  | 7-day vote, 33.4% turnout, more than half yes, expedited proposals with 66.7% of all stake, and a deposit that's kept if the proposal is rejected |

**Token community** is offered only to stakers DAOs. Its deposit is a small share of the token's supply, paid in that token.

The fields, group by group:

* **Voting**
  * **Turnout**: the share of all members (or of all voting power) that must vote for a proposal to count.
  * **Yes**: Yes must be **more than** this share of the Yes and No votes. Abstain counts for the turnout only. Because it's "more than", a tie fails at 50%.
  * **Voting time**: how long voting lasts, in hours or days. It must be between **1 hour and 90 days** at the time of writing.
* **Expedited**: switch expedited proposals on to let a proposer ask for a shorter vote that settles early once enough of **all** voters have voted Yes. You set its voting time and its own turnout and yes bars, which must be at least the normal ones. In a stakers DAO an expedited proposal can't settle until **24 hours** after it was submitted (at the time of writing), so its expedited voting time must be at least that long. Off means every proposal runs its full voting time.
* **Who can propose**: **Members only** (or **Stakers only**), or **Anyone**. With **Anyone**, any address can submit, and on a member list people can ask to join with **Request to join**, shown while the DAO can take a new proposal (it has voters and isn't at its limit of open proposals).
* **Proposal cost**: an amount paid when a proposal is submitted, never returned. Choose where it **Goes to**: **Burned** or **The DAO's treasury**. Leave it at 0 for none.
* **Deposit**: an amount held while a proposal is voted on. Choose when it's **Returned** (**Always**, **Only if it passes** or **Never**) and where **Kept deposits go to** (**Burned** or **The DAO's treasury**).

Cost and deposit can be paid in BZE, in the token your stakers stake, or in another coin.

{% hint style="warning" %}
**Price proposals sensibly.** If proposals cost nothing, or the deposit always comes back, anyone who may submit can fill all of a DAO's proposal slots (**10** open at once at the time of writing) and block real decisions. The form warns you when that's the case. It's fine for a council you trust; for a DAO that lets anyone propose, add a cost or a deposit that isn't always returned.
{% endhint %}

## Review

The last step lists everything you chose: type, name, description, voters, admin, the rules in one sentence, who can propose, and the proposal cost and deposit in plain words.

Under them, **What leaves your wallet** shows the **Creation fee**: **50,000 BZE** at the time of writing, and where it goes (the burner at the time of writing; where it goes is a network setting). It's paid in your [fee token](../../overview/features/fee-token.md) when that can be swapped to BZE, otherwise in BZE, and the box tells you whether you hold enough.

A last line reminds you what's permanent: the DAO, its address and its type can't be deleted; everything else can change by proposal.

Select **Create DAO · pay** (the button names the fee) and approve in your wallet. Once the transaction goes through, the DAO is created and the Factory shows it, with its number and ways to open it.

{% hint style="info" %}
**If the wallet seems stuck.** When the transaction was sent but isn't confirmed yet, the form says **Waiting for the chain** and won't send it again: use **Check again**.
{% endhint %}

## A DAO run by another DAO

A **SubDAO** is a DAO that another DAO runs as its admin. There are three ways to get one:

* **From the DAO app.** A DAO creates a SubDAO itself, with the **Create a SubDAO** action in a proposal or in its admin console. The parent pays the creation fee from its own treasury. See [Running a DAO](running-a-dao.md#subdaos).
* **In this form**, by choosing **Another address or DAO** at the Admin step and picking the parent DAO.
* **By a handover**: an existing DAO's admin nominates a DAO, and that DAO's voters accept.

## Where to next

Your DAO shows up in the [DAOs list](finding-daos.md) and, with your wallet connected, under **My DAOs**. Send it some funds with **Send to treasury**, share its page with your group, and start making decisions.

{% content-ref url="running-a-dao.md" %}
[running-a-dao.md](running-a-dao.md)
{% endcontent-ref %}

{% hint style="info" %}
**The numbers here can change.** The creation fee, the member and reward limits, the shortest lock, the voting time range, the open-proposal limit and the expedited wait are network settings. See [DAO Parameters](../../overview/parameters/dao.md) for what each does, and the [Chain parameters](https://explorer.getbze.com/parameters?group=dao) page of the BZE Explorer for today's values.
{% endhint %}
