# Wissel Docs

Project-wide documentation for **Wissel** — a desktop app for saving media from the web, extended by plugins that run in a sandbox.

This repository holds knowledge that is **not derivable from the source code**: product intent, cross-repository architecture, domain rules, and the reasoning behind decisions. Anything a reader could learn faster by opening the code does not belong here.

## Map

| Section                              | Contains                                 | Read it when                                 |
| ------------------------------------ | ---------------------------------------- | -------------------------------------------- |
| [00-overview/](00-overview/)         | Product intent, glossary, repository map | You are new to the project                   |
| [10-architecture/](10-architecture/) | How the system is built, per layer       | You need to change something structural      |
| [20-features/](20-features/)         | Domain rules per feature                 | You are implementing or debugging a feature  |
| [30-guides/](30-guides/)             | Step-by-step developer procedures        | You need to _do_ a specific task             |
| [40-operations/](40-operations/)     | Deployment, infrastructure, runbooks     | Something is broken in a running environment |
| [50-decisions/](50-decisions/)       | ADRs — decisions and their reasoning     | You wonder "why is it like this?"            |
| [60-conventions/](60-conventions/)   | Code style, Git flow, naming, API design | You are writing code or reviewing a PR       |

Each section carries its own `README.md` listing the documents it holds.

## Writing documentation

See [CONTRIBUTING.md](CONTRIBUTING.md) for the rules: file layout, front matter, how to link to code, and what must never be written down here.

## Licence

The documentation is licensed under [CC BY 4.0](LICENSE). Code samples in it are under [MIT-0](https://spdx.org/licenses/MIT-0.html): copy them into your own code without keeping any notice. Wissel's code is under MIT ([ADR-0008](50-decisions/0008-code-is-under-mit-and-documentation-under-cc-by.md)).
