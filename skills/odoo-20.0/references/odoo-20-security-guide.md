# Odoo 20 Security Guide

## Coding Conventions

- Keep groups in `<module>_groups.xml` and every access row in `security/ir.access.csv`
  (one file for what 19 split into ACLs and record rules). Use an XML
  `<record model="ir.access">` only for long domains or rows that need a comment.
  Load groups before `ir.access.csv` in the manifest `data`.
- Name row IDs `access_<model>_<role>` for permissions and `<model>_<what>_rule` for
  restrictions; keep them unique. Keep domains narrow and never rely on a UI
  restriction as access control.
- Bind any recordset obtained through `sudo()` to a name ending in `_sudo`
  (`partner_sudo = self.partner_id.sudo()`,
  `orders_sudo = self.env['sale.order'].sudo().search(domain)`). A one-shot call
  (`record.sudo().write(vals)`) needs no variable. Never return a `_sudo` recordset
  from a public method or keep it on `self`.

Guide for Odoo 20 security: `ir.access`, groups, field permissions, and security pitfalls.

## Table of Contents

- [Security Overview](#security-overview)
- [Groups](#groups)
- [Access Rows (ir.access)](#access-rows-iraccess)
- [Restrictions and Multi-Company](#restrictions-and-multi-company)
- [ORM Access API](#orm-access-api)
- [Field Access](#field-access)
- [Converting a 19 Addon](#converting-a-19-addon)
- [Testing Access](#testing-access)
- [Security Pitfalls](#security-pitfalls)

---

## Security Overview

Odoo 20 has one data-driven mechanism, the model `ir.access`. It replaces both
`ir.model.access` (ACLs) and `ir.rule` (record rules), which no longer exist. A row
links a model, an optional group, some operations and an optional domain. Users get
rows through their **groups**.

> **19 -> 20**: `security/ir.model.access.csv` and `<record model="ir.rule">` make
> module install fail (the models are not registered). `check_access_rights`,
> `check_access_rule` and `_filter_access_rules` are gone: use `check_access`,
> `has_access`, `_filtered_access` and override `_access_domain`.

---

## Groups

`res.groups` - Users belong to groups, access rows are attached to groups.

### Key Attributes

| Attribute        | Description                                                                     |
| ---------------- | ------------------------------------------------------------------------------- |
| `name`           | User-readable identification (role/purpose)                                     |
| `privilege_id`   | `res.groups.privilege` the group belongs to (labelled "Scope" in the UI)        |
| `implied_ids`    | Other groups set on the user alongside this one                                 |
| `implied_by_ids` | Inverse: groups that imply this one (also settable from the implied side)       |
| `access_ids`     | `ir.access` rows of the group (replaces 19 `model_access` / `rule_groups`)      |
| `comment`        | Additional notes                                                                |

`category_id` is not a field of `res.groups`; the category lives on the privilege.

```
ir.module.category -> res.groups.privilege -> res.groups -> res.users
```

### Example

```xml
<record id="privilege_my_module" model="res.groups.privilege">
    <field name="name">My Module</field>
    <field name="category_id" ref="base.module_category_services"/>
</record>

<record id="group_my_module_user" model="res.groups">
    <field name="name">User</field>
    <field name="privilege_id" ref="privilege_my_module"/>
    <field name="implied_ids" eval="[(4, ref('base.group_user'))]"/>
    <field name="comment">Users can access my module features.</field>
</record>

<record id="group_my_module_manager" model="res.groups">
    <field name="name">Manager</field>
    <field name="privilege_id" ref="privilege_my_module"/>
    <field name="implied_ids" eval="[(4, ref('group_my_module_user'))]"/>
</record>
```

(`addons/hr/security/hr_security.xml` follows the same shape.)

### Base groups

| XML id                    | Meaning                                                                                   |
| ------------------------- | ----------------------------------------------------------------------------------------- |
| `base.group_user`         | Internal user ("Role / User")                                                             |
| `base.group_portal`       | Portal user                                                                               |
| `base.group_public`       | Public (anonymous) user                                                                   |
| `base.group_everyone`     | New in 20. Implied by user, portal and public: every user. Grant "to everyone" with it    |
| `base.group_user_regular` | New in 20. Auto-added for users holding a "regular" (non-light) group; see below          |
| `base.group_system`       | Administrator                                                                             |
| `base.group_erp_manager`  | Access Rights (can manage users and `ir.access`)                                          |

Light groups are listed by `res.groups._get_light_group_xmlids()` (e.g. `base.group_user`,
`base.group_portal`); addons that define their own light groups extend that method. A user
with only light groups is not "regular"; any other group makes `base.group_user_regular`
apply. You rarely touch this unless your addon defines a light role.

---

## Access Rows (ir.access)

`ir.access` - one record is a permission or a restriction.

### Key Attributes

| Attribute   | Description                                                                              |
| ----------- | ---------------------------------------------------------------------------------------- |
| `name`      | Purpose of the row (required)                                                            |
| `model_id`  | Model the row applies to (required)                                                      |
| `group_id`  | Group the row applies to. Set = **permission**; empty = **restriction**                  |
| `operation` | Required. Letters of `crud` in order: `crud`, `cru`, `rud`, `cr`, `ru`, `r`, `c`, `u`, `d`... |
| `domain`    | Python expression of a domain, empty = all records. Which records the row covers         |
| `active`    | Inactive rows are ignored                                                                |
| `note`      | Html free text                                                                           |
| `kind`      | Computed: `permission` or `restriction`                                                  |

### How rows combine

For an operation on a model, Odoo keeps the active rows whose `operation` contains that
letter and whose group is empty or one of the user's groups (including implied ones).

- **Permissions** (with a group) are **OR-ed**: the user may touch the union of the
  domains. An empty domain means the whole model.
- **Restrictions** (no group) are **AND-ed** onto that result, for every user. They
  never grant anything.
- **No matching permission = no access** (default deny), whatever the restrictions say.

```
allowed domain = OR(permission domains) AND AND(restriction domains)
```

A group-less row does not mean "everyone gets access". To grant every user, give the
permission to `base.group_everyone`. A restriction only constrains the operations it
lists, so list all of them (`crud`) when it must always apply. Several restrictions with
non-overlapping domains remove all access for everybody.

### Example CSV

File: `security/ir.access.csv`, listed in the manifest `data` after the groups file.

```csv
id,name,model_id,group_id/id,operation,domain
access_my_model_user,my.model user,my.model,my_module.group_my_module_user,cru,
access_my_model_user_own,my.model user own records,my.model,my_module.group_my_module_user,d,"[('user_id', '=', user.id)]"
access_my_model_manager,my.model manager,my.model,my_module.group_my_module_manager,crud,
my_model_comp_rule,my.model multi-company,my.model,,crud,"[('company_id', 'in', company_ids + [False])]"
```

- `model_id` is the model **name** (`my.model`), not `model_my_model`.
- `group_id/id` is the group external id (`module.xmlid`), empty for a restriction.
- Header is exactly `id,name,model_id,group_id/id,operation,domain`. The file name picks
  the model (`ir.access.csv`).

### Example XML

```xml
<record id="my_model_portal_access" model="ir.access">
    <field name="name">my.model: portal can update own</field>
    <field name="model_id" ref="model_my_model"/>
    <field name="group_id" ref="base.group_portal"/>
    <field name="operation">ru</field>
    <field name="domain">[('partner_id', '=', user.partner_id.id)]</field>
</record>
```

To switch off a standard row from another addon, write its `active` field
(`<record id="base.res_partner_bank_rule_user" model="ir.access"><field name="active" eval="False"/></record>`,
as `addons/hr/security/hr_security.xml` does).

### Domain context

| Variable      | Description                                                              |
| ------------- | ------------------------------------------------------------------------ |
| `user`        | Current user (singleton recordset, empty context)                        |
| `time`        | The `time` module                                                        |
| `company_id`  | Current company id (`self.env.company.id`)                               |
| `company_ids` | Ids of the companies active in the switcher (`self.env.companies.ids`)   |

`context`, `uid` and `datetime` are not available. Use `company_ids`, not
`user.company_ids` (every company the user may access, ignoring the switcher).
Domains may use the `access` operator: `('move_id', 'access', 'read')` is true when the
user can read the many2one target (see `addons/hr_expense/security/ir.access.csv`).
For models with `_inherits`, the parent model's access domain is added automatically as
a restriction.

---

## Restrictions and Multi-Company

Every model with a `company_id` needs a group-less row, otherwise users of company A
read company B's records:

```csv
my_model_comp_rule,my.model multi-company,my.model,,crud,"[('company_id', 'in', company_ids)]"
```

Add `+ [False]` (`company_ids + [False]`, as `addons/hr/security/ir.access.csv` does)
when `company_id` is optional. The row only filters what a user sees. To stop a record from
linking to another company's records, set `_check_company_auto = True` on the model and
`check_company=True` on company-scoped relations (core pattern, e.g. `sale.order`):

```python
class MyModel(models.Model):
    _name = 'my.model'
    _check_company_auto = True  # create()/write() call _check_company()

    company_id = fields.Many2one('res.company', required=True, default=lambda self: self.env.company)
    partner_id = fields.Many2one('res.partner', check_company=True)  # also adds a company domain in the UI
```

---

## ORM Access API

All operations are named `'read'`, `'write'`, `'create'`, `'unlink'`.

| Method                         | Behavior                                                                          |
| ------------------------------ | --------------------------------------------------------------------------------- |
| `check_access(operation)`      | Raises `AccessError` if forbidden on the model or any record of `self`. On an empty recordset it checks model-level access |
| `has_access(operation)`        | Same check, returns a bool                                                        |
| `_filtered_access(operation)`  | Subset of `self` the user may access (same as `filtered(has_access)`)             |
| `_access_domain(operation)`    | Returns the `Domain` the user is allowed on; **the extension point**              |

`check_access`, `has_access` and `_filtered_access` are `@typing.final`: never override them.
To restrict a model further in code, extend the domain:

```python
from odoo.fields import Domain

class MyModel(models.Model):
    _inherit = 'my.model'

    def _access_domain(self, operation):
        domain = super()._access_domain(operation)
        if operation == 'write':
            domain &= Domain('state', '!=', 'locked')
        return domain
```

`_access_domain` is cached per operation and per allowed companies, so keep it free of
other per-call state. `_check_access` still exists but is deprecated since 20.0.

Superuser mode bypasses all checks: `sudo()` returns the recordset with `su=True`,
`with_user(user)` re-attaches it to another user in non-superuser mode. Methods
without a `_` prefix are RPC-callable; add `@api.private` to keep a public-named
helper (`check_access`, `with_company` use it) out of reach.

```python
if not order.has_access('write'):
    raise UserError(self.env._("You cannot edit this order."))
orders.check_access('read')            # AccessError if any record is unreadable
editable = orders._filtered_access('write')
```

---

## Field Access

An ORM field can have a `groups` attribute: a comma-separated list of group external
identifiers. If the current user is in none of them:

- the field is removed from views and from `fields_get()` responses
- reading or writing it raises an access error

```python
notes = fields.Text('Internal Notes', groups='base.group_system')
secret = fields.Char(groups=fields.NO_ACCESS)  # hidden from everybody except superuser mode
```

Related fields are computed with sudo by default, so they can leak a restricted target
field; set `related_sudo=False` for sensitive ones.

In code, `record.has_field_access(field, 'read')` answers and `record.check_field_access(field,
'write')` raises, with `field = record._fields['name']`. Override `_has_field_access(self, field,
operation)` to add a rule.

**`res.users`.** A user may write only the fields declared with `user_writeable=True` on their own
record (`odoo/addons/base/models/res_users.py`). The 19 properties `SELF_READABLE_FIELDS` and
`SELF_WRITEABLE_FIELDS` are gone; overriding them does nothing:

```python
class ResUsers(models.Model):
    _inherit = 'res.users'

    my_preference = fields.Boolean(user_writeable=True)
```

---

## Converting a 19 Addon

```bash
odoo-bin upgrade_code --script 19.4-00-ir-access --addons-path=<core addons>,<custom addons> \
    [--glob 'my_module/**/*'] [--dry-run]
```

- The script is `odoo/upgrade_code/19.4-00-ir-access.py`. It is not idempotent, and needs
  the core addons on the path (it resolves groups and their implications). Exit code is 1
  when files changed.
- It builds `security/ir.access.csv` from `ir.model.access.csv` and `ir.rule` records, merges
  each ACL with the rules of an implied group into one row, keeps global rules as
  group-less restrictions, edits the manifest and removes the old files and rule records.
- Update the core checkout first. Until December 2026 the script turned an ACL without group into one
  row for everyone and ignored the record rules of internal, portal and public users, so they got more
  access than before. It now splits such a row per user type and drops redundant rows. Review every
  `base.group_everyone` row, whatever the version.
- Review every WARNING: partially handled rows and orphan group rules (a rule with no
  matching ACL operations is dropped) need a manual fix.

After it ran, check that:

1. The manifest lists `security/ir.access.csv` and no `ir.model.access.csv`; version starts with `20.0`.
2. No `ir.rule` record, `env['ir.rule']`, `check_access_rights`, `check_access_rule` or
   `_filter_access_rules` remains (`grep -rn` the addon).
3. Each multi-company model still has its group-less company row.
4. A rule that applied to every user ("global") but was meant to open access is now a
   restriction; real grants need a group (`base.group_everyone` for all).
5. Install the module and run its tests with real users (below).

---

## Testing Access

Run checks as the real user with `with_user()`; the default test environment is superuser.

```python
from odoo.exceptions import AccessError
from odoo.tests import TransactionCase


class TestMyModelAccess(TransactionCase):
    @classmethod
    def setUpClass(cls):
        super().setUpClass()
        cls.user = cls.env['res.users'].create({
            'name': 'My Module User',
            'login': 'my_module_user',
            'group_ids': [(6, 0, cls.env.ref('my_module.group_my_module_user').ids)],
        })
        cls.record = cls.env['my.model'].create({'name': 'Test'})

    def test_user_cannot_delete_foreign_record(self):
        record = self.record.with_user(self.user)
        self.assertTrue(record.has_access('read'))
        with self.assertRaises(AccessError):
            record.unlink()
        self.assertFalse(record.has_access('unlink'))
```

Search results are filtered by the same rows, so also assert on
`self.env['my.model'].with_user(self.user).search([])` for record-level checks.

---

## Security Pitfalls

### Unsafe Public Methods

Any public method can be executed via RPC call. Methods starting with `_` are not callable from action buttons or external API.

> Use the `@api.private` decorator to keep a method without a `_` prefix out of RPC reach.

```python
# BAD: this method is public and arguments can not be trusted
def action_done(self):
    if self.state == "draft" and self.env.user.has_group('base.group_system'):
        self._set_state("done")

# GOOD: use @api.private or an underscore prefix
@api.private
def _set_state(self, new_state):
    self.sudo().write({"state": new_state})
```

### Bypassing the ORM

**Never** use the database cursor directly when the ORM can do the same thing!

#### Wrong (very bad)

```python
# SQL injection vulnerability
self.env.cr.execute('SELECT id FROM auction_lots WHERE auction_id in (' +
                    ','.join(map(str, ids)) + ') AND state=%s AND obj_price > 0',
                    ('draft',))
```

#### Better (no injection, but still wrong)

```python
self.env.cr.execute('SELECT id FROM auction_lots WHERE auction_id in %s '
                    'AND state=%s AND obj_price > 0',
                    (tuple(ids), 'draft',))
```

#### Best (use ORM)

```python
auction_lots_ids = self.search([
    ('auction_id', 'in', ids),
    ('state', '=', 'draft'),
    ('obj_price', '>', 0)
]).ids
```

#### Using SQL class (recommended)

```python
from odoo.tools import SQL

auction_lots_ids = self.env.execute_query(SQL("""
    SELECT id FROM auction_lots
    WHERE auction_id IN %s AND state = %s AND obj_price > 0
""", tuple(ids), 'draft'))
```

### SQL Injections

**Never** use Python string concatenation (+) or interpolation (%) for SQL queries.

Use psycopg2 parameter passing or `odoo.tools.SQL` wrapper.

```python
# BAD: SQL injection vulnerability
self.env.cr.execute('SELECT distinct child_id FROM account_account_consol_rel '
                    'WHERE parent_id IN ('+','.join(map(str, ids))+')')

# GOOD: use parameter passing
self.env.cr.execute('SELECT DISTINCT child_id '
                    'FROM account_account_consol_rel '
                    'WHERE parent_id IN %s',
                    (tuple(ids),))

# BETTER: use SQL wrapper
from odoo.tools import SQL
self.env.cr.execute(SQL("""
    SELECT DISTINCT child_id
    FROM account_account_consol_rel
    WHERE parent_id IN %s
""", tuple(ids)))
```

### Building Domains

Use `odoo.fields.Domain` to handle domain manipulation safely.

```python
# BAD: the user can pass ['|', ('id', '>', 0)] to access all
domain = ...  # passed by user
security_domain = [('user_id', '=', self.env.uid)]
domain += security_domain  # can have side effects
self.search(domain)

# GOOD: use Domain class
from odoo.fields import Domain
domain = Domain(...)
domain &= Domain('user_id', '=', self.env.uid)
self.search(domain)
```

### Unescaped Field Content

`t-raw` and `t-esc` are removed from server QWeb in 20 (the directive is ignored and
outputs nothing); use `t-out`, which escapes plain text. Never feed untrusted markup to
`Markup()`.

#### Good XML

```xml
<div t-name="secure_template">
    <div class="info"><t t-out="message" /></div>
    <div class="subject"><t t-out="subject" /></div>
</div>
```

### Escaping vs Sanitizing

**Escaping** (always mandatory) converts TEXT to CODE.

```python
from markupsafe import Markup

# data is TEXT
from odoo.tools import html_escape
code = html_escape(data)  # Convert to CODE
self.website_description = Markup("<strong>%s</strong>") % code
```

**Sanitizing** converts CODE to SAFER CODE (but not necessarily safe).

```python
from odoo.tools import html_sanitize

code = Markup("<p class='text-warning'>Important</p>")
html_sanitize(code, strip_classes=True)  # => Markup('<p>Important</p>')
```

### Evaluating Content

Avoid `eval()` - use `ast.literal_eval()` for parsing.

```python
# BAD: very bad
domain = eval(self.filter_domain)

# BETTER: still not recommended
from odoo.tools.safe_eval import safe_eval
domain = safe_eval(self.filter_domain)

# GOOD: use literal_eval
from ast import literal_eval
domain = literal_eval(self.filter_domain)
```

### Accessing Object Attributes

Use `__getitem__` instead of `getattr()` for dynamic field access. `record[state_field]`
blocks arbitrary method access, but it still returns the value of *any* field on the
model. If `state_field` comes from an untrusted caller, also validate it against a
fixed allowlist and avoid `sudo()` unless the caller's access to that specific field
is already established.

```python
# BAD: unsafe, can access any attribute (including methods) and any field
def _get_state_value(self, res_id, state_field):
    record = self.sudo().browse(res_id)
    return getattr(record, state_field, False)

# GOOD: blocks method access, restricts fields to an allowlist, no unconditional sudo()
ALLOWED_STATE_FIELDS = {'state', 'stage_id'}

def _get_state_value(self, res_id, state_field):
    if state_field not in ALLOWED_STATE_FIELDS:
        raise ValueError(f"Field {state_field!r} is not allowed")
    record = self.browse(res_id)
    return record[state_field]
```

---

## References

- Source: `odoo/addons/base/models/ir_access.py`, `odoo/orm/models.py` (`_access_domain`, `check_access`, `has_access`), `odoo/addons/base/security/base_groups.xml`
