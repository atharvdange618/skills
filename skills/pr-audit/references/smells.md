# Fowler code-smell baseline

For the spec + standards pass. A fixed set of smells from _Refactoring_, ch. 3, applied on top of whatever the repo documents.

Two rules bind it:

- **The repo overrides.** A documented repo standard always wins. Where it endorses something a smell would flag, drop the smell.
- **Always a judgement call.** Each entry is a labelled heuristic ("possible Feature Envy"), never a hard violation. Skip anything lint, types, or the formatter already enforce.

Each reads _what it is_ -> _how to fix_. Match against the diff:

- **Mysterious Name** — a function, variable, or type whose name doesn't reveal what it does or holds. -> rename it; if no honest name comes, the design is murky.
- **Duplicated Code** — the same logic shape in more than one hunk or file in the change. -> extract the shared shape, call it from both.
- **Feature Envy** — a method that reaches into another object's data more than its own. -> move the method onto the data it envies.
- **Data Clumps** — the same few fields or params keep travelling together. -> bundle them into one type, pass that.
- **Primitive Obsession** — a primitive or string standing in for a domain concept that deserves its own type. -> give the concept its own small type.
- **Repeated Switches** — the same `switch` or `if`-cascade on the same type recurs across the change. -> replace with polymorphism, or one map both sites share.
- **Shotgun Surgery** — one logical change forces scattered edits across many files. -> gather what changes together into one module.
- **Divergent Change** — one file edited for several unrelated reasons. -> split so each module changes for one reason.
- **Speculative Generality** — abstraction, params, or hooks added for needs the spec doesn't have. -> delete it; inline back until a real need shows.
- **Message Chains** — long `a.b().c().d()` navigation the caller shouldn't depend on. -> hide the walk behind one method on the first object.
- **Middle Man** — a class or function that mostly just delegates onward. -> cut it, call the real target direct.
- **Refused Bequest** — a subclass or implementer that ignores or overrides most of what it inherits. -> drop the inheritance, use composition.
