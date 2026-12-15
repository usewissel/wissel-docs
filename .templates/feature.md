---
title: Feature name
status: draft
updated: YYYY-MM-DD
---

# Feature name

## Purpose

What user problem this solves, in two or three sentences. Not how it works.

## User flow

The path a user takes, as steps or a Mermaid sequence diagram. Describe observable behaviour only.

## Domain rules

The rules that are decisions rather than mechanics — the ones a reader could not infer by reading the implementation, or could only infer slowly and unreliably. Examples: how items are selected, what counts as a failure, when a status transitions.

Each rule gets its own bullet so it can be quoted and challenged individually.

## Where it lives

- Server: `<repository>/src/modules/<module>/`
- Client: `<repository>/src/modules/<module>/`
- API: the generated reference

Paths only. Endpoints, payloads and field names are never copied here — the generated reference is authoritative and this document would only go stale beside it.

## Open questions

Things deliberately undecided. Delete the section when empty.

## Related

- Links to neighbouring documents: the architecture pages this feature touches, the glossary entries it relies on, the ADR that shaped it.
