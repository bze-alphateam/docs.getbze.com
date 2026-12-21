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

# Guides and Strategies

Each flow in Token Factory is useful on its own; combined, they're much more powerful. These guides are proven strategies that chain several flows, step by step. You follow them yourself, at your own pace: there is nothing to start in the app. After each action, the app's Done screen suggests the next step anyway, so you rarely have to look far.

Each step links to the page that explains its flow.

## Launch a community token

From nothing to a token people can buy, stake and find in their wallets. Four steps, about 20 minutes plus the registry review.

1. **Create your token.** Home → **Create a token**. See [Creating a Token](creating-a-token.md).
2. **Let people buy and sell it.** Create a liquidity pool, usually paired with BZE. Home → **Create a DEX market** → **Liquidity pool**. See [Getting It Traded](markets-and-liquidity.md#create-a-liquidity-pool).
3. **Make it stakable.** Create a compounded reward, then add a daily prize so stakers have something to earn. Home → **Create staking rewards** → **Compounded reward** → **Create**. See [Growing Your Community](growing-your-community.md#compounded-reward).
4. **Get your logo in every wallet.** Run the registry guide from your token's page. See [Making It Official](making-it-official.md#get-your-logo-in-every-wallet).

{% hint style="info" %}
**Optional, and permanent: fixing the supply.** Some projects eventually promise that no more tokens can ever be minted, so everyone sees **Fixed supply**. It's not part of the launch. The gentler way is to [turn off minting for good](managing-your-token.md#turn-off-minting-for-good) under **Supply** on your token's page: you stay the admin and can still edit your token's page and fees. Neither way can ever be undone.
{% endhint %}

{% hint style="danger" %}
**Renouncing admin goes further.** It also fixes the supply, but you give up admin for good. A description or brand kit you haven't added by then can never be added. It lives under **Permissions** on your token's page. See [Renounce admin](managing-your-token.md#renounce-admin).
{% endhint %}

## Get noticed by another community

Gift your token to people staking a bigger token, so they discover yours. Two steps, about 5 minutes.

1. **Pick a community and gift.** Your token lands in the wallets of everyone staking theirs: once with Home → **Grow a community** → **Airdrop tokens** → **Stakers of a token**, or every day with **Add daily prize** on their compounded reward in **Rewards**. See [Reach another community](growing-your-community.md#reach-another-community).
2. **Make yours stakable.** The people you reached can stake what they got and earn more of it. See [Compounded reward](growing-your-community.md#compounded-reward).

{% hint style="success" %}
**For example.** The book club gifts 30 days of **$PAGE** to everyone staking **$GUILD**. Because $PAGE is already stakable, guild members who like it stake it too, and keep earning $PAGE from the book club's own daily prize.
{% endhint %}

## Reward liquidity providers

Pay people who add to your pool, so trading stays smooth. Two steps, about 5 minutes.

1. **Let people buy and sell it.** Skip this when your token already has a pool. See [Create a liquidity pool](markets-and-liquidity.md#create-a-liquidity-pool).
2. **Run a 30-day simple reward on the LP token.** People who add to the pool on the DEX stake their LP tokens and earn your token. Home → **Create staking rewards** → **Simple reward**, and pick the pool's LP token as what people stake. See [Simple reward](growing-your-community.md#simple-reward).

{% hint style="success" %}
**For example.** The gaming guild has just created **$GUILD** with a $GUILD/BZE pool. It creates a simple reward, picks the pool's LP token, a daily $GUILD amount and 30 days. A month later, the pool is deeper than ever, and anyone can extend the reward from **Rewards**.
{% endhint %}

{% content-ref url="managing-your-token.md" %}
[managing-your-token.md](managing-your-token.md)
{% endcontent-ref %}
