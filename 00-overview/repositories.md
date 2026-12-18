---
title: Repository map
status: draft
updated: 2026-12-17
---

# Repository map

Wissel is split across several repositories under the `usewissel` organisation on GitHub. The app and its plugin SDK live together; whatever has a release rhythm or contributors of its own lives apart.

## Repositories

| Repository                         | Contains                                                                                                                                      | Notes                                                                                      |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| `usewissel/wissel`                 | The desktop app and the plugin SDK, as one npm workspaces monorepo; until the SDK is first published, also the plugins that test the contract | The app is not published to npm; the SDK is published from `packages/sdk` as `@wissel/sdk` |
| `usewissel/wissel-plugins`         | The official plugins, as one monorepo                                                                                                         | Planned. Released on their own whenever a source changes, without a release of the app     |
| `usewissel/wissel-plugin-template` | The starting point for a third-party plugin, as a GitHub template repository                                                                  | Created, still empty                                                                       |
| `usewissel/wissel-catalog`         | The catalog index: the reviewed plugins with their versions and hashes                                                                        | Planned. Takes pull requests from plugin authors, who get no access to the code            |
| `usewissel/wissel-docs`            | This documentation                                                                                                                            |                                                                                            |
| `usewissel/.github`                | The organisation profile and the default community files: contributing guide, code of conduct, issue and pull request templates               | Planned. A repository without its own copy of one of these files inherits it from here     |

Every repository except the main one carries the `wissel-` prefix. A repository's name becomes the folder name on clone and the name of every fork, and `someuser/plugins` says nothing.

## Shared packages

**`@wissel/sdk`** — the plugin contract, published from `wissel/packages/sdk`: the types of `handle` and of the context, the manifest schema, helpers, and a stand-in context for testing plugins. Every plugin depends on it — official, third-party, and the template. The catalog checks manifests against its schema, and the host implements it.

It lives in the app's repository because, until the contract settles, the contract and the host's implementation of it change together, in one commit the compiler checks as a whole ([ADR-0006](../50-decisions/0006-the-sdk-lives-in-the-apps-repository.md)). It shares the app's version ([ADR-0009](../50-decisions/0009-the-plugin-contract-shares-the-apps-version.md)), and like all of Wissel's code it is under MIT ([ADR-0008](../50-decisions/0008-code-is-under-mit-and-documentation-under-cc-by.md)).

**`@urapps/*`** — packages maintained outside this project that the app depends on: `@urapps/common`, `@urapps/react` and `@urapps/ui` in its code and interface, `@urapps/eslint-config`, `@urapps/prettier-config` and `@urapps/tsconfig` for linting, formatting and TypeScript. A change in how the app looks or lints may come from there rather than from `wissel`.

## Boundaries

- **Plugins see only the SDK.** A plugin depends on `@wissel/sdk` and never on the app's internals. Official plugins live outside the app's repository to keep this honest: whatever an official plugin needs, a third-party plugin gets too.
- **The SDK depends on nothing in the app.** Inside `wissel`, `packages/sdk` has its own `package.json` with no dependency on the app, and nothing in it imports from the app; the app depends on the SDK and implements it. With no repository wall between them, this rule is all that keeps the SDK publishable on its own.
- **The SDK carries no transport.** It holds the contract, not the way messages travel between the sandbox and the host. The host supplies the context at run time, so its internal protocol can change without rebuilding a single plugin.
- **The catalog holds data, not code.** A plugin's source stays in its author's repository; the catalog records what was reviewed, and its CI builds plugins from that source.

## Upstream services

Wissel runs no services of its own yet. Once released, the app will reach out for three things: its own updates, the catalog index, and the revocation list. Where each is served from is not decided yet. When the revocation list cannot be fetched, the app keeps applying the last one it got ([ADR-0012](../50-decisions/0012-revoked-plugins-are-switched-off-from-a-signed-list.md)).

## Related

- [product.md](product.md) — what all of this is built for.
- [../10-architecture/](../10-architecture/) — how the pieces fit together at run time.
