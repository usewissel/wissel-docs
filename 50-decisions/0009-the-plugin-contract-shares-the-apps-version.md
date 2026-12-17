---
title: 0009. The plugin contract shares the app's version
status: accepted
updated: 2026-12-17
---

# 0009. The plugin contract shares the app's version

## Context

A plugin declares the versions of the contract it was built for, and the host refuses a plugin outside its range ([plugin-contract.md](../10-architecture/plugin-contract.md#versioning)). The contract is `@wissel/sdk`, which lives in the app's repository ([ADR-0006](0006-the-sdk-lives-in-the-apps-repository.md)).

With two version numbers moving on their own, users and plugin authors would have to translate one into the other: which version of Wissel implements version 1.3 of the SDK? A major version of the contract breaks every plugin built for the one before it.

VS Code (`engines.vscode`) and Obsidian (`minAppVersion`) have plugins declare a version of the app itself.

## Decision

The SDK and the app share their major and minor versions; only patch versions are their own. Wissel 1.4 implements version 1.4 of the contract.

- **The major version changes only when the contract breaks.** Anything else, a redesign of the whole interface included, is a minor version.
- **A minor version of the contract only adds**: new capabilities, new optional fields.
- **A plugin's `apiVersion` is a range of Wissel versions**, such as `^1.4.0`: Wissel 1.4 or any later 1.x.
- **The SDK is published with every minor release of the app**, whether or not the contract changed.
- **The app and the contract reach 1.0 together**, and not before three plugins of very different kinds work on the contract. Until then, a 0.x minor version may break plugins.

## Alternatives considered

- **Independent versions for the SDK and the app.** Rejected: users and authors would have to translate between two numbers, and the host would carry a table of which of its versions implements which version of the contract.
- **Shared major versions only.** Rejected: a major release of the app for any reason other than the contract would raise the SDK's major version too, and every plugin declaring `^1.x` would be refused although nothing it uses had changed.

## Consequences

- "Needs Wissel 1.4 or later" is all a user or a plugin author has to know about compatibility.
- A redesign of the app never makes plugins incompatible by version number alone.
- Some SDK releases change nothing, and plugin authors see version bumps without changes.
- Breaking the contract takes a major release of the whole app, which keeps such breaks rare.
- How long a new major version keeps running plugins built for the previous one is still open.
