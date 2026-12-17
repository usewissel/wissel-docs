---
title: 0005. Plugins sign in to sites through a session they cannot read
status: accepted
updated: 2026-12-17
---

# 0005. Plugins sign in to sites through a session they cannot read

## Context

Many sources show some of their media only to a signed-in user, so a plugin has to make requests as that user.

Plugins are third-party code ([ADR-0003](0003-plugins-run-in-a-sandbox.md)). A session cookie or token in a plugin's hands can be sent to any site the plugin may reach, and kept.

Wissel runs on the user's computer ([ADR-0002](0002-wissel-only-runs-on-the-desktop.md)), so sessions can stay there. Every plugin already has a browser session of its own inside the host, with its own cookies and the network rules that limit it to the sites it declared.

## Decision

A plugin signs in to a site inside its own session, and uses that session without ever seeing it.

- **The site's own sign-in page.** The host opens it in a window running in the plugin's session, and the user signs in there as in a browser.
- **The session stays with the host.** The plugin's requests through `ctx.http`, and the pages it opens in a browser view, carry the session's cookies; the plugin cannot read them.
- **Signing in is a permission.** A plugin declares it in its manifest, and the user sees it before installing.
- **One account per plugin.**

## Alternatives considered

- **Importing cookies from the user's browser.** Rejected: it reads every session the user has, not just the one for the site. Chrome on Windows has also bound its cookies to Chrome itself since 2024, so such an import mostly fails there.
- **The user pastes cookies or a token by hand.** Rejected: hard for people who do not read code, and it teaches them to hand their sessions to software, the habit account theft relies on.
- **Handing the session to the plugin**, as cookies or a token readable through the context. Rejected: whatever a plugin can read, it can send away and keep. A session the plugin cannot read can only be used through the host's requests, inside the plugin's permissions.

## Consequences

- Wissel never asks for a password, a cookie or a token, and no plugin ever holds one.
- A session cannot leave through a plugin, because the plugin's requests reach only the sites it declared.
- A plugin can still act with the session on the sites it declared, as far as the account allows there. That is why signing in is a permission the user sees before installing, and part of what review checks.
- Sites whose sign-in goes through Google cannot be signed in to: Google blocks sign-in from embedded browsers.
- The host has to let the user sign out of a plugin's session, and has to drop the session when the plugin is removed.
- Several accounts in one plugin is a later addition.
