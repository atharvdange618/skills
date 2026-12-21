# File templates

Heading skeletons distilled from Tabi's [`docs/`](https://github.com/atharvdange618/Tabi/tree/main/docs). Follow the order, drop sections the repo does not have, and keep the header shape: `# Title`, blank line, `> Last updated: YYYY-MM-DD.` plus one sentence on what the file covers, then `---` before the first section where the reference used one.

## tech-stack.md

```markdown
# Tech Stack

> Last updated: YYYY-MM-DD.

## Frontend

| Technology | Version | Role |
| --- | --- | --- |

## Backend

| Technology | Version | Role |
| --- | --- | --- |

## Mobile

(only when a mobile app exists)

## Database

| Technology | Role |
| --- | --- |

<collection or table count line, with the real names>

## Infrastructure & External Services

| Service | Platform | Purpose |
| --- | --- | --- |

## Shared Code

| Path | Contents |
| --- | --- |

(only when packages share types, schemas, or constants)

## Tooling & Testing

| Tool | Role |
| --- | --- |

(lint, format, CI, test runners, as configured)

## Design System

(only when tokens, fonts, or a color palette live in the code: aesthetic, colors with hex values from config, typography, component library)
```

Versions come from lockfiles first, manifests second. A version nobody can pin is written as the manifest range or left blank, never guessed.

## database-design.md

```markdown
# Database Design

> Last updated: YYYY-MM-DD. <Engine and version> via <ORM>. <One line on referencing style.>

---

## Collection Naming

<Model to real collection or table name table. Note any naming surprise, such as a model that is not exported from the index file.>

---

## Entity Relationship Overview

```mermaid
erDiagram
    ...
```

---

## 1. <Entity>

<One or two sentences: what this entity is, how it is read and written, why it matters.>

| Field | Type | Required | Default | Notes |
| --- | --- | --- | --- | --- |

**Indexes:**

| Index | Type | Rationale |
| --- | --- | --- |

**Design decisions:**

- <denormalization, embedding vs referencing, hidden fields, invariants enforced in application code>

---

(one numbered section per entity, in dependency order)

## Cross-Cutting Concerns

### Soft Deletes vs Hard Deletes

### Timestamps

### Cascading Deletions

<delete order as code, and anything that runs after the transaction commits>

### Query Access Patterns Summary

| Query | Collection or Table | Index |
| --- | --- | --- |

### Collection Count

**N collections:** `a`, `b`, `c`.
```

For SQL, the fields table gains Unique and Foreign key notes in the Notes column, and constraints and migrations get their own short section. For a repo with no database, keep the title and write one short section on where state actually lives (files, local storage, in-memory maps, external API) and why.

## architecture.md

```markdown
# System Architecture

> Last updated: YYYY-MM-DD. <Product> is a <one-line description> built with <stack>.

---

## High-Level Overview

```mermaid
graph LR
    ...
```

<deployable units named without hosting detail; that lives in system-design.md. External services with the trust boundary for each.>

---

## Technology Choices and Trade-offs

### Why <choice> (not <alternative>)

<comparison table when a note or decision records one, then the deciding reason, then:>

**Trade-off accepted:** <what it costs>

---

## Request Lifecycle

<sequence diagram in the real middleware or pipeline order>

### Middleware Stack

| Order | Middleware | Scope | Purpose |
| --- | --- | --- | --- |

---

## Server Architecture

### Layered Design

<directory tree with one line per layer, then the rules each layer obeys>

### Error Handling Strategy

### Transactions

(only when the data layer uses them)

<feature flows that are load-bearing, each under its own heading: uploads, notifications, background jobs, agent or webhook entry points>

---

## Client Architecture

### Data Flow

<state domains diagram: server state, UI state, form state, and which tool owns each>

### Component Organization

### Query Invalidation Strategy

---

## Shared Code Strategy

(only when code is shared across packages)

## Security Model

### Authentication Flow

### Authorization Model

### Input Validation

## Testing Strategy

<what exists as configured, with counts of test files. Results only when tests were actually run.>
```

## system-design.md

```markdown
# System Design

> Last updated: YYYY-MM-DD.

## Deployable Units

| Unit | Runtime | Host | Entry point |
| --- | --- | --- | --- |

## Topology

```mermaid
graph LR
    ...
```

## External Services

| Service | Role | Trust boundary | Failure behaviour |
| --- | --- | --- | --- |

(failure behaviour from code: logs instead of sending, retries, queues, hard fails)

## Request Routing

<proxy, rewrite, and routing rules as configured in the repo>

## Local Development Stack

<compose services, replica sets, seeded data, watch sync, exact commands>

## Environment and Secrets

<variable names per unit, which unit holds secrets, what is public by prefix>

## Scaling and Limits

<polling intervals, TTLs, caps, connection limits, queue depths, all read from code. End with what breaks first and what the honest next step is.>

## Reliability

<transactions, idempotency, retries, fallbacks, backups when present>

## Deployment Pipeline

<CI steps, deploy steps, manual steps recorded in notes, in order>

## Cost

(only when a note states pricing or tiers)
```

## documentation.md

```markdown
# <Product>: <one-line description>

> Last updated: YYYY-MM-DD.

<name meaning or origin when the README gives one>

---

## What is <Product>?

<the problem in three or four sentences, from the README or notes>

---

## Core Features

### <Feature>

<what the user does, how the system responds, limits and edge behaviour. One subsection per feature present in routes or UI today.>

---

## Architecture Overview

<short summary in four or five sentences, ending with links to architecture.md and system-design.md>

---

## Database Design

<count line, hottest access pattern, three to five key decisions, link to database-design.md>

---

## Security

<bullets as implemented: authentication, authorization, validation, file handling, secret separation>

## Running Locally

<exact commands from README or package scripts, plus local stack notes>

## Known Issues

(only when the survey found broken config or unimplemented plans the notes describe: the config fact, the plan, and what the code does instead)

```

## decisions.md

```markdown
# Decisions

A log of calls a future reader might question, with the reason for each. Read an entry before you undo it. `architecture.md` covers how the parts fit, and this file covers why.

## Adding an entry

Add a new entry at the bottom with the next number, and never renumber. When a call changes, leave the old entry where it is. Set its status to `Superseded by D-0NN` and write the new call as a new entry. Use this shape:

\```
## D-0NN: Short name of the call

**Date:** YYYY-MM-DD · **Status:** Accepted | Open | Superseded by D-0NN

**Context.** What forced a choice.
**Decision.** What we chose.
**Rejected.** What else we looked at, and why not.
**Consequences.** What this costs, and what it means for future work.
**Revisit if.** The change in the world that would reopen it. Optional.
\```

<when backfilled or consolidated, one paragraph here: which sources it came from, the date, and that entries whose reason nobody recorded say so>

---

## D-001: <name>

**Date:** YYYY-MM-DD (`<short sha>`) · **Status:** Accepted

**Context.** ...
**Decision.** ...
**Rejected.** ...
**Consequences.** ...
```

## project-learnings.md

```markdown
# Project Learnings

> Last updated: YYYY-MM-DD. Entries are grounded in notes, commits, and postmortems recorded in this repo.

## <Lesson title>

<what happened, in plain sentences>

<what it cost or taught, and the rule followed since>

---

## <Next lesson>

...

---

## What Would Be Done Differently

**<Item>.** <one or two sentences from a recorded source>
```

Keep entries to events the repo recorded. A bug fix commit with a long body, a revert, a "never again" comment, and a redesign note are all fair sources. A lesson nobody wrote down anywhere does not enter the file.
