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

# DAO Parameters

A **DAO** is an organisation that lives on BeeZee: it has its own treasury, and its voters decide together what it does with a proposal and a vote. You create a DAO in [Token Factory](https://factory.getbze.com) and run it in the [DAO app](https://dao.getbze.com). Each DAO picks its own rules, such as who can propose, how long a vote lasts and how many votes a proposal needs. The network settings on this page are the outer limits every DAO's rules have to fit inside. How DAOs work is explained in [DAOs](../features/daos.md). On the BZE Explorer they're under [DAOs](https://explorer.getbze.com/parameters#dao).

{% hint style="info" %}
Values are shown **at the time of writing**. Governance can change them, so check the [Chain parameters](https://explorer.getbze.com/parameters) page or a block explorer for the current ones. The DAO app always reads the current values before you sign.
{% endhint %}

## Creating a DAO

**What it does.** A flat fee for creating a new DAO, paid once when you create it.

**Who it affects.** Anyone creating a DAO. Voting, proposing and running an existing DAO don't pay it.

**At the time of writing:** **50,000 BZE**, or the same value in your preferred fee token.

**Where it goes.** At the time of writing, the **burner**: it's destroyed on the next scheduled burn. Governance can send it to the **community pool** instead.

**Why it exists.** A DAO lives on the network for good. The fee keeps BeeZee free of throwaway DAOs, and while it goes to the burner, every new DAO shrinks the BZE supply a little.

## Who can vote

A DAO takes its voters from one of two places:

* A **Member list** DAO has a fixed list of addresses, one vote each. It suits a team or a council.
* A **Stakers** DAO gives a vote to everyone staking one token, weighted by how much they stake. Its voters come from that token's staking rewards and, optionally, its holders pool.

| Setting                                  | What it does                                                                                                                                    | At the time of writing |
| ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| **Members of a Member list DAO**         | The most addresses a Member list DAO can have.                                                                                                  | 128                    |
| **Staking rewards per Stakers DAO**      | The most staking rewards a Stakers DAO can count its voters from, on top of one holders pool, all for the same token.                            | 5                      |
| **Shortest lock to join a Stakers DAO**  | Staked tokens only count as votes when unstaking them takes at least this long, so nobody can stake, vote and leave straight away.               | 5 days                 |

## Proposals and votes

| Setting                                  | What it does                                                                                                                                                         | At the time of writing    |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------- |
| **Voting period a DAO may choose**       | Each DAO sets how long its proposals are voted on, anywhere in this range.                                                                                           | 1 hour to 90 days         |
| **Proposals open at once**               | The most proposals one DAO can have in a vote at the same time.                                                                                                      | 10 per DAO                |
| **Size of a proposal**                   | The most actions one proposal can carry.                                                                                                                             | 16 actions                |
| **Title and summary length**             | How long a proposal's title and summary can be. Letters outside the Latin alphabet and emoji take up more room, so the limit holds fewer of them.                  | About 140 and 5,000 characters |
| **Time to retry a failed execution**     | If a proposal passes but carrying it out fails, for example because the treasury is short, anyone can try again for this long after the vote ends. Then it expires. | 14 days                   |
| **Earliest early finish**                | A DAO can let urgent proposals finish early once enough voters agree. In a Stakers DAO, that can't happen sooner than this after the proposal was made, so everyone has time to react. Member list DAOs don't wait. | 24 hours |

{% hint style="success" %}
**For example.** The gaming guild creates a Stakers DAO for **$GUILD** and pays the 50,000 BZE fee in $GUILD. Its voters are everyone staking $GUILD in the guild's holders pool and in two of its staking rewards, all of which lock tokens for at least 5 days after unstaking. The guild picks a 7-day vote, well inside the 1-hour-to-90-days range, so a proposal to pay a tournament prize from the treasury opens on Monday and can be settled the following Monday.
{% endhint %}

## Proposal costs

What a proposal costs isn't a network setting: each DAO decides whether making a proposal costs something, whether proposers leave a deposit and when they get it back, and whether those amounts go to the **burner** or to the DAO's own **treasury**. You'll see a DAO's choices on its page in the DAO app before you propose.
