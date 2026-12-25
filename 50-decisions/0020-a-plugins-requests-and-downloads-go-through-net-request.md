---
title: 0020. A plugin's requests and downloads go through net.request
status: accepted
updated: 2026-12-25
---

# 0020. A plugin's requests and downloads go through `net.request`

## Context

Every request made on a plugin's behalf goes through the plugin's session and the filter that limits it to the sites it declared, downloads included: a download is no way around a plugin's permissions ([ADR-0003](0003-plugins-run-in-a-sandbox.md), [ADR-0019](0019-hls-is-fetched-by-the-host-and-assembled-offline.md)). The requests carry the session's cookies, which the plugin never sees ([ADR-0005](0005-plugins-sign-in-through-a-session-they-cannot-read.md)).

Plugins have to set the headers sites check, `Referer` above all: a CDN commonly accepts a request only from a page of its own site, which is another origin. Plugins also need to know where a link led after its redirects.

Electron offers three ways for the main process to make a request in a session: `net.request`, `ses.fetch`, and its download manager (`ses.downloadURL` with `DownloadItem`). A prototype tried all three ([main-process.md](../10-architecture/main-process.md)).

## Decision

The host makes every request on a plugin's behalf with `net.request` in the plugin's session: the requests of `ctx.http` and the streams of the plugin's downloads.

- **Session cookies, redirects by hand.** Requests use the session's cookies, and redirects are followed one hop at a time: the host checks each hop against the plugin's sites before following it, and knows the final address.
- **A download is a stream** the main process writes to a file and then marks as a file from the internet.
- **The session's `webRequest` filter stays** as a second line: it cancels any request to an undeclared site that the host's own check missed.

## Alternatives considered

- **Electron's download manager** (`ses.downloadURL`). Rejected: its requests do not pass the session's `webRequest` filter at all. In the prototype a download from an undeclared site completed without the filter ever seeing it. It also leaves the macOS quarantine attribute unset. What it adds, progress and pausing, the host gets from a stream it reads itself.
- **`ses.fetch`.** Rejected: Chromium cancels a request whose `Referer` header names another origin, and the `referrer` option sends no header at all. Redirects can only be followed automatically, since `redirect: 'manual'` fails, and the response does not say where they led: `response.url` is empty.
- **Node's own `fetch` or an HTTP library in the main process.** Rejected: they know nothing of the plugin's session, neither its cookies nor its filter, so the host would have to rebuild both.

## Consequences

- A plugin's requests are made one way, checked hop by hop by the host and backed up by the session's filter.
- `net.request` resolves a name itself, after the host has checked it, so the session's gate checks the address each connection goes to ([ADR-0022](0022-a-plugins-connections-go-through-the-hosts-gate.md)).
- Retrying, cancelling, cleaning up partial files and, later, resuming downloads are the host's own code, not Electron's.
- `net.request` exposes `Set-Cookie` in its responses, so the host removes it before a response reaches the plugin.
- The request code is written against Electron's `ClientRequest`, a stream interface, rather than the fetch API.
