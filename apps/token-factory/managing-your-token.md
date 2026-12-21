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

# Managing Your Token

**Tokens**, in the top menu, lists every token made with Token Factory, and every one of them has its own page. The page works for any token: anyone can see it and use the actions open to everyone, and the actions that need the token's **admin** only appear for the admin.

## The Tokens directory

Search by name, ticker or token ID, and filter by **All**, **Created by you** or **Stakable**. You don't need a wallet to browse.

* **Created by you** is pinned on top when your wallet is connected: the tokens whose ID carries your address. Each shows who holds admin today: **You are admin**, **Admin is** another address, or **Admin given up**.
* **All tokens** follows, each with whether it's stakable and how much is staked. **Show 20 more** loads the next ones.

Select a token to open its page. Admin rights are checked on the network every time you open one.

## The token's page

At the top you see the token's name and ticker, its token ID with a copy button, and its **Supply**, how much **You hold** and how much is **Staked**, with links to the token in the [Communities app](../communities/token-pages.md) and on the explorer. Badges tell anyone at a glance where it stands:

* **Mintable**: the admin can still mint more.
* **Fixed supply**: minting is turned off for good, so no new tokens can ever be minted. The token can still have an admin who looks after its page (see [Turn off minting for good](#turn-off-minting-for-good)), or the admin was renounced.
* With your wallet connected, your own role: for example **Created by you · you are admin**, or **You are admin** on a token someone handed to you.

Anyone can check the same on the BZE Explorer, where the token's page says **Nobody can create more** once minting is off (see [Tokens](../explorer/tokens.md)).

### Supply

* **Mint tokens** (admin only, while minting is on): select **Mint** to create more of the token, straight to your wallet. The form shows the new total supply. It costs only the network fee.
* **Turn off minting for good** (admin only): fixes the supply for good while you stay the admin. See [below](#turn-off-minting-for-good). Once it's done, the admin sees **Minting is turned off for this token for good** in place of these two items.
* **Burn tokens**: anyone can destroy the tokens they hold, in the [Burner](../burner/burning-tokens.md) app.
* **Run a burning raffle**: **Start raffle** to run one, or, while one is running, its pot, ticket price, win chance, what a winner gets and the time left, with a link to it on Burner. See [Growing Your Community](growing-your-community.md#run-a-burning-raffle).

{% hint style="warning" %}
**Minting more lowers the share every holder owns.** Use it thoughtfully: minting a lot, or often, can shake holders' trust.
{% endhint %}

#### Turn off minting for good

When you're done minting, you can promise your holders that the supply will never grow again, and keep running your token. Select **Turn off…** and a review dialog shows:

* **Ends for good**: minting more of the token, by anyone, ever. No vote, not even governance, can turn minting back on.
* **Stays the same**: you stay the admin; you can still edit the name, logo and description, the brand kit and the fee settings, and transfer admin. Everyone keeps their tokens, and pools, markets and rewards keep running.
* **Supply, fixed from now on**: the total supply as it is today.

To confirm, type the token's ticker exactly and select **Turn off minting**. **Keep minting on** closes the dialog without changing anything. It costs only the network fee. From then on everyone sees **Fixed supply** on the token's page.

{% hint style="success" %}
**The gentler way to a fixed supply.** Renouncing admin also fixes the supply, but you can no longer change anything else either. If you want holders to know no more tokens can ever be made, and still want to update your logo, description, brand kit or fees later, turn off minting instead.
{% endhint %}

{% hint style="danger" %}
**Turning off minting can never be undone**: not by you, not by BeeZee, not by a governance vote. If you might need more tokens later, for example for rewards, mint them first.
{% endhint %}

### Details and look

* **Name, logo, description**: what wallets and the DEX show. Select **View** to see them. The admin can edit the name and description and saves the change on-chain after a review; wallets and explorers pick it up right away. The ticker, token ID and decimals can never change.
* **Get your logo in every wallet**: **View** opens the registry guide; once it's done, the item reads **Listed in the registry ✓**. See [Making It Official](making-it-official.md).
* **Brand kit**: a small preview of the colours and font of the token's Communities page. The admin gets **Edit brand kit**, which opens the brand kit editor, and can remove the kit. See [Making It Official](making-it-official.md#give-it-a-look-the-brand-kit).

### Trading

Where the token can be traded: its liquidity pools and order-book markets, whoever created them (the ones you created are marked), each with a **DEX** link, where you can add or remove liquidity. **Create DEX market** opens a new pool or market. See [Getting It Traded](markets-and-liquidity.md).

#### Fees and community pool

Also in Trading, everyone can see the token's three fee settings. A new token starts with none of them: both rates at 0% and no community pool.

* **Transfer fee**: an extra charged on top of app fees paid in your token, for example a Token Factory creation fee, a DEX order fee or a daily prize fee. It is never charged when people simply send your token to each other or to another chain. Up to 5%.
* **Gas surcharge**: an extra on the network fee when someone pays it in your token. Up to 200%. Other BeeZee apps, such as Communities and the fee token picker, call the same setting the **network fee surcharge**.
* **Community pool**: the address that receives both of these fees, for example your project's multisig. It also receives the **Treasury** share of the swap fees in your token's liquidity pools whenever that share is paid in your token, that is when someone sells your token in the pool. **None** means there is no community pool: the transfer fee and gas surcharge are then burned.

The admin gets **Edit**, which opens a form with **Community pool (optional)** (a regular wallet address, with **Clear** to remove it), **Transfer fee (%, 0 to 5)** and **Gas surcharge (%, 0 to 200)**. **Reset to defaults** sets everything back to no fees and no pool. Before you save, the form lists every change as old → new. Select **Save fee settings** and confirm in your wallet: it costs only the network fee, and the new settings apply right away.

{% hint style="success" %}
**For example.** The book club wants every $PAGE spent on app fees to help the club. Its admin opens **Fees and community pool**, selects **Edit**, pastes the club's multisig as **Community pool**, sets **Transfer fee** to 1% and saves. Now when a member pays an app fee in $PAGE that comes to 100 $PAGE, they pay 101 $PAGE, and the extra 1 $PAGE lands in the club's multisig.
{% endhint %}

{% hint style="warning" %}
**Keep the fees modest.** Your token is most useful when people happily pay fees in it. A high transfer fee or gas surcharge makes paying in your token more expensive than paying in BZE, so people may stop using it to pay fees. Changes also apply at once, so tell your holders before you raise them.
{% endhint %}

### Rewards

**Rewards on TICKER** lists everything paying the token's stakers, the same way as in [Rewards](growing-your-community.md#the-rewards-directory), and anyone can add to it:

* **Compounded reward**: its unstaking lock, minimum stake and status, and each daily prize with **Extend**, plus **Add daily prize** and a **DEX** link to the reward's page. If the token isn't stakable yet, **Make TICKER stakable** has a **Create** button that leads to the compounded reward form.
* **Simple rewards** where people stake this token or its LP shares, each with **Extend**, **Airdrop** once someone stakes it, and a **DEX** link.

**Create a DAO for TICKER** is open to anyone: it creates a DAO voted by the people who stake the token, in its rewards with a long enough lock. See [A DAO for Your Token](dao-for-your-token.md#create-a-dao-for-your-token).

To airdrop to the token's stakers, use **Airdrop tokens**. See [Growing Your Community](growing-your-community.md#airdrop-tokens).

## Permissions

The last section of the page says who the admin is, read live from the network: **Admin: your wallet**, another address, or **Admin renounced**. If the app can't check, it says so and keeps the admin actions hidden until it knows.

When the admin is a DAO, the section names it, for example **Admin: DAO Honey Guild (#7)**, says how it votes and links to it with **Open the DAO**. Changes to the token then go through the DAO. See [A DAO for Your Token](dao-for-your-token.md#a-token-run-by-a-dao).

The admin can mint more (while minting is on) or turn minting off, edit the name and description, set the brand kit, change the fee settings, and transfer or renounce admin. For the admin, this section has two actions.

### Transfer admin

Give admin rights to another address, for example a team multisig, a DAO or another wallet of yours. Enter the **new admin address**, then review: **you lose** every admin power, **they get** the same, and it's **permanent for you**: only the new admin can give it back.

{% hint style="warning" %}
**Triple-check the address.** Sent to the wrong one, it can't be fixed by anyone but that address's owner.
{% endhint %}

### Renounce admin

**Renounce admin** gives up admin for good and turns minting off for good: you can never undo it or edit the token again, nobody can ever mint more, and everyone sees **Fixed supply**. Select **Renounce…** and a review dialog shows:

* **Gone forever**: minting more (renouncing turns minting off for good), editing the name, logo and description, editing the brand kit, transferring admin, and changing the fee settings.
* **Stays the same**: everyone keeps their tokens; pools, markets and rewards keep running; anyone can still burn the tokens they hold on Burner; the fee settings stay as they are.
* **Supply, fixed from now on**, and a check of your setup: whether the description is filled in and the brand kit is set, because once you renounce they stay as they are.

Minting is gone for everyone, forever: nothing can turn it back on. The rest is gone for you; only an admin appointed by a vote of BZE stakers could ever change it again (see below).

To confirm, type the token's ticker exactly and select **Renounce admin**, or **Keep admin** to back out.

{% hint style="info" %}
**Only want a fixed supply?** [Turn off minting for good](#turn-off-minting-for-good) gives holders the same promise and lets you keep looking after your token's page and fees.
{% endhint %}

{% hint style="danger" %}
**Renouncing admin can never be undone**: not by you and not by BeeZee, and minting stays off for everyone, forever. The only thing that can give any Token Factory token a new admin, renounced or not, is a governance vote: BZE stakers can vote on a public proposal to appoint one (see [Voting on Proposals](../staking/governance-voting.md#giving-a-token-a-new-admin)). That admin could edit the name, logo, description, brand kit and fees, but could never mint. It's rare, it's the whole community's decision and it's not a way to get your admin back, so count on everything you haven't set by then, such as a description or brand kit, staying unset. Token Factory never suggests renouncing as a step; only do it when you are sure.
{% endhint %}

{% hint style="success" %}
**For example.** The gaming guild created **$GUILD** with the founder's wallet as admin. Once the guild has a team multisig, the founder opens **Permissions**, chooses **Transfer admin**, pastes the multisig's address and checks it twice. From then on, minting needs the whole team.
{% endhint %}

{% content-ref url="growing-your-community.md" %}
[growing-your-community.md](growing-your-community.md)
{% endcontent-ref %}
