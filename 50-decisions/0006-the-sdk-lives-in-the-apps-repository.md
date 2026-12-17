---
title: 0006. The SDK lives in the app's repository
status: accepted
updated: 2026-12-17
---

# 0006. The SDK lives in the app's repository

## Context

`@wissel/sdk` holds the plugin contract: the types of `handle` and of the context, the manifest schema, helpers, and a stand-in context for testing plugins. The host implements it, and every plugin depends on it ([repositories.md](../00-overview/repositories.md)).

Until the SDK reaches 1.0, the contract will change often, and each change needs the host's implementation to change with it. Its model already changed once before any code was written ([ADR-0004](0004-a-plugin-leads-the-handling-of-a-link.md)).

## Decision

The SDK is a package inside the app's monorepo, `usewissel/wissel`, at `packages/sdk`, published to npm on its own as `@wissel/sdk`.

- **It depends on nothing in the app.** It has its own `package.json`, and nothing in it imports from the app.
- **It shares the app's version** ([ADR-0009](0009-the-plugin-contract-shares-the-apps-version.md)), and is published to npm with every minor release of the app.
- **It carries the contract, not the transport.** How messages travel between the sandbox and the host stays inside the host, which supplies the context at run time.

## Alternatives considered

- **A repository of its own.** Rejected. Every change to the contract would become a build, a pre-release and a version bump across two repositories, and a mismatch between the contract and the host would surface only when the app picked up the new version. What a separate repository gives — a boundary no import can cross, a home of its own for plugin authors — is cheap to get inside the monorepo: a package that depends on nothing in the app, and a lint rule. Plugin authors arrive through the template and the documentation, not through the SDK's source.

  Open-source apps with plugin APIs commonly keep the API in the main repository: VS Code, Grafana, JupyterLab, Backstage. A separate SDK is the norm for closed apps such as Obsidian and Figma, where nothing else is possible.

## Consequences

- A change to the contract is one commit: the types, the host's implementation of them and its tests, checked by the compiler together.
- The boundary between the SDK and the app is kept by a rule, not by a repository wall. Nothing stops an import from the app into `packages/sdk` until a lint rule does.
- Plugin authors who browse the SDK's source land in the app's repository.
- Moving the SDK out later stays possible with its history (`git subtree split`), given a concrete reason such as a second implementation of the host.
- Publishing one package from the monorepo needs nothing beyond npm workspaces for now; a release tool is chosen when the SDK is first released.
