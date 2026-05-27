# ADR Format

ADRs live in `docs/adr/` and use sequential numbering: `0001-slug.md`, `0002-slug.md`, and so on.

Create the `docs/adr/` directory lazily, only when the first ADR is needed.

## Template

```md
# {Short title of the decision}

{1-3 sentences: what context matters, what was decided, and why.}
```

That is enough for most ADRs. The value is recording that a decision was made and why, not filling out sections.

## Optional sections

Only include these when they add genuine value:

- **Status** frontmatter: `proposed`, `accepted`, `deprecated`, or `superseded by ADR-NNNN`.
- **Considered Options**: Use only when rejected alternatives are worth remembering.
- **Consequences**: Use only when downstream effects are not obvious.

## Numbering

Scan `docs/adr/` for the highest existing number and increment by one.

## When to offer an ADR

All three must be true:

1. **Hard to reverse**: The cost of changing your mind later is meaningful.
2. **Surprising without context**: A future reader will wonder why the choice was made.
3. **Real trade-off**: Serious alternatives existed and one was chosen for specific reasons.

If a decision is easy to reverse, skip it. If it is unsurprising, skip it. If there was no real alternative, skip it.

## What qualifies

- Architectural shape.
- Integration patterns between contexts.
- Technology choices that carry meaningful lock-in.
- Boundary and scope decisions.
- Deliberate deviations from the obvious path.
- Constraints not visible in the code.
- Rejected alternatives when the rejection is non-obvious.