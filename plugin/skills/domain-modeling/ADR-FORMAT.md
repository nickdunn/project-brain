# ADR Format

Each decision is **one child page under the Decisions page**, titled `NNNN: <short title>` (`0001: Event-sourced orders`). Number by scanning the existing children for the highest number and adding one.

## Template

```md
# {Short title of the decision}

{1-3 sentences: the context, what we decided, and why.}
```

An ADR can be a single paragraph. The value is recording *that* a decision was made and *why*.

## Optional sections

Only when they add real value:

- **Considered Options**: only when rejected alternatives are worth remembering.
- **Consequences**: only when non-obvious downstream effects need calling out.

## When a decision changes

Write a new decision page. In its Considered Options, list the old approach ("we did this, and dropped it, because..."). Then **mark the old page Superseded** (never delete it): prepend `> **Superseded** by [<new title>](<url>)` through the store.

## When to offer an ADR

All three must be true: hard to reverse, surprising without context, and the result of a real trade-off. If any is missing, skip it.

### What qualifies

- Product or scope boundaries, including the explicit no-s.
- Integration or ownership decisions between teams or systems.
- Constraints not visible elsewhere (compliance, contracts, partner limits).
- Deliberate deviations from the obvious path, so nobody "fixes" them later.
- Rejected alternatives when the rejection is non-obvious.

Purely technical decisions (frameworks, schemas, deployment) belong in the code repository's ADRs, not here.
