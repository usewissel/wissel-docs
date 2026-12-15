---
title: Overview
status: draft
updated: YYYY-MM-DD
---

# Overview

What Wissel is, the words used to talk about it, and how it is split across repositories.

This section is the entry point for someone who has never seen the project. It answers "what am I looking at" — never "how do I change it", which belongs in [10-architecture/](../10-architecture/) and [30-guides/](../30-guides/).

## Documents

- [product.md](product.md) — what the project is, who it is for, what it deliberately is _not_, and where it is heading. The part that survives every rewrite of the code, and the only place the "not" list can live.
- [glossary.md](glossary.md) — the canonical meaning of every domain term, and the difference between the ones that are easy to confuse.
- [repositories.md](repositories.md) — the repositories, the packages they share, the boundary each one is supposed to respect, and the upstream services they depend on.

## Filling them in

All three ship as skeletons: headings, and a line under each saying what belongs there. Replace that line with content, then set `status: active` and a real `updated` date.

Fill them in the order listed — each one uses terms the previous defines. Start [glossary.md](glossary.md) earlier than it feels necessary: the rest of the documentation is unreadable without shared words, and a term the team quietly uses in two senses shows up here first.
