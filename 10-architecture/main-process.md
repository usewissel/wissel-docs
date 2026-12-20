---
title: Main process
status: draft
updated: 2026-12-20
---

# Main process

The main process: how it runs a plugin — the sandbox it gets, how the plugin's code reaches it, how the two talk, how the plugin's requests, downloads and files are made — how it keeps its own data, how it serves the host's own interface and talks to it, and the rules it keeps at each of those points. Where plugins sit in the app is in [system-overview.md](system-overview.md), what they may ask of the host in [plugin-contract.md](plugin-contract.md); the terms are in the [glossary](../00-overview/glossary.md).

Of the host, only the interface's window and its channel exist in code so far ([The host interface](#the-host-interface)). Everything else below was tried in a prototype on Electron 45.8.2 (Chromium 156, Node 24.24) on macOS, in development, and the sandbox, the protocol and the channel also as a packaged app: [`apps/desktop/src/main/spike/`](https://github.com/usewissel/wissel/tree/spike/electron-2026-12-18/apps/desktop/src/main/spike) tagged `spike/electron-2026-12-18` and never merged into `master`. To run it again from that tag: `npm run build -w @wissel/desktop`, then `WISSEL_SPIKE=<experiments> WISSEL_SPIKE_DATA=<empty folder> npx electron apps/desktop`, where the experiments are any of `runtime`, `sandbox`, `protocol`, `channel`, `webrequest`, `fetch`, `download`, `csp`, `webrtc`, `dns` and `throttle`. `throttle` runs for about seven minutes and needs `WISSEL_SPIKE_WATCHDOG_MS=480000`; `WISSEL_SPIKE_BLINK_SETTINGS` passes a value to Chromium's `--blink-settings`. The numbers come from one machine and show orders of magnitude, not budgets.

## A plugin's sandbox

```mermaid
flowchart LR
    subgraph main [Main process]
        runtime[Plugin runtime]
        handler["Protocol handler, wissel-plugin://id/"]
    end
    subgraph sandbox ["Sandbox: hidden window in a session without network"]
        preload[Preload]
        loader[Loader page]
        plugin[Plugin code]
    end
    handler -->|loader page, plugin files| loader
    runtime -->|message port| preload
    preload -->|message port| loader
    loader --> plugin
    loader <-->|context calls| runtime
```

- **A window per running plugin.** A hidden `BrowserWindow` with `sandbox: true`, context isolation and no Node integration. Each one is a process of its own, sandboxed by the operating system, with no `require`, `process` or `Buffer` in reach of the plugin's code.
- **A session without network for the window.** The window runs in a session of its own (`session.fromPartition`), not in the plugin's session: its page needs no network, and that session sends every connection to a proxy that leads nowhere ([the rules](#rules-for-every-sandbox) say why). The plugin's session, with its cookies and the filter of its declared sites, belongs to the main process, which makes the plugin's requests and downloads in it.
- **Served by the host's own protocol.** The window loads `wissel-plugin://<plugin id>/`. The scheme is registered as standard and secure, and handled in the window's session: the loader page at `/`, the host's loader script, and the plugin's files from its install folder. The plugin's code thus has an origin of its own, `wissel-plugin://<plugin id>`, which no other plugin shares.
- **The loader page.** Its HTML is a line the protocol handler writes itself. The loader script is host code built next to the main process (electron-vite's `?modulePath` import) and read from disk, so it is served the same way in development and in the packaged app, and never comes from the development server.
- **The channel.** The main process creates a `MessageChannelMain` for each sandbox and hands one port to the preload, which passes it to the page with `window.postMessage`. The loader builds the context over that port and imports the plugin's entry point ([ADR-0018](../50-decisions/0018-how-the-apps-code-is-laid-out.md)).
- **The preload is CommonJS.** A sandboxed preload cannot be an ES module, and can `require` nothing but `electron`. With `"type": "module"`, electron-vite builds preloads as ES modules unless told otherwise, so the preload's build sets `format: 'cjs'`.

### What a sandbox costs

- **About 75 MB of memory per running plugin.** The whole app took 303 MB with one sandbox, 455 MB with three and 606 MB with five. The first sandbox also starts the GPU and network processes, which the host's own window needs anyway.
- **About 65–120 ms** from creating the window to the loader holding its port.

This is why a plugin runs only when the user calls on it, and why the runtime stops plugins that sit idle.

### Rules for every sandbox

- **Every page of a plugin is served with the Content Security Policy** `default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self' blob:; font-src 'self'; connect-src 'self'; base-uri 'none'; form-action 'none'`. This is what makes a plugin run only the code it ships ([ADR-0021](../50-decisions/0021-a-plugin-runs-only-the-code-it-ships.md)): it blocks `eval`, `new Function`, inline scripts, scripts and workers from `data:` and `blob:`, and every request the page makes outside the plugin's origin, whether to a site or to another plugin's origin. WebAssembly does not compile even from bytes in the plugin's own archive: `WebAssembly.compile`, `instantiate`, `compileStreaming` and the `Module` constructor are all refused, while `WebAssembly.validate` still answers. Styles, fonts and images load from the plugin's files, and an image whose bytes came over the channel shows as a blob; images and fonts from `data:` or from a site do not. `<style>` elements and `style` attributes added at run time are ignored, while styles set through the CSSOM (`element.style`) and constructed stylesheets (`adoptedStyleSheets`) apply. A `<base>` element changes nothing, and a form is not submitted at all: the policy stops it before the navigation that `will-navigate` would cancel.
- **The protocol handler checks the host and the path.** It is called for every host of the scheme in that session, so a request for another plugin's origin reaches it and must be refused. URL parsing removes `..` and `%2e%2e` before the handler sees a path, but an encoded slash (`..%2f..%2f`) arrives as it is and turns into `../../` once decoded: the handler resolves the decoded path inside the plugin's folder and refuses anything that lands outside it.
- **The window opens nothing and stays on its page.** `setWindowOpenHandler` denies every `window.open`, and `will-navigate` is cancelled. Without both, a plugin could open a window of its own or take its sandbox to any site.
- **WebRTC reaches nothing.** `RTCPeerConnection` lies outside the policy, and its traffic outside any `webRequest` filter. Left open, a plugin sent a server of its choosing 75 UDP packets in four seconds, 65 of them carrying a value it wrote into the ICE username, and opened TCP connections to a TURN server; neither the policy nor the filter saw any of it. Deleting `RTCPeerConnection` and every other `RTC*` interface from the page's globals before the plugin is imported does not help: the plugin takes them back from an `<iframe>` of its own page, `about:blank` or `srcdoc`, or through `window[0]`. Two settings of the main process, out of the plugin's reach, close it together: `webContents.setWebRTCIPHandlingPolicy('disable_non_proxied_udp')` stops UDP and the gathering of local addresses, and the window's session sends every connection to a proxy that leads nowhere, with `<-loopback>` in its bypass rules so that loopback is not exempt. Either one alone leaves a way out: TURN over TCP with the policy alone, UDP with the proxy alone. With both, nothing reached either server. Left open, WebRTC also makes macOS ask the user to let the app find devices on the local network.
- **DNS prefetching is off for the whole app.** A `<link rel="dns-prefetch">` makes Chromium ask the operating system's resolver for any name, past the policy, the filter and the session's proxy, so a plugin could carry data to a DNS server in names it makes up. `X-DNS-Prefetch-Control: off` does not stop it, as it covers only a page's own links. Starting the app with `--blink-settings=dnsPrefetchingEnabled=false` does, and a page cannot turn it back on; it applies to every window, the host's own, sign-in windows and browser views included, which costs them only some speed. `preconnect`, `prefetch` and `preload` hints and ordinary links resolved no name under the policy. Observed in the session's net log (`ses.netLog.startLogging` with `captureMode: 'everything'`, the same log as Chromium's `--log-net-log`): every name the page used was unique, a prefetched one shows as a speculative `HOST_RESOLVER_SYSTEM_TASK`, and a name resolved from the main process with `ses.resolveHost` appeared every time, which shows the log sees resolutions at all.
- **A sandbox window is never shown, and its timers run at full speed.** A window created with `show: false` and never shown keeps `paintWhenInitiallyHidden` at its default, so its page reports `visibilityState: 'visible'` and Chromium does not throttle it. Over 6.5 minutes, past the five after which Chromium throttles hidden pages harder, a 100 ms interval and a chain of 100 ms timeouts fired every 100–102 ms on average, 109 ms at most, and a message over the channel came back within 3 ms; `backgroundThrottling: false` changed nothing. A window that is shown and then hidden was not tried.
- **The runtime watches the port.** When the window goes away, the main process's end of the channel gets `close` within milliseconds. Posting to a closed port fails silently, so the runtime keeps track of which sandboxes are alive.
- **The channel carries structured clones.** A call that holds a function fails inside the sandbox and never reaches the main process. A round trip takes about 0.06 ms, 1 MB of text about 2 ms, 10 MB of bytes about 12 ms, copied.

`localStorage` and IndexedDB work in the sandbox, under the plugin's origin. They last only while the plugin runs ([plugin-contract.md](plugin-contract.md#storage-and-settings-ctxstorage-ctxsettings)): the window's session is a partition in memory, and the runtime clears its storage when it stops the plugin. This is decided, not yet tried.

## Requests and downloads

Every request on a plugin's behalf, the requests of `ctx.http` and the streams of its downloads alike, is made with `net.request` in the plugin's session ([ADR-0020](../50-decisions/0020-a-plugins-requests-and-downloads-go-through-net-request.md)).

- **Cookies and redirects.** Requests use the session's cookies (`useSessionCookies: true`) and follow redirects by hand: the host checks each hop against the sites the plugin declared before following it, and hands the plugin the final address.
- **Addresses, after resolution.** Before each request the host checks the address a name resolved to, and refuses one in the local network or on the user's own computer unless the plugin declared it ([plugin-contract.md](plugin-contract.md#sites)). This is decided, not yet tried.
- **The filter backs it up.** The session's `webRequest` filter cancels anything outside the declared sites as well. It sees requests from the main process, from pages in the session, redirects and navigations, so a check the host misses still never reaches the site. It does not see Electron's download manager (`ses.downloadURL`), which is one reason downloads do not use it.
- **A download is a stream the main process writes to a file**, then marks (see [Files](#files)).
- **Thumbnails take the same path.** The thumbnail of a picker option or of a download item is fetched by the main process in the plugin's session, and the interface shows it from there. A download item's thumbnail is fetched once, when the item is queued, and kept with it, since the history outlives the plugin's session. This is decided, not yet tried.
- **Headers from the plugin.** A plugin may set the headers a site checks. A `Referer` that names another origin, which a CDN commonly checks, goes out only through `net.request` with `referrerPolicy: 'unsafe-url'`; Chromium cancels the whole request if `ses.fetch` is given one. A `Cookie` header is refused ([plugin-contract.md](plugin-contract.md#requests-ctxhttp)): left alone, it would go out while the session has no cookies for the site and be silently replaced by the session's once it has.
- **What the plugin never sees.** The host removes `Set-Cookie` from a response before passing it on. The session stores the cookie on its own.
- **User-Agent.** Electron's default names Electron and the app (`… Wissel/0.0.0 Chrome/156… Electron/45.8.2 …`). The host sets each plugin session's User-Agent from the user's choice in the app's settings: by default the one of the Chrome release inside Electron, without those two tokens, so that the host presents itself as the browser engine it actually runs on; or a value of the user's own; or a random one, picked once and kept for the plugin's session, since sites tie a sign-in to the User-Agent. The values offered are Chrome's, matching the engine underneath. A plugin may still set its own for a single request.

## Files

Only the main process writes, and every file it saves gets the macOS quarantine attribute, `com.apple.quarantine`, set with `xattr`: downloads and files from `ctx.files.write` alike. Neither Electron's download manager nor a plain write sets it. Windows' Mark of the Web is not tried yet.

## Data

- **`node:sqlite`** is in Electron's Node (SQLite 3.54.1) and loads without an experimental warning; a file database in WAL mode keeps its data across reopening, in development and packaged ([ADR-0014](../50-decisions/0014-the-host-keeps-its-data-in-sqlite.md)). `better-sqlite3` is not needed.
- **`DatabaseSync` is synchronous** and runs on the main process's thread. Ten thousand inserts in one transaction take about 5 ms, so the cost lies in many small transactions: frequent updates, such as the progress of the queue, are written in batches.
- **`URLPattern`** is a global of the main process ([ADR-0015](../50-decisions/0015-match-patterns-use-urlpattern.md)); no polyfill is needed. A pattern that leaves out the query and the fragment matches any; it matches neither another subdomain nor another scheme. An invalid pattern throws when it is constructed, which is the check at install.

## The host interface

The host's own window shows the main process's state and passes the user's commands back ([ADR-0018](../50-decisions/0018-how-the-apps-code-is-laid-out.md)). It runs only the host's code, but it shows what plugins send, and its channel is the one through which the user's commands reach the main process, so it is closed off as carefully as a sandbox, by other means: it needs no network and loads nothing from outside the app. The code is in `apps/desktop/src/main/window/` and `src/main/ipc/`, `src/preload/host.ts`, `src/shared/ipc/` and `src/renderer/`.

- **A sandboxed renderer that stays on its page.** The window has `sandbox: true`, context isolation and no Node integration. `setWindowOpenHandler` denies every `window.open`, `will-navigate` is cancelled, and every permission its session is asked for or checked against is refused; a permission the interface comes to need is allowed by name. A link dropped on the window does not navigate it, since `navigateOnDragDrop` stays off.
- **Served by the host's own protocol.** The packaged app loads the interface from `wissel-host://app/index.html`, a scheme registered as standard and secure, so that the page has an origin of its own: under `file:`, the policy's `'self'` would cover every file on the disk. The handler serves the built interface and answers 404 for another host and for a path that leaves its folder once decoded. In development the window loads the dev server instead. `protocol.registerSchemesAsPrivileged` can be called only once, so the sandbox's `wissel-plugin` scheme is to be registered in the same call.
- **Its Content Security Policy** is `default-src 'none'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self'; font-src 'self'; connect-src 'self'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'`, sent as a header by the protocol handler and by the dev server alike. It makes the rule that the interface never loads an address a plugin gave hold in the engine: an image pointed at a site is refused. Inline styles are allowed and inline scripts are not, because the theme of `@urapps/ui` inserts a `<style>` element with its variables at run time, as Vite does in development. Thumbnails will add `blob:` to `img-src`. The dev server answers a revalidated page with `304` and none of its headers, so DevTools shows the policy only after a reload with the cache disabled; the page runs under it either way.
- **The channel.** The interface's preload exposes `window.wissel` with two functions: `invoke`, over `ipcRenderer.invoke`, and `on`, for the events the main process sends with `webContents.send`. A listener receives the payload alone, never the event, through which `ipcRenderer` would be in reach. Every channel is described by a zod schema in `src/shared/ipc/` ([ADR-0010](../50-decisions/0010-schemas-are-defined-with-zod.md)): the main process parses the argument of every call against it, while what the main process sends is described for its types and not parsed again.
- **A call is checked for its sender before its argument.** It is accepted only from the main frame of the host window open at the time, compared by `processId` and `routingId`, while that frame shows a page on the interface's origin. A frame inside the page, another window, a plugin's sandbox and a frame already gone are refused before the argument is read, and a call that does not parse is refused with its issues; either way the interface gets a rejected promise. Events go to the host window alone.
- **The interface mirrors the main process's state.** That state is split into slices, each with a schema and the revision of its last change, and a change carries its slice whole. The interface subscribes to `state:changed`, then asks for `state:snapshot`, builds its zustand store from the snapshot and renders only once it has it; from then on it applies a change only if its revision is above the one it holds for that slice. It thus ends in the main process's state however a change and the answer to the snapshot cross, an order Electron does not document. Only the app's name and version are mirrored so far; whether the download queue, which changes many times a second, is sent whole or as deltas is not decided yet.
- **The theme follows the system.** `@urapps/ui` keeps a theme the user picks in the interface's `localStorage`, while everything the host keeps belongs in its database ([ADR-0014](../50-decisions/0014-the-host-keeps-its-data-in-sqlite.md)); a setting for the theme has to settle which.

## Related

- [system-overview.md](system-overview.md) — where the sandboxes sit and the rules every part keeps.
- [plugin-contract.md](plugin-contract.md) — what a plugin may ask of the host.
- [ADR-0003](../50-decisions/0003-plugins-run-in-a-sandbox.md), [ADR-0007](../50-decisions/0007-the-app-is-built-on-electron.md), [ADR-0018](../50-decisions/0018-how-the-apps-code-is-laid-out.md), [ADR-0020](../50-decisions/0020-a-plugins-requests-and-downloads-go-through-net-request.md), [ADR-0021](../50-decisions/0021-a-plugin-runs-only-the-code-it-ships.md) — the decisions this shape follows.
