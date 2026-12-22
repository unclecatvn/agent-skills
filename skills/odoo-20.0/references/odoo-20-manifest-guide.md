# Odoo 20 Manifest Guide

## Coding Conventions

Load security before views and actions before menus; use focused model-based filenames.

Guide for configuring `__manifest__.py` in Odoo 20 modules.

## Table of Contents
- [Manifest File](#manifest-file)
- [Required Fields](#required-fields)
- [Module Information](#module-information)
- [Dependencies](#dependencies)
- [Data Files](#data-files)
- [Assets](#assets)
- [Hooks](#hooks)
- [External Dependencies](#external-dependencies)
- [Auto-Install](#auto-install)

---

## Manifest File

The manifest file declares a python package as an Odoo module and specifies module metadata.

File: `__manifest__.py`

```python
{
    'name': "A Module",
    'version': '20.0.1.0.0',
    'depends': ['base'],
    'author': "Author Name",
    'category': 'Category',
    'description': """
    Description text
    """,
    'data': [
        'views/my_model_views.xml',
    ],
    'demo': [
        'demo/demo_data.xml',
    ],
}
```

---

## Required Fields

### name (str, required)

The human-readable name of the module.

```python
'name': "My Module",
```

---

## Module Information

### version (str)

Module version. The first part is the Odoo series: the loader accepts `x.y`, `x.y.z`,
`20.x.y` and `20.x.y.z`, and a short version is prefixed with `20.0.` (`'1.0'` becomes
`20.0.1.0`). Any other prefix is invalid: a leftover `'19.0.1.0'` logs "has an incompatible
version, setting installable=False" and the module silently stops being installable.
Use the full form:

```python
'version': '20.0.1.0.0',
```

The key defaults to `1.0` when omitted. Migration folders are matched against this version
(see the migration guide).

### description (str)

Extended description in reStructuredText.

```python
'description': """
This module does something useful.
""",
```

### author (str)

Name of the module author.

```python
'author': "UncleCat",
```

### website (str)

Website URL for the module author.

```python
'website': "https://github.com/unclecat",
```

### license (str, default: LGPL-3)

Distribution license.

Possible values:
- `GPL-2`
- `GPL-2 or any later version`
- `GPL-3`
- `GPL-3 or any later version`
- `AGPL-3`
- `LGPL-3`
- `Other OSI approved licence`
- `OEEL-1` (Odoo Enterprise Edition License v1.0)
- `OPL-1` (Odoo Proprietary License v1.0)
- `Other proprietary`

A missing `license` is replaced by `LGPL-3` with a warning at load time. The values are
the selection of `ir.module.module.license`.

```python
'license': 'LGPL-3',
```

### category (str, default: Uncategorized)

Classification category within Odoo.

Use existing categories or create hierarchies with `/`:

```python
'category': 'Tools / My Category',
```

### application (bool, default: False)

Whether the module should be considered a fully-fledged application.

```python
'application': True,  # Appears in Apps menu
```

### installable (bool, default: True)

Whether a user can install the module from the Web UI.

```python
'installable': False,  # Hidden from Apps menu
```

### maintainer (str)

Person or entity in charge of maintenance.

```python
'maintainer': "UncleCat",
```

---

## Dependencies

### depends (list(str))

Odoo modules which must be loaded before this one.

```python
'depends': ['base', 'web', 'sale'],
```

**Important**: An empty `depends` is replaced by `['base']` (only `base` itself has none), so
do not list `base` just to be updated with it: upgrading `base` upgrades every module anyway.
List the modules whose models, views or data you actually use.

When a module is installed, all dependencies are installed first.

---

## Data Files

### data (list(str))

Data files always loaded at installation and update.

```python
'data': [
    'security/my_module_groups.xml',
    'security/ir.access.csv',
    'data/my_model_data.xml',
    'views/my_model_views.xml',
    'report/my_model_templates.xml',
    'report/my_model_reports.xml',
    'views/my_module_menus.xml',
],
```

Access rights live in one file, `security/ir.access.csv`
(`id,name,model_id,group_id/id,operation,domain`). The `ir.model.access` and `ir.rule` models
no longer exist, so a `security/ir.model.access.csv` or `<record model="ir.rule">` entry in
`data` fails to load. Extra restrictions are `ir.access` rows without a group, or
`<record model="ir.access">` records in a `security/*_security.xml` file. Files are loaded in
list order, so groups come before the access file and the access file before views.

The keys `init_xml`, `update_xml` and `demo_xml` are no longer read; use `data` and `demo`.

### other_files (list(str))

Data files shipped with the module but not loaded at install or update (the loader only
reads `data` and `demo`; the test lint treats `other_files` as a data key):

```python
'other_files': [
    'data/big_reference_file.xml',
],
```

### demo (list(str))

Data files only loaded in demonstration mode. Odoo 20 creates new databases **without**
demo data unless the server runs with `--with-demo`.

```python
'demo': [
    'demo/demo_data.xml',
],
```

---

## Assets

### assets (dict)

Definition of how static files are loaded in asset bundles.

```python
'assets': {
    'web.assets_backend': [
        'my_module/static/src/js/my_script.js',
        'my_module/static/src/scss/my_style.scss',
    ],
    'web.assets_frontend': [
        'my_module/static/src/js/frontend.js',
    ],
    'web.assets_unit_tests': [
        'my_module/static/tests/**/*.test.js',
    ],
    'web.assets_tests': [
        'my_module/static/tests/tours/*.js',
    ],
},
```

Bundles you will meet: `web.assets_backend` (backend client), `web.assets_frontend`
(website and portal), `web.assets_unit_tests` (hoot `*.test.js` files and their helpers),
`web.assets_tests` (tour files). jQuery and FontAwesome are no longer in the bundles, and the
`web._assets_jquery` and `web.qunit_suite_tests` bundles are gone. Operations such as
`('include', 'bundle')`, `('remove', 'path')` and globs are unchanged.

---

## Hooks

### {pre_init, post_init, uninstall}_hook (str)

Hooks for module installation/uninstallation.

```python
# In __init__.py
def pre_init_hook(env):
    """Executed prior to module installation"""
    pass

def post_init_hook(env):
    """Executed right after module installation"""
    pass

def uninstall_hook(env):
    """Executed after module uninstallation"""
    pass
```

```python
# In __manifest__.py
'pre_init_hook': 'pre_init_hook',
'post_init_hook': 'post_init_hook',
'uninstall_hook': 'uninstall_hook',
```

The manifest value is the **plain name** of the function defined (or imported) in the addon's
`__init__.py`, never a dotted path such as `'my_module.pre_init_hook'`. `pre_init_hook` and
`post_init_hook` run on install only; `uninstall_hook` runs on uninstall.

**Usage**: Only when setup/cleanup is extremely difficult or impossible through the API.

### Other keys

`summary`, `sequence`, `post_load` (name of a function called when the module is loaded),
`iap_paid_service` (bool: the module contains in-app purchases, shown on the module as
"Contains In-App Purchases"), `images`, `cloc_exclude`, `countries`, `bootstrap`, `web`.

---

## External Dependencies

### external_dependencies (dict(key=list(str)))

Dictionary of Python and binary dependencies.

```python
'external_dependencies': {
    'python': ['requests', 'openpyxl'],
    'bin': ['zip', 'unzip'],
},
```

The module won't be installed if dependencies are not available.

---

## Auto-Install

### auto_install (bool or list(str), default: False)

If `True`, automatically installs if all dependencies are installed.

Used for "link modules" implementing integration between independent modules.

```python
'auto_install': True,  # Install when all dependencies are present
```

If it is a list, must contain a subset of dependencies:

```python
'auto_install': ['sale', 'crm'],  # Install when both sale and crm are present
```

If the list is empty, always auto-install regardless of dependencies.

```python
'auto_install': [],  # Always install
```

---

## Complete Example

```python
{
    'name': "My Awesome Module",
    'version': '20.0.1.0.0',
    'category': 'Tools',
    'summary': 'Does something awesome',
    'description': """
My Awesome Module
=================

This module adds awesome functionality to Odoo.
""",
    'author': "UncleCat",
    'website': "https://github.com/unclecat/my_module",
    'license': 'LGPL-3',
    'depends': ['web'],
    'data': [
        'security/my_module_groups.xml',
        'security/ir.access.csv',
        'data/my_model_data.xml',
        'views/my_model_views.xml',
        'report/my_model_templates.xml',
        'report/my_model_reports.xml',
        'views/my_module_menus.xml',
    ],
    'demo': [
        'demo/demo_data.xml',
    ],
    'assets': {
        'web.assets_backend': [
            'my_module/static/src/js/my_widget.js',
            'my_module/static/src/scss/my_style.scss',
        ],
    },
    'external_dependencies': {
        'python': ['requests'],
    },
    'application': True,
    'installable': True,
    'auto_install': False,
}
```

---

## References

- Source: Odoo 20 source: `odoo/modules/module.py` (`_DEFAULT_MANIFEST`, `adapt_version`), `odoo/modules/loading.py`
