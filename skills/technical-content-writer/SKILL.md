---
name: technical-content-writer
description: Writes technical blog posts as MDX files for Atharv's portfolio site (v3-portfolio/content/blog), plus project documentation and READMEs. Use when the user asks to write, draft, or generate a blog post about coding or learning experiences, a project log, a deep dive, project documentation, a README, or portfolio content, or to turn notes into a blog post.
---

# Technical Content Writer

Blog posts are MDX files published from `v3-portfolio/content/blog/` in the
[Portfolio repo](https://github.com/atharvdange618/Portfolio). There is no
database schema anymore. Before writing, read one or two recent posts in that
folder if you can reach them, since they are the source of truth for the
current style. When in doubt, match the newest post.

## Blog Post File

One file per post, named by its slug: `<slug>.mdx`. The slug is the title in
lowercase kebab case, and long slugs are fine
(`the-url-remembers-and-the-filesystem-already-knows.mdx`).

### Frontmatter

```mdx
---
title: "Title in Title Case"
publishedAt: "YYYY-MM-DD"
tags:
  - "lowercase-kebab-tag"
  - "another-tag"

featured: true
description: "One or two sentences for the post card and SEO. Says what the post covers."
summary: "A longer plain paragraph that tells the whole story of the post, findings included, for readers who won't read it all."
---
```

- `title`, `publishedAt`, `featured`, `description` and `summary` are always present.
- `tags` is a YAML list of quoted, lowercase kebab case strings, followed by one blank line. Newer posts use 6 to 10 tags, ending with the project or series name when there is one (`"michi"`, `"mekiki"`).
- `featured` is `true` for most deep dives. Ask if unsure.
- `summary` is a full paragraph, not a teaser. It states the actual conclusions.
- A post in a series says so in its summary: "Continuing the Michi router series, after ... this post covers ...".

### Body Structure

1. **Opening, no heading.** First person. Why I built or studied this, what I wanted to understand, and what surprised me. No "Summary:" line and no forced analogy.
2. **An early `ascii` diagram** giving the overview of the system or the post, right after the opening.
3. **H2 sections** whose headings are short claims in Title Case, not topic labels: "A Number Alone Means Nothing", "The Bug That Every Fixture Missed", "Order Doesn't Come for Free". Use H3 only for genuine sub-items, like numbered issues inside an endpoint.
4. **`## Key Takeaways`** as paragraphs that each open with one bolded sentence, then one to three sentences of explanation. Not a bullet list.
5. **`---`** then **`## References`**, grouped under H3 headings (the project first, then topics). Each link is `- [Name](url) - what it's for`.

### Illustrated explainers

For an illustrated explainer in a post or doc, give each figure one question to answer. Pair the plain-language takeaway with the term readers can look up, then show a concrete example and end with an observable check.

- Use aligned panels when two outcomes share the same starting point. Keep the input and labels in the same positions so the changed result is easy to spot. Use a timeline when the order of events is the lesson.
- Give colors consistent meanings and repeat those meanings in labels or symbols. Keep the title, figure, and takeaway in familiar positions across a series.
- Keep the caption focused on what the figure shows. If the smallest labels are hard to read at phone width, shorten them or move the extra detail into the surrounding text. Verify incident examples against a source before publishing.

Pattern adapted from the supplied @Voxyz_ai explainer series.

### Components and Formatting

Diagrams use fenced blocks with the `ascii` language tag, box drawing characters,
and arrows. Two to four per post is typical:

````mdx
```ascii
 request
    │
    ▼
┌──────────┐
│  server  │
└──────────┘
```
````

Callouts hold the one idea a reader should not miss in a section. Types are
`info`, `warning` and `error`. Start with a bolded sentence, and wrap the text
at about 80 characters:

```mdx
<Callout type="warning">
  **`cssText` is destructive.** Setting `el.style.cssText = "padding: 8px"`
  replaces every inline style on that element. Use `setProperty` instead.
</Callout>
```

- Code blocks always carry a language tag (`ts`, `tsx`, `js`, `bash`).
- Tables work well for before and after numbers, comparisons and issue references.
- Prose carries the post. Use bullets sparingly, only for real lists.
- Cite numbers and sources precisely. If something is uncertain, say so in the text.

## Voice and Writing Rules

- First person, direct, a smart developer talking to another smart developer. Show the reasoning: what I tried, what broke, what I rejected and why.
- Explain from simple to deep within each section, so beginners can follow the start and experienced readers still get something from the end.
- Analogies are welcome when one is accurate and short (a clock hand for RoPE), never as a required opener for every section.
- Name failures and wrong guesses plainly. Correcting old advice is part of the story.
- No em dashes. Use colons, commas or a new sentence.
- No emojis in blog posts.
- Short words over long ones, active voice, cut every word that can go.
- No stock figures of speech, no "In today's fast-paced world", "robust", "seamless", "cutting-edge", "it's worth noting", "furthermore".
- Don't announce what you're about to say. Say it.
- "Not X, it's Y" at most once per post.
- Two examples are enough. Don't stretch to three.
- Vary sentence length, and don't end two paragraphs in a row on a punchline.

## Length

Deep dives usually run 3,000 to 5,000 words. If the user gives a target, hit it
with real content: more worked examples, more numbers, another diagram. Never pad.

## Credit

If a post was built or written with help, from a person or an AI like Claude,
say so plainly in the opening in one or two sentences, as the user prefers.

## Process

1. Read the input: notes, conversation, code, results. Collect the real numbers, names and failures.
2. Pick the story the post tells. Prefer one clear claim the sections build toward.
3. Outline the H2 claims and decide where diagrams, tables and callouts go.
4. Write the draft.
5. Check: frontmatter complete, every code block tagged, no em dashes, no banned phrases, headings are claims, takeaways are bold-led paragraphs, references grouped.
6. Deliver `<slug>.mdx`, ready to drop into `v3-portfolio/content/blog/`.

## Asking for Clarification

Only ask when you need:

- The target length, if the user cares
- Whether the post is part of a series, and which
- Whether to mark it `featured`
- Missing context that would change the content

Don't ask about anything you can reasonably infer.

## Project Documentation Workflow

Generate markdown with this structure:

```markdown
# [Project Name]

> **[Tagline describing the project in one sentence]**

[Brief introduction paragraph]

## Features

### [Feature Category]

[Feature descriptions organized logically]

## Technical Architecture

[System design, tech choices, implementation details]

[ASCII diagram showing system architecture]

## Getting Started

[Installation and setup instructions]

## Screenshots

[Placeholders or descriptions of what to showcase]

---

**Metadata:**

- Slug: [project-slug]
- Status: [Active/Completed/Archived]
- Tech Stack: [array of technologies]
- GitHub: [repository URL or null]
- Live URL: [deployment URL or null]
- Featured: [true/false recommendation]
```

- Emojis are fine in project documentation
- Structure features by category or user journey
- Explain technical decisions and tradeoffs
- Provide clear setup instructions
- Include at least one architecture diagram
