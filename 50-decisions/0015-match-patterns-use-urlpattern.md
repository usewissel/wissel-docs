---
title: 0015. Match patterns use URLPattern
status: accepted
updated: 2026-12-18
---

# 0015. Match patterns use URLPattern

## Context

A plugin's manifest lists the links it handles, and the host matches a link against those patterns without running any plugin code ([plugin-contract.md](../10-architecture/plugin-contract.md#the-manifest)). Plugin authors write the patterns, and the catalog's review reads them.

## Decision

Match patterns are written in the syntax of `URLPattern`, the web standard, which matches the protocol, host, path and query of a link separately. A pattern of `*` alone stands for any link.

- **The host checks every pattern when a plugin is installed**, and refuses a manifest with a pattern that does not parse.
- **Matching runs in the main process**, where `URLPattern` is a global; no polyfill is needed ([main-process.md](../10-architecture/main-process.md#data)).

## Alternatives considered

- **Match patterns of browser extensions**, such as `https://*.example.com/*`. Rejected: less expressive, with no way to match on the query, and a syntax known only to extension authors.
- **Glob patterns.** Rejected: globs have no single meaning for links, so authors and the host could read the same pattern differently.

## Consequences

- An author can try a pattern in any browser's console, with `new URLPattern(...)`.
- Patterns can be as narrow as a path and a query parameter, which keeps plugins from claiming links they do not handle.
- A pattern that leaves out the query and the fragment matches any of them; it never matches another subdomain or another scheme.
