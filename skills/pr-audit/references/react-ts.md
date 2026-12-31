# React and TypeScript

Read this when the diff touches `.ts` or `.tsx`. The repo's own `AGENTS.md` or `CLAUDE.md` wins when it already covers the same point.

## Runtime boundaries

- API responses, `JSON.parse`, storage, URL params, `postMessage`, and webhook payloads stay `unknown` until narrowed. An `as SomeType` or `any` at those edges is a finding.
- Mutually exclusive UI state (`idle` / `loading` / `error` / `ready`) belongs in a discriminated union, not an optional-property blob.
- Prefer `satisfies` over `as` when the goal is to keep inference. Prefer `as const` unions over `enum` for simple string sets.
- In a `switch` default over a union, assign the value to `never` so a new variant fails the build.
- Parse with the repo's schema library and infer the type from the schema. A hand-written guard that can lie is a finding.
- Keep `T[]` while every operation stays total. Flag `!`, `arr[0] as T`, and "should never happen" throws that a stronger type would remove.

## React state, effects, hydration

- Flag `useEffect` used for a derived render value, event-handler logic, initial state, resetting on prop change (use `key` or move ownership), or data fetching that a router or query layer already owns.
- Transient item feedback (`copied`, `pending`) sinks into the item. Do not lift it into a parent map unless siblings truly coordinate.
- Do not mirror server or query data into local or global client stores.
- Shareable filters, tabs, sort, and pagination belong in URL search params.
- Flag SSR/CSR mismatches that swap an active input after hydration, flip `key`, switch controlled and uncontrolled, or reset form focus or value on mount.

## Data and modules

- TanStack Query: query keys include every variable the query function uses. Normal and infinite queries do not share keys. `invalidateQueries()` is scoped. Optimistic updates roll back on error.
- Shared UI in `components/ui` does not import business modules, call queries, or hardcode product copy.
- A large table, feed, log, or chat transcript with no virtualization is a finding. Streaming a token should not rerender the whole list.
