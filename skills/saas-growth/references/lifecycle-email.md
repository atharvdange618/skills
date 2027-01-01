# Lifecycle email and onboarding

A lifecycle email goes to one person because of what they have or have not done. It beats a newsletter to everyone. It is often a few days of engineering.

## Activation

Activation is the first real value a user gets. Define it today as one function over the account, such as "scheduled more than 5 appointments". Refine it later. Many users never return after the first session, so shorten the path to that moment first.

## The sequences, in build order

1. **Day 0 and 1**: welcome, then the one step that leads to activation, specific to what the user came for.
2. **Stuck**: names the missing step ("you have not added the tracking code") with instructions.
3. **Mid to late trial** (day 20 of 30): activated users get the value they have received, in their numbers. The rest get two questions, "Do you need more time?" and "What got in the way?", an offer to extend, a real person's reply address, and the charge date.
4. **Week 1 or later**: a second use case, to bring them back.
5. **Annual offer** to settled monthly payers; see [`pricing.md`](pricing.md).

Before automation exists, a hand-written version to each new trial user is enough and teaches more.

## Requiring a card

Asking for a card at trial start usually yields more paying customers early on. Dropping it pays off only once onboarding, email and direct outreach are good.

## Calls and concierge setup

Early on, offer a call to every new user: 80% learning their business, 20% showing the product. Setup help bundled into higher or annual plans raises conversion and lowers churn.

## Sending rules

Send marketing email only with consent, with a working unsubscribe, following the law where recipients live. Make sends idempotent and re-check account state at send time, so an activated or cancelled user never gets the rescue email.

Sources: [introduction](https://training.kalzumeus.com/newsletters/archive/lifecycle_emails_1), [reactivation email](https://training.kalzumeus.com/newsletters/archive/lifecycle_emails_2), [business of SaaS](https://stripe.com/guides/atlas/business-of-saas).
