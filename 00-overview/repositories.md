---
title: Repository map
status: draft
updated: YYYY-MM-DD
---

# Repository map

Which repository holds what, what they share, and what they depend on. The document that tells a newcomer where to start reading.

## Repositories

One row each. "Contains" is a sentence, not a directory listing.

| Repository | Contains | Notes |
| ---------- | -------- | ----- |

## Shared packages

Code published separately and consumed by several repositories: what each package holds and who depends on it. Whether something is shared rather than duplicated is a decision — record the reasoning in [../50-decisions/](../50-decisions/) and link to it from here.

## Boundaries

What each repository is allowed to know about the others, and what it is not. This is the part of the map that has value: the rule that is easy to break silently, and the thing that is duplicated on purpose with nothing detecting drift.

## Upstream services

The services the project depends on but does not own — third-party APIs, sibling services from the same team. For each: what it provides, and what stops working when it is unavailable.

Where they run and how they are configured is [../40-operations/](../40-operations/); here it is only what depends on what.

## History

Renames, extractions, merges, repositories that were abandoned rather than deleted. Someone who meets an old name in a commit message, an issue or a stale bookmark should be able to resolve it here — that is the whole purpose of the section.

## Related

- [product.md](product.md) — what all of this is built for.
- [../10-architecture/](../10-architecture/) — how the pieces fit together at run time.
