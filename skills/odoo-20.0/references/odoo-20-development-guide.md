# Odoo 20 Development Guide

## Coding Conventions

Use singular, descriptive module names and model-oriented filenames. Keep
Python, XML, JS, CSS, and SCSS concise and purpose-specific; Odoo 20 runtime
behavior and established addon style take precedence over a style-only rewrite.

Guide for developing Odoo 20 modules: creating modules, manifest, structure, and common patterns.

## Table of Contents
- [Module Structure](#module-structure)
- [Creating a Module](#creating-a-module)
- [Manifest File](#manifest-file)
- [Models](#models)
- [Views](#views)
- [Security](#security)
- [Data Files](#data-files)
- [Assets](#assets)
- [Wizards](#wizards)
- [Settings Page](#settings-page)
- [Command Line](#command-line)

---

## Module Structure

### Standard Structure

```
my_module/
├── __init__.py
├── __manifest__.py
├── models/
│   ├── __init__.py
│   └── my_model.py
├── views/
│   └── my_model_views.xml
├── security/
│   ├── ir.access.csv
│   └── my_module_groups.xml
├── data/
│   └── my_model_data.xml
├── demo/
│   └── demo_data.xml
├── migrations/
│   └── 20.0.1.0/
│       └── post-migration.py
├── tests/
│   ├── __init__.py
│   └── test_my_model.py
├── wizard/
│   ├── __init__.py
│   └── make_my_model.py
├── controllers/
│   ├── __init__.py
│   └── my_model.py
├── static/
│   ├── src/
│   │   └── my_feature/        # one folder per feature: .js, .xml, .scss together
│   ├── tests/
│   │   ├── my_feature.test.js # hoot unit test
│   │   └── tours/
│   └── description/
│       └── icon.png
└── report/
    ├── my_model_templates.xml
    └── my_model_reports.xml
```

---

## Creating a Module

### Step 1: Create Directory

```bash
mkdir -p my_module/models
mkdir -p my_module/views
mkdir -p my_module/security
mkdir -p my_module/static/src/my_feature
```

### Step 2: Create __init__.py

```python
# __init__.py

from . import models
from . import controllers
```

```python
# models/__init__.py

from . import my_model
```

### Step 3: Create Model

```python
# models/my_model.py

from odoo import models, fields

class MyModel(models.Model):
    _name = 'my.model'
    _description = 'My Model'

    name = fields.Char(string="Name", required=True)
    description = fields.Text(string="Description")
    active = fields.Boolean(string="Active", default=True)
```

### Step 4: Create Manifest

```python
# __manifest__.py

{
    'name': 'My Module',
    'version': '20.0.1.0.0',
    'category': 'Tools',
    'summary': 'My awesome module',
    'description': """
        My Module
        ==========
        This module does something useful.
    """,
    'author': 'Your Name',
    'website': 'https://github.com/yourname/my_module',
    'license': 'LGPL-3',
    'depends': ['base'],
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
            'my_module/static/src/my_feature/**/*',
        ],
        'web.assets_unit_tests': [
            'my_module/static/tests/**/*',
            ('remove', 'my_module/static/tests/tours/**/*'),
        ],
        'web.assets_tests': [
            'my_module/static/tests/tours/**/*',
        ],
    },
    'installable': True,
    'application': False,
}
```

---

## Manifest File

### Required Fields

```python
{
    'name': 'My Module',      # Required
    'version': '20.0.1.0.0',   # Optional; if set: x.y[.z] or starting with 20.0
    'depends': ['base'],       # Optional but recommended
}
```

A `version` starting with `19.0` makes the module non-installable on Odoo 20.

### Common Fields

```python
{
    # Information
    'name': 'My Module',
    'version': '20.0.1.0.0',
    'category': 'Tools',
    'summary': 'Short description',
    'description': 'Long description',
    'author': 'Author Name',
    'website': 'https://example.com',
    'license': 'LGPL-3',

    # Dependencies
    'depends': ['base', 'web'],
    'data': ['views/views.xml'],
    'demo': ['demo/demo.xml'],

    # Assets
    'assets': {
        'web.assets_backend': [
            'my_module/static/src/my_feature/file.js',
        ],
    },

    # Other
    'application': False,
    'installable': True,
    'auto_install': False,
}
```

---

## Models

### Basic Model

```python
from odoo import models, fields

class MyModel(models.Model):
    _name = 'my.model'
    _description = 'My Model'
    _order = 'name'

    name = fields.Char(string="Name", required=True)
    code = fields.Char(string="Code")
    description = fields.Text(string="Description")
    active = fields.Boolean(string="Active", default=True)
```

### Model Inheritance (Extension)

```python
class Partner(models.Model):
    _inherit = 'res.partner'

    my_field = fields.Char(string="My Field")
```

### Model Inheritance (Prototype)

```python
class NewModel(models.Model):
    _name = 'new.model'
    _inherit = 'base.model'

    # Inherits all fields and methods from base.model
    my_field = fields.Char(string="My Field")
```

---

## Views

### Create Views

```xml
<?xml version="1.0" encoding="UTF-8"?>
<odoo>
    <!-- List View -->
    <record id="my_model_view_list" model="ir.ui.view">
        <field name="name">my.model.list</field>
        <field name="model">my.model</field>
        <field name="arch" type="xml">
            <list string="My Models">
                <field name="name"/>
                <field name="code"/>
                <field name="active"/>
            </list>
        </field>
    </record>

    <!-- Form View -->
    <record id="view_my_model_form" model="ir.ui.view">
        <field name="name">my.model.form</field>
        <field name="model">my.model</field>
        <field name="arch" type="xml">
            <form string="My Model">
                <sheet>
                    <group>
                        <group>
                            <field name="name"/>
                            <field name="code"/>
                        </group>
                        <group>
                            <field name="active"/>
                        </group>
                    </group>
                    <notebook>
                        <page string="Description">
                            <field name="description"/>
                        </page>
                    </notebook>
                </sheet>
            </form>
        </field>
    </record>

    <!-- Search View -->
    <record id="view_my_model_search" model="ir.ui.view">
        <field name="name">my.model.search</field>
        <field name="model">my.model</field>
        <field name="arch" type="xml">
            <search string="Search My Models">
                <field name="name"/>
                <field name="code"/>
                <filter string="Active" name="active" domain="[('active','=',True)]"/>
            </search>
        </field>
    </record>

    <!-- Action -->
    <record id="action_my_model" model="ir.actions.act_window">
        <field name="name">My Models</field>
        <field name="res_model">my.model</field>
        <field name="view_mode">list,form</field>
        <field name="help" type="html">
            <p class="o_view_nocontent_smiling_face">
                Create your first my.model!
            </p>
        </field>
    </record>

    <!-- Menu -->
    <menuitem id="menu_my_model_root" name="My Module" web_icon="my_module,static/description/icon.png"/>
    <menuitem id="menu_my_model" name="My Models" parent="menu_my_model_root" action="action_my_model"/>
</odoo>
```

---

## Security

Odoo 20 has one access model, `ir.access`; `ir.model.access` and `ir.rule` no longer exist.
A row with a group is a permission (permissions are OR-ed). A row without a group is a
restriction applied to everyone (restrictions are AND-ed on top). No permission means no
access. To grant every user, use the group `base.group_everyone`.

### Access Rights (CSV)

File: `security/ir.access.csv`, listed in the manifest `data` after the groups file.
`model_id` is the model name, `operation` is a subset of `crud`.

```csv
id,name,model_id,group_id/id,operation,domain
access_my_model_user,my.model user,my.model,base.group_user,cru,
access_my_model_manager,my.model manager,my.model,group_my_module_manager,crud,
```

### Restrictions and Record-Level Access (CSV or XML)

A multi-company restriction is a group-less row:

```csv
my_model_company_rule,my.model multi-company,my.model,,crud,"[('company_id', 'in', company_ids)]"
```

A permission limited to some records is a row with a group and a domain. The XML form is
`ir.access` (domain context: `user`, `time`, `company_ids`, `company_id`):

```xml
<odoo>
    <data noupdate="1">
        <!-- User can only see their own records -->
        <record id="my_model_user_own" model="ir.access">
            <field name="name">My Model: user can see own records</field>
            <field name="model_id" ref="model_my_model"/>
            <field name="group_id" ref="base.group_user"/>
            <field name="operation">r</field>
            <field name="domain">[('create_uid', '=', user.id)]</field>
        </record>
    </data>
</odoo>
```

Porting a 19 addon: `odoo-bin upgrade_code --script 19.4-00-ir-access --addons-path=<core>,<custom>`.

---

## Data Files

### Create Records

```xml
<odoo>
    <record id="my_model_1" model="my.model">
        <field name="name">Record 1</field>
        <field name="code">R001</field>
    </record>

    <record id="my_model_2" model="my.model">
        <field name="name">Record 2</field>
        <field name="code">R002</field>
    </record>
</odoo>
```

### noupdate Flag

```xml
<odoo>
    <data noupdate="1">
        <!-- Only loaded on install -->
        <record id="demo_data" model="my.model">
            <field name="name">Demo</field>
        </record>
    </data>

    <!-- Loaded on install and update -->
    <record id="core_data" model="my.model">
        <field name="name">Core</field>
    </record>
</odoo>
```

---

## Assets

### JavaScript, CSS, and SCSS Conventions

- Organize `static/src` by feature: one folder per feature holding its JS, XML templates and
  SCSS together, not `js/`, `xml/` and `scss/` folders. Keep `static/lib` for bundled
  third-party code (unminified).
- Use one component or concern per file, explicit imports/exports, and Odoo's
  module conventions. Do not load remote third-party assets from a manifest.
- Prefer SCSS for themed styles. Scope selectors beneath a module/component
  class, use variables and nesting sparingly, and avoid `!important`.
- Keep CSS/SCSS presentation-only and put behavior in JS; list assets in the
  appropriate bundle in dependency order.
- Removed in 20: jQuery, `publicWidget`, QUnit (bundles `web._assets_jquery` and
  `web.qunit_suite_tests` are gone) and FontAwesome. Use OWL 3 components, `Interaction`
  classes in `public.interactions`, Hoot tests, and Material Symbols icons
  (`<i class="oi" data-icon="person" role="img" aria-label="Customer"/>`).

### JavaScript

```python
'assets': {
    'web.assets_backend': [
        'my_module/static/src/my_feature/**/*',
    ],
    'web.assets_frontend': [
        'my_module/static/src/interactions/**/*',
    ],
},
```

### CSS/SCSS

```python
'assets': {
    'web.assets_backend': [
        'my_module/static/src/my_feature/my_style.scss',
    ],
    'web.assets_frontend': [
        'my_module/static/src/scss/frontend.scss',
    ],
},
```

### Tests

```python
'assets': {
    'web.assets_unit_tests': [
        'my_module/static/tests/**/*',
        ('remove', 'my_module/static/tests/tours/**/*'),
    ],
    'web.assets_tests': [
        'my_module/static/tests/tours/**/*',
    ],
},
```

Hoot unit tests (`*.test.js`) go in `web.assets_unit_tests`, tours in `web.assets_tests`.

---

## Wizards

### TransientModel

```python
from odoo import models, fields

class MyModelMake(models.TransientModel):
    _name = 'my.model.make'
    _description = 'Make My Model'

    date = fields.Date(string="Date", required=True, default=fields.Date.context_today)
    note = fields.Text(string="Note")

    def action_confirm(self):
        # Do something
        return {'type': 'ir.actions.act_window_close'}
```

### Wizard View

```xml
<record id="view_my_model_make_form" model="ir.ui.view">
    <field name="name">my.model.make.form</field>
    <field name="model">my.model.make</field>
    <field name="arch" type="xml">
        <form string="Make My Model">
            <group>
                <field name="date"/>
                <field name="note"/>
            </group>
            <footer>
                <button name="action_confirm" string="Confirm" type="object" class="btn-primary"/>
                <button string="Cancel" class="btn-secondary" special="cancel"/>
            </footer>
        </form>
    </field>
</record>
```

### Action to Open Wizard

```python
def action_open_wizard(self):
    return {
        'type': 'ir.actions.act_window',
        'name': 'Make My Model',
        'res_model': 'my.model.make',
        'view_mode': 'form',
        'target': 'new',
        'context': {
            'default_date': fields.Date.context_today(self),
        }
    }
```

---

## Settings Page

Add options to the Settings app by extending `res.config.settings` (a `TransientModel`). The field
name or attribute decides where the value goes (`odoo/addons/base/models/res_config.py`):

| Declaration | Stored in |
|-------------|-----------|
| `x = fields.Char(config_parameter='my_module.x')` | `ir.config_parameter`, one value for the database. Boolean, Integer, Float, Char, Selection, Many2one, Datetime only |
| `x = fields.Boolean(related='company_id.x', readonly=False)` | The company record: use this for a per-company option |
| `group_x = fields.Boolean(implied_group='my_module.group_x')` | Adds the group to `base.group_user` (or to `group='...'`) |
| `module_x = fields.Boolean()` | Installs or uninstalls module `x` on save |
| `default_x = fields.Selection([...], default_model='my.model')` | `ir.default`, the default value of `my.model.x` |

```python
class ResCompany(models.Model):
    _inherit = 'res.company'

    my_approval_limit = fields.Float(default=1000.0)


class ResConfigSettings(models.TransientModel):
    _inherit = 'res.config.settings'

    my_api_url = fields.Char("API URL", config_parameter='my_module.api_url')
    my_approval_limit = fields.Float(related='company_id.my_approval_limit', readonly=False)
    group_my_feature = fields.Boolean("Advanced Feature", implied_group='my_module.group_my_feature')
```

- For anything else override `set_values()` and `get_values()`, calling `super()`. Never override `execute()`.
- Name a field with the prefix `default_`, `group_` or `module_` only for that purpose: the first two raise
  without `default_model` / `implied_group`.
- Only `group_erp_manager` ("Access Rights") may save. Read a parameter in business code with
  `self.env['ir.config_parameter'].sudo().get_str('my_module.api_url')`.
- Declare a non-zero default on the field: an unset parameter shows the field default in the page, but
  `get_int()` in your code returns `0`. Pass the same default to the getter, or ship the parameter as data.

The view inherits `base.res_config_settings_view_form`: see
[Settings Views](./odoo-20-view-guide.md#settings-views).

---

## Command Line

`odoo-bin <command> --help` lists the options. Commands useful while developing on 20:

| Command | Use |
|---------|-----|
| `odoo-bin module install NAME -d DB` | Install; `upgrade NAME`, `upgrade all --outdated`, `uninstall NAME`, `list`, `force-demo`. `-n` simulates and rolls back |
| `odoo-bin shell -d DB` | Python prompt with `env` as superuser. Changes are rolled back on exit: call `env.cr.commit()` to keep them. A script can be piped in: `odoo-bin shell -d DB < check.py` |
| `odoo-bin db init / load / dump / duplicate / rename / drop` | Manage databases. A copy of production needs `--neutralize` |
| `odoo-bin neutralize -d DB` | Disable mail servers, payment providers, crons... in a copied database. `--stdout` prints the SQL. A module adds its own statements in `data/neutralize.sql` |
| `odoo-bin duplicate -d DB --models ...` | Multiply records for performance tests (replaces `populate`) |
| `odoo-bin i18n export / import / loadlang` | Translations (see the translation guide) |
| `odoo-bin upgrade_code` | Rewrite source code from an older version (see the migration guide) |
| `odoo-bin scaffold NAME DIR` | Module skeleton. It still writes a 19-style access file |

If your module calls an external service, sends messages or charges money, ship `data/neutralize.sql`.

---

## Common Patterns

### State Field

```python
state = fields.Selection([
    ('draft', 'Draft'),
    ('confirmed', 'Confirmed'),
    ('done', 'Done'),
], string='State', default='draft', tracking=True)
```

### Create Default from Context

```python
def default_get(self, fields_list):
    defaults = super().default_get(fields_list)
    if 'field' in fields_list:
        defaults['field'] = self.env.context.get('default_field', 'default')
    return defaults
```

### Name Search

Set the fields searched by the display name instead of overriding `name_search`:

```python
class MyModel(models.Model):
    _name = 'my.model'
    _rec_names_search = ('name', 'code')
```

For custom logic override `_search_display_name(self, operator, value)` and extend the
domain returned by `super()`.

---

## References

- Based on Odoo 20 best practices
