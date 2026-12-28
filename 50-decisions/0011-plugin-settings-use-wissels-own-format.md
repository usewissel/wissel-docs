---
title: 0011. Plugin settings use Wissel's own format, with texts in locale files
status: accepted
updated: 2026-12-28
---

# 0011. Plugin settings use Wissel's own format, with texts in locale files

## Context

A plugin declares its settings; the host draws the form in its own interface, stores the values, and the plugin only reads them ([plugin-contract.md](../10-architecture/plugin-contract.md#storage-and-settings-ctxstorage-ctxsettings)).

The host needs a plugin's settings without running the plugin: to draw the form, to supply defaults in `ctx.settings`, to check stored values, and to carry them across updates. Review needs to see them in the archive. The settings form is part of the host's trusted interface.

A plugin's texts are translated: its name, its description and the labels of its settings. The name and the description are shown before a plugin is installed, when nothing of it may run.

## Decision

- **Settings are data in the manifest, in a format of Wissel's own.** They are an ordered list of fields. Each field has a key, a kind (text, number, toggle, choice), a label, an optional description, a default, and simple limits: a range for a number and whether it is whole, at most 1,000 characters for a text, the options for a choice, each a value of letters, digits, `_` and `-` that can stand in the key of its label's text. The format holds nothing the host cannot draw.
- **Texts live in locale files.** The archive carries one file per language. The manifest refers to texts by key and names a default language. This covers the name, the description, and the labels of settings and of their options, and the texts the plugin shows while it runs, under keys of its own. The default language's file holds every text; another language's translates some of them, under the same keys and with the same placeholders, and adds none, which the host checks at install.
- **The host hands a plugin its texts.** With every call, the plugin's context carries its texts in the language the host shows its name and settings in, over those of its default language, and `ctx.text` gives one by key, synchronously, with its placeholders filled in; `ctx.locale` names the language. One rule chooses the language for everything the plugin shows, and the plugin reads nothing but what the host checked.
- **Authors write neither by hand.** They describe the settings in code with the SDK's `defineSettings`, texts beside them in every language. A step of the plugin's build, `writeSettings` from `@wissel/sdk/build`, writes the manifest's settings and the texts into the built plugin's locale files and checks them as the host does, and `SettingsValuesOf` gives the type of the values in `ctx.settings`; `manifestSettings` gives a plugin's tests the manifest's settings the step writes, without a build. The step is a function that any build calls once it has written the plugin, not a part of one bundler.
- **The host checks stored values** against a zod schema it builds from the plugin's settings ([ADR-0010](0010-schemas-are-defined-with-zod.md)). A value an update leaves its setting not taking counts as not saved, and is kept for a version that takes it again, as one rolled back does.

An illustration; the exact syntax is the SDK's:

```json
{
  "defaultLocale": "en",
  "name": "%name%",
  "settings": [
    {
      "key": "quality",
      "type": "choice",
      "label": "%settings.quality.label%",
      "options": [
        { "value": "best", "label": "%settings.quality.options.best%" },
        { "value": "audio", "label": "%settings.quality.options.audio%" }
      ],
      "default": "best"
    }
  ]
}
```

```json
{
  "name": "Internet Archive",
  "settings.quality.label": "Preferred quality",
  "settings.quality.options.best": "Best available",
  "settings.quality.options.audio": "Audio only"
}
```

## Alternatives considered

- **A subset of JSON Schema.** Rejected: it describes data, not a form. It has no translations, gives a choice's options labels only through verbose `oneOf` and `const`, does not guarantee the order of fields, and says nothing about how to draw one. Authors would not know which part of the specification the host supports.
- **A zod or joi schema exported by the plugin.** Rejected: that is code, not data, and the host could only get it by running the plugin.
- **A method such as `getSettings()`, returning the settings at run time.** Rejected. The plugin would run just to show a form, and again whenever the host needed the schema. Review would see one set of settings while users could get another. Texts chosen at run time and drawn in the host's trusted interface could imitate the host itself, for example by asking for a password, out of review's sight.
- **Translations inline in the manifest.** Rejected: the manifest grows with every language, and adding a language means editing it.
- **The plugin reading its locale files from its own origin, the host telling only the language.** Rejected: the SDK would carry a second copy of the rule that chooses the language, which could drift from the host's, the texts would come asynchronously, a plugin's tests would need a stand-in for `fetch` all the same, and the languages the sandbox's page reports are not those of the system the host chooses by.
- **A plugin of one bundler, such as Vite, or a command-line tool for the build step.** Rejected: a bundler's plugin ties every author to that bundler, and a command-line tool would have to load the author's TypeScript itself; a function that the build calls once it has written the plugin needs neither.

## Consequences

- Everything the host shows about a plugin outside a run comes from files it can read without running the plugin, and that review can inspect.
- Adding a language is adding one file.
- The settings form offers only the kinds of field the host draws; anything richer belongs on the plugin's screen.
- A plugin's texts at run time, for its messages and later for its screen, come from the same files as those of its manifest, and pass the same check.
