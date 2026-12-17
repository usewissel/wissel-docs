---
title: Product
status: draft
updated: 2026-12-17
---

# Product

Wissel is a desktop app for saving media from the web. It knows no website by itself: support for each source comes from a plugin, and every plugin runs isolated from the system, reaching only the sites it declared, with its files kept in a folder Wissel gives it. It is built for people who want media off the web without command-line tools or ad-ridden download sites.

## What Wissel is

A desktop application for macOS, Linux and Windows, made of two parts: the app itself, called the host, and plugins.

The host knows no website. It takes a link, finds the plugins that declare they can handle it, lets the user pick one, and does everything that is the same for every source: queueing and downloading files, merging and converting media, signing in to sites, keeping a history. A plugin does the one thing that differs between sources: it understands a site, works out what can be saved from a link, and asks the host to save what the user picked.

Every plugin runs in a sandbox, much like a browser extension. It has no access to the computer, reaches only the sites it declared, saves files only through the host, and never sees the user's passwords or cookies. What a plugin is allowed to reach is shown before it is installed, and it cannot go beyond that.

Wissel is open source, with no ads and no tracking.

The name is Dutch for railway points: the mechanism that does not move the train, only sends it down the right track.

## Who it is for

**People who want to keep media from the web** — a video, a track, a set of photos — and do not read code. Today they paste links into download sites full of ads and worse, or give up. Wissel is built for them first: its safety rests on the sandbox, not on the user judging what a plugin does.

**Plugin authors** — developers who want to add a source. They get a stable contract, an SDK, a catalog, and users who already trust the app with plugins they did not write.

It is not built for automation and scripting, which command-line tools already do better, nor for archiving at scale.

## Core capabilities

**Getting media**

- Paste or drop a link and see which installed plugins can handle it.
- Choose what to save: the quality, audio only, individual images.
- Use plugins that bring their own screen, for example to pick which images on a web page to save.
- Sign in to a site inside Wissel, so a plugin can reach what needs an account without ever seeing the credentials.

**Downloads**

- One queue for everything, whichever plugin started it; downloads go on while the window is closed.
- Audio and video served as separate tracks come out as one file.
- A history of what was saved.

**Plugins**

- Install a plugin from the catalog or from a file, seeing what it is allowed to reach before it is installed.
- Plugins update themselves; an update that asks for more access waits for the user's consent.

## What it deliberately is not

- **A way around DRM** or any other technical protection of content. It is illegal in most jurisdictions, and the catalog does not accept plugins that do it.
- **A bulk downloader.** The host offers no way to save whole channels or profiles in one action. Wissel saves what its user picks; it is not a crawler.
- **A web service or a mobile app.** On the desktop, sign-ins stay on the user's computer and requests come from the user's own connection. The App Store does not allow an app to download code that changes what it does, and that is what a plugin is ([ADR-0002](../50-decisions/0002-wissel-only-runs-on-the-desktop.md)).
- **A media library or a player.** Wissel saves files and remembers what it saved; organising and playing them is left to the apps the user already has.
- **Built-in support for any website.** Every source is a plugin, so every source plays by the same rules, and a change on one site never needs a new release of Wissel.
- **A product that tracks its users.** No analytics; crash reports are sent only with consent.

## Direction

First, the host and the plugin contract: links matched to plugins, the path from a link to a saved file, the download queue, and the sandbox.

Then plugins that go beyond that path: their own screens, a browser view of a page, signing in to sites. Once three very different plugins work on the same contract, the plugin SDK reaches 1.0.

Then a public release: signed builds that update themselves, plugin updates checked against their permissions, a plugin catalog, and a way to switch off a plugin found to be malicious. macOS comes first, Linux and Windows by the release.

After that, more ways to hand a link to Wissel than pasting it.

## Related

- [glossary.md](glossary.md) — the terms this document uses.
- [repositories.md](repositories.md) — where the product is built.
