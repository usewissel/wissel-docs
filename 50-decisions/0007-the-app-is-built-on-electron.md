---
title: 0007. The app is built on Electron
status: accepted
updated: 2026-12-17
---

# 0007. The app is built on Electron

## Context

Wissel is a desktop app for macOS, Linux and Windows ([ADR-0002](0002-wissel-only-runs-on-the-desktop.md)).

Plugins and their screens run in a sandbox that needs a real process boundary, a browser session of its own for every plugin, and a way to filter every request a plugin makes ([ADR-0003](0003-plugins-run-in-a-sandbox.md), [ADR-0005](0005-plugins-sign-in-through-a-session-they-cannot-read.md)). The host also shows web pages itself: sign-in windows, and the browser view plugins use for pages assembled by scripts.

Plugins are web code, and the app is written in TypeScript, with an interface in React on the `@urapps/*` packages ([repositories.md](../00-overview/repositories.md#shared-packages)).

## Decision

The host is an Electron app. Its interface is React, built with Vite, with zustand for state, i18next for texts and `@urapps/ui` for components.

The plugin sandbox is built on what Electron provides:

- **A sandboxed renderer per plugin**, with context isolation and no Node integration, in a session of its own that has no network ([ADR-0021](0021-a-plugin-runs-only-the-code-it-ships.md)).
- **A session per plugin** (`session.fromPartition`), holding the plugin's cookies, in which the main process makes the plugin's requests ([ADR-0020](0020-a-plugins-requests-and-downloads-go-through-net-request.md)).
- **Request filtering on that session** (`webRequest`), which limits the plugin to the sites it declared.
- **A protocol of the host's own** to serve a plugin's files to its sandbox.

## Alternatives considered

- **Tauri.** Rejected. It renders through the system's web view, which differs between platforms — WebKit on macOS, WebView2 on Windows, and WebKitGTK on Linux, which lags noticeably behind — so plugins and their screens would behave differently on each. The primitives the sandbox stands on are built into Electron and would have to be assembled per platform on Tauri, with its core in Rust rather than TypeScript. A smaller installer does not outweigh either.

## Consequences

- One engine everywhere: plugins and their screens behave the same on all three platforms.
- The installer is large, Chromium and Node with ffmpeg on top, and the app takes more memory than a native one. Every running plugin adds a process.
- Electron supports only its latest few major versions, so keeping the sandbox's foundation patched means upgrading Electron regularly.
- Under Flatpak, Chromium's sandbox needs a helper (zypak) to work inside Flatpak's own.
- Conventions for the main process, the messages between processes and packaging have to be established for this project ([ADR-0013](0013-the-app-is-built-with-electron-vite-and-packaged-with-electron-builder.md), [ADR-0018](0018-how-the-apps-code-is-laid-out.md)).
