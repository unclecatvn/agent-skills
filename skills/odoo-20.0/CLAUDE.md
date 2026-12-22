# Odoo 20 Development Guide

This file provides guidance to AI agents when working with Odoo 20 code in this repository.

> **For setup instructions with different AI IDEs, see [AGENTS.md](./AGENTS.md)**

## Documentation Structure

The `skills/odoo-20.0/references/` directory contains modular guides for Odoo 20 development:

```
skills/odoo-20.0/
├── SKILL.md                       # Master index
├── references/                    # Development guides (18 files + api-highlights)
│   ├── api-highlights.md            # Odoo 20 ruleset: read first
│   ├── odoo-20-actions-guide.md     # ir.actions.*, cron, bindings
│   ├── odoo-20-controller-guide.md  # odoo.http package, routes, RPC
│   ├── odoo-20-data-guide.md        # XML/CSV data files, records
│   ├── odoo-20-decorator-guide.md   # @api decorators
│   ├── odoo-20-development-guide.md # Module layout, wizards (overview)
│   ├── odoo-20-field-guide.md       # Field types, parameters
│   ├── odoo-20-manifest-guide.md    # __manifest__.py reference
│   ├── odoo-20-mixins-guide.md      # mail.thread, tracking, activities
│   ├── odoo-20-model-guide.md       # ORM, CRUD, search, Domain
│   ├── odoo-20-migration-guide.md   # Porting from 19, upgrade_code, scripts
│   ├── odoo-20-owl-guide.md         # OWL 3 components, plugins
│   ├── odoo-20-performance-guide.md # N+1 prevention, caches
│   ├── odoo-20-reports-guide.md     # QWeb reports, PDF/HTML
│   ├── odoo-20-security-guide.md    # ir.access, groups, sudo
│   ├── odoo-20-testing-guide.md     # Test classes, tags, tours
│   ├── odoo-20-transaction-guide.md # Savepoints, errors
│   ├── odoo-20-translation-guide.md # Translations, i18n
│   └── odoo-20-view-guide.md        # XML views, QWeb, icons
├── CLAUDE.md                      # This file
└── AGENTS.md                      # AI agents setup
```

## Which Guide to Use

| Task                                  | Guide                                     |
| ------------------------------------- | ----------------------------------------- |
| Porting an addon from Odoo 19         | `references/odoo-20-migration-guide.md`   |
| Creating actions, menus, cron jobs    | `references/odoo-20-actions-guide.md`     |
| Creating a new module                 | `references/odoo-20-development-guide.md` |
| Configuring `__manifest__.py`         | `references/odoo-20-manifest-guide.md`    |
| Creating XML/CSV data files           | `references/odoo-20-data-guide.md`        |
| Writing ORM queries/search            | `references/odoo-20-model-guide.md`       |
| Defining model fields                 | `references/odoo-20-field-guide.md`       |
| Using @api decorators                 | `references/odoo-20-decorator-guide.md`   |
| Writing XML views                     | `references/odoo-20-view-guide.md`        |
| Fixing slow code/N+1 queries          | `references/odoo-20-performance-guide.md` |
| Handling database errors              | `references/odoo-20-transaction-guide.md` |
| Creating HTTP endpoints               | `references/odoo-20-controller-guide.md`  |
| Building OWL components               | `references/odoo-20-owl-guide.md`         |
| Using mail.thread, activities, mixins | `references/odoo-20-mixins-guide.md`      |
| Creating QWeb reports                 | `references/odoo-20-reports-guide.md`     |
| Configuring access rights             | `references/odoo-20-security-guide.md`    |
| Writing tests                         | `references/odoo-20-testing-guide.md`     |
| Adding translations/localization      | `references/odoo-20-translation-guide.md` |

## Key Odoo 20 Changes (from 19)

| Change                | Odoo 19                                      | Odoo 20                                                    |
| --------------------- | -------------------------------------------- | ---------------------------------------------------------- |
| Access rights         | `ir.model.access.csv` + `ir.rule`            | `security/ir.access.csv` (`ir.access`), default deny       |
| Access hook           | `check_access_rights` / `check_access_rule`  | `check_access` (final), override `_access_domain`          |
| HTTP imports          | `odoo/http.py`, everything in `odoo.http`    | `odoo/http/` package; 5 public names + submodules          |
| Config parameters     | `get_param` / `set_param`                    | `get_str` / `get_int` / `get_bool` / `set_*`               |
| ormcache invalidation | `registry.clear_cache()`                     | `env.transaction.invalidate_ormcache()`                    |
| Binary values         | `bytes` / base64 `bytes`                     | base64 `str` or `BinaryValue`; no `ir.attachment.datas`    |
| SQL view models       | `_table_query`                               | `_table_sql` property returning `SQL`                      |
| `read_group`          | deprecated, dicts                            | new signature, tuples with ids; `_read_group` unchanged    |
| QWeb output           | `t-out` (t-esc deprecated)                   | `t-out` only; `t-esc` / `t-raw` removed                    |
| `t-call` parameters   | `<t t-set>` children                         | attributes: `x="expr"`, `x.f="..."`, `x.translate="..."`   |
| Icons                 | FontAwesome `fa fa-*`                        | Material Symbols `<i class="oi" data-icon="..."/>`         |
| OWL                   | 2.8, `static props`, `useState`              | 3.0, `useProps`, `proxy`, `this.` in templates             |
| Frontend JS           | jQuery, `publicWidget`, QUnit                | `public.interactions`, hoot                                |
| Test tags default     | `at_install`                                 | `post_install`                                             |
| Reports               | wkhtmltopdf in base, `report_file`           | engine addons, no `report_file`                            |
| Own user fields       | `SELF_WRITEABLE_FIELDS`                      | `user_writeable=True` on the field                         |
| Unit of measure       | `product_uom`, `product_uom_id`              | `uom_id` (stock, purchase, mrp; not `sale.order.line`)     |
| Time off type         | `hr.leave.type`, `holiday_status_id`         | `hr.work.entry.type`, `work_entry_type_id`                 |
| Scrap                 | `stock.scrap`                                | `stock.move` with `is_scrap`                               |
| Tracking              | in `mail.thread`, `mail.thread.cc`           | `mail.track.mixin`; cc via `message_post(partner_cc_ids=)` |

Still valid from 19: `<list>`, direct `invisible=` / `readonly=`, `@api.ondelete`, `aggregator=`,
`models.Constraint` / `Index`, `@api.private`, `privilege_id` groups, kanban `t-name="card"`.

## Critical Anti-Patterns

| Anti-Pattern                                                   | Why Bad                                  | Correct Approach                                     |
| -------------------------------------------------------------- | ---------------------------------------- | ---------------------------------------------------- |
| Shipping `ir.model.access.csv` / `ir.rule` records             | Models no longer exist: install fails    | `security/ir.access.csv`                             |
| A group-less `ir.access` row to "allow everyone"               | It restricts everyone, grants nothing    | Permission row on `base.group_everyone`              |
| `t-esc` / `t-raw`                                              | Outputs nothing (QWeb) or install error  | `t-out`                                              |
| `<t t-set>` inside `<t t-call>`                                | Callee never sees the value              | Attributes on the `t-call` node                      |
| `<i class="fa fa-user"/>`                                      | FontAwesome is not shipped: blank icon   | `<i class="oi" data-icon="person" role="img" .../>`  |
| `static props = {...}` in a component                          | Throws in the constructor                | `props = useProps({...})`                            |
| `get_param(...)`                                               | Method removed                           | `get_str(...)` / `get_int(...)` / `get_bool(...)`    |
| `@api.depends('partner_id')` then accessing `partner_id.email` | N queries per record                     | Add `@api.depends('partner_id.email')`               |
| `search()` / `create()` inside a loop                          | N+1 queries / N INSERTs                  | `IN` domain, `_read_group()`, `create([...])`        |
| Overriding `unlink()` for validation                           | Breaks module uninstall                  | `@api.ondelete(at_uninstall=False)`                  |
| `_sql_constraints`                                             | Ignored since 19                         | `models.Constraint(...)`                             |

## Coding Conventions

Before writing code, run the `odoo-workflow` skill if it is installed (trace the real
source, Context Brief with `file:line`, definition of done); install it alongside this pack.

Read `references/api-highlights.md` before writing code and apply its Quick review
checks: the ❌ items are what not to use in Odoo 20.

Apply the Coding Conventions section in the guide you open. Odoo 20 runtime
behavior takes precedence, followed by the surrounding addon style; keep
convention-only changes focused. The Odoo 20 source ships Odoo's own house rules
in `<odoo_root>/skills/` (`odoo-guidelines`, `odoo-web-guidelines`,
`odoo-security`): read the matching section when the checkout has it.

- Use the development and OWL guides for module layout, assets, JavaScript, CSS,
  and SCSS conventions.
- Use data, actions, reports, security, and views guides for XML formatting
  and external IDs.
- Use model, field, decorator, performance, transaction, and translation
  guides for Python, recordsets, context, database work, and i18n.

## @api Decorator Decision Tree

```
Need to define field behavior?
├── Field computed from other fields → @api.depends
│   └── CAN use dotted paths: `@api.depends('partner_id.email')`
├── Validate data → @api.constrains
│   └── CANNOT use dotted paths: only simple field names
├── Prevent record deletion → @api.ondelete (Odoo 18+)
└── Update form UI → @api.onchange
    └── NO CRUD operations allowed

Need to define method behavior?
├── Method-level, doesn't depend on self → @api.model
├── Mark method as non-RPC callable → @api.private
└── Normal record method → no decorator needed
```

## Common Patterns Reference

### Access rights (Odoo 20)

```csv
id,name,model_id,group_id/id,operation,domain
access_my_model_user,my.model user,my.model,base.group_user,cru,
access_my_model_manager,my.model manager,my.model,base.group_system,crud,
my_model_company_rule,my.model multi-company,my.model,,crud,"[('company_id', 'in', company_ids + [False])]"
```

### N+1 Query Prevention

```python
# BAD: search in loop
for order in orders:
    payments = self.env['payment'].search([('order_id', '=', order.id)])

# GOOD: single query
payments = self.env['payment'].search_fetch([('order_id', 'in', orders.ids)], ['order_id', 'amount'])
```

### Delete Validation

```python
@api.ondelete(at_uninstall=False)
def _unlink_if_not_draft(self):
    if any(rec.state != 'draft' for rec in self):
        raise UserError(self.env._("Cannot delete non-draft records"))
```

## Module Structure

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
├── migrations/
│   └── 20.0.1.1/
│       └── post-migrate.py
├── tests/
│   ├── __init__.py
│   └── test_my_model.py
├── wizard/
│   ├── __init__.py
│   └── make_my_model.py
├── controllers/
│   ├── __init__.py
│   └── main.py
└── static/
    ├── src/
    │   └── my_feature/          # one folder per feature: .js, .xml, .scss together
    └── tests/
        └── my_feature.test.js   # hoot
```

## Base Code Reference

The guides are based on Odoo 20.0 source code (community commit `81171d3e8`, 2026-12-15):

- `odoo/orm/models.py`, `odoo/orm/fields*.py`, `odoo/orm/domains.py` - ORM, fields, domains
- `odoo/orm/cache.py`, `odoo/orm/models_cached.py` - caches
- `odoo/http/` - HTTP layer
- `odoo/addons/base/models/ir_access.py` - access rights
- `odoo/addons/base/models/ir_qweb.py` - QWeb
- `odoo/tools/translate.py` - translation system
- `odoo/upgrade_code/` - automatic rewrites from 19
- `addons/web/static/src/` - web client (OWL 3)
