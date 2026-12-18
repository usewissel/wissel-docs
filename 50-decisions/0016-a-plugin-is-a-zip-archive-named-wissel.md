---
title: 0016. A plugin is a zip archive with the .wissel extension
status: accepted
updated: 2026-12-18
---

# 0016. A plugin is a zip archive with the .wissel extension

## Context

A plugin is installed as one file: its manifest, its locale files, its code, its screen if it has one, and an icon ([plugin-contract.md](../10-architecture/plugin-contract.md#what-a-plugin-is)). The file comes from the catalog, from a link or from disk, and the catalog records its hash. Reviewers and curious users want to look inside it.

## Decision

A plugin is a zip archive with the `.wissel` extension.

- **The manifest is `manifest.json` at the archive's root**; the other files sit where the manifest says.
- **The host reads the archive with `fflate`**, a library with no dependencies of its own, and refuses an archive with absolute paths or paths that climb out of it.
- **The catalog's hash is the hash of the archive file.**
- **Opening a `.wissel` file opens Wissel's install screen**, once the app registers the extension at packaging.

## Alternatives considered

- **tar.gz.** Rejected: Node has no reader for tar, and fewer people can open it by hand.
- **Electron's asar.** Rejected: Electron reads it without a library, but ordinary tools cannot open it, and reviewers would need Electron's own utility.
- **An npm package tarball.** Rejected: it brings npm's meaning with it, dependencies and install scripts included, which plugins must not have.

## Consequences

- Anyone can inspect a plugin by renaming it to `.zip`.
- The same archive is what the catalog hashes, what the host installs, and what a link points to.
