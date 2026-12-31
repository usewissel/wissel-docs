---
title: Plugin contract
status: active
updated: 2026-12-31
---

# Plugin contract

What a plugin is made of, what the host does with it, what a plugin may ask of the host, and the rules on both sides. It is the reference for writing the host's plugin runtime and for writing plugins.

The host installs plugins and runs their `handle` in a sandbox, and every capability of the context the SDK has works: `ctx.progress`, `ctx.signal`, `ctx.text` with `ctx.locale`, `ctx.http`, `ctx.ui.choose`, `ctx.ui.signIn`, `ctx.downloads`, `ctx.files.write`, `ctx.storage` and `ctx.settings`. `probe`, `ctx.browser` and `ctx.tools` are not in the SDK yet, and of the plugin's screen only the manifest's `screen` is, which the host does not act on yet. The SDK exists. `@wissel/sdk`, in `packages/sdk` of the `wissel` repository, holds the contract's types and schemas, and they are the source of truth for names and fields. The names below are the SDK's; this document keeps what the types cannot say: the rules, the guarantees and the reasons. Where something here is decided but not yet in the SDK, it says so.

Read [system-overview.md](system-overview.md) first: it shows where plugins sit in the host. The terms are defined in the [glossary](../00-overview/glossary.md). The decisions this contract rests on are [ADR-0003](../50-decisions/0003-plugins-run-in-a-sandbox.md) (the sandbox), [ADR-0004](../50-decisions/0004-a-plugin-leads-the-handling-of-a-link.md) (the plugin leads, the host downloads and writes), [ADR-0005](../50-decisions/0005-plugins-sign-in-through-a-session-they-cannot-read.md) (signing in), [ADR-0009](../50-decisions/0009-the-plugin-contract-shares-the-apps-version.md) (versions), [ADR-0010](../50-decisions/0010-schemas-are-defined-with-zod.md) (schemas), [ADR-0011](../50-decisions/0011-plugin-settings-use-wissels-own-format.md) (settings and texts), [ADR-0012](../50-decisions/0012-revoked-plugins-are-switched-off-from-a-signed-list.md) (revocation), [ADR-0020](../50-decisions/0020-a-plugins-requests-and-downloads-go-through-net-request.md) (requests and downloads) and [ADR-0021](../50-decisions/0021-a-plugin-runs-only-the-code-it-ships.md) (the code a sandbox runs). How the host implements the sandbox and the requests is in [main-process.md](main-process.md).

## What a plugin is

A plugin is a prebuilt archive, a zip file with the `.wissel` extension ([ADR-0016](../50-decisions/0016-a-plugin-is-a-zip-archive-named-wissel.md)):

- **a manifest**, which the host reads without running anything;
- **locale files**, one per language, holding the plugin's texts;
- **the plugin's code**, bundled into a single file that runs in the plugin's sandbox and exports the entry points;
- **the plugin's screen**, if it has one, bundled the same way;
- **an icon.**

The archive has no dependencies and no install scripts: whatever a plugin uses is bundled into it, and nothing runs when it is installed. Plugins are web code — TypeScript compiled to JavaScript — with no Node, no `fs`, no `child_process` and no Node libraries. What the sandbox itself offers, such as `DOMParser` and `JSON` for parsing, is available; everything else comes through the context. A plugin runs only the code in its archive: its sandbox refuses to evaluate strings as code, to run WebAssembly and to load scripts from anywhere else, and makes no request of its own outside the plugin's files ([ADR-0021](../50-decisions/0021-a-plugin-runs-only-the-code-it-ships.md)).

The archive holds `manifest.json` at its root. The host refuses an archive larger than 16 MiB, with more than 1,000 entries, or larger than 64 MiB once unpacked. Every name in it is a path under the rules of [Paths](#paths); no two names may be one once case and Unicode normalization are ignored, as they are on macOS, and no name may be both a file and a folder. Entries are stored or compressed with deflate. An archive made with macOS Finder usually breaks these rules: Finder adds entries such as `__MACOSX/._manifest.json`, and a folder above the plugin's files when it compresses a folder. `zip -r ../plugin.wissel . -x '.*' -x '*/.*'`, run inside the folder of the plugin's files, makes one that keeps them: without the two exclusions `zip` adds hidden files and folders, such as `.DS_Store` and `.git`, at any depth, and the host refuses their names.

Plugins are written against `@wissel/sdk` ([ADR-0006](../50-decisions/0006-the-sdk-lives-in-the-apps-repository.md)), which has five entries:

| Entry                              | For                                                                                                                                                                                                                              |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `@wissel/sdk`                      | Plugins: the contract's types, `definePlugin`, `defineSettings`, `safeFileName`, `isHostError`, `isHostErrorCode` and `createHostError`. Nothing behind it imports zod or Node at run time, so neither reaches a plugin's bundle |
| `@wissel/sdk/schemas`              | The host, plugin builds and the catalog's checks: every schema of the contract, defined with zod ([ADR-0010](../50-decisions/0010-schemas-are-defined-with-zod.md))                                                              |
| `@wissel/sdk/testing`              | Plugin tests: `createTestContext`, a stand-in context ([Testing a plugin](#testing-a-plugin))                                                                                                                                    |
| `@wissel/sdk/build`                | Plugin builds, in Node: `writeSettings`, which writes the settings described with `defineSettings`, and their texts, into the built plugin ([The manifest](#the-manifest)); `manifestSettings`, the manifest's `settings` they come to, for a plugin's tests |
| `@wissel/sdk/manifest.schema.json` | Editors: the manifest's schema as JSON Schema. It cannot express every rule, so a full check needs `@wissel/sdk/schemas`                                                                                                         |

The SDK does not carry the transport between the sandbox and the host: the host supplies the context at run time.

## The manifest

The manifest tells the host everything it needs before running a plugin: whether the plugin fits a link, what it may reach, what to show the user at install.

| Part           | Meaning                                                                                                                                                                                                                                                                                                                                                                                                |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Identity       | `id`, of the form `publisher.name`, at most 64 characters, unique and never changed ([ADR-0017](../50-decisions/0017-a-plugin-id-is-publisher-and-name.md)). The plugin's session, storage, settings, download folder and history entries all belong to this id, so an update keeps them, and a plugin under a new id starts from nothing                                                              |
| Version        | `version`, the plugin's own, semver                                                                                                                                                                                                                                                                                                                                                                    |
| API version    | `apiVersion`, a caret range on a minor version of Wissel, such as `^1.4.0`: the contract shares the app's version ([ADR-0009](../50-decisions/0009-the-plugin-contract-shares-the-apps-version.md)). Only the minor version is named, since a minor version only adds and any wider range would claim a future major. The key does not carry the product's name, so a rename never breaks the contract |
| Files          | `main`, the plugin's code; `icon`; `locales`, the folder of locale files. Paths inside the archive, under the same rules as every other path ([Paths](#paths))                                                                                                                                                                                                                                         |
| Texts          | `name` and `description`, as `%key%` references into the locale files, and `defaultLocale` ([ADR-0011](../50-decisions/0011-plugin-settings-use-wissels-own-format.md))                                                                                                                                                                                                                                |
| Match patterns | `matches`: the links the plugin handles, in `URLPattern` syntax without regular-expression groups, or `*` alone for any link ([ADR-0015](../50-decisions/0015-match-patterns-use-urlpattern.md)). Matching runs in the main process, where a backtracking expression from someone else's manifest could hang the host                                                                                  |
| Probe          | `probe`: whether the plugin wants to be asked about links its patterns fit ([`probe(url)`](#probeurl)). Not in the SDK yet, so a manifest that names it is refused                                                                                                                                                                                                                                     |
| Permissions    | `permissions.sites`: the sites the plugin may reach ([Sites](#sites)). `permissions.signIn`: the sign-in pages it opens, each an `https:` address on a declared site. `permissions.tools`: the host's tools it calls through `ctx.tools`, `ffmpeg` or none; putting the streams of a download together, and writing tags and a cover into it, needs none ([Tools](#tools-ctxtools))                    |
| Screen         | `screen`: whether the plugin has a screen of its own ([The screen](#the-screen)). The host does not act on it yet                                                                                                                                                                                                                                                                                      |
| Settings       | `settings`: the plugin's settings in Wissel's own format, from which the host draws the form ([ADR-0011](../50-decisions/0011-plugin-settings-use-wissels-own-format.md))                                                                                                                                                                                                                              |

Every object in a manifest is strict: an unknown key, a typo included, is refused. `screen`, `settings`, `signIn` and `tools` may be left out, which is why the SDK has two types: `ManifestInput` as an author writes it, `Manifest` as the host holds it.

An illustrative manifest:

```json
{
  "id": "example.archive",
  "version": "1.2.0",
  "apiVersion": "^0.1.0",
  "main": "plugin.js",
  "icon": "icon.png",
  "locales": "locales",
  "defaultLocale": "en",
  "name": "%name%",
  "description": "%description%",
  "matches": ["https://archive.org/details/*"],
  "permissions": {
    "sites": ["archive.org", "*.archive.org"],
    "tools": ["ffmpeg"]
  }
}
```

The texts the manifest refers to live in the locale files, one per language, keyed the same way in each: the name, the description, and the labels of settings and of their options. Settings are an ordered list of fields, each with a key, a kind (text, number, toggle, choice), a label, an optional description, a default and simple limits: a number has an optional range and may ask for a whole number, which makes its default and its range whole too; a text holds at most 1,000 characters; a choice has its options, each a value of letters, digits, `_` and `-`, at most 64 of them, with a label. The format holds nothing the host cannot draw. Authors write neither by hand. They describe the settings in code with `defineSettings` from `@wissel/sdk`, each text a string in the default language or an object of texts by language tag. Once the plugin is built, `writeSettings` from `@wissel/sdk/build` writes the manifest's `settings` and the texts into the locale files of the built plugin, each text under a key of its own, `settings.<key>.label`, `settings.<key>.description` and `settings.<key>.options.<value>`, a file made for a language the plugin has none of; it checks what comes of it as the host checks a plugin it installs, and writes nothing when that finds a problem. `SettingsValuesOf` gives `definePlugin` the type of the values. The plugin's code imports the description with `import type`, so none of it reaches the plugin's bundle; `examples/hello` in the `wissel` repository calls `writeSettings` from its Vite build. [ADR-0011](../50-decisions/0011-plugin-settings-use-wissels-own-format.md) has a fuller example.

Every file in the folder of locale files is named by its language tag in canonical case, such as `pt-BR.json`. The default language's file holds every text the manifest refers to, and every text the plugin shows while it runs ([Texts](#texts-ctxtext-ctxlocale)); another language's may hold some, and a text it lacks is shown in the default language. It holds only texts under keys the default language's file has a text under, each with only the placeholders the default language's text under the key has: it translates, and adds nothing. The host refuses a plugin whose files break this, and `writeSettings` writes none that do. The host shows a plugin's texts in the first of the user's languages that the plugin has, a language matching with its last subtags dropped, as `pt-BR` falls back to `pt`, and in the default language when it has none of them. The icon is a PNG or an SVG file, as its extension tells.

Permissions are shown to the user before installing and enforced by the host at run time. A plugin cannot widen them from its code, and a call outside them is refused with an error: the host never asks the user for more access while a plugin runs.

### Sites

The sites a plugin declares are host names, `localhost` and IP addresses, each written as a URL writes it: a name in lowercase and in punycode, an address as `192.168.1.10` or, for IPv6, `[::1]`. `archive.org` is that name exactly; `*.archive.org` is its subdomains at any depth, but not `archive.org` itself, so a plugin that needs both lists both. A site carries no scheme, port or path: on a declared site both `http:` and `https:` are reachable, on any port.

`*` stands for every public site: every name and every public IP address, but not the user's own computer or the local network, neither `localhost` and the names under it nor an address the public internet does not reach. Beside `*` a list holds only such sites, `localhost` and local addresses, since any other would add nothing to it.

A name reaches only public addresses, under `*` and when declared alike. The host checks every address a name resolves to, right before it connects, and connects only to the public ones, refusing the request when there is none: a declared name that someone points at the local network, as DNS rebinding does, reaches nothing there. A plugin whose work is on the user's own computer or in the local network declares what it needs: `localhost`, which reaches the user's own computer alone, or IP addresses, each of which reaches itself alone. A name under `localhost` is refused in a manifest; the user's own computer is declared as `localhost`. The user sees these sites at install as a separate warning. On macOS, the first request to an address in the local network makes the system ask the user, once for the whole app, to let Wissel find devices on the local network, and until they do, such requests fail as `network`.

Addresses in `198.18.0.0/15`, set aside for benchmarking, count as public: VPN clients in fake-ip mode answer every name with one of them and connect on to the name themselves, so where such a client takes a name is out of the host's sight.

## Lifecycle

1. **Install.** The host checks the archive (against the catalog's hash, if it comes from the catalog), reads the manifest and shows the user the plugin's name, description, version and icon and what it may reach: its sites, `*` shown as every public site, its sign-in pages and its tools, with a separate warning for addresses in the local network or on the user's own computer. Nothing runs, and nothing is written until the user agrees. A plugin under the id of an installed one is an update of it (item 6). In developer mode the plugin comes from a folder instead, which the host watches and reads again whenever it changes: a plugin that stops passing the host's check stays installed and shows why, one whose manifest names another id does not pass, and one that comes to ask for more than the user granted waits for their consent, as an update does. Such a plugin's card offers the DevTools of its sandbox, which follow the plugin as its folder is read again.
2. **Matching.** When the user gives the host a link, it compares it with the match patterns of every installed plugin whose files pass the host's check. A pattern that leaves out the query or the fragment fits any; one that names a query matches it as it is written, so `?v=*` fits `?v=1&t=2` but not `?t=2&v=1`. A plugin that declares a probe is to be started and asked, but only once its patterns have fitted; probes are not in the SDK yet ([`probe(url)`](#probeurl)).
3. **Start.** The host starts a plugin's sandbox when the user calls on it: hands it a link, opens its screen or, for a plugin loaded from a folder, opens its DevTools. The host never starts a plugin on its own, save the next sandbox of a plugin loaded from a folder whose DevTools stay open while the folder is read again, and starts only one that is switched on and ready: not one waiting for consent, built for other versions of Wissel, or whose files do not pass the check.
4. **Calls.** The host calls an entry point with a context. A plugin handles one link at a time. Every call can be cancelled.
5. **Stop.** The host may stop a plugin whenever no call is running and its screen is closed; it stops one that has had no call for a minute, unless the plugin is loaded from a folder and the DevTools of its sandbox are open. A plugin keeps nothing between runs that it cannot afford to lose, neither in memory nor in its sandbox's web storage, which is cleared when it stops; what has to last goes to its storage.
6. **Update.** The host replaces the archive and keeps everything bound to the plugin's id. If the new version asks for more permissions than the user granted, the plugin waits for the user to agree again and does not run until they do; whether it is switched on stays as the user left it. Installing a plugin under the id of an installed one, from an archive or from a folder, is an update: the review shows the installed version and marks every permission the user has not granted, and once they agree, what they have granted becomes what the new manifest asks for, whether narrower or wider. An older version may replace a newer one, marked as older in the review, since otherwise the only way back from a broken update would be removing the plugin and everything bound to its id. An update from an archive, or from another folder than the one the installed plugin is loaded from, takes over the plugin's session with its sign-ins: when the user granted the installed plugin sign-in pages and its session holds a cookie, the review tells that the update can act on the user's behalf on those sites, and offers, switched on, to sign the plugin out before installing it ([Signing in](#signing-in-ctxuisignin)). A cookie alone does not tell that the user signed in, since a site may set one in answer to any of the plugin's requests, so the review says the user may be signed in. A plugin that changes in the middle of a call — updated, read again from its folder, switched off or removed — is stopped at once, the call with it: the code it runs is no longer the plugin's files, and what it may reach may have changed.
7. **Revocation.** A plugin on the revocation list is switched off on every computer and is not started again. The list is signed and versioned; the host keeps the last one it got and never asks the user what to do when a fresh one cannot be fetched ([ADR-0012](../50-decisions/0012-revoked-plugins-are-switched-off-from-a-signed-list.md)).
8. **Removal.** The host deletes the plugin's session, storage and settings, the answers the user asked the picker to remember for it, and its own copy of the plugin's archive; a folder the plugin was loaded from stays as it is. The files in its download folder stay, and so does its history: they are the user's, and a plugin installed again under the id finds them.

## Entry points

A plugin's code exports its entry points as its default export, wrapped in `definePlugin`, which gives `ctx` its type.

### `handle(url, ctx)`

Called when the user hands a link to the plugin. From here the plugin leads ([ADR-0004](../50-decisions/0004-a-plugin-leads-the-handling-of-a-link.md)): it may make requests, ask the user to choose through the picker, queue downloads, write its own files, open its screen with the link — or any combination of these, or nothing but report that the link offers nothing.

`handle` returns once the plugin's part is done. Queued downloads do not keep it running: they belong to the host. Once `handle` returns or throws, `ctx.signal` is aborted, and the host refuses with an `AbortError` any call made afterwards by work the plugin left going. If `handle` throws a plain `Error`, one whose `name` is `Error`, with a message, the host shows the user the message alone, as the plugin's own words: this is how a plugin tells that a link offers nothing it can save, or why it stopped, in a text from its locale files ([Texts](#texts-ctxtext-ctxlocale)). Anything else it throws, a `TypeError`, a `HostError` it let through or an `Error` with no message, the host shows as the plugin failing, with the name and the message of what it threw. A run that went well may end with a summary for the user in the same way, such as how many items it queued and how many were unavailable: `handle` resolves with a text, which the host shows in the run's row as the run finishing, in place of the word that it finished. The summary and the message of a plain `Error` keep their line breaks, and the host cuts either to 1,000 characters; an empty text is no summary, and a cancelled run shows none. `handle` resolving with anything but a text or nothing is the plugin's mistake, and fails the run with a `TypeError`. If the user cancels, `ctx.signal` is aborted, and the plugin is expected to stop promptly ([Progress and cancelling](#progress-and-cancelling-ctxprogress-ctxsignal)).

```ts
import { definePlugin, safeFileName } from '@wissel/sdk';

export default definePlugin({
  async handle(url, ctx) {
    const page = await ctx.http.get(url);
    const item = parseItem(page.text());

    // Options may carry fields of their own, such as `url`; the picker sees only its own fields.
    const choice = await ctx.ui.choose({ title: item.title, options: item.variants });
    if (!choice) return;

    await ctx.downloads.enqueue({
      streams: [{ url: choice.url }],
      path: safeFileName(item.title, choice.extension),
      key: item.id,
      title: item.title,
    });
    await ctx.files.write(safeFileName(item.title, '.json'), JSON.stringify(item.meta));
  },
});
```

### `probe(url)`

Optional, declared in the manifest. Called during matching, for a link the plugin's patterns already fit, to answer whether the plugin really handles it. A probe receives no context, makes no requests and has a short time limit: it inspects the link alone. This keeps matching free of network traffic before the user has chosen anything, the same reason short links are not expanded automatically.

Probes are not in the SDK yet: neither the manifest's `probe` nor the entry point, and the host asks no plugin about a link. They are to come once a plugin needs more than its match patterns can tell: answering means starting the plugin's sandbox while the user is still giving the link, a cost no plugin has called for yet.

### The screen

If the plugin has a screen, the host opens it in a tab, either from `handle` with a link or when the user opens the plugin. The screen gets the same context as `handle`, and the host's theme as CSS variables (colours, fonts, light or dark); `@urapps/ui` is the plugin author's option, not a requirement. Whatever the screen saves goes through the same queue. The screen talks only to the host, through the context: it never reaches the host's own interface or another plugin. Of screens, only the manifest's `screen` is in the SDK yet: the host does not act on it, and the context has no way to open a screen.

## The context

Every capability but the plugin's texts is asynchronous, since each call crosses from the sandbox to the host; the texts come with the call.

| Capability      | What it does                                                                                                    |
| --------------- | --------------------------------------------------------------------------------------------------------------- |
| `ctx.http`      | `request(request)` and `get(url, { headers })`: a request in the plugin's session                               |
| `ctx.browser`   | Opens a page in a browser view in the plugin's session, and runs the plugin's scripts in it. Not in the SDK yet |
| `ctx.ui`        | `choose(request)` and `chooseMany(request)`: the picker, of one option or of several; `signIn(page)`: signing in. Opening the plugin's screen is not in the SDK yet |
| `ctx.downloads` | `enqueue(request)` queues a download; `downloaded(keys)` tells which of the plugin's item keys were downloaded, and `states(keys)` where each of them stands |
| `ctx.files`     | `write(path, content)`: a text file in the plugin's download folder                                             |
| `ctx.storage`   | `get`, `set`, `delete` and `keys` over the plugin's own JSON values                                             |
| `ctx.settings`  | `get()`: the plugin's settings                                                                                  |
| `ctx.text`      | `text(key, values)`: the plugin's text in the user's language, its placeholders filled in; `ctx.locale` its language |
| `ctx.tools`     | Typed operations of the host's tools. Not in the SDK yet                                                        |
| `ctx.progress`  | `progress({ fraction })`: how far the current call has got                                                      |
| `ctx.signal`    | An `AbortSignal`, aborted when the current call is cancelled                                                    |

### Requests: `ctx.http`

The host makes the request on the plugin's behalf, in the plugin's session ([ADR-0020](../50-decisions/0020-a-plugins-requests-and-downloads-go-through-net-request.md)). Only the plugin's sites are reachable ([Sites](#sites)); anything else is refused, and so is a redirect that leads elsewhere. If the user signed in, the session's cookies go with the request. The host is not a browser page, so the same-origin rules of the web do not limit these requests.

A request has a URL, a method, headers and, unless it is a `GET` or a `HEAD`, a body. A plugin may set the headers a site checks, such as `Referer`. It may not set `Cookie`, since the cookies of a request are the session's alone, the same whether or not the user signed in; nor `Host`, which would lead a request on a shared server past the sites the plugin declared; nor `Proxy-*` or the headers the network stack writes itself. A body, text counted in UTF-8, holds at most 16 MiB; a larger one is refused as `invalid`. The User-Agent is that of the Chrome inside the app, as Chrome itself sends it, and the session asks sites for the user's languages; a plugin may set its own User-Agent for a request. A choice of the User-Agent in the app's settings is not in this version yet.

The response tells the address the request finally reached after its redirects, the status, the headers with lower-case names, a repeated header joined with commas, and the body as bytes, decoded as the site encoded it, with `text()` and `json()` to read it. `Set-Cookie` is never among the headers: the session stores cookies on its own, and the plugin never sees them. A `HEAD` request, and a `204` or `304` response, has no body, whatever its `content-length` says.

The body holds at most 16 MiB. A larger response is refused as `too-large`, as soon as its `content-length` says so, or once its bytes pass the limit when it is encoded or says nothing: a file that large is a download ([Downloads](#downloads-ctxdownloads)). A request waits at most 30 seconds for each byte, before the headers of its response and between the pieces of its body, and is refused as `network` once none comes. It has no limit as a whole; `ctx.signal` stops it instead, so a cancelled run breaks off its requests at once. The network stack holds back the first bytes of a body whose type it guesses, some 512 of them, so a response with no type, `text/plain` or `application/octet-stream` that trickles slower than that comes as no byte at all until they are in.

### Pages: `ctx.browser`

Opens a page in a browser view running in the plugin's session — for pages that assemble their content with scripts, and for plugins that let the user pick things on any page. The plugin can run its scripts in the page and read back what they return. Signed-in sessions apply. How the browser view treats requests a page makes to sites the plugin did not declare is not decided yet: a strict filter breaks most real pages, and an open one gives the plugin's scripts a way out.

### The picker: `ctx.ui.choose`, `ctx.ui.chooseMany`

Asks the host to show the picker. Each option is a variant, with what the user needs to choose: a label, optional details, a size, a thumbnail. Each also has an `id`, unique among the options and naming the same variant from one link to the next, so that the host can remember a choice. The plugin's options may carry fields of their own, such as the address to download; the picker receives only its own fields, and `choose` resolves with the plugin's own option object, or with `null` if the user dismissed the picker. The request around the options carries nothing of the plugin's own: a field the picker does not know is refused as `invalid`. A request offers at most 100 options; a choice among more belongs on the plugin's screen.

A request may name its question in `rememberAs`, such as `quality`, and only then does the picker offer to remember the answer. The name stays the same from one link to the next and names the question, never a thing a link leads to: a plugin that passed an item's id would have the host keep an answer for every item the user ever opened. The host keeps the answer for the plugin under that name, as the `id` of the option chosen, and from then on answers a request under it at once, without showing anything, whenever that `id` is among the options; otherwise it shows the picker with remembering switched on. The user forgets the answer by choosing with remembering switched off, or from the plugin's card. The plugin is not told whether the user answered or the host did.

`ctx.ui.chooseMany` asks the user to check any of the options instead, such as the tracks of an album to save. Its options are those of `choose`, each shown with a box to check; those the plugin marks `checked` are checked when the picker opens, and the user may check all of them, or none, at once. It resolves with the plugin's own option objects the user checked, in the order of the options, whatever order the user checked them in. When the user confirms none, it resolves with no options, which tells the plugin that the user wants none of these; only a picker the user dismissed resolves with `null`. The button that answers tells how many options are checked and, if any of them has a size, the sum of their sizes, given as the least it may be while some of them have none. The host never remembers an answer to it, so its request names no question: one with `rememberAs` is refused as `invalid`.

A thumbnail is an address the host fetches itself, in the plugin's session ([Rules](#rules)), once the picker comes to show the option. It reaches only the plugin's sites and goes out with none of the plugin's headers, so a site that wants a `Referer` gives no thumbnail. The host shows a PNG, JPEG, GIF or WebP of at most 2 MiB and 2048 pixels on each side, and tells the format by its bytes, not by the type the site sends. Any other image, a response that is not a success, and a request that fails or is refused leave the option without a thumbnail; the plugin is not told.

The picker asks one question at a time; a run that asks several at once, with `choose` or `chooseMany`, gets them one after another. A picker stays open until the user answers it, or until the run is cancelled or stops, which closes it. Waiting for the answer is part of the run, so a plugin waiting for the user is not stopped as idle. Using the picker is up to the plugin: it may ask on its own screen instead, or not ask at all.

### Signing in: `ctx.ui.signIn`

A plugin signs in to a site through its session, which it never reads ([ADR-0005](../50-decisions/0005-plugins-sign-in-through-a-session-they-cannot-read.md)). The host opens the site's own sign-in page, one of those `permissions.signIn` declares, in a window running in the plugin's session, and the user signs in there. The cookies stay in the session: the plugin's requests, its downloads and the thumbnails the host fetches for it carry them. The user opens the window from the plugin's card, at any of its sign-in pages, while the plugin is switched on and ready, or when the plugin asks; the host never opens it on its own. A plugin has one sign-in window open at most, and opening it again brings it to the front; it has one account on a site, since it has one session.

The window goes only to `https:` addresses on the plugin's sites, whether a link of its page or a server's redirect takes it there, and loads nothing from any other site, as no request of the plugin's session does: a site whose sign-in page needs another one, such as the host of its scripts, is signed in to once the plugin declares that site as well. Signing in with an account of another site works only on the same terms, and never with Google's, which refuses embedded browsers. The page opens no window, downloads nothing, and gets none of the permissions it asks for, nor Web Bluetooth or the file pickers of the File System Access API; a file input, through which the user gives the site a file, works.

`ctx.ui.signIn(page)` asks the user to sign in on `page`, one of the sign-in pages the manifest declares, or on the first of them when the plugin names none. A page that is no `https:` address is refused as `invalid`; one the manifest does not declare, and any while it declares none, as `forbidden`. The host shows the request in the row of the plugin's run, where the user opens the sign-in window or skips the request. The call resolves once the plugin's sign-in window is closed, whether the request or the card opened it, or once the user skips. It tells nothing of whether the user signed in, which the host does not know: every site has cookies and pages of its own. The plugin finds out with a request of its own for what it needs the sign-in for, once the call resolves, and asks again only when such a request shows the user is not signed in. Waiting for the user is part of the run, as at the picker: when the run is cancelled or stops, the call rejects with an `AbortError`, and the window stays open, since it is the user's.

The user signs the plugin out from its card. Signing out closes the sign-in window and deletes everything the plugin's session keeps, cookies and the sites' storage, the cookies that answers to the plugin's own requests set included; downloads already going on go on, and those that start later go without the sign-in. Removing the plugin deletes its session as well, and an update takes it over ([Lifecycle](#lifecycle), item 6).

### Downloads: `ctx.downloads`

`enqueue` turns a download request into a download item in the host's queue and returns without waiting for the download. A request carries:

- **the streams**, one to four, each an address of at most 8,192 characters with the headers it needs, and whether it is a plain file or an HLS media playlist, whose segments the host fetches itself ([ADR-0019](../50-decisions/0019-hls-is-fetched-by-the-host-and-assembled-offline.md)). One plain file with neither tags nor a cover is saved as it comes, under a path of any extension. Several streams, or an HLS stream, are put together in one file, with nothing re-encoded, in the container the extension of the path names: `.mp4`, `.m4a`, `.mov`, `.mkv`, `.webm`, `.ts` or `.mp3`, in any case; a request of them under any other path is refused as `invalid`, and so is one of several streams into `.mp3`, which holds one. The video and the audio of every stream are taken, in the order of the streams, and none of the pictures a stream carries, such as the cover of an MP3 or an M4A: the host's ffmpeg cannot write a picture whose size it learns only by decoding it ([ADR-0023](../50-decisions/0023-the-host-ships-its-own-minimal-build-of-ffmpeg.md)). Whether its codecs fit the container is the plugin's to know: H.264 does not go into WebM, nor anything but MP3 into `.mp3`, and an item that asks for it fails;
- **the path** of the result, relative to the plugin's download folder ([Paths](#paths));
- **the item key**, the plugin's own identifier for what is being downloaded, such as the id the source gives it, of at most 200 characters;
- **what to show** in the queue and the history: a title of at most 300 characters, and a thumbnail, an address of at most 8,192 characters;
- **the tags and the cover** of the file, if the plugin gives them ([Tags and a cover](#tags-and-a-cover)).

An HLS stream points at a media playlist that has ended, as a recorded video's has. The host reads it, fetches its initialisation segment and its segments one at a time, decrypts those encrypted with AES-128 in the `identity` key format, and joins them into one file before it puts the streams together ([ADR-0019](../50-decisions/0019-hls-is-fetched-by-the-host-and-assembled-offline.md)). The stream's headers go with every request of it: its playlist, its keys and its segments. Every address the playlist names must be on the plugin's sites: one outside fails the item before a segment is requested. An item fails, too, for a master playlist, which the plugin reads with `ctx.http` to choose a variant from; a live one, which has no `#EXT-X-ENDLIST`; one encrypted otherwise, such as with SAMPLE-AES or in a key format of DRM; and one above 16 MiB, 100,000 segments, or 32 MiB of addresses once resolved against its own. A segment that fails on the way, or whose site is busy, answering with a `5xx` or a `429`, is tried twice more.

The streams are downloaded in the plugin's session and through its filter, like its requests: a download is no way around the plugin's permissions. A stream outside the plugin's sites, whichever of the request's streams it is, is refused when it is queued, as `forbidden`; one that leads outside later, by a redirect, fails the item instead.

Once queued, an item is the host's. The host downloads three items at a time, in the order they were queued, and goes on once the plugin's run is over, however it ended. The streams of an item are downloaded one after another, then put together with the host's ffmpeg; an item whose streams cannot be put together fails, as any item does. It retries none on its own; the user may retry an item, or every item that failed or stopped at once, which downloads each from the start at the end of the queue. The plugin is not told how its items end. An item stops when the plugin may no longer run, switched off, removed or waiting for the user's consent, and the user may retry it once the plugin may run again. The queue holds at most 10,000 items of a plugin that are not over; one more is refused as `too-large`. A download never replaces a file: if its path is taken, the host saves it under a free name beside it, `name (2).ext` and on, and the history keeps the name. The thumbnail is fetched once, when the item is queued, as the picker fetches its own ([The picker](#the-picker-ctxuichoose-ctxuichoosemany)): from the plugin's sites, with none of its headers.

`downloaded(keys)`, given at most 1,000 keys, answers with those of them that name a finished item of the plugin, in their order; an item still queued counts once it finishes. A plugin learns this way about downloads that finished while it was not running: the history, not the plugin, is the record of what was downloaded.

`states(keys)`, given at most 1,000 keys, answers with what the host knows of each of them, in their order: whether an item of the plugin under the key is in the queue now, waiting or downloading (`queued`); whether one ever finished (`downloaded`), as `downloaded(keys)` tells; and how the last of them to end ended (`ended`): `finished`, `failed`, `cancelled` or `stopped`, the one queued later among those that ended at once. A key the host knows nothing of is neither queued nor downloaded, with no `ended`. A retry queues the same item again, so its key is queued and the way it ended before is forgotten; a key queued anew keeps its earlier items in the history, so a key downloaded before stays downloaded. A plugin run again while the items of its earlier run still download thus tells the keys it never queued from those waiting in the queue, and from those that failed, stopped or were cancelled, which it may queue again with fresh addresses. The plugin is still not told when any of this changes: it asks.

#### Tags and a cover

A request may give the tags of its file: `title`, `artist`, `album`, `albumArtist`, `genre` and `comment`, each a text of 1 to 300 characters with no control character and no lone surrogate; `track` and `disc`, each a number from 1 to 65,535 with how many there are, if that is known; and `date`, a year, `YYYY`, or a day of the calendar, `YYYY-MM-DD`. Tags hold at least one of them. It may give, too, the address of a cover, of at most 8,192 characters. A request with tags or a cover goes through ffmpeg, the one plain file of it too, and nothing is re-encoded, so its path names a container that keeps them: tags go into `.mp3`, `.m4a`, `.mp4`, `.mkv` and `.webm`, a cover into `.mp3` and `.m4a` alone. Any other request with them is refused as `invalid`: `.mov` would lose the album's artist and the numbers, and `.ts` keeps no tags. Which container is the plugin's to choose by what the stream holds, MP3 into `.mp3` and AAC into `.m4a`.

Tags and a cover each replace only their own. Tags replace the tags of the file the first stream comes with, and its chapters; the metadata of its tracks, such as their language and their names, stay. Given a cover alone, a file keeps its source's tags as ffmpeg reads them, and a plugin to whom they matter gives its own: ffmpeg reads an ID3v2.3 tag with the unsynchronisation flag only up to the first frame in which a byte was inserted. A cover is the only picture a file gets, since the host takes none of those its streams carry, so a file given tags alone loses the picture its source holds. An MP3 gets ID3v2.3 tags, which more players read than v2.4, and no ID3v1, its comment a COMM frame of the language `eng` whatever the language of its text, since Music shows no comment of the language `und`; an M4A gets the tags of iTunes; ffmpeg adds no tag of its own.

The cover is fetched in the plugin's session, through its filter, asking for a JPEG or a PNG, and a cover outside the plugin's sites is refused when the request is queued, as `forbidden`. It is fetched when the item's turn comes, before any of its streams, and once for every item of the plugin that names its address while the queue holds them, so the tracks of an album ask for its cover once. It must be a JPEG or a PNG of at most 16 MiB and 8,192 pixels a side, `MAX_COVER_BYTES` and `MAX_COVER_SIDE` of `@wissel/sdk/schemas`, as its header tells; the host does not decode it and writes its bytes as they are. A cover that cannot be had — its request refused or failed on the way, a redirect outside the plugin's sites included, a status other than a success, a body or a side too large, or another type — leaves every item that names it without a cover; it is asked for once for them all, as one that can be had is. The items go on: one with tags, several streams or an HLS stream through ffmpeg, its tags written, and one plain file without tags saved as it comes, keeping its source's tags and picture. Such an item finishes, `downloaded` counts it, and the history tells why it has no cover; the plugin is not told.

### Files: `ctx.files.write`

Writes a text file, such as metadata in JSON next to the media, at a path relative to the plugin's download folder ([Paths](#paths)). Like every file the host saves, it carries the operating system's mark of a file from the internet. A file holds at most 16 MiB of text in UTF-8; a larger one is refused as `invalid`. A file written at a path that has one replaces it, in one step, so a plugin may write its metadata again on every run; the folders of the path are made as needed. A failure on the disk, such as a file standing where the path needs a folder, reaches the plugin as `internal`, which does not tell the plugin's folder's path.

### Paths

A path a plugin gives, for a download or a file, is relative to its download folder: segments joined by `/`, each a name every desktop system takes as it is. A path is refused if it is absolute, climbs out of the folder, holds a backslash or a drive letter, has a segment that starts with a dot or ends with a dot or a space, uses a name Windows reserves, holds a control or bidirectional-override character, has a segment longer than 255 bytes, or is longer than 512 bytes in all. `safeFileName(text, extension)` turns any text, such as a title from a site, into a name that passes.

### Storage and settings: `ctx.storage`, `ctx.settings`

Storage is the plugin's own data, a store of keys and JSON values held by the host apart from the download folder and out of the user's sight. It lasts across runs and updates and is deleted with the plugin. A plugin that tracks something over time, such as which items of a list it has already offered, keeps that here. It is the only store of a plugin that lasts: `localStorage` and IndexedDB work in its sandbox but last only while the plugin runs, so that what a plugin keeps is always in one place the host can see and delete.

A key holds 1 to 200 characters, with no lone surrogate, which text in UTF-8 cannot keep. A value is JSON of at most 1 MiB once written, in UTF-8, that nests at most 100 levels of arrays and objects; a value held in several places of another counts in each, as JSON writes it. A key or a value past these is refused as `invalid`. The storage holds at most 10,000 keys and 10 MiB of keys and values written as JSON, counted in UTF-8, and a value that would take it past either is refused as `too-large`; the value it replaces no longer counts. `keys()` gives the keys in the order of their code points.

Settings are read only. The user changes them in the form the host draws from the settings in the manifest, and the host checks stored values against them; a plugin never draws its own settings form, even on its own screen. `definePlugin` takes the type of the settings, so that `ctx.settings.get()` returns it; `SettingsValuesOf` takes that type from settings described with `defineSettings`.

`ctx.settings.get()` gives every setting the plugin's current manifest declares: the value the user saved, if the setting takes it, or else the setting's default; a plugin without settings gets an empty object. A value an update leaves its setting not taking, since the kind of the field changed, an option went or the limits narrowed, counts as not saved, and a setting the manifest no longer declares is not given. The host keeps such a value all the same, and it counts again once the manifest declares a setting under its key that takes it, as a plugin rolled back after a broken update does. The user may change the settings while the plugin runs, and the plugin is not told: it reads them again with `ctx.settings.get()`.

### Tools: `ctx.tools`

Typed operations of the tools the host ships, such as ffmpeg, on files in the plugin's download folder. A plugin never passes a tool raw arguments, and uses only the tools its manifest declares. Most plugins will never call `ctx.tools` directly, because post-processing is part of a download request: putting several streams together, and writing tags and a cover into the file ([Tags and a cover](#tags-and-a-cover)), already are. That is the host's own work on what it downloaded itself, the plugin hands ffmpeg no argument, only streams, tags the host checks field by field and a cover the host fetches, and so it needs no `tools` permission ([ADR-0003](../50-decisions/0003-plugins-run-in-a-sandbox.md)). Which operations of `ctx.tools` exist at the start is not decided yet; the candidates are changing the container, extracting audio and converting.

### Texts: `ctx.text`, `ctx.locale`

`ctx.text(key, values)` gives the plugin's text under `key` in its locale files, in the language the host shows the plugin's name and settings in, or in the plugin's default language where that language's file has none ([The manifest](#the-manifest)). It is synchronous: the host hands the plugin its texts in that language with every call, as they read when the call starts. The texts the plugin shows while it runs, such as the title of a picker or the message of an error it throws for the user, live in the same files as those of its manifest, under keys of the plugin's own; the keys `name`, `description` and `settings.<key>…` are those of the manifest and of `writeSettings`.

A text may hold placeholders, a name between braces such as `{title}`, which `ctx.text` fills in with the values of the same names: a string as it is, a number as `String` writes it, never formatted, so that a year stays `2024`. Braces around anything but a name stay as they are. A value that itself holds a placeholder is put in once, as it is. A key no file has a text under throws a `RangeError`, and a placeholder with no value a `TypeError`: both are mistakes of the plugin, and the host shows them as such ([`handle`](#handleurl-ctx)). There are no plural forms: a text is written so as not to need one, as "Files: 12".

`ctx.locale` is the tag of the locale file the texts come from, such as `ru`, for formatting numbers and dates with `Intl` in the same language.

### Progress and cancelling: `ctx.progress`, `ctx.signal`

`ctx.progress({ fraction })` reports how far the current call has got, from 0 to 1, for the host to show; a report that does not parse is dropped. `ctx.signal` is an `AbortSignal`, aborted when the user cancels or the host needs to stop the plugin. Both are part of the contract from the start, because adding cancelling to plugins later would mean rewriting all of them.

When the user cancels, the signal is aborted with an `AbortError`, the calls still waiting for the host's answer reject with an `AbortError` at once, and so does every call the plugin makes from then on. The call counts as cancelled once `handle` ends, whether it returns or throws. A plugin that has not ended it five seconds later is stopped, its sandbox closed.

## Errors

A call the host refuses rejects with an `Error` whose `name` is `HostError` and whose `code` says why:

| `code`      | Meaning                                                                                                                                    |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `invalid`   | The call does not parse against the contract's schema; the error lists the issues                                                          |
| `forbidden` | The call reaches outside the plugin's permissions, such as a site it did not declare                                                       |
| `network`   | The request or download failed on the way                                                                                                  |
| `too-large` | The call asks for more than the host takes or hands over: a response above 16 MiB, a download past the most the queue holds of a plugin, or a value past what the plugin's storage holds |
| `internal`  | The host failed on its own side                                                                                                            |

The issues of an `invalid` error name, for each thing that does not parse, its `path` in the call's arguments, key by key, and a `message`. A call of one argument is parsed as that argument, and one of several as an object of them by name, so a path in `ctx.files.write(path, content)` starts with `path` or `content`.

A cancelled call rejects with an `AbortError`. The error crosses from the host to the sandbox as data and is rebuilt there, so a plugin recognises it by its `code`, with `isHostError` from the SDK, never with `instanceof`. `createHostError` builds one, for a plugin's tests that answer a request with a refusal, such as a `network` error.

A later minor version of the host may add codes, since a minor version adds ([Versioning](#versioning)). `isHostError` recognises a refusal by its name and a code of any text, so a plugin built against an earlier SDK still recognises it, and takes a code its SDK does not know, which `isHostErrorCode` tells, for `internal`.

## Testing a plugin

`createTestContext` from `@wissel/sdk/testing` gives a plugin's tests a `ctx` that behaves like the host's. It takes the plugin's manifest, settings, storage and locale files, and answers for requests, for the picker of one option and of several, for sign-ins, and for `downloaded` and `states`, from the keys a test gives as downloaded, each as a key whose last item finished, and the states of keys it gives, a key the plugin queues in the test being queued from then on; it records what the plugin did: requests, choices of one option and of several, the pages it asked the user to sign in on, downloads, files, storage and progress. With a manifest, every value of settings a test gives must be one of a setting the manifest declares, and one that setting takes, as every value the host hands a plugin is; otherwise the context is not made. So must the states of keys a test gives be ones the host could give, a key downloaded with an item that ended, and one whose last item finished downloaded. So must the storage a test starts with be one the host could hold: every entry one that `ctx.storage.set` keeps, and all of them within the keys and the bytes the host keeps for a plugin. So must the locale files: each one the host takes, the language a test chooses among them, by default the manifest's default language, and with a manifest, a file of the default language and translations it backs; `ctx.text` then gives the texts of the language chosen over those of the default one, as the host does, and `ctx.locale` that language. It parses every call as the host does, with `parseContextCall` from `@wissel/sdk/schemas` against `contextCalls`, the table of the context's calls with the schemas of their arguments and results, and refuses it the same way: as `invalid` when it does not parse, as `forbidden` when a request or a download, its cover included, reaches outside the manifest's sites or a sign-in asks for a page the manifest does not declare, as `too-large` when a test answers a request with a body above 16 MiB, when the plugin queues a 10,001st download, since none of them is ever over in a test, and when a value would take the plugin's storage past its keys or its bytes. It gives the keys of the storage in the order of their code points, as the host does. It resolves no name, so a request to a name that points into the local network, which the host refuses, passes in a test. Once a test aborts the signal with `abort`, a call still running and every call made after reject with an `AbortError`. Unlike the host, it throws on progress that does not parse, so that a test notices. At the picker, a test plays the user and the host's memory alike: it gets the request as the picker receives it, `rememberAs` included. At the picker of several, a test plays the user with the ids of the options to check, in any order, none of them, or `null`, and gets the request as the picker receives it, `checked` included; the context gives the plugin the options checked in their order, and fails the test on an id that is not one of the options, or one given twice, as the host refuses such an answer. At a sign-in, a test plays the user closing the sign-in window or skipping: its `signIn` is called with the page the host would open, the first of the manifest's when the plugin names none, and a test that has the user sign in answers the plugin's requests as for a signed-in user from then on. A plugin whose settings are described with `defineSettings` has no `settings` in the manifest it ships until its build writes them, so its tests give the context a manifest with `manifestSettings(settings)` from `@wissel/sdk/build`, the `settings` the build writes, and the context takes the values of those settings without a build. `examples/` in the `wissel` repository keeps a plugin's tests in `test/`, beside its `src/`, with the responses of sites they replay recorded in `test/fixtures/`.

## Rules

What the host guarantees:

- A plugin starts only when the user calls on it, and never in the background; a plugin loaded from a folder whose DevTools the user keeps open starts again each time its folder is read again.
- A plugin's session, storage, settings, remembered answers, download folder and history entries belong to its id and survive runs and updates.
- Downloads outlive the plugin that queued them.
- A plugin is never asked for more access while it runs; what it may reach is what the user saw at install.
- Whatever a plugin sends is parsed against the contract's schema before the host acts on it; a call that does not parse is refused whole, never carried out in part ([ADR-0010](../50-decisions/0010-schemas-are-defined-with-zod.md)).
- Every address a plugin hands the host — for a request, a download, a thumbnail or a cover — is fetched by the main process in the plugin's session, through its filter. The host's own interface never loads one itself: an image tag pointed at a site would be a request outside the plugin's permissions.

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
- **How the host checks `apiVersion`.** `^0.Y.0` allows Wissel 0.Y alone, and `^X.Y.0` with X above 0 allows Wissel X.Y and every later X.Z; the patch, pre-release and build of the app's version do not count. The host checks `apiVersion` before the rest of the manifest, so a plugin built for a later version, whose manifest may hold keys this version does not know, is refused as built for another version rather than as invalid.
- How long the host keeps supporting the previous major version is not decided yet. Without such a window, every third-party plugin stops working on the day of the first major release.

## Open questions

- How the browser view treats requests a page makes to sites the plugin did not declare.
- What opening a plugin without a screen does, when the user clicks its card without a link.
- How a download whose addresses expired in a long queue gets fresh ones; the item key is the hook for asking the plugin. Until then a plugin run again gets them itself, and queues anew the keys `states(keys)` tells are neither queued nor downloaded ([Downloads](#downloads-ctxdownloads)).
- How the host treats a plugin installed from a file under a publisher the catalog reserves for someone else.
- How a plugin's screen plays audio and video from its sites. Images come through `ctx.http` and are shown as blobs ([ADR-0021](../50-decisions/0021-a-plugin-runs-only-the-code-it-ships.md)).
- The post-processing operations beyond putting streams together and writing tags and a cover, such as extracting audio or changing the container, and how a download request asks for them.
- The support window for the previous major version of the contract.
