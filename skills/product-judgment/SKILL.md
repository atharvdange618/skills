---
name: product-judgment
description: "Product judgment from Shreyas Doshi's frameworks. Use when deciding what to build or cut, prioritizing features, a backlog or a week's tasks, judging a product or feature idea, writing or reviewing product strategy, running a pre-mortem before a build or launch, or working out why a project keeps slipping."
---

# Product judgment

Make the call on the user's specific bet. Each framework below is a lens for finding what is true about this product; the answer to "what should we do" is a named feature, segment or cut.

Read the repo, README and notes first. Label each claim about users or the market as **seen** (you can point to it) or **guess**. Guesses that would flip the decision go to the user as questions. For gathering that evidence, use `customer-research`.

Pick the branch that matches the request.

## Reframe an abstract question

"Wide or deep", "platform or point tool", "CAC or LTV" let everyone sound smart without knowing a customer. Restate it as: which specific feature will make which specific person buy and stay? Answer that one.

## Judge an idea or feature

Answer in order, and stop at the first that fails:

1. Who is it for, and what problem do they have?
2. Where does that problem rank against their other problems? This is the **Customer Problem Stack Rank**. Solving a real problem ranked seventh gets polite interest and no adoption. Any problem sounds urgent while you are talking about only that problem, so the rank has to come from asking the customer to order the whole list.
3. What is different about this answer, that a competitor can't copy quickly?
4. How will those people hear about it?
5. What will we now have to keep? Each shipped feature gets defended and maintained, and it narrows later choices.

End with a plain verdict. The three that reviews tend to dodge: "this problem isn't important", "there is no differentiation here", "we can build it but can't sell it".

## Prioritize a roadmap or backlog

Ask "is this the best use of the time?" in place of "is this worth doing?". Ranking by return on effort puts time in the denominator, so quick wins fill the plate and the one large, unclear bet never gets picked.

- Name that large bet out loud, even when it is the hardest item to scope.
- Set the split before picking items. Doshi's example: 60% incremental features, 30% one or two big bets, 10% stability. Adjust to the product's stage.
- Treat ICE and similar scores as a rough check across a handful of comparable features. Compare what is given up, in words; a number for opportunity cost is false precision.
- Match the stage: exploring, expanding and extracting call for different goals and measures.

## Prioritize a person's tasks (LNO)

Sort each task:

- **Leverage**: returns 10x or more. Do it at full quality, at the best hour of the day.
- **Neutral**: returns about what you put in. Do it well enough.
- **Overhead**: returns less. Do the minimum.

The same task type can be any of the three: a bug report for a data-loss bug is L, one for a stray margin is O. An L task the user keeps putting off is usually frightening more than it is long, so offer its first small piece.

## Write or review strategy

A strategy answers three questions rigorously: which customer segments, what differentiation for them, how we reach them. Cut segments along lines that change how people use this product; company size and industry rarely do.

## Pre-mortem

Before a large build or launch, state: "It is six months on and this has failed." List causes under:

- **Tigers**: threats that will hurt us.
- **Paper Tigers**: threats others may fear that we don't, with the reason.
- **Elephants**: things nobody is saying.

Draft the list from the code and plan, then ask the user what you missed. With a team, each person writes alone and in silence before reading the others and voting. Finish with an action table for the worst Tigers and Elephants only: the concern word for word, one owner, and the step that lowers its odds or limits its damage. Say which risks we choose to live with.

## A project keeps slipping

Check the cause before fixing execution. A fix that was applied and did not hold points to one of:

- **Strategy**: no one knows it, or people follow different ones.
- **Culture**: what gets rewarded works against what is needed.
- **People**: two of them can't work together.

Real execution problems exist (old infrastructure, a missing skill); name the evidence if you call it one.

When two people argue past each other, check the level each is on: **impact** (what it does for customers and the business), **execution** (getting it shipped) or **optics** (making the work visible). Say which level the decision needs.

## Biases to name when you see them

- Building what is easy for us to build today.
- Building before understanding the problem, to stay in motion.
- Keeping something because we built it.
- Proposing what the person in charge will approve.
- Reaching for the framework or metric we already like.
- Ignoring a rare outcome that would be a disaster.

"Move fast" and "build carefully" both fail as rules. Decide from this case.

## Sources

- [Lenny's Podcast interview](https://www.lennyspodcast.com/shreyas-doshi-on-pre-mortems-the-lno-framework-the-three-levels-of-product-work-why-most-execution-problems-are-strategy-problems-and-roi-vs-opportunity-cost-thinking/): pre-mortem, LNO, levels, execution problems, opportunity cost
- [Pre-mortems](https://medium.com/@shreyashere/how-to-use-pre-mortems-to-prevent-problems-blunders-and-disasters-6ecc6df6e22a)
- [Frameworks thread](https://threadreaderapp.com/thread/1399042778613485578.html): stack rank, strategy questions, stages
- [Get to the Core of the Thing](https://shreyasdoshi.substack.com/p/get-to-the-core-of-the-thing)
- [The Problem with Product Reviews](https://shreyasdoshi.substack.com/p/the-problem-with-product-reviews)
- [The Product Builder's True Journey](https://shreyasdoshi.substack.com/p/the-product-builders-true-journey): biases, attachment
- [Product Sense in the AI age](https://shreyasdoshi.substack.com/p/why-product-sense-is-the-only-product): empathy, simulation, strategy, taste, creative execution
