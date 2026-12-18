---
title: 0014. The host keeps its data in SQLite
status: accepted
updated: 2026-12-18
---

# 0014. The host keeps its data in SQLite

## Context

The host keeps data between runs: the installed plugins, their settings and storage, the download queue and the history, the choices the user asked the picker to remember, and the last revocation list. The history grows with every download, and the queue changes many times a second while downloads run.

This data belongs to the main process; the interface and the plugins reach it only through the main process ([system-overview.md](../10-architecture/system-overview.md)).

## Decision

The host keeps its data in one SQLite database in the app's data folder, opened by the main process.

- **`node:sqlite`, built into Node**, is the driver, if the Node inside Electron provides it. Otherwise `better-sqlite3`.
- **The schema is versioned** with the host's own numbered migrations, run when the app starts.

## Alternatives considered

- **JSON files.** Rejected: the history keeps growing and has to be searched, and a file rewritten many times a second can be left half written by a crash.
- **IndexedDB in the interface.** Rejected: the data belongs to the main process, and the interface is only one of its readers.
- **`better-sqlite3` from the start.** Rejected while the built-in driver is available: it is a native module that has to be rebuilt for every Electron release.

## Consequences

- The queue and the history survive a crash, and the history can be searched and filtered.
- Changing the shape of the data means writing a migration.
- Whether `node:sqlite` is usable inside Electron is checked before the first code that needs it; if it is not, the native module and its rebuilds come in.
