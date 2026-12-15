---
title: Features
status: draft
updated: YYYY-MM-DD
---

# Features

Domain rules, one document per feature, organised by **domain rather than by repository** — a feature spanning the server and the client is documented once, here.

A feature earns a document when it has rules that are decisions rather than mechanics: how items get chosen, what counts as a failure, when a status changes. Plain CRUD does not need one; the generated API reference already covers it. How something is built goes in [10-architecture/](../10-architecture/); what a term means goes in `../00-overview/glossary.md`.

Start from [.templates/feature.md](../.templates/feature.md).

## Documents

Nothing written yet. One row per feature, added in the same change as the document itself:

| Feature | Status | Summary |
| ------- | ------ | ------- |

## Where the list comes from

There is no generic starting set here — the features are the project. Two sources fill this list:

- A rule that currently lives in one person's head, and that someone has now asked about twice.
- A rule that was argued over before it was implemented. If it took a discussion to arrive at, reading the implementation will not give it back.

Everything else can wait until it is needed.
