---
name: saas-growth
description: SaaS pricing, trial conversion, churn, lifecycle email and customer acquisition, from Patrick McKenzie's (patio11) essays. Use when setting or changing prices and plans, writing a pricing page, planning onboarding or retention email, getting the first customers or search traffic, or asking why revenue is flat.
---

# SaaS growth

Revenue is a system with a few multiplied terms. Find the weakest term, then change that one.

## The equation

- Long-run revenue = acquisition × conversion × ARPU ÷ monthly churn.
- LTV = ARPU × gross margin ÷ monthly churn. Work out margin first for products that pay per use (LLM calls, SMS, video): the essays assume COGS under 10%, and that assumption fails there.
- Customer count plateaus at new paying customers per month ÷ monthly churn.
- Gains multiply: +10% acquisition and +10% conversion give +21%.
- Spend at most a third of LTV to acquire a customer. Check payback in months too (CAC ÷ monthly margin per customer), because cash goes out long before it returns.

## Benchmarks (low-touch, self-serve; published 2018)

| Measure | Weak | Normal | Strong |
| --- | --- | --- | --- |
| Trial to paid, no card | well under 1% | ~1% | 2%+ |
| Trial to paid, card required | well under 40% | ~40% | 60% |
| Monthly churn | 7%+ (10%+ threatens the company) | ~5% | 2% |

High-touch (sales-led, about $6K+ a year per account): 10% annual churn is reasonable early, 7% is excellent.

Treat these as rough. The user's own trend beats them.

## Steps

1. **Collect the numbers**: current plans and prices, visitors, trials, paying customers, churn, gross margin, and who the best customers are. Read the codebase for plans, trial rules and emails already sent. Done when each is a value or marked "unknown". Keep unknowns unknown; if most are, the first recommendation is to instrument them.
2. **Name the sales model**, low-touch or high-touch. It decides price points, channels and support. Flag a mismatch between product and model before anything else.
3. **Pick the weakest term**: acquisition, conversion, ARPU or churn. With no product/market fit (few users who would miss it), the work is conversations with users; say so and use the cold start section.
4. **Read the reference for that term**:
   - ARPU, plans, pricing page, annual billing, price tests: [`references/pricing.md`](references/pricing.md)
   - Conversion or churn through email and onboarding: [`references/lifecycle-email.md`](references/lifecycle-email.md)
   - Acquisition, first customers, SEO, purchase funnel: [`references/acquisition.md`](references/acquisition.md)
5. **Recommend** up to three changes, ranked. Done when each states the term it moves, the expected effect labelled as an assumption, how to measure it, and the effort in hours.

Price is usually the cheapest lever to pull, so check it even when the question is about something else.

## Honest by default

Every claim in an offer is true: "limited time" ends, "only by email" stays only by email, a plan limit shown is the limit enforced or a more generous one. Quote the essays' revenue figures as one author's results, never as a forecast for the user.
