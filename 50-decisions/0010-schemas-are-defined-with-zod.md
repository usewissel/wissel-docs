---
title: 0010. Schemas are defined with zod
status: accepted
updated: 2026-12-17
---

# 0010. Schemas are defined with zod

## Context

The host checks data it does not trust. Above all, that is every message from a plugin's sandbox: download requests, paths, files to write, answers for the picker. It is also manifests, the catalog index and the revocation list.

The same structures are TypeScript types in the SDK, which plugin authors write against. Plugin authors also edit or generate `manifest.json`, and editors can check a JSON file against a JSON Schema it names. The catalog's CI checks the manifests of submitted plugins.

The host's main process runs on Node, its interface and the plugins' sandboxes in Chromium.

## Decision

Schemas are defined once, with zod: in the SDK for what belongs to the contract (the manifest, the arguments of the context's calls), and in the host for its own data.

- **TypeScript types are inferred from the schemas**, never written beside them.
- **The manifest's schema is also published as JSON Schema**, generated from the zod one, for editors and for the catalog's checks.
- **Everything a plugin sends is parsed against its schema** in the main process before the host acts on it. What does not parse is refused.

## Alternatives considered

- **joi.** Rejected: its types have to be written separately and drift from the checks, and it is built for Node first.
- **JSON Schema as the source, checked with a validator such as ajv.** Rejected: TypeScript types would have to be generated from it in a build step, and schemas written as JSON are harder to compose than schemas written in code. JSON Schema remains the published form of the manifest's schema.
- **`ur-validator`.** Rejected: at version 0.0.2 it is too young to build the contract on, and it cannot produce JSON Schema.

## Consequences

- One definition gives the check at run time, the TypeScript type and the JSON Schema, and they cannot disagree.
- Checking what comes out of a sandbox happens at one point, the boundary in the main process, rather than in each capability's code.
- zod becomes a dependency of the SDK and of the host.
- The settings a plugin declares are data in its manifest, not a zod schema; the host builds a zod schema from them to check stored values.
