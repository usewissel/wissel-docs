---
title: Architecture decisions
status: active
updated: 2026-12-26
---

# Architecture decisions

Each non-obvious choice is recorded as a numbered ADR. ADRs are append-only: a reversed decision gets `status: superseded` plus a forward link, and a new ADR is written. See [CONTRIBUTING.md](../CONTRIBUTING.md#decisions).

Template: [.templates/adr.md](../.templates/adr.md)

File names follow `NNNN-kebab-case-title.md`, where `NNNN` is the next free four-digit number. Numbers are never reused and never renumbered — a link to an ADR must keep working forever.

## Index

| #                                                                                      | Decision                                                                     | Status   |
| -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | -------- |
| [0001](0001-documentation-in-a-separate-repository.md)                                 | Documentation in a separate repository                                       | accepted |
| [0002](0002-wissel-only-runs-on-the-desktop.md)                                        | Wissel only runs on the desktop                                              | accepted |
| [0003](0003-plugins-run-in-a-sandbox.md)                                               | Plugins run in a sandbox                                                     | accepted |
| [0004](0004-a-plugin-leads-the-handling-of-a-link.md)                                  | A plugin leads the handling of a link; the host downloads and writes         | accepted |
| [0005](0005-plugins-sign-in-through-a-session-they-cannot-read.md)                     | Plugins sign in to sites through a session they cannot read                  | accepted |
| [0006](0006-the-sdk-lives-in-the-apps-repository.md)                                   | The SDK lives in the app's repository                                        | accepted |
| [0007](0007-the-app-is-built-on-electron.md)                                           | The app is built on Electron                                                 | accepted |
| [0008](0008-code-is-under-mit-and-documentation-under-cc-by.md)                        | Code is under MIT, documentation under CC BY 4.0                             | accepted |
| [0009](0009-the-plugin-contract-shares-the-apps-version.md)                            | The plugin contract shares the app's version                                 | accepted |
| [0010](0010-schemas-are-defined-with-zod.md)                                           | Schemas are defined with zod                                                 | accepted |
| [0011](0011-plugin-settings-use-wissels-own-format.md)                                 | Plugin settings use Wissel's own format, with texts in locale files          | accepted |
| [0012](0012-revoked-plugins-are-switched-off-from-a-signed-list.md)                    | Revoked plugins are switched off from a signed list, without asking the user | accepted |
| [0013](0013-the-app-is-built-with-electron-vite-and-packaged-with-electron-builder.md) | The app is built with electron-vite and packaged with electron-builder       | accepted |
| [0014](0014-the-host-keeps-its-data-in-sqlite.md)                                      | The host keeps its data in SQLite                                            | accepted |
| [0015](0015-match-patterns-use-urlpattern.md)                                          | Match patterns use URLPattern                                                | accepted |
| [0016](0016-a-plugin-is-a-zip-archive-named-wissel.md)                                 | A plugin is a zip archive with the .wissel extension                         | accepted |
| [0017](0017-a-plugin-id-is-publisher-and-name.md)                                      | A plugin's id is its publisher and its name                                  | accepted |
| [0018](0018-how-the-apps-code-is-laid-out.md)                                          | How the app's code is laid out                                               | accepted |
| [0019](0019-hls-is-fetched-by-the-host-and-assembled-offline.md)                       | HLS is fetched by the host and assembled offline by ffmpeg                   | accepted |
| [0020](0020-a-plugins-requests-and-downloads-go-through-net-request.md)                | A plugin's requests and downloads go through net.request                     | accepted |
| [0021](0021-a-plugin-runs-only-the-code-it-ships.md)                                   | A plugin runs only the code it ships                                         | accepted |
| [0022](0022-a-plugins-connections-go-through-the-hosts-gate.md)                        | A plugin's connections go through the host's gate                            | accepted |
| [0023](0023-the-host-ships-its-own-minimal-build-of-ffmpeg.md)                         | The host ships its own minimal build of ffmpeg, under the LGPL               | accepted |

## Worth recording

The decisions a project made before it had anywhere to record them. Replace this list with the project's own; these are only the usual suspects.

- The repository layout: one repository or several.
- The framework, ORM or state library chosen over its obvious rival.
- The authentication scheme.
- Whether shared code is published as packages or duplicated on purpose.
- Anything a new team member has now questioned twice.
