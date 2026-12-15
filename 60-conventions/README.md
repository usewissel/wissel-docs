---
title: Conventions
status: draft
updated: YYYY-MM-DD
---

# Conventions

The agreements that keep several repositories looking like one project.

Only conventions that tooling does **not** already enforce belong here. Formatting is the formatter's job, linting is the linter's, type checking is the compiler's — to change any of those, change the config, do not write a document about it.

## Documents

Nothing written yet.

## Write these first

### Git flow

Branch naming, commit message format, what gets reviewed, and how a change spanning two repositories is coordinated and merged.

### Releases

What makes a release major rather than minor, whether versions across repositories are meant to track each other, and what has to pass before one goes out.

### API design

Resource naming, pagination, error semantics, and what counts as a breaking change.

### Testing

What must have a test. If the honest answer today is "nothing", that is itself worth recording — deliberate, or overdue?

### Shared code

When something moves into a shared package instead of being duplicated, and what is allowed to be duplicated on purpose.

### Naming

Mostly visible in the code already. Worth writing only where it is contested, or where a domain term and the name used in the code have drifted apart.

## When to write one

Write a convention down when it stops being obvious — when you have explained it twice, or when two parts of the codebase have answered the same question differently. Then add it to the list above.
