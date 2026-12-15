# How to maintain this documentation

## The one rule

**Do not write down what the code already states.** Endpoint signatures, DTO fields, enum values and directory listings go stale within weeks and are always available from the source. Write down the things source code cannot express: intent, constraints, rejected alternatives, domain rules, and the shape of the system as a whole.

Concretely, everything this project already generates must never be duplicated here. Keep the list below current, so a writer can check it at a glance:

- Nothing yet.

Reference them by link instead.

## Never here

- **Secrets.** No credentials, tokens, keys or connection strings, not even for a local environment and not even expired. Document which values exist and where they come from; never what they are.
- **Personal data.** No real user records in examples.
- **Anything generated.** See above.

## File layout

- Top-level folders carry numeric prefixes (`00-`, `10-`, …) so that alphabetical sorting in the editor matches reading order, with gaps left for future sections.
- One topic per file. `kebab-case.md`. If a file passes ~300 lines, split it.
- Every section has a `README.md` listing the documents it holds, one line each. Add a new document to that list in the same change — a document missing from its section index does not exist for the reader.
- The root [README.md](README.md) maps the sections only. It does not list documents, so adding one never touches it.
- [.templates/](.templates/) holds starting points for ADRs, features and guides. Architecture documents deliberately have no template — their shape differs too much from one to the next for a common skeleton to help.

## Front matter

Every document starts with:

```yaml
---
title: Short human title
status: draft | active | deprecated
updated: YYYY-MM-DD
---
```

- `status: draft` — being written, do not rely on it.
- `status: active` — believed to match reality as of `updated`.
- `status: deprecated` — kept for history; must link to its replacement.

Update `updated` whenever you change the substance of a document, not for typo fixes.

ADRs are the one exception: they use their own lifecycle, `status: proposed | accepted | superseded`. A decision is not "deprecated", it is replaced by a later decision.

## Language

Documentation is written in **English**, including headings, file names and diagram labels.

## Formatting

Markdown is not hard-wrapped. One paragraph, bullet or table row is one line however long it runs, and the editor wraps it on screen. A newline starts a new block; it is never the continuation of a sentence. Hard wrapping makes every later edit reflow a whole paragraph and turns a one-word change into a multi-line diff.

## Linking to code

Relative paths such as `../wissel/src/...` resolve inside an editor workspace but break on GitHub. Prefer:

1. **A path in backticks** when you mean "this concept lives roughly here" — `server/src/modules/billing/`. Survives GitHub, readable, no false precision.
2. **A GitHub permalink with a commit SHA** when you mean a specific line and it must not drift: `https://github.com/usewissel/<repo>/blob/<sha>/src/...#L42`.

Never link to a line number on a branch — it silently starts pointing at unrelated code.

## Diagrams

Use **Mermaid fenced blocks** inside the Markdown, not exported images. GitHub renders them natively, editors render them in preview, and they produce readable diffs in a pull request. Binary images belong in `assets/` and only when Mermaid genuinely cannot express the thing.

## Decisions

Non-obvious choices are recorded as ADRs in [50-decisions/](50-decisions/) using [.templates/adr.md](.templates/adr.md).

ADRs are **append-only**. A decision that is reversed is not edited: its `status` becomes `superseded` with a link forward, and a new ADR is written. The history of decisions is more valuable than a tidy current snapshot.

## Keeping it honest

Documentation rots silently. Two habits prevent most of it:

- When a change makes a document wrong, fix the document **in the same pull request**.
- When you find a stale document, either fix it or mark it `status: deprecated`. Leaving a confidently wrong document in place is worse than having no document.

## Keep a rendered site possible

There is no documentation site today, but the structure stays compatible with MkDocs Material so that one can be added later without moving content. In practice that means: flat numbered top-level sections, a `README.md` index in each of them, relative links between documents, and no reliance on how a file happens to sit on disk.

The reasoning is in [ADR-0001](50-decisions/0001-documentation-in-a-separate-repository.md).
