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

# Any Token as a Fee Token

On BeeZee, almost any token can be used to pay network fees — one created here, or one bridged in from another chain — as long as it has a liquidity pool paired with BZE that holds enough BZE. The network sets that minimum amount of BZE liquidity, and a token whose trading has been paused can't pay fees. The same applies to any custom fees an app charges: those can be collected in that token too. All the people using your app need is your token; they never have to hold BZE, and the blockchain does its work quietly in the background.

With enough liquidity behind it, a token can make the whole chain feel like it was built just for that project — its token pays for everything, everywhere, apart from the network's own staking, which stays in BZE to keep the chain secure.

If a token stops qualifying — its pool shrinks below the minimum, for example — the apps automatically go back to charging fees in BZE for anyone who had picked it, so nothing breaks for your users. Keeping your pool healthy keeps your token working as a fee token.

This is a big deal for builders. It means you can launch a flexible token on a proven, ready-made blockchain and offer apps that feel entirely your own — your token, your brand, your community — without ever running or maintaining the infrastructure yourself. BeeZee works for you and your users behind the scenes.

{% hint style="success" %}
**For example.** Picture that book club's **$PAGE** token. Members open its app, stake $PAGE, join a raffle, send tokens to a friend — and every fee along the way is paid in $PAGE. As far as they can tell, they are using "the $PAGE network," even though BeeZee is quietly doing the work underneath.
{% endhint %}

## A little extra for your community

A token created on BeeZee can ask for a little extra when people pay fees with it. Whoever controls the token can set two things:

* a **network fee surcharge** (shown as **Gas surcharge** in the Token Factory app), which makes the network fee a bit higher when it's paid in the token. It never applies to app fees, and
* a **transfer fee**, a small extra on top of the app fees paid in the token. Plain sends are never charged.

Both extras go to the token's community pool, or are burned when the token has none. Tokens bridged in from other chains can't set them, so paying fees in those never carries an extra.

Nobody is caught by surprise: the apps show these extras next to the token before anyone picks it as their fee token. If someone's balance covers an app fee but not the transfer fee on top, that app fee is simply taken in BZE instead. For how to pick a fee token and what the apps show, see [Fees & Settings](../../using-the-apps/fees-and-settings.md#preferred-fee-token).

{% hint style="success" %}
**For example.** The book club sets a small network fee surcharge on **$PAGE**. Every time a member pays a fee in $PAGE, a little of it lands in the club's community pool. Members who pay their fees in $PAGE are quietly helping fund the club.
{% endhint %}
