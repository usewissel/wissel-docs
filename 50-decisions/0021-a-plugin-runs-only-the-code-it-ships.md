---
title: 0021. A plugin runs only the code it ships
status: accepted
updated: 2026-12-25
---

# 0021. A plugin runs only the code it ships

## Context

A plugin bundles everything it uses and loads no code at run time ([plugin-contract.md](../10-architecture/plugin-contract.md#rules)). Until now that was a rule for plugin authors, with nothing to enforce it.

Review is what makes the sandbox worth trusting: a reviewer, or an automated audit, checks what a plugin asks of the host ([ADR-0003](0003-plugins-run-in-a-sandbox.md)). A plugin that can evaluate a string as code, or load a script from a site, can do something other than what was reviewed, and the string can arrive after review.

A plugin reaches sites through `ctx.http`, which the host filters and makes in the plugin's session. Its pages, the one its code runs in and its screen if it has one, are served by the host's own protocol ([main-process.md](../10-architecture/main-process.md)), so the host decides their Content Security Policy.

## Decision

The host serves every page of a plugin with the policy:

```
default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self' blob:; font-src 'self'; connect-src 'self'; base-uri 'none'; form-action 'none'; sandbox allow-scripts allow-same-origin
```

- **Only the plugin's own files run.** No `eval`, no `new Function`, no inline scripts, no scripts or workers from `data:` or `blob:`, no WebAssembly, nothing from another origin.
- **The page makes no request outside its own origin.** Sites are reached through `ctx.http` only.
- **Styles, fonts and images come from the plugin's own files.** Images may also be blobs, which is how a screen shows an image it fetched through `ctx.http`.
- **The page is a sandboxed frame on its own origin.** `sandbox` lets its scripts run and keeps its origin, and forbids the rest, which the page and every frame inside it cannot undo: no windows, forms or downloads, and no printing or dialogs, through which the user would be asked something while a plugin runs or could save the page as a file past the host.
- **What the policy does not cover is closed from the main process**, where a plugin cannot undo it. A plugin's page runs in a session of its own that sends every connection to a proxy leading nowhere, loopback included, and its window allows WebRTC only through a proxy, so WebRTC reaches nothing. DNS prefetching is switched off for the whole app ([main-process.md](../10-architecture/main-process.md#rules-for-every-sandbox)).

## Alternatives considered

- **Leaving the rule to review.** Rejected: review would have to prove that no string a plugin evaluates ever comes from the network, which neither a reviewer nor an automated check can do. With the policy in place, review needs to look at the archive alone.
- **Allowing `'unsafe-eval'`** for libraries that generate code. Rejected for now: it is precisely the way to run code that review never saw.
- **Allowing `'wasm-unsafe-eval'`** for WebAssembly bundled into a plugin. Rejected for now for the same reason: it compiles any bytes, including bytes fetched at run time.
- **Removing WebRTC from the page's globals** in the loader, before the plugin is imported. Rejected: a plugin takes it back from an iframe of its own page.
- **`X-DNS-Prefetch-Control: off`** on the page. Rejected: it covers a page's own links, not `<link rel="dns-prefetch">`.

## Consequences

- What runs in a sandbox is what is in the plugin's archive, and a request from the page itself cannot get around `ctx.http`.
- Libraries that generate code at run time, such as some template engines and validators that compile their schemas, can be bundled into a plugin only in a mode that does not.
- WebAssembly does not run in a plugin, even when it ships in the archive.
- A screen's styles live in its CSS files or are set through the CSSOM: `<style>` elements and `style` attributes added at run time, as some CSS-in-JS libraries add them, are ignored, while `element.style` and constructed stylesheets work.
- A screen cannot use `alert`, `confirm`, `prompt` or `print`: whatever it asks of the user it asks in its own page.
- A screen shows an image from a site by fetching it through `ctx.http` and displaying it as a blob. How it plays audio and video from a site is decided together with plugin screens.
- A plugin's page and the plugin's session are different sessions. The page has no network at all; the plugin's cookies and the filter of its sites belong to the session in which the main process makes the plugin's requests.
- DNS prefetching is off in every window of the app, the host's own and sign-in windows included, which costs them some speed.
- The decision is cheap to loosen. Widening a directive later breaks no plugin and can come in a minor release, if a real need appears. Tightening it after plugins had come to rely on it would break them, which is why it starts strict.
