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

# Fees & Settings

The **Settings** toggle sits at the top of every BeeZee app, next to the Wallet button. Open it to fine-tune how the app looks and how you pay your fees.

## Appearance

Flip the **Dark Mode** switch to move between dark and light mode, whichever is easier on your eyes. It changes right away, and your choice sticks the next time you visit.

## Preferred fee token

Every action on BeeZee costs a small network fee. By default that's paid in BZE — but you don't have to stop there. You can choose to pay your fees in **another token instead**. Pick it from the **Preferred Fee Token** list here and click **Save Settings**, and the app takes care of the rest quietly in the background.

The list only offers tokens that can actually pay fees right now. A token qualifies when:

* it has a liquidity pool paired with BZE,
* that pool holds at least a **minimum amount of BZE**, set by the network, and
* trading in it hasn't been paused.

Paused tokens are listed under **Halted denoms** on the BZE Explorer's [Parameters page](../apps/explorer/parameters.md#halted-denoms).

If the token you picked stops qualifying later — say its pool drops below the minimum — your fees are paid in BZE in the meantime, so your transactions keep working. Your choice stays saved: the list marks the token **not usable right now**, and it goes back to paying your fees as soon as it qualifies again.

This is one of BeeZee's signature ideas: with a pool behind it, almost any token can pay the fees, so an app can feel like it was built entirely around that one token.

{% hint style="success" %}
**For example.** A member of that book club sets their preferred fee token to **$PAGE**. From then on, every send, swap, and stake they make is paid in $PAGE — they take part in everything without ever needing to hold BZE, and BeeZee handles the details behind the scenes.
{% endhint %}

### Some tokens cost a little more

A token created on BeeZee can ask a little extra when you pay fees with it. Whoever controls the token decides how much, and the money supports that token's community:

* a **network fee surcharge** — the network fee costs a bit more when this token pays it (the Token Factory app calls this the **Gas surcharge**), and
* a **transfer fee** — a small extra on top of the app fees you pay in this token, like the fee for creating a token or placing an order. Simply sending the token to someone is never charged.

The extra goes to the token's community pool, or is burned when the token has none.

You always see this before you choose. In the **Preferred Fee Token** list, a short note sits next to each token that charges extra, for example *network fee +50% · app fees +1%*. Pick the token and a line under the list spells it out, such as *Paying fees in PAGE costs 50% more network fee, which goes to the PAGE community.* (or *…which is burned.* when the token has no community pool). Tokens with no note charge nothing extra.

When an app shows you an app fee in that token, the line also carries a note like *includes +50% PAGE surcharge*. That is a reminder that the token's surcharge applies to the transaction: the surcharge is only ever added to the network fee, never to the app fee itself. Click the fee to see the network fee the transaction pays alongside it.

### When BZE pays instead

Your fee token pays whenever it can. When it can't, the app fee is taken in BZE instead. For example, when:

* your balance of the token doesn't cover the fee plus the token's transfer fee on top — click the fee in the app to see exactly how it will be charged,
* the token's pool with BZE is too small, or trading in the token is halted, or
* the price in the token's pool with BZE has just jumped sharply — for a short while, fees such as creating a token, a market or a DAO are taken in BZE until the price settles. How big a jump counts is a network setting: see the [DEX Parameters](../overview/parameters/dex.md) page.

To learn more about how this works across the whole network:

{% content-ref url="../overview/features/fee-token.md" %}
[fee-token.md](../overview/features/fee-token.md)
{% endcontent-ref %}

Why some actions cost more than a normal transaction (extra gas and feature fees), and where every fee goes: see [Network Parameters](../overview/parameters/README.md).

## Advanced

{% hint style="info" %}
**For power users, optional.** If you run your own BeeZee node or prefer a specific provider, the **BeeZee Endpoints** section lets you point the app at your own REST and RPC endpoints instead of the defaults. **Validate Endpoints** checks them, **Save Settings** applies them, and **Reset to Defaults** puts everything back. Most people never need to touch this — the app works out of the box.
{% endhint %}
