---
title: Guides
status: draft
updated: YYYY-MM-DD
---

# Guides

Procedures: things you follow, step by step, to get something done.

A guide answers "how do I do this", not "how does this work" — that belongs in [10-architecture/](../10-architecture/) — and not "why is it like this", which belongs in [50-decisions/](../50-decisions/). If a document is being read rather than followed, it is in the wrong section.

Start from [.templates/guide.md](../.templates/guide.md).

## Documents

Nothing written yet.

## Write these first

- **`local-setup.md`** — running the whole stack on a machine that has nothing installed, and what breaks when a piece of it is missing. Every project needs this one, and it pays for itself on the next person's first day.
- **`migrations.md`**, or whatever changes the schema — the commands, the naming, the workflow for one schema change, and every trap the team has already walked into.
- **Releasing** — what triggers a release, what has to pass before it, and how versions relate across repositories.
- **Adding an endpoint, or a new unit of the domain** — the paths that cross several repositories and are easy to leave half finished.

## What makes a guide worth having

Write one after the second time someone is talked through the same procedure. Before that, the steps are still changing and the document will be wrong by the time it is read.

Troubleshooting rows are recorded as failures actually happen — a symptom the reader can recognise, the cause behind it, the exact fix. Invented failure modes are noise: they make the table longer and the real rows harder to find.
