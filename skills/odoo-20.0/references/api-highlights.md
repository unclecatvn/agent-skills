---
name: odoo-20-api-highlights
description: Version-distinguishing API patterns for Odoo 20. Read this when the target version is 20.0 so the reviewer/tracer applies the right rules.
---

# Odoo 20 API Highlights

Use this file as the version-specific ruleset when the resolved Odoo version is `20.0`. It supplements, not
replaces, the general review checklist. Everything from 19 applies unless noted below. Paths are relative
to the Odoo 20.0 source; checked against community commit `81171d3e8`
(2026-12-15). Items marked *Dec 2026* are missing from older 20.0 checkouts.

Odoo 20 is a large break from 19: a 19 addon usually fails to install (access rights) and its JavaScript
fails to load (OWL 3). Several changes are silent: the module installs and renders the wrong thing.

## Access rights: `ir.access`

- `ir.model.access` and `ir.rule` no longer exist. One model, `ir.access`
  (`odoo/addons/base/models/ir_access.py:66`), holds both: `name`, `model_id`, `group_id` (optional),
  `operation` (a subset of `crud`, e.g. `r`, `ru`, `crud`), `domain`, `active`.
- A row **with** a group is a *permission*; a row **without** a group is a *restriction*. The user's
  permissions are OR-ed, all restrictions are AND-ed on top; no permission means no access
  (`_access_domain`, `odoo/orm/models.py:3605`).
- A group-less row does **not** grant access to everyone, it restricts everyone. To grant every user,
  use the group `base.group_everyone`.
- Addon file: `security/ir.access.csv`, listed in the manifest `data`:
  `id,name,model_id,group_id/id,operation,domain`; `model_id` is the model name, not `model_xxx`
  (`addons/hr/security/ir.access.csv`). The XML form is `<record model="ir.access">` with
  `model_id` as `ref="module.model_x_y"`. Domain context: `user`, `time`, `company_ids`, `company_id`.
- `check_access(operation)`, `has_access(operation)` and `_filtered_access(operation)` remain and are
  `@typing.final`; override `_access_domain(operation)` instead. `check_access_rights`,
  `check_access_rule` and `_filter_access_rules` are gone; `_check_access` is deprecated.
- New domain operator: `('partner_id', 'access', 'read')`.
- Convert a 19 addon: `odoo-bin upgrade_code --script 19.4-00-ir-access --addons-path=<core>,<custom>`.
  The script is not idempotent and needs the core addons on the path to resolve groups.
- `odoo-bin scaffold` still writes a 19-format `security/ir.model.access.csv` (commented out in the
  generated manifest, `odoo/cli/templates/default/`): replace it with `ir.access.csv` before enabling it.

## Python and ORM

- **Imports that fail**: `odoo.osv` (use `odoo.fields.Domain`), `odoo.tools.Query`
  (now `from odoo.models import Query, TableSQL`), `api.deprecated` (use `odoo.tools.func.deprecated`),
  `api.Self` (use `typing.Self`), `tools.ormcache_context`, `tools.lazy_property`, `tools.pycompat`,
  `tools.misc.ustr`, `PREFETCH_MAX` (prefetch chunks now follow `BIG_RECORDSET_SIZE`; `IN` batching uses
  `IN_MAX`, `odoo/tools/constants.py`). Import `ormcache` from `odoo.api`; importing it
  from `odoo.tools` warns (`odoo/tools/__init__.py:25`).
- **`odoo.http`** exports only `Controller`, `Response`, `request`, `request_var`, `route` and its
  submodules (`odoo/http/__init__.py`). `Request` is in `odoo.http.requestlib`, `Stream` and
  `content_disposition` in `odoo.http.stream`, `Session` and `authenticate()` / `logout()` in
  `odoo.http.session`.
- **Read-only API keys** (*Dec 2026*): a key starting with `ro_` runs every request on a read-only cursor;
  a write fails.
- **`ir.config_parameter`**: `get_param` / `set_param` are gone. Use `get_str`, `get_int`, `get_float`,
  `get_bool` and `set_str`, `set_int`, `set_float`, `set_bool`
  (`odoo/addons/base/models/ir_config_parameter.py:66-124`). A getter returns its `default`
  argument (`''`, `0`, `False`) when the key is unset, and checks read access first: only
  `base.group_system` has it, so code running as a normal user calls
  `self.env['ir.config_parameter'].sudo().get_str('my_module.key')`.
- **ormcache**: `registry.clear_cache()` is gone; call `self.env.transaction.invalidate_ormcache(name)`
  (`odoo/orm/environments.py:835`). `ormcache(skiparg=...)` is silently ignored. New model attributes
  `_clear_cache_name` / `_clear_cache_on_fields`, and `models.CachedModel` (`odoo/orm/models_cached.py`)
  for small, rarely written tables (`res.company`, `res.currency`, `res.lang`, `res.country`, `uom.uom`,
  `website`). Its cached fields may be translated (*Dec 2026*).
- **Binary fields** hold `BinaryValue`. Writing `bytes` raises `TypeError` (`odoo/orm/fields_binary.py:112`):
  write a base64 `str` or a `BinaryValue`. `ir.attachment.datas` is gone; use `raw` (bytes) or `db_datas`.
- **SQL views**: `_table_query` is gone; override the property `_table_sql` returning `SQL`
  (`odoo/orm/models.py:531`). A model that still sets `_table_query` is created as a real table.
- **`read_group`** has a new signature and is the public form of `_read_group`:
  `read_group(domain, groupby, aggregates, having, offset, limit, order)` returns tuples with ids
  (`odoo/orm/models.py:1932`). The 19 form `read_group(domain, fields, groupby, lazy=)` returning dicts is
  gone; `formatted_read_group()` (web) returns dicts. Backend code keeps `_read_group()`.
- **Domains**: `'<>'`, `'=='` and upper-case operators are no longer normalised; write `'!='`, `'='`.
- **Fields**: `group_operator=` is ignored with a warning (use `aggregator=`); `Char(size=)` no longer
  truncates; a `name` Char gets a `" (copy)"` suffix on `copy()`. New: `compute_sql=`, `init_storage=`,
  callable `copy=`, `Selection(order_by_key=True)` (*Dec 2026*: sort on the stored key so an index applies).
- **`res.users`**: `SELF_READABLE_FIELDS` / `SELF_WRITEABLE_FIELDS` are gone; declare a field with
  `user_writeable=True` to let users write it on their own record
  (`odoo/addons/base/models/res_users.py`).
- **Time zones**: `pytz` is gone from the requirements; `env.tz` and the data-file `pytz.timezone()` give
  `zoneinfo.ZoneInfo`, which has no `.localize()`.
- **Translations**: prefer `self.env._("...")` and pass values as arguments: `self.env._("Hello %s", name)`,
  never `_("Hello %s") % name`.
- `_rec_names_search` is a tuple: `('name', 'ref')`.
- Unchanged from 19: `models.Constraint` / `Index` / `UniqueIndex` (`_sql_constraints` still ignored),
  `@api.private`, `@api.ondelete`, `@api.model_create_multi`, `search_fetch`, `Command`, `_name` rules,
  no `@api.returns`, `self.env.cr` / `uid` / `context` instead of `self._cr` / `_uid` / `_context`.

## Views, QWeb, data, reports

- **`t-esc` and `t-raw` are removed** from server QWeb: an unknown directive only logs a warning and
  outputs nothing; inside kanban, form or calendar archs it fails at install. Use `t-out`.
- **`t-call` parameters are attributes.** `<t t-set>` children of `<t t-call>` no longer reach the
  callee. Write `<t t-call="mod.tpl" partner="doc.partner_id" title.f="Order {{doc.name}}"
  label.translate="Total"/>`; the body is still available as `t-out="0"`
  (`odoo/addons/base/models/ir_qweb.py:2692-2713`).
- **FontAwesome is gone** (no `fa` classes ship). Icons are Material Symbols:
  `<i class="oi" data-icon="person" role="img" aria-label="Customer"/>`, `oi-filled` for the filled
  variant, `t-att-data-icon` when dynamic. Buttons take `icon="person"`. `fa fa-*` renders blank.
- **Search filters**: `start_month`, `end_month`, `start_year`, `end_year` are rejected by the RNG; a
  date filter is `<filter name="date" date="date_order"/>`, with optional `end_date` and
  `default_period`. A `<filter>` needs `name` or `string`.
- **Calendar**: `date_delay` is removed; use `date_start` / `date_stop`.
- **Data files**: `type="base64"` with `file=` becomes `type="bytes"`.
- **Reports**: `report_file` is gone from `ir.actions.report`; PDF engines are separate addons
  (`base_report_wkhtmltox`, `base_report_paper_muncher`); without one, `qweb-pdf` renders as HTML.
- **Actions**: a server action runs only when the context `active_model` matches its model, except
  `code` and `multi` actions. `get_formview_action` is now `get_record_default_action`.

## Web client (OWL 3)

- OWL is `3.0.0-beta.2` (`addons/web/static/lib/owl/owl.js`). `static props` / `static defaultProps`
  throw in the constructor: declare `props = useProps({ title: t.string(), count: t.number().optional(0) })`
  (`addons/web/static/src/owl2/owl3_compatibility_layer.js:38-47`).
- `useState` / `reactive` become `proxy`; derived values use `computed`, refs use `signal.ref()`.
  OWL 3 no longer exports `useState`, `useRef`, `useEnv`, `useSubEnv`, `useExternalListener`,
  `onRendered`, `onWillRender`, `useComponent`, `reactive`; new are `useListener`, `useOnChange`,
  `usePlugin`, `useProps`. `useEffect(fn)` takes no dependency list: it re-runs when the signals it
  reads change (`useOnChange(deps, callback)` for explicit dependencies).
- Templates name component members with `this.`: `t-out="this.props.title"`,
  `t-on-click="this.onClick"`. A bare name reads the rendering context and gives `undefined`.
- `t-slot` becomes `t-call-slot`; `t-ref` takes a signal.
- Services become plugins: `usePlugin(...)`; `useService(...)` survives only through a temporary
  compatibility starter.
- jQuery, `publicWidget` and QUnit are removed. Frontend behaviour goes in
  `registry.category("public.interactions")`; JS tests run under hoot in `web.assets_unit_tests`.

## Tests and modules

- Tests default to `standard` + **`post_install`** (19: `at_install`) (`odoo/tests/common.py:598-605`).
- `SingleTransactionCase` and the `odoo.tests.common.Form` shim are removed; use `odoo.tests.Form`.
  `TransactionCase.mock_datetime_and_now()` freezes the cursor time; `freeze_time` is still importable
  from `odoo.tests.common`.
- A manifest `version` must be `x.y[.z]` or start with `20.0`; a `19.0.x` version makes the module
  non-installable. Migration folders: `migrations/20.0.x.y/` or `migrations/x.y/`.
- Removed manifest keys: `demo_xml`, `init_xml`, `update_xml`. New: `other_files`.
- `odoo-bin populate` is removed; `odoo-bin duplicate` is new.

## Mixins and base models

- `mail.thread.cc` is removed; pass cc with `message_post(partner_cc_ids=...)`.
- Tracking moved to `mail.track.mixin` (inherited by `mail.thread`); `_track_subtype` and
  `_track_template` are gone.
- `res.bank` is gone: `res.partner.bank` has `account_number` (was `acc_number`), `bank_name`,
  `bank_bic`. `res.partner.company_registry` becomes `additional_identifiers` (Json).
  `res.currency.date` becomes `rate_date`.

## Business addons

Many modules, models and fields were merged or renamed: `product_uom` / `product_uom_id` is `uom_id` in stock,
purchase and mrp (but not on `sale.order.line`), `hr.leave.type` is `hr.work.entry.type`, `stock.scrap` is a
`stock.move` with `is_scrap`, `base_vat`, `base_iban`, `hr_org_chart` and `stock_picking_batch` are merged. Read
the tables in [the migration guide](./odoo-20-migration-guide.md#business-addons-renamed-and-removed) before
writing code against `sale`, `stock`, `purchase`, `mrp`, `account` or `hr`, and trace every name you use.

## Automatic rewrites

`odoo-bin upgrade_code --script <name> --addons-path=<core>,<custom> [--dry-run]` (exit code 1 when files
changed). Review every diff; dynamic code needs a manual pass.

| Script | Rewrites | Left to you |
| --- | --- | --- |
| `19.1-00-t-call` | `t-set` children of `t-call` into attributes | `t-set` with complex bodies |
| `19.3-00-base64-in-xml` | `type="base64"` with `file=` into `type="bytes"` | - |
| `19.4-00-ir-access` | ACL CSV and `ir.rule` records into `ir.access` | WARNING lines; orphan rules are dropped |
| `19.4-00-ormcache-on-transaction` | `registry.clear_cache` into `transaction.invalidate_ormcache` | the receiver (`self.env.registry` becomes `self.env.transaction`) |
| `19.5-00-material-symbols-icons` | `fa`/`oi` classes into `data-icon` | icons built from strings or stored in data |
| `19.5-00-tuple-rec_names_search` | `_rec_names_search` lists into tuples | - |
| `20.0-00-search-date-filters` | drops `start_month`... from filters | - |
| `owl3-migration` | `useState` to `proxy`, `this.` in templates, `t-esc` to `t-out`, `t-slot` to `t-call-slot` | `static props` to `useProps`, `useRef`, `useEffect`, services to plugins |

## Quick review checks (v20-specific)

- ❌ `ir.model.access.csv`, `<record model="ir.rule">`, `env['ir.rule']`, `check_access_rights`,
  `check_access_rule`, `_filter_access_rules` → `ir.access.csv` / `_access_domain` / `check_access`.
- ❌ A group-less `ir.access` row meant to grant everyone → it restricts everyone; use `base.group_everyone`.
- ❌ `from odoo.http import Request` / `Stream` / `content_disposition` / `serialize_exception`;
  `request.session.authenticate(...)` → the `odoo.http` submodules.
- ❌ `get_param` / `set_param` → `get_str` / `get_int` / `get_bool` / `set_*`.
- ❌ `registry.clear_cache()` → `env.transaction.invalidate_ormcache()`.
- ❌ `odoo.osv.expression`, `odoo.tools.Query`, `api.deprecated`, `tools.ormcache_context`.
- ❌ Writing `bytes` / `base64.b64encode(...)` into a Binary field; `ir.attachment.datas`.
- ❌ `_table_query` → `_table_sql`. ❌ `group_operator=` → `aggregator=`.
- ❌ `read_group(domain, fields, groupby, lazy=...)` → `_read_group(...)` or the 20 `read_group(...)`.
- ❌ `pytz.timezone(...).localize(...)` → `zoneinfo` and `datetime.replace(tzinfo=...)`.
- ❌ `t-esc`, `t-raw`; `<t t-set>` inside `<t t-call>`; `fa fa-*`; `start_month` / `end_year` on filters;
  calendar `date_delay`; `type="base64"`; `report_file`.
- ❌ `static props`, `useState`, bare names in OWL templates, `t-slot`, jQuery, `publicWidget`, QUnit.
- ❌ `SingleTransactionCase`; tests that need `at_install` without tagging it.
- ❌ Manifest `version` starting with `19.0`.
- ❌ `SELF_READABLE_FIELDS` / `SELF_WRITEABLE_FIELDS` → `user_writeable=True` on the field.
- ❌ `product_uom` / `product_uom_id` on stock, purchase and mrp models → `uom_id`; `hr.leave.type`,
  `holiday_status_id` → `hr.work.entry.type`, `work_entry_type_id`; `stock.scrap`, `stock.return.picking`.
- ❌ `depends` on `base_vat`, `base_iban`, `hr_org_chart`, `stock_picking_batch`, `website_sale_wishlist`.
- ❌ `mail.thread.cc`, `_track_subtype`, `acc_number`, `bank_id` on `res.partner.bank`, `company_registry`.
- ✅ `models.Constraint` / `Index`, `@api.private`, `@api.ondelete`, `_read_group`, `search_fetch`, `<list>`,
  direct-expression `invisible=` / `readonly=`, `aggregator=`.
