---
title: 0002. Wissel only runs on the desktop
status: accepted
updated: 2026-12-17
---

# 0002. Wissel only runs on the desktop

## Context

Wissel saves media from websites through plugins ([product.md](../00-overview/product.md)). Three things about that work decide where it can run:

- **Many sources need the user to be signed in.** Whatever runs the plugin holds the user's session on that site.
- **Sites judge requests by where they come from.** Requests from a home connection go through; requests from a data centre are challenged or blocked far more often.
- **Plugins are code written by third parties.** Wherever a plugin runs, its sandbox is all that stands between it and everything else there.

The first draft of the project planned several surfaces over one shared core: a desktop app, a web app backed by a server, and a Telegram bot on the same server.

## Decision

Wissel is a desktop app for macOS, Linux and Windows, and nothing else. Plugins, sign-in sessions and downloads all live on the user's computer: there is no web version, no server, no bot and no mobile app.

## Alternatives considered

- **A web app backed by a server**, as the main surface or next to the desktop app. Rejected:
  - Signing in to a source would mean the server holding the sessions of every user on every site they use. A breach of that store cannot be undone, and refusing to keep it leaves every source that needs an account out of reach.
  - The server's requests come from a data centre. Keeping them working means paying for residential proxies, and maintaining them for as long as the server runs.
  - Third-party plugins would run on the server, next to other users' data. A sandbox good enough for one person's computer is not a boundary to share a server behind, so only plugins reviewed by the maintainers could run there, and the plugin ecosystem would mean little for the web version.
  - Every file would pass through the server unless a source allows a direct link, and the server would pay for that traffic.
- **A Telegram bot on the same server.** Rejected together with the server it needs, and limited further by the 50 MB cap on files a bot may send.
- **Mobile apps.** Rejected. The App Store does not allow an app to download and run code that changes its behaviour, which is exactly what a plugin is, so the plugin model cannot exist on iOS. An Android-only app would be a second product to build before the first one is released.
- **One core with adapters for each surface**, keeping the alternatives above open for later. Rejected: the core would have to stay independent of the desktop runtime and abstract whatever differs between surfaces — the job queue, storage, how files reach the user — for surfaces nobody plans to build.

## Consequences

- Sign-in sessions never leave the user's computer, and Wissel holds nobody's sessions.
- Requests go out from the user's own connection. There are no proxies to pay for and no servers to keep running; what remains to operate is distribution: app updates, the catalog index and the revocation list ([repositories.md](../00-overview/repositories.md#upstream-services)).
- The host is built directly on its desktop runtime, with no layer kept for surfaces that will not exist.
- Users have to install the app. Builds must be signed on macOS and Windows, and each signing certificate costs a yearly fee.
- Each platform is packaging work of its own. On Linux that includes Flatpak, whose own sandbox the plugins' sandbox has to fit inside.
- There is no Wissel on a phone, and no way to use it without installing it.
