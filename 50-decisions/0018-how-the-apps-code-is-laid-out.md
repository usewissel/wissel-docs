---
title: 0018. How the app's code is laid out
status: accepted
updated: 2026-12-30
---

# 0018. How the app's code is laid out

## Context

The app runs in three kinds of process: the main process, the host's interface, and one sandbox per running plugin ([system-overview.md](../10-architecture/system-overview.md)). Nearly all of the logic — plugins, matching, sessions, the queue — lives in the main process. The interface shows the main process's state and passes the user's commands back. Everything that crosses from another process into the main process is checked against a schema ([ADR-0010](0010-schemas-are-defined-with-zod.md)).

## Decision

```
wissel/
├─ apps/desktop/
│  ├─ src/main/        — the main process, by module
│  ├─ src/preload/     — preload scripts of the interface and of the plugin sandbox
│  ├─ src/renderer/    — the host's interface
│  ├─ src/sandbox/     — the page a plugin runs in
│  └─ src/shared/      — what processes share: the schemas of the channels to the interface and to a sandbox
├─ packages/sdk/       — @wissel/sdk
└─ examples/           — plugins that test the contract until the SDK is published
```

- **Code of one process does not import another's.** What processes share lives in `src/shared/`, and the code of the interface and of a plugin's sandbox, `src/shared/` included, reaches neither Electron nor Node. The sandbox's code and the preloads import zod, and what imports it, only as types: their bundles leave it out. Lint rules enforce all of it.
- **The main process is split into modules**: `plugins`, `matching`, `runtime`, `sessions`, `picker`, `downloads`, `postprocess`, `settings`, `ipc`, `storage`, and `window`, the host interface's window. Each module has a public `index.ts`, and no module imports another's internals. Dependencies point one way: `storage` imports no other module, `plugins` builds on it, the modules of a plugin's work read the installed plugins from `plugins`, and `ipc` is the one module on top that imports those the interface calls on. Work a module needs from one it may not import reaches it as a function the main process's `index.ts` passes in when it creates the modules: that is how each call of a plugin's context reaches the module that answers it, while `runtime` imports `plugins` alone. A lint rule enforces this: a table in `eslint.config.mjs` names, for each module, the modules it may import, and a module imports no other that its row does not name ([main-process.md](../10-architecture/main-process.md#modules)).
- **The interface is laid out by screen and panel**: `app/` starts it and puts the window together, `screens/` holds one folder per screen with its components (a component with files of its own, such as its styles, in a folder of its own, any other as a single file), `panels/` one folder per panel the window shows beside its screens, laid out as a screen is, such as the downloads panel at the bottom of the window, `components/` holds what screens and panels share on top of `@urapps/ui`, `state/` holds the zustand store that mirrors the main process together with the interface's own state, `ipc/` holds the client of the channel to the main process, and `i18n/` holds the host's texts for i18next. Screens and panels do not import one another, which a lint rule enforces: a table of the screens and the panels in `eslint.config.mjs`, as for the modules of the main process.
- **The interface and the main process talk through a thin layer of our own** over `ipcRenderer.invoke` and events from the main process. Each channel is described by a zod schema in `src/shared/`, shared by both sides, and the main process checks who sent a call before its argument ([main-process.md](../10-architecture/main-process.md#the-host-interface)).
- **Each plugin sandbox gets a message port of its own** (`MessageChannelMain`), handed over when the sandbox starts, separate from the interface's channels. A prototype confirmed it ([main-process.md](../10-architecture/main-process.md#a-plugins-sandbox)). Its messages are described by zod schemas in `src/shared/sandbox/`: the main process parses every message against them, and the loader in the sandbox takes their types.
- **`examples/` imports only `@wissel/sdk`**, enforced by a lint rule. Each example is a workspace that Vite builds into a folder the host loads a plugin from. The rule holds its `src/`, the code that goes into its bundle; its tests sit beside it in `test/`, since they import `vitest` and `@wissel/sdk/testing`, and replay the responses of sites recorded in `test/fixtures/`, which formatting leaves as they came. Official plugins move to `wissel-plugins` once the SDK is published.

## Alternatives considered

- **Feature-Sliced Design for the interface.** Rejected: it pays off when an interface carries much business logic across many interacting features. Here the interface is a thin view of the main process; most slices would be a component and a re-export, and its entities are types the IPC schemas already define. The boundaries that matter are between processes and between modules of the main process.
- **TanStack Router and TanStack Query in the interface.** Rejected: the app has a handful of screens and no address bar, so the current screen is state; and the data lives next door in the main process, which announces its own changes, so a cache of server requests has nothing to do.
- **A library for the channel**, such as electron-trpc. Rejected: the channels are few, and zod already describes them.
- **Example plugins in `wissel-plugins` from the start.** Rejected: until the SDK is published, every change to the contract would need edits in two repositories, the friction [ADR-0006](0006-the-sdk-lives-in-the-apps-repository.md) avoids.

## Consequences

- The rules that matter are checked by the linter: the boundaries between processes, module boundaries in the main process, screens and panels that do not import one another, and the SDK as the only import of example plugins.
- If the interface grows past what screens and shared components can hold, moving to a layered structure is cheap while it is small.
- The interface re-renders from the zustand store; the main process is the only source of truth.
