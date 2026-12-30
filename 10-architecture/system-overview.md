---
title: System overview
status: active
updated: 2026-12-30
---

# System overview

How Wissel is put together: the parts of the host, the plugins beside it, how a link becomes a file on disk, and the rules every part keeps. This is the design the code is to follow, and where the code departs from it, this document says so. Most of it is in code. Not yet: a plugin's screen and the tabs that hold it, probes, the browser view, the operations of `ctx.tools` beyond putting a download's streams together, revoking plugins, and the host's own updates and the catalog, so the host reaches outside the computer for nothing of its own yet; and the app has been built and tried on macOS alone.

The terms are defined in the [glossary](../00-overview/glossary.md); the reasons behind the shape are in the [decisions](../50-decisions/).

## Components

Wissel is one desktop app built on Electron ([ADR-0007](../50-decisions/0007-the-app-is-built-on-electron.md)). Everything runs on the user's computer ([ADR-0002](../50-decisions/0002-wissel-only-runs-on-the-desktop.md)).

```mermaid
flowchart LR
    user((User))
    subgraph host [Host]
        ui[Host interface]
        main[Main process]
    end
    subgraph sandbox ["Plugin sandbox, one per running plugin"]
        code[Plugin code]
        screen[Plugin screen]
    end
    user --> ui
    user --> screen
    ui --- main
    code ---|context| main
    screen ---|context| main
    main -->|"plugin's session"| sources[(Sources)]
    main --> folders[(Download folders)]
    main --> ffmpeg[ffmpeg]
```

**The main process** is the host proper. Its parts:

- **Plugins** — installing, updating and revoking plugins, reading their manifests, and holding the permissions the user granted.
- **Matching** — finding the plugins whose match patterns fit a link.
- **Plugin runtime** — starting a plugin's sandbox when the user calls on it, supplying its context, and stopping it when nothing needs it.
- **Sessions** — one browser session per plugin, with its cookies, the filter that limits its requests to the sites it declared, and the gate every one of its connections goes through, which lets a name reach only the addresses those sites allow ([ADR-0022](../50-decisions/0022-a-plugins-connections-go-through-the-hosts-gate.md)). Sign-in windows run in it.
- **Downloads** — the queue, progress, cancelling, retrying when the user asks, and the history; saving files into download folders.
- **Post-processing** — the operations run on downloaded streams with a build of ffmpeg the host makes itself, which only remuxes local files ([ADR-0023](../50-decisions/0023-the-host-ships-its-own-minimal-build-of-ffmpeg.md)). So far it puts the several streams of a download together and writes into the result the tags and the cover a plugin gives.
- **Storage** — plugin settings, kept by the schema each plugin declares, and plugin storage. Everything the host keeps lives in one SQLite database ([ADR-0014](../50-decisions/0014-the-host-keeps-its-data-in-sqlite.md)).

**The host interface** is the host's own window: the link field and plugin cards, the picker, the downloads, the settings forms, and the tabs that hold plugin screens.

**A plugin sandbox** is a sandboxed Chromium process with no Node ([ADR-0003](../50-decisions/0003-plugins-run-in-a-sandbox.md)). It holds the plugin's code and, if the plugin has one, its screen. It reaches nothing but the main process, through the context.

## From a link to a file

```mermaid
sequenceDiagram
    actor User
    participant UI as Host interface
    participant Main as Main process
    participant Plugin as Plugin sandbox
    participant Source
    User->>UI: paste or drop a link
    UI->>Main: match the link
    Main-->>UI: plugins whose patterns fit
    User->>UI: pick a plugin
    UI->>Main: hand the link to the plugin
    Main->>Plugin: start if needed, then handle(url, ctx)
    Plugin->>Main: ctx.http request
    Main->>Source: request in the plugin's session
    Source-->>Main: response
    Main-->>Plugin: response
    opt the plugin asks the user to choose through the picker
        Plugin->>Main: ctx.ui.choose(options)
        Main->>UI: show the picker
        User->>UI: choose
        UI-->>Main: the choice
        Main-->>Plugin: the choice
    end
    Plugin->>Main: ctx.downloads.enqueue(request)
    Plugin-->>Main: handle returns
    Main->>Source: download the streams in the plugin's session
    Main->>Main: post-process, save, mark, record in the history
```

The diagram follows one common path, and every call the plugin makes in it is its own choice. The picker in particular is optional: a plugin may offer a choice on its own screen, or have nothing to ask and queue a download straight away.

1. **Matching.** The host compares the link with the match patterns of the installed plugins and shows those that fit, enabled or not. No plugin code runs. The exception is a plugin that declares a probe: it is started to answer, and only once its pattern has already fitted.
2. **Handing over.** The user picks a plugin, and the host calls its `handle` with the link ([ADR-0004](../50-decisions/0004-a-plugin-leads-the-handling-of-a-link.md)). From here the plugin leads: it makes requests, asks the user to choose through the picker, queues downloads, writes its own files, or opens its screen with the link.
3. **Downloading.** Each download request becomes a download item in the queue. The host downloads the streams, runs the post-processing step, saves the result in the plugin's download folder, marks it as a file from the internet, and records the item with the plugin's key in the history.
4. **After the plugin.** Once `handle` returns and the plugin's screen is closed, its sandbox may stop. Downloads it queued go on, with the app's window closed too, until the user quits the app.

A plugin screen follows the same path from step 2: it calls the same context, and whatever it saves goes through the same queue.

## Signing in

Wissel has no accounts of its own, and nothing signs in to Wissel. Signing in exists only between a plugin's session and a site ([ADR-0005](../50-decisions/0005-plugins-sign-in-through-a-session-they-cannot-read.md)).

The host opens the site's own sign-in page in a window running in the plugin's session, and the user signs in there. The user opens it from the plugin's card, or the plugin asks for it while it runs (`ctx.ui.signIn`) and the host shows the request in the row of the run, where the user opens the window or skips; the host never opens it on its own. The window goes only to the plugin's sites over `https:` and loads nothing from any other site. The cookies stay in that session. The plugin's requests, its browser view and its downloads carry them; the plugin itself cannot read them. Whether signing in succeeded, the host does not know: the plugin checks with a request of its own once its call resolves. The user signs the plugin out from its card, which deletes everything its session keeps, and an update from a file of a plugin that may be signed in says so in its review and offers to sign out first ([plugin-contract.md](plugin-contract.md#signing-in-ctxuisignin)).

## Rules every part keeps

- **Plugin code runs only in its sandbox, and only when the user calls on it.** The host never starts a plugin on its own: not on a schedule, not in the background. The exceptions are a probe, run while matching a link the user gave, and a plugin loaded from a folder whose DevTools the user keeps open, which starts again each time its folder is read again.
- **Every request on a plugin's behalf goes through the plugin's session, its gate and its filter.** That covers `ctx.http`, the browser view, the sign-in window, and the downloads the plugin queues. A download request is no way around a plugin's permissions: an address outside the sites it declared is refused like any other request.
- **The host's interface never loads an address a plugin gave.** The images the interface shows come from the host's own `wissel-host://media`: the icons of plugins, the thumbnails in the picker, which the main process fetches in the plugin's session, and those of the download items, which it fetches the same way when an item is queued; an image the interface loaded itself would be a request outside the plugin's permissions. The interface's Content Security Policy refuses any address outside the app, so this holds in the engine as well as in the code ([main-process.md](main-process.md#the-host-interface)).
- **Everything a plugin sends is checked at the boundary.** The main process parses every call from a sandbox against the contract's schema before acting on it, and refuses what does not parse ([ADR-0010](../50-decisions/0010-schemas-are-defined-with-zod.md)).
- **Only the main process writes to disk.** It writes plugin files only inside that plugin's download folder, by a relative path, and every file it saves there carries the operating system's mark of a file from the internet.
- **The history knows what was downloaded, not the plugin.** A plugin learns which of its item keys finished, and which are queued or ended otherwise, by asking the history, since downloads outlive the plugin's run.
- **A plugin screen talks to the main process only through the context.** It never reaches the host interface or another plugin.
- **The context is supplied at run time.** How messages travel between a sandbox and the main process is internal to the host and can change without rebuilding plugins ([ADR-0006](../50-decisions/0006-the-sdk-lives-in-the-apps-repository.md)).

## What reaches outside the computer

Plugins reach the sites they declared, through their sessions, and only at public addresses unless they declared an address in the local network ([plugin-contract.md](plugin-contract.md#sites)). The host itself reaches out for three things only: its own updates, the catalog index and the revocation list ([repositories.md](../00-overview/repositories.md#upstream-services)). The revocation list is signed, and the host keeps applying the last one it got while it cannot fetch a fresh one ([ADR-0012](../50-decisions/0012-revoked-plugins-are-switched-off-from-a-signed-list.md)).
