# Languages

## Supported languages

Zephyr supports the following languages:

- English (`en`)
- French (`fr`)
- Spanish (Spain) (`es-ES`)
- Portuguese (Brazil) (`pt-BR`)
- Chinese, Simplified (`zh-CN`)
- Russian (`ru`)
- Arabic (`ar`), with right-to-left layout

The default is whatever your OS locale is. If your locale isn't in the list, you get English.

## Switching

**Settings → Language →** pick from the dropdown. The change is immediate; no restart needed.

## RTL

Arabic is the only RTL language currently supported. Selecting it flips the layout direction. If you spot layout issues in RTL mode, please report them, those problems can be hard to catch during testing.

## What's translated, what isn't

**Translated:**

- Every label, button, menu, dialog, toast, and error message in Zephyr itself.
- Built-in tooltips and help text.

**Not translated:**

- Mod names, descriptions, and readmes.
- Mod config-file comments.
- APWorld names and option text from third-party Archipelago worlds.
- External documentation.

## Contributing translations

Translation strings live in [`messages/<locale>.json`](https://github.com/Prismo-Studio/Zephyr/tree/main/messages) using the [Inlang Paraglide](https://inlang.com/m/gerre34r/library-inlang-paraglideJs) format. See the [[Translations contributing guide|Translations]] for instructions on adding or improving languages.
