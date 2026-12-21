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

# A DAO for Your Token

A token's community can decide together through a **DAO**: a group with its own treasury that decides by vote. Token Factory can create a DAO voted by the people who stake your token, and it lets the token's admin hand the token to a DAO, so that changes to the token need the DAO's say. If DAOs are new to you, start with [DAOs](../../overview/features/daos.md).

DAOs are created here in Token Factory (see [Creating a DAO](../dao/creating-a-dao.md)) and run in the [BeeZee DAO](../dao/README.md) app, where their voters make proposals and vote.

## Create a DAO for your token

Every token's page has **Create a DAO for TICKER** in its **Rewards** group, and anyone can use it, not only the token's admin. It sets up a stakers DAO: the people who stake the token vote, with voting power equal to their stake.

**Who votes.** The token's rewards where people stake exactly this token and the unstaking lock is at least **5 days** at the time of writing: its **Compounded reward** (the holders pool) and up to **5 Simple rewards** (staking programs) at the time of writing (see [DAO Parameters](../../overview/parameters/dao.md#who-can-vote)). The item lists them, for example **Voted by the stakers of: Compounded reward, Simple reward #12**, with the total staked. If more than 5 simple rewards qualify, the ones with the most stake are used, and the item says so.

* **No reward qualifies yet.** The item says **No reward of TICKER can vote yet**, and what to do:
  * If the token isn't stakable yet, it adds **Make it stakable first (above).**: the **Make TICKER stakable** item just above it creates the compounded reward.
  * If the token has rewards whose lock is too short, it lists each one with its lock and the lock it needs, and links to **Make TICKER stakable**.

  Either way it also links to **Create a simple reward with at least 5 days of lock**. Rewards with a shorter lock can never count, and a reward's lock can't be changed later, so pick a long enough one when you create it.
* **Nobody stakes yet.** The item says **Nobody stakes TICKER yet. The DAO needs an admin until someone does.** You can still create the DAO, but the wizard won't let you pick **Nobody: its voters decide** as its admin, because a DAO without an admin has to be able to vote from day one.
* **A DAO already votes with these stakers.** Every such DAO is listed as **Voted by its stakers:** with a link to it, and the button reads **Create another DAO** instead of **Create**.
* **The token is run by a DAO.** The item adds a line, **This token is run by DAO** and its name. The button doesn't change.

Select **Create** to open the DAO wizard with your token already picked. The **Voters** step starts with the qualifying rewards ticked; you can untick some or tick others, but the token itself is fixed. The other steps, the DAO's name, its admin and its voting rules, are the same as for any DAO.

The **Admin** step asks **Who can change the DAO without a vote?**

* **Nobody: its voters decide**: every change goes through a proposal and a vote. Only possible once someone stakes.
* **Me, for now**: you can act as the DAO while you set it up.
* **Another address or DAO**: a person, or a DAO that oversees this one.

**The creation fee.** Creating a DAO costs a one-time fee, **50,000 BZE** at the time of writing, and you can pay it in your preferred fee token. The review shows the fee, what you pay it in and whether you hold enough before you sign with **Create DAO**. See [DAO Parameters](../../overview/parameters/dao.md#creating-a-dao) for the current amount and where it goes.

Once you confirm in your wallet, the DAO is created and you get a link to it in the DAO app.

{% hint style="info" %}
**Stake counts from the next proposal.** Stake that is in place when a proposal opens counts on it; tokens staked or topped up later only count on proposals opened after that. See [How stake counts in a stakers DAO](../../overview/features/daos.md#how-stake-counts-in-a-stakers-dao).
{% endhint %}

## Hand your token to a DAO

The token's admin can make a DAO the new admin, so that the token is changed only through the DAO. On the token's page, open **Permissions** and choose **Transfer admin**.

1. **New admin address.** Search the DAO by name or paste its address. When the address belongs to a DAO, the dialog shows the DAO's name and number, how it votes (for example **Voted by the stakers of GUILD**) and who controls it: **Controlled by its voters**, or the admin that can act without the DAO's vote. If you haven't created the DAO yet, the hint under the field links to **Create a DAO for TICKER**.
2. **Review.** You see the new admin, that they get admin and you lose it, the DAO's details again and what this means: **From now on, changes to TICKER need this DAO: a proposal its voters pass**, or, when the DAO has an admin, that admin too.

Select **Transfer admin** and confirm in your wallet. It costs only the network fee.

{% hint style="warning" %}
**Check who controls the DAO first.** If the DAO has an admin, that admin can change your token without a vote, just as it can act for the DAO in everything else. For a token only its stakers decide about, hand it to a DAO that shows **Controlled by its voters**.
{% endhint %}

You can also make a DAO the admin from the start: in [Creating a Token](creating-a-token.md#step-3-permissions), choose **Another address** and search or paste the DAO.

## A token run by a DAO

Once a DAO is the admin, the token's **Permissions** section names it, for example **Admin: DAO Honey Guild (#7)**, with how it votes and an **Open the DAO** link. Token Factory then shows no admin actions to anyone: changes to the token happen through the DAO, as a proposal its voters pass, or by the DAO's admin if it has one.

In the [BeeZee DAO](../dao/README.md) app there's no ready-made form for token changes: such a proposal uses the **Custom message (advanced)** action. Once it's made, the proposal's page says in plain words what it will do, for example mint more or set a new admin.

What the DAO can change is what any admin can: it can mint (while minting is on), edit the name and description, set the brand kit and the fee settings, and transfer admin again. A DAO is bound by the same rules as anyone else: if minting was [turned off for good](managing-your-token.md#turn-off-minting-for-good), not even a DAO can mint again.

{% hint style="success" %}
**For example.** The gaming guild wants its players to decide about **$GUILD**. Its holders pool locks staked tokens for 7 days, so on the $GUILD page **Create a DAO for GUILD** shows the guild's stakers as the voters. The founder creates the DAO with **Nobody: its voters decide** as admin and pays the fee in $GUILD. Then, under **Permissions**, the founder chooses **Transfer admin**, finds the new DAO by name, sees **Controlled by its voters** and confirms. From now on, minting more $GUILD or changing its fees needs a proposal the $GUILD stakers pass.
{% endhint %}

{% content-ref url="../dao/creating-a-dao.md" %}
[creating-a-dao.md](../dao/creating-a-dao.md)
{% endcontent-ref %}
