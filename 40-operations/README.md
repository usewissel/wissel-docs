---
title: Operations
status: draft
updated: YYYY-MM-DD
---

# Operations

How Wissel runs outside a developer's machine, and what to do when it misbehaves.

Running it _on_ a developer's machine is a guide, in [30-guides/](../30-guides/). This section is for deployed environments.

## Documents

Nothing written yet.

## Write these first

- **Environments.** What exists beyond local, and the address of each.
- **Deployment.** What builds the artifact, what triggers the build, and how the artifact reaches a running environment.
- **Secrets.** How configuration values are supplied in each environment and who holds the real ones. Which values exist, never what they are — see [CONTRIBUTING.md](../CONTRIBUTING.md#never-here).
- **Upstream services.** What the project depends on, where each one runs, and what happens to the project when it is down.
- **Backups.** What is backed up, how often, and whether a restore has ever been rehearsed. Usually the most valuable document in the section, and usually the last one written.
- **Runbooks.** One per failure mode, written to be followed under pressure rather than read at leisure.

## Start from what the repositories already tell you

Most of this section can be recovered without asking anyone: CI workflows, entrypoint scripts, compose files and Dockerfiles between them describe what gets built, what runs before the application starts, and what the application expects to find. Writing that down costs an hour and stops the next person rediscovering it.

The gaps it leaves are the point. Whatever is in no repository — how an image actually reaches a server, where the real secrets live, what backs up the database — is a question for whoever knows, and the answer only exists here once it is written.

Reading the deployment path usually also turns up things that need a decision rather than a document: a migration that runs unattended on every deploy, a release nothing gates. Those belong in [50-decisions/](../50-decisions/), not in a runbook.
