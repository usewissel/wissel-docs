---
title: 0008. Code is under MIT, documentation under CC BY 4.0
status: accepted
updated: 2026-12-17
---

# 0008. Code is under MIT, documentation under CC BY 4.0

## Context

Wissel is open source ([product.md](../00-overview/product.md)). It is made of the app, the plugin SDK, the official plugins, a template for third-party plugins, the catalog index, and this documentation ([repositories.md](../00-overview/repositories.md)).

Plugins have to be free to be under any licence, closed ones included, or third-party authors will not write them. Examples from the documentation and the template get copied into plugins.

The project is maintained by one developer, and there is no contributor licence agreement. Once others contribute, the licence of their code can only change with the consent of every one of them.

The first draft put the app under AGPL-3.0, so that a closed web service built on the app's code would have to publish its source. That reason went with the server ([ADR-0002](0002-wissel-only-runs-on-the-desktop.md)).

## Decision

| What                                                   | Licence                                 |
| ------------------------------------------------------ | --------------------------------------- |
| All code: the app, `@wissel/sdk`, the official plugins | MIT                                     |
| The plugin template                                    | MIT-0                                   |
| The catalog index                                      | CC0                                     |
| The documentation                                      | CC BY 4.0; code samples in it are MIT-0 |

- **Copyright belongs to the Wissel contributors.** Each contributor keeps the copyright of what they contributed, and notices name "The Wissel contributors".
- **The licence covers the code, not the name.** A fork is to be called something else, and the README of `wissel` says so.

## Alternatives considered

- **GPL-3.0-or-later for the app**, with an explicit permission for plugins that talk to it only through the SDK. Rejected. Its protection here is mostly theoretical: a single maintainer is unlikely to enforce it, people who bundle a downloader with adware do not comply with licences, and with the SDK under MIT a closed host compatible with Wissel's plugins is possible either way. What actually tells Wissel from a clone is its name, its signed builds, its official channels and its catalog, and those work under any licence. Meanwhile the app and the SDK would sit under two licences in one repository, plugin authors would have to read a custom exception, and loosening the licence later would need every contributor's consent.
- **AGPL-3.0 for the app**, as in the first draft. Rejected: it differs from GPL only for programs run as a network service, and Wissel has no server. It is also the licence companies most often forbid, and it makes plugin authors wonder whether it reaches their code.
- **Apache-2.0.** Rejected: its explicit patent grant matters little here, and the `NOTICE` file it asks for is friction MIT does not have.
- **ISC**, used by the `@urapps/*` packages. Equivalent to MIT in substance; MIT is more familiar to plugin authors.
- **CC BY-SA 4.0 for the documentation**, as in the first draft. Rejected: share-alike would bind plugin authors who quote the documentation in their own. Creative Commons licences also suit code poorly, hence MIT-0 for the samples.

## Consequences

- All code in the app's repository is under one licence: `packages/sdk` needs no licence of its own, and plugins need no exception.
- Anyone may build a closed product on Wissel's code, a closed fork of the app included. What stays with Wissel is the name, the signed builds, the official channels and the catalog.
- The licence can be made stricter for later versions. Versions already published stay under MIT.
- Plugin authors may copy the template and the documentation's code samples without keeping any notice.
- The documentation may be reused with attribution.
