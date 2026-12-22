# Odoo 20 Migration Guide

Guide for migrating modules to Odoo 20: porting an Odoo 19 addon, and writing migration scripts and hooks.

## Table of Contents
- [Migrating from Odoo 19 to 20](#migrating-from-odoo-19-to-20)
- [Business Addons: Renamed and Removed](#business-addons-renamed-and-removed)
- [Migration Overview](#migration-overview)
- [Key Changes](#key-changes)
- [Migration Scripts](#migration-scripts)
- [Module Hooks](#module-hooks)
- [Common Migrations](#common-migrations)
- [Testing Migrations](#testing-migrations)

---

## Migrating from Odoo 19 to 20

A 19 addon usually does not install as-is: its manifest version is rejected, its access files
target models that no longer exist, and its JavaScript is written for OWL 2. Port in this
order, and read [api-highlights.md](./api-highlights.md) for the full rule set and the table
of `upgrade_code` scripts (not repeated here).

1. **Manifest.** Set `'version': '20.0.1.0.0'`. A `19.0.x` version makes the module
   non-installable (`installable=False` with a warning). Remove `init_xml`, `update_xml`,
   `demo_xml`; `other_files` is new. Hooks are plain function names.
2. **Access rights.** `ir.model.access.csv` and `ir.rule` are gone; write
   `security/ir.access.csv` (`id,name,model_id,group_id/id,operation,domain`). A row with a
   group is a permission, a row without a group restricts everyone; to grant everyone use
   `base.group_everyone`. Convert with
   `odoo-bin upgrade_code --script 19.4-00-ir-access --addons-path=<core addons>,<custom addons>`
   (not idempotent, needs the core addons on the path, run once and review the diff).
3. **Run the rewriters.** Dry run first:
   `odoo-bin upgrade_code --from 19.0 --addons-path=<core addons>,<custom addons> --dry-run`.
   Exactly one of `--script NAME` or `--from VERSION` is required; `--to` defaults to
   `20.0` and `--glob` selects files. `--script` also accepts a file path, to run an
   out-of-tree script. The exit code is 1 when files changed. Review every diff: dynamic code
   needs a manual pass.
4. **Python imports.** `odoo.http` only exports `Controller`, `Response`, `request`,
   `request_var`, `route` and submodules: `Request` is in `odoo.http.requestlib`, `Stream` and
   `content_disposition` in `odoo.http.stream`, session handling in `odoo.http.session`
   (`authenticate(session, env, credential)`, `logout(session)`, no longer methods of
   `request.session`). `odoo.service.db` moved to `odoo.modules.db`;
   `load_manifest()` is gone (use `Manifest`).
5. **ORM and models.** `get_param` / `set_param` become `get_str` / `get_int` / `get_bool` and
   `set_*`; `registry.clear_cache()` becomes `env.transaction.invalidate_ormcache()`;
   Binary fields take a base64 `str` or `BinaryValue`, not `bytes`; `_table_query` becomes
   `_table_sql`; `read_group` has a new signature; `check_access_rights` and
   `check_access_rule` become `check_access` / `_access_domain`; `odoo.osv` and
   `odoo.tools.Query` imports move (see api-highlights).
6. **Views and QWeb.** `t-esc` / `t-raw` become `t-out`; `<t t-set>` children of `<t t-call>`
   become attributes; `fa fa-*` icons become `<i class="oi" data-icon="..."/>`; date filters
   lose `start_month` / `end_year`; calendar `date_delay` is removed; the widgets `remaining_days`
   and `selection_badge*` become `relative_date` and `badges_selection`; `type="base64"` data
   becomes `type="bytes"`.
7. **JavaScript.** OWL 3 (`useProps`, `proxy`, `this.` in templates, `t-call-slot`), services
   become plugins, jQuery, `publicWidget` and QUnit are removed (use
   `registry.category("public.interactions")` and hoot). Run
   `odoo-bin upgrade_code --script owl3-migration` first, then fix `static props` and the output that
   does not run on the current core (`useRef`, `useExternalListener`, `t-ref`): see
   [Migrating from 19](./odoo-20-owl-guide.md#migrating-from-19).
8. **Tests.** The default tag is `post_install` (was `at_install`); `SingleTransactionCase`
   and the `odoo.tests.common.Form` shim are removed (`from odoo.tests import Form`).
   Tours stay in `web.assets_tests`; JS unit tests go in `web.assets_unit_tests`.
9. **Operations.** `odoo-bin populate` is removed, `odoo-bin duplicate` is new;
   `odoo-bin module install|upgrade|uninstall -n` simulates and rolls back, `module list` is new.
   `--http-interface` now defaults to `127.0.0.1` and `-s` is gone (use `--save`). The
   `/jsonrpc` and `/xmlrpc` endpoints are deprecated (removal in Odoo 22) and no longer expose
   the `db` service; prefer `/json/2`. Minimum Python is 3.12, minimum PostgreSQL 16.
10. **Upgrade a copy of the database**, then run the module tests (see the testing guide).

---

## Business Addons: Renamed and Removed

`upgrade_code` does not touch any of this. A missing module in `depends` blocks the install; a
missing model or field fails when the registry or the view loads. The list was built by comparing
the model definitions of 19.0 and 20.0 community (`l10n_*` left out) and is not exhaustive:
check any name you use with `odoo_trace.py` from the `odoo-workflow` skill.

### Modules

| 19 module | In 20 |
|-----------|-------|
| `base_vat` | `base`: VAT and other identifiers are checked on `res.partner` (`odoo/tools/partner_identifiers.py`) |
| `base_iban` | `base`: `validate_iban(env, iban)` in `odoo/tools/bank_account_number.py` |
| `hr_org_chart`, `hr_homeworking`, `hr_hourly_cost` | `hr` (`hr.employee.location`, `hourly_cost`) |
| `hr_homeworking_calendar` | `hr_calendar` |
| `stock_picking_batch` | `stock` (`stock.picking.batch`) |
| `website_sale_wishlist`, `website_sale_comparison` | `website_sale` |
| `website_sale_autocomplete` | `website_address_autocomplete` |
| Alternatives part of `purchase_requisition`, `purchase_requisition_sale` | `purchase_alternative`, `purchase_alternative_sale`, `purchase_alternative_stock` |
| Stock part of `point_of_sale` | `pos_stock` (auto-installed with `stock_account`) |
| `transifex`, `iot_base`, `iot_box_image`, `delivery_mondialrelay` | Removed |

### Models

| 19 model | In 20 |
|----------|-------|
| `hr.leave.type` | `hr.work.entry.type` ("Time Type"), with `requires_allocation`, `request_unit`, `time_off_selectable` |
| `hr.work.entry` | Not stored: `hr.version.generate_work_entries(date_start, date_stop)` returns a list of dicts |
| `hr.contract.type` | `hr.employee.type` |
| `hr.departure.wizard` | `hr.employee.departure`, a regular model |
| `hr.attendance.overtime.line` / `.rule` / `.ruleset` | `hr.time.rule` |
| `stock.scrap` | A `stock.move` with `is_scrap`: fill it and call `action_scrap()` |
| `stock.return.picking` (wizard) | `picking._create_return()`, or `action_return()` for the button |
| `account.group` | Parent accounts: `account.account.parent_id` |
| `product.template.attribute.exclusion`, `utm.source.mixin`, `mail.thread.cc`, `res.bank` | Removed |

### Fields

| Models | 19 | 20 |
|--------|----|----|
| `stock.move`, `stock.warehouse.orderpoint`, `repair.order` | `product_uom` | `uom_id` |
| `stock.move.line`, `stock.quant`, `stock.lot`, `purchase.order.line`, `product.supplierinfo`, `mrp.production`, `mrp.workorder`, `mrp.bom`, `mrp.bom.line`, `mrp.unbuild` | `product_uom_id` | `uom_id` |
| `sale.order.line`, `account.move.line`, `pos.order.line`, `hr.expense` | `product_uom_id` | unchanged |
| `stock.move`, `purchase.order.line`, `mrp.production` | `location_final_id` | `forecasted_location_id` |
| `sale.order.line`, `purchase.order.line`, `account.move.line` | `translated_product_name` | `label` (product name + description) |
| `hr.leave`, `hr.leave.allocation` | `holiday_status_id` | `work_entry_type_id` |
| `hr.leave` | `request_unit_half`, `request_unit_hours` | `request_duration` (`full`, `am`, `pm`, `specific`) |
| `hr.version` | `employee_type`, `contract_type_id` | `employee_type_id` |
| `hr.applicant`, `hr.job` | `user_id` | `recruiter_id` (an `hr.employee` on the applicant) |
| `resource.calendar` | `tz` | `res.company.tz`, or `tz` of the resource / employee version |
| `maintenance.request` | `user_id`; `kanban_state`, `done`, `archive` | `user_ids`; `state` |
| `account.move` | `checked` | `review_state` |
| `account.journal` | `bank_acc_number`, `bank_id` | `bank_account_number`, `bank_name`, `bank_bic` |
| `product.template` | `expense_policy` | `reinvoice_policy` |
| `res.partner` | `company_type` | `is_company` |
| `res.partner` | `company_registry`, `peppol_eas`, `peppol_endpoint` | `additional_identifiers`; `routing_scheme`, `routing_endpoint` |
| `res.partner`, `hr.employee` | `im_status` | `im_status` of the user |
| `mail.message` | `starred`, `starred_partner_ids` | `is_bookmarked`, `bookmarked_partner_ids` |
| `res.groups` | `model_access`, `rule_groups` | `access_ids` |
| `sale.order`, `purchase.order`, `account.move` | `tax_totals` as `Binary` | `Json` |

### Methods and hooks

| 19 | 20 |
|----|----|
| `SELF_READABLE_FIELDS`, `SELF_WRITEABLE_FIELDS` on `res.users` | `user_writeable=True` on the field (see the security guide) |
| `_track_subtype`, `_track_template` | See "Logging Changes" in the mixins guide |
| `get_formview_action` | `get_record_default_action` |
| `_get_product_catalog_order_data`, `_get_product_catalog_record_lines`, `_update_order_line_info` overridden on orders | Implemented once in `product.catalog.mixin`; the per-line part is `product.catalog.line.mixin` (`_get_quantity_field`, `_get_product_uom_field`, `_get_catalog_unit_price`) |
| `button_scrap` on pickings and productions | `stock.move.action_scrap` |

---

## Migration Overview

### When to Migrate

- **Major version upgrade**: Odoo 19 → 20
- **Module dependencies changed**
- **API breaking changes**

### Migration Strategy

1. Review changelog and breaking changes
2. Update `__manifest__.py` version
3. Run migration scripts
4. Test thoroughly
5. Update documentation

---

## Key Changes

### Odoo 20 Key Changes

| Area | Change |
|------|--------|
| **List view** | Use `<list>` instead of `<tree>` |
| **Dynamic attributes** | Use direct attributes instead of `attrs` |
| **Delete validation** | Use `@api.ondelete` instead of overriding `unlink()` |
| **Field aggregation** | Use `aggregator=` instead of `group_operator=` |
| **SQL queries** | Use `odoo.tools.SQL` class |
| **Batch create** | Use list of dicts instead of single dict |
| **Access rights** | `security/ir.access.csv` (`ir.access`) replaces `ir.model.access.csv` and `ir.rule` |
| **Manifest version** | Must be `x.y[.z]` or start with `20.0` |
| **Test tags** | Default is `post_install` |

### Odoo 18 Key Changes

| Area | Change |
|------|--------|
| **Views** | Use `<list>` instead of `<tree>` |
| **attrs** | Deprecated, use direct attributes |
| **ondelete** | New `@api.ondelete` decorator |

---

## Migration Scripts

### Migration Script Location

```
my_module/
└── migrations/
    └── 20.0.1.0/
        ├── pre-migration.py
        ├── end-migration.py
        └── post-migration.py
```

The folder name is a module version: `x.y`, `x.y.z`, `20.0.x.y` or `20.0.x.y.z` (a folder with
another name is ignored with a warning, and `tests` is skipped). A major-less folder such as
`1.0` is treated as `20.0.1.0` but is not re-run when only the major version changes. The
folder `0.0.0` holds scripts that run on every version change (first in `pre`, last in
`post` and `end`). A script runs when the installed version is lower than the folder version
and the folder version is lower than or equal to the manifest version. Folders are read
from `migrations/` and `upgrades/` in the module.

### Migration Script Naming

| Script | When it runs |
|--------|--------------|
| `pre-<name>.py` | Before module update |
| `post-<name>.py` | After module update |
| `end-<name>.py` | After all modules are updated |

Only the prefix matters: `pre-`, `post-` or `end-` followed by any name
(`pre-migration.py`, `post-fix-prices.py`). Files that start otherwise are not run.

### Migration Script Template

```python
def migrate(cr, version):
    """
    Migration script for Odoo 20
    """
    # Your migration code here
    pass
```

The function must be named `migrate` and take exactly `(cr, version)` (the installed version;
`_cr` and `_version` are also accepted). It receives a raw cursor, not an environment.

---

## Common Migrations

### Tree to List View

**Odoo 17 and earlier**:

```xml
<tree string="Records">
    <field name="name"/>
</tree>
```

**Odoo 18+**:

```xml
<list string="Records">
    <field name="name"/>
</list>
```

### attrs to Direct Attributes

**Odoo 17 and earlier**:

```xml
<field name="state" attrs="{'invisible': [('state', '!=', 'draft')]}"/>
```

**Odoo 18+**:

```xml
<field name="state" invisible="state != 'draft'"/>
```

### Delete Validation

**Odoo 17 and earlier**:

```python
def unlink(self):
    for record in self:
        if record.state != 'draft':
            raise UserError("Cannot delete non-draft records")
    return super().unlink()
```

**Odoo 18+**:

```python
@api.ondelete(at_uninstall=False)
def _unlink_if_not_draft(self):
    if any(rec.state != 'draft' for rec in self):
        raise UserError("Cannot delete non-draft records")
```

### Field Aggregation

**Odoo 17 and earlier**:

```python
amount_total = fields.Monetary(group_operator="sum")
```

**Odoo 18+**:

```python
amount_total = fields.Monetary(aggregator="sum")
```

---

## Module Hooks

### pre_init_hook

```python
def pre_init_hook(env):
    """Called before module installation"""
    # Create custom tables, etc.
    pass
```

### post_init_hook

```python
def post_init_hook(env):
    """Called after module installation"""
    # Set default values, create records, etc.
    pass
```

### uninstall_hook

```python
def uninstall_hook(env):
    """Called after module uninstallation"""
    # Clean up custom tables, files, etc.
    pass
```

### Register Hooks in Manifest

The value is the plain name of a function reachable from the addon's `__init__.py`, not a
dotted path:

```python
{
    ...
    'pre_init_hook': 'pre_init_hook',
    'post_init_hook': 'post_init_hook',
    'uninstall_hook': 'uninstall_hook',
}
```

`pre_init_hook` and `post_init_hook` run on install only, not on upgrade; use migration
scripts for upgrades.

---

## Migration Checklist

- [ ] Review Odoo 20 changelog
- [ ] Set `__manifest__.py` version to `20.0.x.y.z`
- [ ] Update dependencies (modules merged or removed in 20) and renamed models / fields
- [ ] Convert access rights to `security/ir.access.csv` and list it in `data`
- [ ] Run `odoo-bin upgrade_code` scripts and review the diff
- [ ] Fix `odoo.http` imports and `request.session` calls
- [ ] Replace `registry.clear_cache()` and `get_param` / `set_param`
- [ ] Replace `t-esc`, `fa` icons, `static props`, jQuery and QUnit usage
- [ ] Rename `<tree>` to `<list>`
- [ ] Replace `attrs` with direct attributes
- [ ] Replace `unlink()` override with `@api.ondelete`
- [ ] Update field aggregators
- [ ] Update SQL queries to use `odoo.tools.SQL`
- [ ] Run migration scripts
- [ ] Test all functionality
- [ ] Update documentation

---

## Testing Migrations

### Test Migration Script

```python
from odoo.tests import TransactionCase

class TestMigration(TransactionCase):
    def test_migration(self):
        # Test migration script
        pass
```

### Manual Testing

1. Install previous version with sample data
2. Update to Odoo 20
3. Verify all data migrated correctly
4. Test all features

---

## References

- Odoo 20 changelog
- [api-highlights.md](./api-highlights.md)
- Source: `odoo/modules/migration.py`, `odoo/modules/module.py`, `odoo/cli/upgrade_code.py`, `odoo/upgrade_code/`
