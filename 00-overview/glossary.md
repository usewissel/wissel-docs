---
title: Glossary
status: draft
updated: 2026-12-31
---

# Glossary

The canonical meaning of every domain term used in this documentation, in the code, and in conversation. When a document and a conversation disagree about a word, this file decides.

A term earns an entry once it has been misunderstood once. Terms nobody has ever tripped on do not need defining, and a glossary padded with them stops being read.

Where the code uses a different name for the same thing, say so in the entry. That mismatch is exactly what a reader trips on, and writing it down is cheaper than renaming.

## The application

**Host** — the Wissel app itself: everything except plugins. It matches links to plugins, runs the download queue, post-processes files, keeps sign-in sessions and the history. It extracts nothing from any site by itself.

**Plugin** — a module that understands one or more sources: given a link, it works out what can be saved and asks the host to save what the user picked. It runs in a sandbox and reaches the computer only through the host.

**Source** — a website a plugin gets media from. One plugin may serve several sources, and several plugins may serve the same one.

**Sandbox** — the isolated process a plugin runs in: no access to the system, no Node, and no network of its own. It reaches sites only through the host, which makes the plugin's requests in the plugin's session.

**Official plugin** — a plugin written by Wissel's maintainers. It runs in the same sandbox and under the same permissions as any other; there is no trusted tier.

## Describing and installing a plugin

**SDK** — the package plugins are written against, `@wissel/sdk`. It holds the plugin contract: the manifest format, the functions a plugin provides, and the context it receives. It shares the app's version: Wissel 1.4 implements version 1.4 of the contract.

**Manifest** — the description a plugin ships with: the range of Wissel versions it was built for, its match patterns, its permissions, whether it has a screen, its settings, and the keys of its name and description in its locale files. The host reads it without running the plugin.

**Locale file** — a file in a plugin's archive holding the plugin's texts in one language: its name, its description, the labels of its settings, and the texts it shows while it runs, which it reads with `ctx.text`. The manifest refers to these texts by key and names a default language, whose file holds every text; the other files translate some of them.

**Match pattern** — a pattern in the manifest describing the links a plugin handles, in `URLPattern` syntax; `*` alone stands for any link. The host filters plugins for a link by match patterns alone.

**Permission** — something a plugin declares in its manifest and the user sees before installing it: the sites it may reach (or every public site), addresses in the local network it needs, signing in to sites, the host's tools. A plugin cannot reach beyond its permissions.

**Catalog** — the index of plugins that passed review, with a version and a hash for each. Every update is reviewed and built from source before it enters. A plugin can also be installed from a file or a link, outside the catalog.

**Revocation list** — the signed list of plugins found to be malicious. The host keeps the last one it got, checks for a fresh one, and switches the plugins on it off on users' computers.

**Developer mode** — loading a plugin from a folder, reloaded on every change and with developer tools, for writing plugins.

## From a link to a file

**Probe** — an optional check a plugin runs when a match pattern cannot tell on its own whether the plugin handles a link. `probe` in the contract.

**Handle** — what a plugin does with a link the user gave it. From there the plugin leads: it asks the host to show a picker, queues downloads, writes files, or opens its screen. `handle` in the contract.

**Picker** — the standard screen the host draws when a plugin asks the user to choose, for example between qualities, or to check any of several options, for example the tracks of an album. It looks the same for every plugin, and the host may remember the answer to a choice of one option and give it on the user's behalf next time. `ctx.ui.choose` and `ctx.ui.chooseMany` in the contract.

**Plugin screen** — a plugin's own interface, opened in a tab, for what the picker does not cover. Optional. It runs in the sandbox like the rest of the plugin, and whatever it saves goes through the same queue.

**Variant** — one form in which something can be saved, offered to the user in the picker or on the plugin's screen: a quality, a container, audio only, a single image. A variant may need several streams and a post-processing step, for example a video track and an audio track merged into one file.

**Stream** — one file the host downloads for a variant: a video track, an audio track, an image, or an HLS playlist, whose segments the host joins into one file.

**Download request** — what a plugin passes to the host to queue a download: the addresses of the streams, the headers they need, the file name, whose extension names the container several streams are put together in, or tags and a cover written into, the item key, and the tags and the address of the cover of the file, if the plugin gives them. The plugin downloads nothing itself. The argument of `ctx.downloads.enqueue` in the contract.

**Download item** — an entry in the host's queue, made from a download request. It carries the plugin's item key, and stays in the history once it finishes or fails.

**Item key** — an identifier a plugin attaches to a download item, such as the id the source gives to a post or a track. The plugin later asks the history which of its keys were downloaded, and where each of them stands, queued or how its last item ended, and so learns about downloads that ended while it was not running.

**History** — the host's record of past download items.

**Download folder** — the folder where the host saves what a plugin downloads or writes: one per plugin, inside the root folder the user chose. A plugin may arrange subfolders in it and have its own text or JSON files written there, but never sees its path.

**Post-processing** — work the host does on downloaded streams: putting several of them together in one file and writing into it the tags and the cover a plugin gives, and later changing the container, extracting audio, converting. A plugin requests it; it never runs it. Neither needs a request of its own: a download request of several streams, or of an HLS stream, has its streams put together, and one with tags or a cover has them written.

**Tool** — an external program the host ships and runs, such as ffmpeg. Plugins use a tool only through typed operations, never by passing it raw arguments. The host also runs a tool for its own work, such as putting the streams of a download together or writing tags and a cover into it, which needs no permission of the plugin's.

## Plugin context

**Context** — what the host hands a plugin when it calls it: the capabilities, the plugin's settings, a cancellation signal, and a way to report progress. `ctx` in the contract.

**Capability** — a part of the host's API a plugin reaches through the context: making requests, opening a page in a browser view, showing the picker, queueing downloads, writing files to its download folder, keeping data, calling tools.

**Plugin session** — the plugin's own browser session inside the host, with its cookies and its network rules. Signing in to a site happens in a window the host opens in this session; the plugin's requests carry the session, but the plugin cannot read it.

**Plugin storage** — data a plugin keeps between runs, held by the host apart from the plugin's download folder. In the code it is kept by the main process's module `settings`, in the table `plugin_storage`; the module named `storage` is the host's database as a whole.

**Plugin settings** — values the user sets for a plugin, in a form the host draws from the settings declared in the plugin's manifest. A plugin never draws its own settings, and only reads their values.

## Easily confused

| Term             | Not to be confused with | The difference                                                                                                                                                                                             |
| ---------------- | ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Permission       | Capability              | A capability is what the host's API offers; a permission decides how far it reaches for one plugin. Making requests is a capability; the sites a plugin may request are a permission                       |
| Picker           | Plugin screen           | The picker is drawn by the host and looks the same for every plugin; a plugin screen is the plugin's own interface. A plugin without a screen that has something to ask can ask it only through the picker |
| Variant          | Stream                  | A variant is what the user picks; a stream is a file the host downloads for it. One variant may need several streams                                                                                       |
| Plugin           | Source                  | A source is a website; a plugin is code that handles it. The relation is many to many                                                                                                                      |
| Official plugin  | Catalog plugin          | Official means written by Wissel's maintainers; in the catalog means reviewed. Neither gets more access than any other plugin                                                                              |
| Download request | Download item           | The request is what a plugin passes to the host; the item is the queue entry the host makes from it                                                                                                        |
| Plugin storage   | Download folder         | Storage holds the plugin's own data, out of the user's sight; the download folder holds the files the user saved through it, including text or JSON files the plugin wrote there                           |

## Related

- [product.md](product.md) — what the project these terms describe actually does.
