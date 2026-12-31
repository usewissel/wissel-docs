---
title: 0004. A plugin leads the handling of a link; the host downloads and writes
status: accepted
updated: 2026-12-31
---

# 0004. A plugin leads the handling of a link; the host downloads and writes

## Context

A plugin turns a link into files. The first draft of the plugin contract had the plugin answer the host's questions: `resolve(url)` returned metadata and a list of variants, the host drew the choice, `fetch(variant)` described how to download the one chosen, and the host downloaded it. The split served two needs: choosing a quality in the interface, and streaming files through a server, which Wissel no longer has ([ADR-0002](0002-wissel-only-runs-on-the-desktop.md)).

Plugins need more than describing variants. They save text or JSON files of their own next to the media, decide things along the way, take several steps, or open their own screen for a link.

Plugins run in a sandbox, with no disk and no Node ([ADR-0003](0003-plugins-run-in-a-sandbox.md)). Downloads go on after the user closes a plugin's tab, and while the app's window is closed.

## Decision

The plugin leads the handling of a link; the host does the downloading and the writing.

- **`handle(url, ctx)` is the one entry point for a link.** From there the plugin decides what happens: asking the user to choose through the host's picker (`ctx.ui.choose`, or `ctx.ui.chooseMany` to check any of several options), queueing downloads (`ctx.downloads.enqueue`), writing its own text or JSON files (`ctx.files.write`), or opening its own screen with the link.
- **The host draws the picker.** A plugin without a screen can ask the user to choose only through it; whether to ask at all is up to the plugin. It looks the same in every plugin, and the host may remember the answer to a choice of one option and give it on the user's behalf next time.
- **Bytes and the disk belong to the host.** A plugin never downloads media and never writes to disk itself. It passes a download request — the streams, the headers they need, a post-processing step, a file name, an item key — and the host downloads, post-processes and saves. Whatever a plugin writes lands in its own download folder, at a relative path.
- **Everything the host saves carries the operating system's mark of a file from the internet**, quarantine on macOS and Mark of the Web on Windows, as a browser's downloads do.
- **The host keeps track of what was downloaded.** A plugin asks the host which of its item keys finished, and where each of them stands: whether an item under it is in the queue, whether one ever finished, and how the last of them ended. So it learns about downloads that completed while it was not running, and a run made while its earlier items still download queues again only what is neither queued nor downloaded. The host never tells a plugin how its items end; the plugin asks.

## Alternatives considered

- **The host leads and the plugin answers**, with `resolve` and `fetch` as in the first draft. Rejected: a plugin that only returns data can describe variants only in the form the host expects. Saving metadata files, deciding along the way or taking several steps would each make the returned structure grow. Its one lasting advantage, a consistent way to choose, is kept by the picker.
- **The plugin downloads the media itself, through the sandbox.** Rejected: large files are slow to pass out of the sandbox; downloads have to outlive the plugin and be retried; and only the host should write to disk, so that it controls the paths and marks what it saves.
- **Every plugin draws its own choice.** Rejected: a plugin would need a screen just to offer a quality, and choosing would look different in every plugin.

## Consequences

- A plugin can take several steps and save metadata next to the media, within its own download folder.
- The contract has one operation for a link instead of two. Whether a link leads to the picker, the plugin's screen or neither is the plugin's call, so the manifest does not declare it.
- The host can offer behaviour across all plugins through the picker, such as always taking the best quality.
- One queue serves every plugin: progress, cancelling, retries and the history work the same everywhere, and downloads continue after a plugin stops.
- A plugin cannot drop an executable into the user's folders that would start without the operating system's warning.
- The host learns less up front: it cannot tell what a link offers without running the plugin.
- A download request may hold addresses that expire before a long queue reaches them. The item key is the hook for asking the plugin to refresh them; how that works is still open.
- Testing a plugin means running `handle` against a stand-in context, which the SDK provides.
