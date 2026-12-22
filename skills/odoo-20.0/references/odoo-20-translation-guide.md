# Odoo 20 Translation Guide

## Coding Conventions

- Translate literal source strings with parameters, never dynamically built strings.
- Use `self.env._()` for immediate Python translations and `_t()` in JavaScript;
  pass values as arguments of the call (`self.env._("Hello %s", name)`), never
  with `%` after the lookup and never by concatenating translated text.
- Keep technical identifiers and markup outside translatable strings unless
  they are part of the user-visible message.

Guide for adding translations and localization in Odoo 20: Python, JavaScript, and QWeb templates.

## Table of Contents

- [Translation Overview](#translation-overview)
- [Python Translations](#python-translations)
- [JavaScript Translations](#javascript-translations)
- [QWeb Translations](#qweb-translations)
- [Translated Fields](#translated-fields)
- [Export/Import](#exportimport)
- [Languages](#languages)
- [Quick Checklist](#quick-checklist)

---

## Translation Overview

Odoo supports multi-language through:

- Python `self.env._()` (bare `_()` from `odoo` still works but guesses the language from the caller's frame)
- JavaScript `_t()` function
- Translatable fields
- QWeb translation mechanisms

### Supported File Formats

| Format | Use                           |
| ------ | ----------------------------- |
| `.po`  | Portable Object (main format) |
| `.pot` | Portable Object Template      |
| `.csv` | For some data imports         |

---

## Python Translations

### Basic Translation

```python
def my_method(self):
    return self.env._("Hello World")
```

The bare `_` (`from odoo import _`) inspects the caller's frame for an environment; in plain
functions and comprehensions it can silently return the untranslated string. Prefer `self.env._`.

### Translation with Parameters

```python
# Positional arguments
message = self.env._("Hello %s", name)

# Named arguments (use these for several variables); args or kwargs, not both
message = self.env._("Hello %(name)s", name=name)

# BAD: formats after the lookup, bypasses placeholder validation and Markup escaping
message = self.env._("Hello %s") % name
```

### Lazy Translation

```python
from odoo.tools.translate import LazyTranslate

_lt = LazyTranslate(__name__)

# Lazy translation (evaluated when displayed, not when imported); a module-level
# _() runs at import time without a language and stays untranslated
ERROR_MESSAGE = _lt("Error occurred")

def my_method(self):
    # translated in the environment's language
    return {'error': self.env._(ERROR_MESSAGE)}
```

### Multi-Line Translation

```python
message = self.env._(
    "This is a long message "
    "that spans multiple lines"
)
```

### Context Translation

```python
# env._() has no translator-context argument: keyword arguments are format
# parameters. Terms are looked up per module, so disambiguate with a more
# specific source string.
message = self.env._("Cancel Refund")
```

---

## JavaScript Translations

### Basic Translation

```javascript
import { _t } from "@web/core/l10n/translation";

const message = _t("Hello World");
```

### Translation with Parameters

```javascript
const message = _t("Hello %(name)s", { name: "John" });
```

### Lazy Translation

```javascript
import { _t } from "@web/core/l10n/translation";

// _t() returns a lazy TranslatedString while translations are not loaded yet,
// so it is safe at module level (there is no _lt or lazyTranslation export in 20)
const ERROR_MESSAGE = _t("Error occurred");
```

### Class Translation

```javascript
import { Component } from "@odoo/owl";
import { _t } from "@web/core/l10n/translation";

class MyDialog extends Component {
  static title = _t("Error occurred");
}
```

---

## QWeb Translations

### Translate Static Text

```xml
<template id="my_template">
    <h1>Hello World</h1>
</template>
```

### Translate in Code

```xml
<!-- There is no translate() helper: static text and string attributes are
     extracted and translated; pass dynamic strings translated from Python -->
<template id="my_template">
    <h1>Hello World</h1>
    <h2 t-out="title"/>
</template>
```

### Translate t-call Parameters

Literal text passed to a called template is marked translatable with the `.translate`
suffix (any attribute whose name ends in `.translate` is extracted); `.f` is a format string
and `name="expr"` a Python expression.

```xml
<t t-call="my_module.my_layout" label.translate="Total" title.f="Order {{ doc.name }}"/>
```

Attributes such as `string`, `title`, `placeholder`, `alt`, `help`, `confirm`,
`confirm-title` and their `t-attf-*` forms are translated automatically, except on a node
carrying `t-call`. `<select>` and `<option>` are not inline elements any more: the text of
an `<option>` is its own term.

### Translate Field Content

```xml
<template id="my_template">
    <span t-field="record.name"/>
</template>
```

### Translate Template Content

```xml
<template id="my_template">
    <div>
        <p>This content is translatable</p>
    </div>
</template>
```

---

## Translated Fields

### Define Translated Field

```python
name = fields.Char(translate=True)
description = fields.Text(translate=True)
```

### Translation Options

```python
# Enable translation
name = fields.Char(translate=True)

# HTML / XML content: translate term by term
body = fields.Html(translate=html_translate)  # from odoo.tools.translate import html_translate
```

### Read Translated Field

```python
# Record is fetched in user's language
record = self.env['my.model'].browse(record_id)
print(record.name)  # Translated name
```

### Read in Specific Language

```python
# Read in French
record_fr = record.with_context(lang='fr_FR')
print(record_fr.name)  # French name
```

---

## Export/Import

Odoo 20 replaced the `--i18n-export` / `--i18n-import` server flags with the `odoo-bin i18n`
subcommand (`odoo/cli/i18n.py`). Update the module first (`-u <module>`) so new terms are in
the database, then:

### Export the template (`.pot`)

```bash
odoo-bin i18n export -c odoo.conf -d mydb my_module
# writes my_module/i18n/my_module.pot ('pot' is the default language)
```

### Export a language (`.po`)

```bash
odoo-bin i18n loadlang -c odoo.conf -d mydb -l fr        # once, if not installed yet
odoo-bin i18n export -c odoo.conf -d mydb my_module -l pot fr
# writes my_module/i18n/my_module.pot and my_module/i18n/fr.po
# -o file.po (with a single -l value) merges several modules into one file
```

- Put the module names **before** `-l`: `-l/--languages` takes one or more values and
  swallows a module written after it (`... -l fr my_module` fails with
  `the following arguments are required: MODULE`).
- Pass the language's `iso_code` (`fr` for `fr_FR`, `vi` for `vi_VN`); the `.po` is named after
  it (`fr.po`, `vi.po`). The locale code (`fr_FR`) also matches but logs a misleading
  `Ignoring not found languages` warning.
- `export` skips a language that is not installed (warning only), so run `loadlang` first.

### Import translations

```bash
odoo-bin i18n import -c odoo.conf -d mydb -l fr my_module/i18n/fr.po
# -w / --overwrite replaces terms already translated in the database
```

**Via UI**: Settings → Translations → Export Translations / Import Translations.

---

## Languages

### Install Language

```python
# Activate the language record (module terms are loaded by `odoo-bin i18n loadlang`
# or the Settings > Languages wizard)
language = self.env['res.lang']._activate_lang('fr_FR')
```

### Available Languages

```python
languages = self.env['res.lang'].search([])
for lang in languages:
    print(lang.code, lang.name)
```

### Get User Language

```python
user_lang = self.env.user.lang
context_lang = self.env.context.get('lang', 'en_US')
```

---

## Translation Best Practices

### Always Use Translation Functions

```python
# GOOD
message = self.env._("Hello World")

# BAD
message = "Hello World"
```

### Use Parameters for Dynamic Content

```python
# GOOD
message = self.env._("Hello %(name)s", name=name)

# BAD
message = self.env._("Hello ") + name
```

### Provide Context When Needed

```python
# GOOD (unambiguous source string)
message = self.env._("Cancel Refund")

# BAD (ambiguous; keyword arguments are format parameters, not translator context)
message = self.env._("Cancel", default_code="refund_cancel")
```

### Don't Concatenate Translations

```python
# BAD
message = self.env._("Hello ") + name + self.env._("!")

# GOOD
message = self.env._("Hello %(name)s!", name=name)
```

---

## Quick Checklist

When adding translatable content to an Odoo 20 module:

- [ ] Python runtime strings wrapped in `self.env._()` with arguments (no `%`), module-level constants in `_lt()` resolved through `self.env._(LABEL)`
- [ ] JavaScript/OWL strings wrapped in `_t()`
- [ ] Translatable field values declared with `translate=True` (or `html_translate`)
- [ ] `string=` / `help=` / `placeholder=` present in views (auto-extracted)
- [ ] `i18n/<module>.pot` regenerated by `odoo-bin i18n export -c <conf> -d <db> <module>` after `-u <module>`
- [ ] Every shipped locale has a `.po` in `i18n/` refreshed from that `.pot` (`msgmerge --quiet --update --no-fuzzy-matching --backup=none <lang>.po <module>.pot`, or re-export with `<module> -l <iso_code>`); fuzzy entries are loaded as real translations
- [ ] Dynamic content uses `%(name)s` placeholders passed as arguments, never f-strings / `+` / `%` after the lookup
- [ ] Tests cover at least one non-`en_US` language switch

---

## Common Translation Terms

| English | French      | German     | Spanish  |
| ------- | ----------- | ---------- | -------- |
| Save    | Enregistrer | Speichern  | Guardar  |
| Cancel  | Annuler     | Abbrechen  | Cancelar |
| Delete  | Supprimer   | Löschen    | Eliminar |
| Edit    | Modifier    | Bearbeiten | Editar   |
| Create  | Créer       | Erstellen  | Crear    |
| Search  | Rechercher  | Suchen     | Buscar   |

---

## References

- Odoo 20 translation documentation
- GNU gettext documentation
