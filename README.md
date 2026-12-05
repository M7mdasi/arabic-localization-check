# Arabic Localization Check

A command-line checker for game localization teams that work with JSON catalogs. Run it after translation and before importing the catalog into the game.

مدقق لملفات تعريب الألعاب بصيغة JSON. قارن ملف الترجمة بالملف الأصلي قبل استيراده في اللعبة لاكتشاف النصوص الناقصة ومتغيرات النص المفقودة والمحارف المخفية.

## Run locally

Requires Python 3.9 or newer. No packages to install.

~~~console
python check_localization.py examples/en.json examples/ar.json
python check_localization.py examples/en.json examples/ar-broken.json
~~~

The first command reports zero findings. The second points to a missing menu entry, a blank string, missing placeholders, and an added right-to-left override.

~~~console
python check_localization.py en.json ar.json --format json --strict
~~~

| Exit code | Meaning |
| --- | --- |
| 0 | No errors. Warnings are allowed unless you use `--strict`. |
| 1 | At least one error, or at least one warning in strict mode. |
| 2 | Unreadable or invalid input, or invalid command-line usage. |

## What it checks

- Missing and extra entries, including nested objects and arrays. Array entries are matched by position and paths are JSON Pointers, such as `/dialogue/0/welcome`.
- Changed JSON value types and blank translations of nonblank source strings.
- Missing or extra brace placeholders such as `{player}` and `{0}`. Reordering is allowed and repeated placeholders are counted. Double braces can escape literal braces.
- Newly added direction controls, zero-width spaces, and embedded byte-order marks. Review these warnings in context because a direction control can be intentional.

Inputs must be UTF-8 JSON objects with unique keys. This release checks named and numbered brace placeholders. Format strings using printf, ICU MessageFormat, or engine-specific markup need separate validation. Visual issues such as lam-alef shaping or final meem still need an in-game rendering test.

## License

MIT. See the LICENSE file.
