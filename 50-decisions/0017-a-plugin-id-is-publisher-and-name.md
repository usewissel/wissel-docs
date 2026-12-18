---
title: 0017. A plugin's id is its publisher and its name
status: accepted
updated: 2026-12-18
---

# 0017. A plugin's id is its publisher and its name

## Context

A plugin's session, storage, settings, download folder and history entries all belong to its id, so the id must never change, across updates included ([plugin-contract.md](../10-architecture/plugin-contract.md#the-manifest)). The id also names folders and database keys. Two plugins installed from files may claim the same id.

## Decision

A plugin's id is `publisher.name`: two segments of lowercase Latin letters, digits and hyphens, joined by a dot, such as `example.archive`.

- **The id never carries a version or a platform.** The version is a field of its own; plugins are the same code on every platform.
- **The catalog reserves a publisher for its author**, so that only that author's plugins enter the catalog under it.

## Alternatives considered

- **A reverse domain name**, such as `org.example.archive`. Rejected: it asks authors for a domain, and is longer without being clearer.
- **A single name.** Rejected: two authors would collide on obvious names.
- **The id with a version and a platform**, as in the folder names VS Code gives installed extensions. Rejected: everything bound to the id would be lost on every update, and plugins have no platform.

## Consequences

- An id reads as who made the plugin and what it is.
- The host can keep an installed copy as `id-version` and switch to a new version in one step; that naming is internal to the host.
- How the host treats a plugin installed from a file under a publisher reserved by someone else is still open.
