---
title: 0012. Revoked plugins are switched off from a signed list, without asking the user
status: accepted
updated: 2026-12-17
---

# 0012. Revoked plugins are switched off from a signed list, without asking the user

## Context

When a plugin turns out to be malicious, the revocation list is the only way to stop it on the computers where it is already installed ([plugin-contract.md](../10-architecture/plugin-contract.md#lifecycle)).

The host fetches the list over the network. It may be unreachable — no network, the server down, the address blocked — and it may be tampered with on the way.

Wissel's users do not read code, and have nothing to judge by whether plugins should run while the list is out of reach. Without a network, plugins cannot reach their sites anyway.

## Decision

- **The host keeps the last list it got.** At start it applies the kept list at once, then fetches a fresh one in the background, and again every few hours.
- **A revocation applies at once.** When a fresh list revokes an installed plugin, the host switches it off, stops it if it is running, and tells the user why.
- **The list is signed and versioned.** The host checks the signature against a key built into the app, and refuses a list whose signature fails or whose version is older than the one it holds.
- **The user is never asked.** If the list cannot be fetched, plugins keep running under the kept list. If it has not been refreshed for a long time, on the order of a week, the host shows a notice, not a question.

## Alternatives considered

- **Asking the user whether to run plugins while the list is unreachable.** Rejected: the user has nothing to decide with, so the question becomes "do you want to take a risk?", answered yes every time. Each such answer also trains users to click through Wissel's warnings, the habit malware relies on.
- **Refusing to run plugins until a fresh list arrives.** Rejected: one unreachable server would stop every plugin for every user, while without a network the plugins could not do anything anyway.
- **An unsigned list.** Rejected: anyone between the user and the server could serve an empty or an old list, and revocation would stop working without a sign.

## Consequences

- A plugin revoked while the list is out of reach keeps running until the host gets a fresh list, for as long as the outage lasts.
- The private key that signs the list must be kept safe: whoever holds it can sign a list that revokes nothing. Replacing the key takes a release of the app.
- The host keeps a small store of its own for the list and its version.
- Where the list is served from is still open.
