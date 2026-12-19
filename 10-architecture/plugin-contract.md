---
title: Plugin contract
status: draft
updated: 2026-12-18
---

# Plugin contract

What a plugin is made of, what the host does with it, what a plugin may ask of the host, and the rules on both sides. It is the reference for writing `@wissel/sdk` and the host's plugin runtime, and for writing a plugin before either exists.

No SDK or host code exists yet. The sketches below show the shape of things and their names are illustrative. Once the SDK's types exist, they are the source of truth for names and fields, and this document keeps only what the types cannot say: the rules, the guarantees and the reasons.

Read [system-overview.md](system-overview.md) first: it shows where plugins sit in the host. The terms are defined in the [glossary](../00-overview/glossary.md). The decisions this contract rests on are [ADR-0003](../50-decisions/0003-plugins-run-in-a-sandbox.md) (the sandbox), [ADR-0004](../50-decisions/0004-a-plugin-leads-the-handling-of-a-link.md) (the plugin leads, the host downloads and writes), [ADR-0005](../50-decisions/0005-plugins-sign-in-through-a-session-they-cannot-read.md) (signing in), [ADR-0009](../50-decisions/0009-the-plugin-contract-shares-the-apps-version.md) (versions), [ADR-0010](../50-decisions/0010-schemas-are-defined-with-zod.md) (schemas), [ADR-0011](../50-decisions/0011-plugin-settings-use-wissels-own-format.md) (settings and texts), [ADR-0012](../50-decisions/0012-revoked-plugins-are-switched-off-from-a-signed-list.md) (revocation), [ADR-0020](../50-decisions/0020-a-plugins-requests-and-downloads-go-through-net-request.md) (requests and downloads) and [ADR-0021](../50-decisions/0021-a-plugin-runs-only-the-code-it-ships.md) (the code a sandbox runs). How the host implements the sandbox and the requests is in [main-process.md](main-process.md).

## What a plugin is

A plugin is a prebuilt archive, a zip file with the `.wissel` extension ([ADR-0016](../50-decisions/0016-a-plugin-is-a-zip-archive-named-wissel.md)):

- **a manifest**, which the host reads without running anything;
- **locale files**, one per language, holding the plugin's texts;
- **the plugin's code**, bundled into a single file that runs in the plugin's sandbox and exports the entry points;
- **the plugin's screen**, if it has one, bundled the same way;
- **an icon.**

The archive has no dependencies and no install scripts: whatever a plugin uses is bundled into it, and nothing runs when it is installed. Plugins are web code — TypeScript compiled to JavaScript — with no Node, no `fs`, no `child_process` and no Node libraries. What the sandbox itself offers, such as `DOMParser` and `JSON` for parsing, is available; everything else comes through the context. A plugin runs only the code in its archive: its sandbox refuses to evaluate strings as code, to run WebAssembly and to load scripts from anywhere else, and makes no request of its own outside the plugin's files ([ADR-0021](../50-decisions/0021-a-plugin-runs-only-the-code-it-ships.md)).

Plugins are written against `@wissel/sdk`, which holds the types of the contract, the manifest schema, helpers, and a stand-in context for tests ([ADR-0006](../50-decisions/0006-the-sdk-lives-in-the-apps-repository.md)). The schemas are defined with zod and the types inferred from them; the manifest's schema is also published as JSON Schema, for editors and for the catalog's checks ([ADR-0010](../50-decisions/0010-schemas-are-defined-with-zod.md)). The SDK does not carry the transport between the sandbox and the host: the host supplies the context at run time.

## The manifest

The manifest tells the host everything it needs before running a plugin: whether the plugin fits a link, what it may reach, what to show the user at install.

| Part           | Meaning                                                                                                                                                                                                                                                                                                            |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Identity       | An id of the form `publisher.name`, unique and never changed ([ADR-0017](../50-decisions/0017-a-plugin-id-is-publisher-and-name.md)). The plugin's session, storage, settings, download folder and history entries all belong to this id, so an update keeps them, and a plugin under a new id starts from nothing |
| Version        | The plugin's own version, semver                                                                                                                                                                                                                                                                                   |
| API version    | The range of Wissel versions the plugin was built for, such as `^1.4.0`: the contract shares the app's version ([ADR-0009](../50-decisions/0009-the-plugin-contract-shares-the-apps-version.md)). The key does not carry the product's name, so a rename never breaks the contract                                 |
| Texts          | The name and the description, as keys into the locale files, and the default language ([ADR-0011](../50-decisions/0011-plugin-settings-use-wissels-own-format.md))                                                                                                                                                 |
| Match patterns | The links the plugin handles, in `URLPattern` syntax; `*` alone stands for any link ([ADR-0015](../50-decisions/0015-match-patterns-use-urlpattern.md))                                                                                                                                                            |
| Probe          | Whether the plugin wants to be asked about links its patterns fit                                                                                                                                                                                                                                                  |
| Permissions    | The sites the plugin may reach, or every site; whether it signs in to sites, and where their sign-in page is; which tools of the host it uses                                                                                                                                                                      |
| Screen         | Whether the plugin has a screen of its own                                                                                                                                                                                                                                                                         |
| Settings       | The plugin's settings in Wissel's own format, from which the host draws the form ([ADR-0011](../50-decisions/0011-plugin-settings-use-wissels-own-format.md))                                                                                                                                                      |

An illustrative manifest:

```json
{
  "id": "example.archive",
  "version": "1.2.0",
  "apiVersion": "^0.3.0",
  "defaultLocale": "en",
  "name": "%name%",
  "description": "%description%",
  "matches": ["https://archive.org/details/*"],
  "probe": false,
  "permissions": {
    "sites": ["archive.org", "*.archive.org"],
    "signIn": null,
    "tools": ["ffmpeg"]
  },
  "screen": false,
  "settings": []
}
```

The texts the manifest refers to live in the locale files, one per language, keyed the same way in each: the name, the description, and the labels of settings and of their options. Settings are an ordered list of fields, each with a key, a kind (text, number, toggle, choice), a label, an optional description, a default and simple limits; the format holds nothing the host cannot draw. Authors write neither by hand: the SDK's helper produces the settings, the locale files and the type of `ctx.settings` at build time. [ADR-0011](../50-decisions/0011-plugin-settings-use-wissels-own-format.md) has a fuller example.

Permissions are shown to the user before installing and enforced by the host at run time. A plugin cannot widen them from its code, and a call outside them is refused with an error: the host never asks the user for more access while a plugin runs.

## Lifecycle

1. **Install.** The host checks the archive (against the catalog's hash, if it comes from the catalog), reads the manifest and shows the user what the plugin may reach. Nothing runs.
2. **Matching.** When the user gives the host a link, it compares it with the match patterns of every installed plugin. A plugin that declares a probe is started and asked, but only once its patterns have fitted.
3. **Start.** The host starts a plugin's sandbox when the user calls on it: hands it a link, or opens its screen. The host never starts a plugin on its own.
4. **Calls.** The host calls an entry point with a context. Every call can be cancelled.
5. **Stop.** The host may stop a plugin whenever no call is running and its screen is closed. A plugin keeps nothing between runs that it cannot afford to lose, neither in memory nor in its sandbox's web storage, which is cleared when it stops; what has to last goes to its storage.
6. **Update.** The host replaces the archive and keeps everything bound to the plugin's id. If the new version asks for more permissions than the user granted, the plugin is switched off until the user agrees again. When a plugin is updated in the middle of a call is not decided yet.
7. **Revocation.** A plugin on the revocation list is switched off on every computer and is not started again. The list is signed and versioned; the host keeps the last one it got and never asks the user what to do when a fresh one cannot be fetched ([ADR-0012](../50-decisions/0012-revoked-plugins-are-switched-off-from-a-signed-list.md)).
8. **Removal.** The host deletes the plugin's session, storage and settings. The files in its download folder stay: they are the user's.

## Entry points

### `handle(url, ctx)`

Called when the user hands a link to the plugin. From here the plugin leads ([ADR-0004](../50-decisions/0004-a-plugin-leads-the-handling-of-a-link.md)): it may make requests, ask the user to choose through the picker, queue downloads, write its own files, open its screen with the link — or any combination of these, or nothing but report that the link offers nothing.

`handle` returns once the plugin's part is done. Queued downloads do not keep it running: they belong to the host. If `handle` throws, the host shows the user that the plugin failed. If the user cancels, `ctx.signal` is aborted, and the plugin is expected to stop promptly.

```ts
async function handle(url: string, ctx: Context): Promise<void> {
  const page = await ctx.http.get(url);
  const variants = parseVariants(page);

  const choice = await ctx.ui.choose({ title: variants.title, options: variants.options });
  if (!choice) return;

  await ctx.downloads.enqueue({
    streams: choice.streams,
    postprocess: { op: 'merge', container: 'mp4' },
    path: `${variants.title}.mp4`,
    key: variants.id,
  });
  await ctx.files.write(`${variants.title}.json`, JSON.stringify(variants.meta));
}
```

### `probe(url)`

Optional, declared in the manifest. Called during matching, for a link the plugin's patterns already fit, to answer whether the plugin really handles it. A probe receives no context, makes no requests and has a short time limit: it inspects the link alone. This keeps matching free of network traffic before the user has chosen anything, the same reason short links are not expanded automatically.

### The screen

If the plugin has a screen, the host opens it in a tab, either from `handle` with a link or when the user opens the plugin. The screen gets the same context as `handle`, and the host's theme as CSS variables (colours, fonts, light or dark); `@urapps/ui` is the plugin author's option, not a requirement. Whatever the screen saves goes through the same queue. The screen talks only to the host, through the context: it never reaches the host's own interface or another plugin.

## The context

Every capability is asynchronous, since each call crosses from the sandbox to the host.

| Capability      | What it does                                                                                |
| --------------- | ------------------------------------------------------------------------------------------- |
| `ctx.http`      | Makes a request in the plugin's session                                                     |
| `ctx.browser`   | Opens a page in a browser view in the plugin's session, and runs the plugin's scripts in it |
| `ctx.ui`        | Shows the picker; opens the plugin's screen                                                 |
| `ctx.downloads` | Queues a download; tells which of the plugin's item keys were downloaded                    |
| `ctx.files`     | Writes a text or JSON file into the plugin's download folder                                |
| `ctx.storage`   | Keeps the plugin's own data between runs                                                    |
| `ctx.settings`  | Reads the plugin's settings                                                                 |
| `ctx.tools`     | Runs typed operations of the host's tools                                                   |
| `ctx.progress`  | Reports the progress of the current call                                                    |
| `ctx.signal`    | Tells the plugin the current call was cancelled                                             |

### Requests: `ctx.http`

The host makes the request on the plugin's behalf, in the plugin's session ([ADR-0020](../50-decisions/0020-a-plugins-requests-and-downloads-go-through-net-request.md)). Only the sites the plugin declared are reachable; anything else is refused, and so is a redirect that leads elsewhere. The plugin learns the address a request finally reached. If the user signed in, the session's cookies go with the request; the plugin never sees them, and response headers that would carry cookies are not passed back to it. The host is not a browser page, so the same-origin rules of the web do not limit these requests.

A plugin may set the headers a site checks, such as `Referer`, but not `Cookie`: the cookies that go with a request are the session's alone, the same whether or not the user signed in. The User-Agent is the one the user chose in the app's settings, unless the plugin sets its own for a request.

### Pages: `ctx.browser`

Opens a page in a browser view running in the plugin's session — for pages that assemble their content with scripts, and for plugins that let the user pick things on any page. The plugin can run its scripts in the page and read back what they return. Signed-in sessions apply. How the browser view treats requests a page makes to sites the plugin did not declare is not decided yet: a strict filter breaks most real pages, and an open one gives the plugin's scripts a way out.

### The picker: `ctx.ui.choose`

Asks the host to show the picker with the options the plugin gives — each one a variant, with what the user needs to choose: a label, a size, a thumbnail. It resolves with the user's choice, or with nothing if the user dismissed it. The host may answer without showing anything, from a choice the user asked it to remember for this plugin.

Using the picker is up to the plugin. It may ask on its own screen instead, or not ask at all.

### Downloads: `ctx.downloads`

`enqueue` turns a download request into a download item in the host's queue and returns without waiting for the download. A request carries:

- **the streams**, each an address with the headers it needs; an HLS media playlist counts as one stream, whose segments the host fetches itself ([ADR-0019](../50-decisions/0019-hls-is-fetched-by-the-host-and-assembled-offline.md));
- **a post-processing step**, if the streams have to be merged or converted;
- **the path** of the result, relative to the plugin's download folder;
- **the item key**, the plugin's own identifier for what is being downloaded, such as the id the source gives it;
- **what to show** in the queue and the history: a title, a thumbnail.

The streams are downloaded in the plugin's session and through its filter, like its requests: a download is no way around the plugin's permissions. A path that tries to leave the download folder is refused.

The plugin asks the history which of its item keys were downloaded, and so learns about downloads that finished while it was not running. The history, not the plugin, is the record of what was downloaded.

### Files: `ctx.files.write`

Writes a text or JSON file, such as metadata next to the media, at a path relative to the plugin's download folder. A path that tries to leave the folder is refused. Like every file the host saves, it carries the operating system's mark of a file from the internet. Limits on the size and kind of such files are not decided yet.

### Storage and settings: `ctx.storage`, `ctx.settings`

Storage is the plugin's own data, a store of keys and JSON values held by the host apart from the download folder and out of the user's sight. It lasts across runs and updates and is deleted with the plugin. A plugin that tracks something over time, such as which items of a list it has already offered, keeps that here. It is the only store of a plugin that lasts: `localStorage` and IndexedDB work in its sandbox but last only while the plugin runs, so that what a plugin keeps is always in one place the host can see and delete.

Settings are read only. The user changes them in the form the host draws from the settings in the manifest, and the host checks stored values against them; a plugin never draws its own settings form, even on its own screen.

### Tools: `ctx.tools`

Typed operations of the tools the host ships, such as ffmpeg, on files in the plugin's download folder. A plugin never passes a tool raw arguments, and uses only the tools its manifest declares. Most plugins never call `ctx.tools` directly, because post-processing is part of a download request. Which operations exist at the start is not decided yet; the candidates are merging, changing the container, extracting audio, converting, and embedding a cover and metadata.

### Progress and cancelling: `ctx.progress`, `ctx.signal`

`ctx.progress` reports how far the current call has got, for the host to show. `ctx.signal` is an `AbortSignal`, aborted when the user cancels or the host needs to stop the plugin. Both are part of the contract from the start, because adding cancelling to plugins later would mean rewriting all of them.

## Rules

What the host guarantees:

- A plugin starts only when the user calls on it, and never in the background.
- A plugin's session, storage, settings, download folder and history entries belong to its id and survive runs and updates.
- Downloads outlive the plugin that queued them.
- A plugin is never asked for more access while it runs; what it may reach is what the user saw at install.
- Whatever a plugin sends is parsed against the contract's schema before the host acts on it; a call that does not parse is refused whole, never carried out in part ([ADR-0010](../50-decisions/0010-schemas-are-defined-with-zod.md)).

What a plugin must keep to:

- Everything it uses is bundled; it loads no code at run time. The sandbox enforces this ([ADR-0021](../50-decisions/0021-a-plugin-runs-only-the-code-it-ships.md)), so a bundled library that generates code at run time fails there, and so does WebAssembly.
- It keeps nothing in memory or in its sandbox's web storage that has to survive a stop.
- It stops promptly when `ctx.signal` is aborted.
- Its probe, if it has one, looks at the link alone.

## Versioning

The contract is `@wissel/sdk`, and it shares the app's version ([ADR-0009](../50-decisions/0009-the-plugin-contract-shares-the-apps-version.md)): Wissel 1.4 implements version 1.4 of the contract. A plugin declares the range of Wissel versions it was built for, and the host refuses to load a plugin outside its range with a message the user can understand, instead of failing at run time.

- **The SDK and the app share major and minor versions.** Only patch versions are their own. The SDK is published with every minor release of the app, whether or not the contract changed.
- **A minor version only adds.** Adding a capability or an optional field does not break plugins: a plugin that does not know it does not use it.
- **A major version is for breaking the contract, and nothing else.** Changing what a function takes or returns breaks plugins, so signatures do not change within a major version. A redesign of the app is a minor version.
- **The app and the contract stay at 0.x** until three plugins of very different kinds work on the contract: one that downloads streams over plain requests (HLS or DASH), one with a screen and a browser view (picking images on any page), and one that signs in to a site. Until then a minor version may break plugins without ceremony, and both reach 1.0 together.
- How long the host keeps supporting the previous major version is not decided yet. Without such a window, every third-party plugin stops working on the day of the first major release.

## Open questions

- Whether the picker lets the user choose several items at once, or a choice of many stays with plugin screens.
- How the browser view treats requests a page makes to sites the plugin did not declare.
- What opens the sign-in window — the plugin asking, the user from the plugin's settings, or both — and how the host tells that signing in succeeded.
- What opening a plugin without a screen does, when the user clicks its card without a link.
- How a download whose addresses expired in a long queue gets fresh ones; the item key is the hook for asking the plugin.
- How the host treats a plugin installed from a file under a publisher the catalog reserves for someone else.
- Limits on the size and kind of files `ctx.files.write` accepts.
- How a plugin's screen plays audio and video from its sites. Images come through `ctx.http` and are shown as blobs ([ADR-0021](../50-decisions/0021-a-plugin-runs-only-the-code-it-ships.md)).
- Limits on `ctx.http`: the largest response it hands to a plugin and how long it waits. A response larger than that is a download, not a request.
- How a plugin reaches its locale files at run time, for its screen and its messages.
- The post-processing operations available at the start.
- What happens to a call that is running when its plugin is updated.
- The support window for the previous major version of the contract.
