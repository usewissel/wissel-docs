---
title: 0001. Documentation in a separate repository
status: accepted
updated: 2026-12-15
---

# 0001. Documentation in a separate repository

## Context

Wissel spans several repositories. A significant part of its knowledge — domain rules, the API contract, deployment topology — belongs to no single one of them, and had nowhere to live.

The requirement was Confluence-like documentation: nested sections, comfortable editing outside a browser, and readable in the editor workspace that already holds the code.

## Decision

Documentation lives in a dedicated `wissel-docs` git repository as Markdown files in numbered folders, edited alongside the code. No rendering layer for now.

## Alternatives considered

- **GitHub Wiki.** Rejected. Its repository can be cloned and edited locally, so the offline requirement is met, but the rest does not hold up:
  - Pages are addressed by file name, not by path, so the page tree is flat. Hierarchy has to be faked by hand in `_Sidebar.md` and re-faked on every rename.
  - GitHub does not support pull requests against a wiki, so there is no review step.
  - A wiki belongs to exactly one repository, which fits a multi-repository project badly.
  - Relative links between documents work in the editor but not in the wiki's flat routing, so local and rendered views cannot both be correct.
  - No CI, so no link checking or linting.
- **Documentation inside the main application repository.** Rejected: implies that application owns cross-cutting knowledge, and buries product and client documentation in a repository that has nothing to do with them.
- **A static site generator (MkDocs Material, Docusaurus) from day one.** Deferred, not rejected. It adds CI and a toolchain before there is enough content to justify them. The folder structure is kept compatible so it can be added later without moving content.

## Consequences

- Documentation gets pull requests, history, and CI, like code.
- Reading requires the workspace or GitHub's Markdown view — there is no search-optimised site. Acceptable while the audience is small.
- Documentation changes cannot be atomic with the code changes they describe, since they land in a different repository. This is the real cost of the decision: it must be countered by discipline, hence the rule in [CONTRIBUTING.md](../CONTRIBUTING.md#keeping-it-honest) to update affected documents as part of the same piece of work.
