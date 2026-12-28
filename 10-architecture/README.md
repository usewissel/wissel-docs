---
title: Architecture
status: draft
updated: 2026-12-28
---

# Architecture

How Wissel is built: the pieces, the shape of each one, and the decisions visible in that shape.

This section describes **how the system is put together**. What it is for belongs in [00-overview/](../00-overview/), the rules of a particular feature in [20-features/](../20-features/), and the reasoning behind a choice in [50-decisions/](../50-decisions/).

Architecture documents have no template on purpose — see [CONTRIBUTING.md](../CONTRIBUTING.md#file-layout).

## Documents

- [system-overview.md](system-overview.md) — the parts of the host and the plugin sandboxes, how a link becomes a file, how signing in works, and the rules every part keeps.
- [plugin-contract.md](plugin-contract.md) — what a plugin is made of, its lifecycle and entry points, every capability of the context with its rules, and how the contract is versioned.
- [main-process.md](main-process.md) — the modules of the main process and which may use which, what holds for the whole app, how the main process runs a plugin (its sandbox and loader page, the channel to it, a run of its `handle` from the user's call to its end, cancelling and stopping it, the DevTools of a plugin loaded from a folder, how its requests, downloads and files are made), how it keeps its own data, how it installs plugins (reading archives and folders, the copies it keeps, developer mode), how it matches a link to them (what a link is, which plugins can fit and in what order), how it asks the user through the picker (the open pickers, the answers it remembers, the thumbnails it fetches), how it serves the host's interface and talks to it (the window's protection, the channel, the mirrored state), the rules kept at each of those points, and what each costs.

## Write these first

- **`system-overview.md`** — the components, how a request travels through them, and how authentication works across them. Write it before the others: each of them assumes it.
- **One document per deployable** — `server.md`, `client.md`, one per application or service. What it is made of, how its parts are allowed to reach each other, and what is switched on globally.
- **`data-model.md`** — the entities, their relationships, and the consequences of how ownership and deletion are wired. Pairs with whichever document owns the schema.

## What makes these documents worth reading

A layout listing is worthless — the reader can open the directory tree. What they cannot see is the rule behind it: which module may import which, what happens by default, what the database does on its own without the application asking, and which constraint everyone is expected to keep but nothing enforces.

Write those. And where the codebase already breaks its own rule, say so in the document rather than quietly describing the intended version — a known exception costs one paragraph, a surprise costs an afternoon.
