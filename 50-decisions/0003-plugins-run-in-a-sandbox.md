---
title: 0003. Plugins run in a sandbox
status: accepted
updated: 2026-12-26
---

# 0003. Plugins run in a sandbox

## Context

Wissel's plugins are written by third parties and installed by people who do not read code ([product.md](../00-overview/product.md)). A plugin may come from the catalog, from a file, or from a link.

What a plugin needs is narrow: requests to a few sites, parsing HTML and JSON, a browser view of a page now and then, and handing files to the host. Some plugins also work with the user's signed-in session on a site.

Software that downloads media is a common disguise for malware, so a host that lets any plugin do anything would be one of the easiest ways to deliver it.

A plugin can also have a screen of its own ([glossary](../00-overview/glossary.md#from-a-link-to-a-file)). Third-party interface code drawn inside the app has to be isolated from the host whatever the plugin's code is allowed to do.

The host is an Electron app ([ADR-0007](0007-the-app-is-built-on-electron.md)), so Chromium's process sandbox is at hand.

## Decision

Every plugin runs in a sandbox modelled on browser extensions.

- **Isolation.** A plugin's code and its screen run in a sandboxed Chromium process, with no Node and no access to the host's internals. Everything a plugin does goes through the context the host supplies.
- **Permissions.** The manifest declares what a plugin may reach: the sites, signing in to them, the host's tools. The user sees this before installing. Requests are filtered on the plugin's own session, so a plugin cannot reach a site it did not declare; access to every site is a permission of its own, shown with a warning.
- **No native code.** A plugin ships no binaries and starts no processes. It uses the host's tools, such as ffmpeg, through typed operations only. The host's own work with a tool, such as putting the streams of a download together, needs no permission: the plugin hands the tool nothing but the streams it asked the host to download.
- **One set of rules.** Official plugins run under the same sandbox and permissions as any other; there is no trusted tier.

## Alternatives considered

- **Plugins as ordinary Node code with full access**, trusted through review and install-time warnings — the model of VS Code and Obsidian. Rejected:
  - Those tools serve developers, who can judge what they install, and whose extensions need to run compilers and read whole projects. Wissel serves people who do not read code, and its plugins need a few sites and a folder.
  - Review cannot protect users from a plugin with full access: the plugin can download its real code after it has passed review. In a sandbox, reviewing a plugin means checking its permissions and what it asks of the host — something a reviewer, or an automated audit, can actually verify.
  - The choice is not symmetric. Moving from full access to a sandbox later would break every plugin, after users had already run unrestricted code; moving the other way stays possible.
- **A sandbox by default, with a full-access tier for trusted plugins.** Rejected: once such a tier exists, every plugin author asks for it, and the sandbox stops being the norm. If a real need for native code appears, a tier like this can still be added later without breaking existing plugins — kept out of the catalog, with a warning on every install and every update.
- **Isolating plugins inside the host's own process** with Node's `vm` module, the `vm2` library or Node's permission model. Rejected: none of them is a security boundary. Node's documentation says so of `vm` and of the permission model, and `vm2` was abandoned over escapes that could not be fixed.

## Consequences

- A plugin installed from anywhere cannot read the user's files or reach sites it did not declare, and what it may reach is visible before it is installed.
- Plugins are web code bundled into a single file: no `fs`, no `child_process`, no Node libraries. Parsing HTML and JSON uses what the sandbox already provides.
- The host has to provide everything plugins cannot do themselves: requests with the plugin's session, a browser view, downloads, writing files, storage, post-processing. Each new need becomes a capability of the host, added in a host release; adding one does not break existing plugins.
- Ready-made native command-line tools are the one kind of need the sandbox leaves out. They can only become tools of the host, called through typed operations.
- Every running plugin is a process of its own. Plugins therefore start only when the user calls on them, and links are matched against manifests without running any plugin code.
- Reviewing plugins for the catalog becomes feasible, because a plugin's reach is declared and enforced rather than promised.
