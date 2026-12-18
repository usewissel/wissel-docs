---
title: 0013. The app is built with electron-vite and packaged with electron-builder
status: accepted
updated: 2026-12-18
---

# 0013. The app is built with electron-vite and packaged with electron-builder

## Context

The app has three kinds of code to build: the main process, preload scripts, and the host's interface, plus the page plugins run in ([ADR-0007](0007-the-app-is-built-on-electron.md)). It is to ship for macOS first, then Linux, including Flatpak, and Windows, and it updates itself ([product.md](../00-overview/product.md#direction)).

## Decision

- **electron-vite builds the app**: one Vite configuration for the main process, the preload scripts and the interface, with hot reload in development.
- **electron-builder packages it**: DMG on macOS, AppImage and Flatpak on Linux, an installer on Windows, and `electron-updater` for the app's own updates.
- **Development runs on Node 24**, pinned in `engines` and `.nvmrc`. The main process runs on whatever Node the Electron release bundles.

## Alternatives considered

- **Electron Forge**, Electron's own tool. Rejected: its Vite integration spent a long time marked experimental, and electron-builder already covers every package format and the update mechanism the app needs.
- **Plain Vite configurations per process**, with electron-builder. Rejected: it means maintaining by hand what electron-vite already does, starting with reloading the main process in development.

## Consequences

- Building and packaging are two tools with two configurations, kept in step by hand.
- Signing and notarising on macOS, and the update feed, are configured in electron-builder when the app is first released.
