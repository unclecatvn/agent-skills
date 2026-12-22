---
name: odoo-20
description: >-
  Odoo 20 development knowledge base with 18 specialized guides covering
  Actions (ir.actions.*, cron jobs, server actions), Controllers (odoo.http
  package, routes, json2/jsonrpc, bearer auth), Data files (XML/CSV records,
  type="bytes", noupdate), API Decorators (@api.depends, @api.constrains,
  @api.ondelete, @api.private), Model constraints and indexes
  (models.Constraint, models.Index), Module development, Field types
  (BinaryValue, compute_sql, aggregator), Manifest configuration, Mixins
  (mail.thread, mail.track.mixin, mail.activity.mixin, mail.alias.mixin,
  utm.mixin, portal.mixin), ORM methods (search, CRUD, Domain, _read_group,
  ormcache and CachedModel, typed ir.config_parameter getters), Migration
  from Odoo 19 (odoo-bin upgrade_code scripts), OWL 3 frontend components
  (useProps, proxy, signals, plugins, hoot tests), Performance, QWeb
  Reports (t-call attribute parameters, PDF engine addons), Security
  (ir.access permissions and restrictions replacing ir.model.access and
  ir.rule, groups and privileges), Testing (post_install default,
  mock_datetime_and_now, tours), Transactions, Translations, XML Views
  (list/form/search/kanban, Material Symbols icons, card templates, xpath
  inheritance). Use when writing, reviewing, or debugging any Odoo 20
  Python, XML or JavaScript code, creating or modifying modules, porting an
  addon from Odoo 19, or looking up Odoo 20 API patterns. Includes CSS/SCSS
  asset authoring and review for Odoo addons.
globs: "**/*.{py,xml,csv,js,ts,css,scss}"
---

# Odoo 20 Skill - Master Index

Master index for all Odoo 20 development guides. Read `references/api-highlights.md` first, then the
guide for your task from `references/`.

## Quick Reference

| Topic          | File                                      | When to Use                                             |
| -------------- | ----------------------------------------- | ------------------------------------------------------- |
| API highlights | `references/api-highlights.md`            | Always first: what changed from 19, what not to use     |
| Actions        | `references/odoo-20-actions-guide.md`     | Creating actions, menus, scheduled jobs, server actions |
| API Decorators | `references/odoo-20-decorator-guide.md`   | Using @api decorators, compute fields, validation       |
| Controllers    | `references/odoo-20-controller-guide.md`  | Writing HTTP endpoints, routes, web controllers         |
| Data Files     | `references/odoo-20-data-guide.md`        | XML/CSV data files, records, shortcuts                  |
| Development    | `references/odoo-20-development-guide.md` | Creating modules, wizards, settings page, command line  |
| Field Types    | `references/odoo-20-field-guide.md`       | Defining model fields, choosing field types             |
| Manifest       | `references/odoo-20-manifest-guide.md`    | `__manifest__.py` configuration, dependencies, hooks    |
| Migration      | `references/odoo-20-migration-guide.md`   | Porting from 19, renamed business models, scripts       |
| Mixins         | `references/odoo-20-mixins-guide.md`      | mail.thread, tracking, activities, aliases, bus         |
| Model Methods  | `references/odoo-20-model-guide.md`       | Writing ORM queries, CRUD, domains, sequences           |
| OWL Components | `references/odoo-20-owl-guide.md`         | Building OWL 3 components, plugins, hoot tests          |
| Performance    | `references/odoo-20-performance-guide.md` | Optimizing queries, caches, preventing N+1              |
| Reports        | `references/odoo-20-reports-guide.md`     | QWeb reports, PDF/HTML, templates, paper formats        |
| Security       | `references/odoo-20-security-guide.md`    | `ir.access`, groups, sudo, field and method access      |
| Testing        | `references/odoo-20-testing-guide.md`     | Writing tests, mocking, assertions, tours               |
| Transactions   | `references/odoo-20-transaction-guide.md` | Handling database errors, savepoints, UniqueViolation   |
| Translation    | `references/odoo-20-translation-guide.md` | Adding translations, localization, i18n                 |
| Views & XML    | `references/odoo-20-view-guide.md`        | Writing XML views, menus, QWeb templates, icons         |

## Coding Conventions

Before writing code, run the `odoo-workflow` skill if it is installed (trace the real
source, Context Brief with `file:line`, definition of done); install it alongside this pack.

Read `references/api-highlights.md` before writing code and apply its Quick review
checks: the ❌ items are what not to use in Odoo 20. Most 19 habits that break on 20
fail silently (`t-esc`, `t-set` inside `t-call`, `fa fa-*` icons, test tags).

Apply the convention section in the guide you open. Odoo 20 runtime behavior,
then existing addon style, takes precedence; keep diffs focused.

The Odoo 20 source ships Odoo's own house rules in `<odoo_root>/skills/`
(`odoo-guidelines`, `odoo-web-guidelines`, `odoo-security`, `odoo-stable-policy`). When the checkout has
that folder, read the section that matches the files you touch; it is the
upstream reference for conventions. Do not copy it into the project.

- Module naming, assets, JavaScript, CSS, and SCSS: development and OWL guides.
- XML formatting and IDs: data, actions, reports, security, and views guides.
- Python, recordsets, transactions, and translations: model, field, decorator,
  performance, transaction, and translation guides.

## File Structure

```
skills/odoo-20.0/
├── SKILL.md                          # This file - master index
└── references/
    ├── api-highlights.md             # Odoo 20 ruleset, read first
    ├── odoo-20-actions-guide.md
    ├── odoo-20-controller-guide.md
    ├── odoo-20-data-guide.md
    ├── odoo-20-decorator-guide.md
    ├── odoo-20-development-guide.md
    ├── odoo-20-field-guide.md
    ├── odoo-20-manifest-guide.md
    ├── odoo-20-migration-guide.md
    ├── odoo-20-mixins-guide.md
    ├── odoo-20-model-guide.md
    ├── odoo-20-owl-guide.md
    ├── odoo-20-performance-guide.md
    ├── odoo-20-reports-guide.md
    ├── odoo-20-security-guide.md
    ├── odoo-20-testing-guide.md
    ├── odoo-20-transaction-guide.md
    ├── odoo-20-translation-guide.md
    └── odoo-20-view-guide.md
```

## Base Code Reference (Odoo 20)

The guides were checked against Odoo 20.0 community commit `81171d3e8` (2026-12-15):

- `odoo/orm/models.py`, `odoo/orm/fields*.py`, `odoo/orm/domains.py` - ORM, fields, `Domain`
- `odoo/orm/cache.py`, `odoo/orm/models_cached.py` - `ormcache`, `CachedModel`
- `odoo/orm/decorators.py`, `odoo/api/__init__.py` - decorators and the `odoo.api` surface
- `odoo/http/` - HTTP layer (package: `routing_map`, `requestlib`, `session`, `stream`, `router`)
- `odoo/addons/base/models/ir_access.py` - access rights
- `odoo/addons/base/models/ir_qweb.py`, `odoo/addons/base/rng/` - QWeb and view validation
- `odoo/tools/translate.py` - translation system
- `odoo/upgrade_code/` - automatic 19 to 20 rewrites
- `addons/web/static/lib/owl/owl.js`, `addons/web/static/src/` - OWL 3 and the web client

## External Documentation

- [Odoo 20 Official Documentation](https://github.com/odoo/documentation/tree/20.0)
- [Odoo 20 ORM Reference](https://github.com/odoo/documentation/blob/20.0/content/developer/reference/backend/orm.rst)
- [Odoo Coding Guidelines (20.0)](https://github.com/odoo/documentation/blob/20.0/content/contributing/development/coding_guidelines.rst)
