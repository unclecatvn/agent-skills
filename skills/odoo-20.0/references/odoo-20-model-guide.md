# Odoo 20 Model Guide

## Python and Odoo Conventions

- Order imports into standard/external libraries, `odoo` imports, then imports
  from Odoo addons; alphabetize within each group.
- Prefer readable built-ins, comprehensions, and recordset helpers such as
  `filtered`, `mapped`, and `sorted` over clever abstractions. Avoid custom
  generators and decorators in addon business code.
- Use singular dotted model names, CamelCase classes, and `snake_case`
  variables. Reserve `_id`/`_ids` for integer IDs rather than recordsets.
- Order declarations as private attributes, defaults, fields, compute/inverse/
  search methods, selection methods, constraints/onchanges, CRUD overrides,
  actions, then business methods.
- Make overrides extendable: call `super()`, do not assume a singleton without
  `ensure_one()`, and never mutate context directly; use `with_context()` for a
  derived environment.
- Context is immutable and propagated automatically. Prefix custom behavior
  keys with the module name; avoid generic `default_<field>` keys because they
  can leak into nested creates on unrelated models.

Guide for working with Odoo 20 ORM, recordsets, CRUD operations, and domain filters.

## Table of Contents

- [Models](#models)
- [Fields](#fields)
- [SQL Constraints](#sql-constraints)
- [Database Indexes](#database-indexes)
- [Recordsets](#recordsets)
- [CRUD Operations](#crud-operations)
- [Search Domains](#search-domains)
- [Environment](#environment)
- [SQL Execution](#sql-execution)
- [Caching](#caching)
- [Sequences](#sequences)
- [Inheritance](#inheritance)

---

## Models

### Defining a Model

> **Since 19, unchanged in 20**: when `_name` is missing, Odoo derives it from the CamelCase class name (each capital letter → `.` separator, e.g. `ResPartner` → `res.partner`, `SaleOrder` → `sale.order`) and logs the warning `Class ... has no _name, please make it explicit`. Keep `_name` explicit on new models. A string `_inherit` without `_name` still sets `_name = _inherit`; a list `_inherit` does not (a one-item list meant `_inherit[0]` in Odoo 18), so `class Partner` with `_inherit = ['res.partner']` and no `_name` creates a new model `partner`.

> **Changed in 20**: reading `_inherit` on a registry class or a record raises `AttributeError`
> (use `issubclass`), and extending a model (`_inherit` without a new `_name`) while setting
> `_table` raises `TypeError`. An extension also cannot turn an abstract model into a regular one.

```python
from odoo import models, fields

class MyModel(models.Model):
    _name = 'my.model'  # omitting it works (derived from the class name) but logs a warning
    _description = 'My Model'

    field1 = fields.Char()
    field2 = fields.Integer(string="Field Label")
```

```python
# When _name differs from class name convention, specify explicitly:
class CustomNameModel(models.Model):
    _name = 'custom.different.name'
    _description = 'Custom Named Model'

    name = fields.Char()
```

### Model Attributes

| Attribute       | Description                                                                   |
| --------------- | ----------------------------------------------------------------------------- |
| `_name`         | Model name (derived from the CamelCase class name with a warning if missing)  |
| `_description`  | Model description                                                             |
| `_order`        | Default sort order                                                            |
| `_rec_name`     | Field used as name representation (default `''`; `name_create` raises `NotImplementedError` when empty) |
| `_rec_names_search` | Tuple of fields (dotted paths to relational fields allowed) searched by `name_search`, e.g. `('name', 'ref')` |
| `_inherit`      | Model(s) to inherit from                                                      |
| `_inherits`     | Delegation inheritance                                                        |
| `_table`        | Database table name                                                           |
| `_log_access`   | Enable create_date, write_date, create_uid, write_uid                         |
| `_auto`         | Auto-create database table                                                    |
| `_abstract`     | Abstract model                                                                |
| `_transient`    | Transient model                                                               |
| `_parent_store` | Enable parent_path field                                                      |
| `_parent_name`  | Many2one used as the tree parent (default `parent_id`)                        |
| `_active_name`  | Field used by `active_test` (`active` or `x_active` when present)             |
| `_check_company_auto` | `create()` / `write()` call `_check_company()` (see the security guide) |
| `_fold_name`    | Field for kanban fold                                                         |
| `_clear_cache_name` | Name of the ormcache cleared on create/write/unlink (see Caching)         |
| `_clear_cache_on_fields` | Fields whose write clears that cache (`None`: any field)             |
| `_check_inherits_access` | Whether `_inherits` parents' access also applies (default `True`)    |
| `_explanation`  | Free text describing the model's purpose                                      |
| `_table_sql`    | Property returning `SQL`; override it to back a model with a SQL view (see SQL Execution) |

### Model Types

| Class                   | Description                        |
| ----------------------- | ---------------------------------- |
| `models.Model`          | Regular database model             |
| `models.TransientModel` | Temporary/wizard model             |
| `models.AbstractModel`  | Abstract model (no database table) |

---

## Fields

### Field Definition

Fields are defined as class attributes on the model.

```python
from odoo import models, fields

class MyModel(models.Model):
    _name = 'my.model'

    name = fields.Char(required=True)
    description = fields.Text()
    active = fields.Boolean(default=True)
    count = fields.Integer()
    price = fields.Float(digits='Product Price')
```

### Default Values

```python
# Value
name = fields.Char(default="A value")

# Function
def _default_name(self):
    return self.get_value()

name = fields.Char(default=lambda self: self._default_name())
```

### Field Types

| Type              | Class                        | Description                 |
| ----------------- | ---------------------------- | --------------------------- |
| **Basic**         |                              |                             |
| Boolean           | `fields.Boolean()`           | True/False                  |
| Char              | `fields.Char()`              | Single-line string          |
| Float             | `fields.Float()`             | Floating-point number       |
| Integer           | `fields.Integer()`           | Integer                     |
| **Advanced**      |                              |                             |
| Binary            | `fields.Binary()`            | File; value is a `BinaryValue` |
| Html              | `fields.Html()`              | HTML content                |
| Image             | `fields.Image()`             | Image (resizing Binary)     |
| Monetary          | `fields.Monetary()`          | Monetary amount             |
| Selection         | `fields.Selection()`         | Selection from list         |
| Text              | `fields.Text()`              | Long text                   |
| **Date**          |                              |                             |
| Date              | `fields.Date()`              | Date (no time)              |
| Datetime          | `fields.Datetime()`          | Date and time               |
| **Relational**    |                              |                             |
| Many2one          | `fields.Many2one()`          | Many-to-one                 |
| One2many          | `fields.One2many()`          | One-to-many                 |
| Many2many         | `fields.Many2many()`         | Many-to-many                |
| **Pseudo**        |                              |                             |
| Reference         | `fields.Reference()`         | Reference to any model      |
| Many2oneReference | `fields.Many2oneReference()` | Many2one with dynamic model |

### Computed Fields

```python
from odoo import api

total = fields.Float(compute='_compute_total', store=True)

@api.depends('value', 'tax')
def _compute_total(self):
    for record in self:
        record.total = record.value + record.value * record.tax
```

### Related Fields

```python
nickname = fields.Char(related='partner_id.name', store=True)
```

### Changed in 20 (fields)

`group_operator=` is ignored with a warning (use `aggregator=`); `Char(size=)` no longer truncates;
a Char `name` is copied with a `" (copy)"` suffix; Binary values are `BinaryValue` and writing
`bytes` raises `TypeError`; new parameters `compute_sql=`, `init_storage=` and callable `copy=`.
See the field guide.

### Automatic Fields

| Field          | Type     | Description           |
| -------------- | -------- | --------------------- |
| `id`           | int      | Identifier            |
| `display_name` | char     | Display name          |
| `create_date`  | datetime | Creation timestamp    |
| `create_uid`   | Many2one | Creator               |
| `write_date`   | datetime | Last update timestamp |
| `write_uid`    | Many2one | Last modifier         |

### Reserved Field Names

| Name          | Type      | Purpose                   |
| ------------- | --------- | ------------------------- |
| `name`        | Char      | Default `rec_name`        |
| `active`      | Boolean   | Toggles global visibility |
| `state`       | Selection | Lifecycle stages          |
| `parent_id`   | Many2one  | Tree structure parent     |
| `parent_path` | Char      | Tree structure path       |
| `company_id`  | Many2one  | Multi-company field       |

---

## SQL Constraints

> **Since Odoo 19**: `_sql_constraints` is **no longer supported** (ignored with a warning). Use `models.Constraint` instead.

### models.Constraint (Odoo 20)

SQL constraints are now defined as model attributes using `models.Constraint`:

```python
from odoo import models, fields

class MyModel(models.Model):
    _name = 'my.model'
    _description = 'My Model'

    name = fields.Char(required=True)
    code = fields.Char()
    quantity = fields.Integer()

    # UNIQUE constraint
    _unique_name = models.Constraint(
        'UNIQUE(name)',
        'Name must be unique!',
    )

    # UNIQUE on multiple fields
    _unique_name_code = models.Constraint(
        'UNIQUE(name, code)',
        'The combination of name and code must be unique!',
    )

    # CHECK constraint
    _check_quantity = models.Constraint(
        'CHECK(quantity > 0)',
        'Quantity must be positive!',
    )
```

### Constraint Naming

The attribute name must start with `_`; the SQL name is `<table>_<attribute name without the leading _>`
(`_unique_name` on `my_model` → `my_model_unique_name`). There is no separate name argument, and
`_sql_constraints` is ignored in 20 (a warning is logged). For a unique index with a message, use
`models.UniqueIndex('(name)', 'Name must be unique!')`. Do not end an attribute name with
`_not_null`: PostgreSQL 18 uses that suffix for column NOT NULL constraints, so it warns.

### Migration from `_sql_constraints`

```python
# ❌ OLD (Odoo 18 and earlier) — NO LONGER WORKS in Odoo 20
class MyModel(models.Model):
    _name = 'my.model'
    _sql_constraints = [
        ('name_uniq', 'UNIQUE(name)', 'Name must be unique!'),
        ('check_qty', 'CHECK(quantity > 0)', 'Quantity must be positive!'),
    ]

# ✅ NEW (Odoo 20)
class MyModel(models.Model):
    _name = 'my.model'

    _name_uniq = models.Constraint(
        'UNIQUE(name)',
        'Name must be unique!',
    )

    _check_qty = models.Constraint(
        'CHECK(quantity > 0)',
        'Quantity must be positive!',
    )
```

### Overriding Constraints in Inherited Models

Constraints can be overridden or removed in inherited models:

```python
class ExtendedModel(models.Model):
    _inherit = 'my.model'

    # Override constraint with different check
    _check_qty = models.Constraint(
        'CHECK(quantity >= 0)',
        'Quantity cannot be negative!',
    )
```

---

## Database Indexes

### Field-Level Index

```python
name = fields.Char(index=True)  # Simple btree index
```

### Declarative Index (Odoo 20)

For composite or custom indexes, use `models.Index`:

```python
class MyModel(models.Model):
    _name = 'my.model'

    name = fields.Char()
    code = fields.Char()
    date = fields.Date()

    # Composite index on multiple fields
    _name_code_idx = models.Index('(name, code)')

    # Index with specific method
    _date_idx = models.Index('(date DESC)')
```

> **Warning**: Don't over-index — indexes consume space and impact INSERT/UPDATE/DELETE performance.

---

## Recordsets

### Active Record Interface

```python
# Read field
record.name
record.company_id.name

# Write field
record.name = "Bob"

# Dynamic field access
field = "name"
record[field]
```

### Iteration

```python
def do_operation(self):
    for record in self:
        # record is a single record
        print(record.name)
```

### Combining recordsets

Prefer `|` / `&` / `-` for a few recordsets. To build one from many, start from an empty
recordset and pass a single iterable:

```python
merged = self.browse().union(order.line_ids for order in orders)
# or: self.browse().concat(...) to keep duplicates and order
```

> **Changed in 20**: `rs.union(a, b)`, `rs.concat(a, b)` (several positional arguments) and calling
> them on a non-empty recordset log a `UserWarning`.

### Record Cache and Prefetching

Odoo maintains a cache and prefetches records/fields following heuristics.

```python
# Without prefetching: 2000 queries
for partner in partners:
    print(partner.name)
    print(partner.lang)

# With prefetching: 1 query
for partner in partners:
    print(partner.name)
    print(partner.lang)
```

---

## CRUD Operations

### Create

```python
# Single record
record = self.env['model.name'].create({'field': 'value'})

# Multiple records (batch)
records = self.env['model.name'].create([
    {'field': 'value1'},
    {'field': 'value2'},
])
```

### Read

```python
# Browse
record = self.env['model.name'].browse(record_id)
records = self.env['model.name'].browse([id1, id2, id3])

# Read
data = records.read(['field1', 'field2'])
```

### Write

```python
# Single record
record.write({'field': 'value'})

# Multiple records
records.write({'field': 'value'})
```

### Unlink (Delete)

```python
# Single record
record.unlink()

# Multiple records
records.unlink()
```

---

## Search Domains

A search domain is a first-order logical predicate for filtering.

### Domain Condition

```python
# Simple condition
domain = [('name', '=', 'ABC')]

# Multiple conditions
domain = [('name', '=', 'ABC'), ('phone', 'like', '7620')]
```

### Operators

| Operator                             | Description        |
| ------------------------------------ | ------------------ |
| `=`                                  | equals             |
| `!=`                                 | not equals         |
| `>`, `>=`, `<`, `<=`                 | comparison         |
| `=?`                                 | unset or equals    |
| `=like`, `like`, `ilike`, `=ilike` (and `not ...`) | pattern matching   |
| `in`, `not in`                       | in list            |
| `child_of`, `parent_of`              | tree traversal     |
| `any`, `any!`, `not any`, `not any!` | relation traversal |
| `access`                             | `('partner_id', 'access', 'read')`: the record is readable/writable/creatable/unlinkable by the user (many2one or `id` only) |

> **Changed in 20**: operators are no longer normalised. `'<>'`, `'=='` and upper-case operators
> (`'ILIKE'`, `'IN'`) raise `ValueError` (invalid operator): write `'!='`, `'='`, lower case. A
> boolean field compared to a non-boolean value warns, and an aware datetime in a domain warns
> (use naive UTC datetimes).

### Logical Operators

```python
# AND (implicit)
domain = [('name', '=', 'ABC'), ('state', '=', 'draft')]

# OR
domain = '|', [('name', '=', 'ABC')], [('name', '=', 'XYZ')]

# NOT
domain = '!', [('state', '=', 'draft')]
```

### Domain Class

```python
from odoo.fields import Domain

# Create domain
d1 = Domain('name', '=', 'abc')
d2 = Domain('phone', 'like', '7620')

# Combine
d3 = d1 & d2  # AND
d4 = d1 | d2  # OR
d5 = ~d1      # NOT

# Parse from list
domain = Domain([('name', '=', 'abc'), ('phone', 'like', '7620')])

# Serialize to list
domain_list = list(domain)

# Combine many (the former expression.AND / expression.OR)
Domain.AND([d1, d2, d3])
Domain.OR([d1, d2, d3])
```

> **Changed in 20**: `odoo.osv` is removed, never import `expression`. `Domain` objects are
> not hashable (no dict keys or set members): key a cache on `tuple(map(repr, domain))` or the
> list form. Passing raw `SQL` as a condition value raises `TypeError`; use a custom domain:
>
> ```python
> custom = Domain.custom(to_sql=lambda table: SQL("%s > %s", table.amount, table.limit))
> ```
>
> A domain on an attachment-backed Binary field only supports `in` / `not in` with `[False]`.

### Search Methods

```python
# Search
records = self.env['model'].search(domain)

# Search with limit
records = self.env['model'].search(domain, limit=10)

# Search with offset
records = self.env['model'].search(domain, offset=20)

# Search with order
records = self.env['model'].search(domain, order='name ASC')

# Search count
count = self.env['model'].search_count(domain)

# Search and read
records = self.env['model'].search_read(domain, ['field1', 'field2'])

# Search fetch: search and load only these fields into the cache in one query
records = self.env['model'].search_fetch(domain, ['field1', 'field2'])

# Name search
records = self.env['model'].name_search('keyword', operator='ilike')
```

Use `search_fetch` when you read only a few fields of many records (fewer columns than a
plain `search` followed by prefetching). Use `search_read` for dicts.

### Grouping: read_group and _read_group

```python
# Backend code: tuples, groupby values are records, 'recordset' aggregates are recordsets
rows = self.env['sale.order']._read_group(
    [('state', '=', 'sale')],
    groupby=['partner_id'],
    aggregates=['amount_total:sum', '__count'],
)
for partner, total, count in rows:
    ...
```

> **Changed in 20**: the 19 `read_group(domain, fields, groupby, lazy=...)` returning dicts is
> gone (old-style calls fail with `TypeError`). `read_group(domain, groupby, aggregates, having,
> offset, limit, order)` now exists with the same signature as `_read_group`, but returns plain
> tuples with ids instead of records (RPC-safe); it is `@typing.final`. Dicts with `__domain` /
> `__count` come from `formatted_read_group()` in the `web` addon. Passing neither `groupby` nor
> `aggregates` raises `ValueError`. In Python code keep using `_read_group`.

---

## Environment

The environment holds:

- Database cursor (`cr`)
- Current user (`user`, `uid`)
- Context (`context`)
- Record cache

### Accessing Environment

```python
# From recordset
env = record.env

# Create new recordset in another model
model = env['another.model']

# Access properties
env.uid         # Current user id
env.user        # Current user recordset
env.company     # Current company
env.companies   # Allowed companies
env.lang        # Current language
env.tz          # zoneinfo.ZoneInfo of the context/user timezone
env.website     # Website selected by context['website_id'] (website addon)
env.su          # True in superuser mode
env.ref('module.xmlid', raise_if_not_found=False)

env.is_admin()      # group "Access Rights", or superuser mode
env.is_system()     # group "Settings", or superuser mode
env.is_superuser()  # superuser mode only
```

`is_admin()` and `is_system()` are true for anyone after `sudo()`: check the real user before
switching, or test `env.user.has_group(...)`.

> **Changed in 20**: `env.tz` is a `ZoneInfo` (no `.localize()`). `env.cache` and `env.clear()` are
> deprecated: use `env.transaction.clear()` and the field/recordset invalidation methods
> (`invalidate_recordset`, `invalidate_model`, `env.invalidate_all()`). Note
> `with_company(company)` puts that company first in `env.companies`.

### Altering Environment

Each of these returns a **new** recordset bound to the modified environment; the
original recordset is unchanged. Always use the return value (assign it or chain
the next call on it).

```python
# Change context
records_fr = records.with_context(lang='fr_FR')

# Change user
records_as_user = records.with_user(user_id)

# Change company
records_for_company = records.with_company(company_id)

# Change environment completely
records_new_env = records.with_env(new_env)

# Sudo (superuser mode)
records_sudo = records.sudo()
```

---

## SQL Execution

### Raw SQL

```python
# Execute query
self.env.cr.execute("SELECT id FROM table WHERE field = %s", (value,))

# Fetch results
results = self.env.cr.fetchall()
row = self.env.cr.fetchone()
```

### SQL Class (Recommended)

```python
from odoo.tools import SQL

# Build query
query = SQL("SELECT id FROM table WHERE field = %s", value)

# Execute
self.env.cr.execute(query)

# Execute and read rows (flushes the fields the query depends on)
rows = self.env.execute_query(SQL("SELECT id FROM res_partner WHERE active = %s", True))
dicts = self.env.execute_query_dict(query)

# Identifiers and lists
SQL("SELECT %s FROM %s", SQL.identifier('name'), SQL.identifier('res_partner'))
```

> **Changed in 20**: `SQL.code`, `SQL.params` and tuple-unpacking of an `SQL` are removed. To display
> a query use `repr(query)` or `self.env.cr.mogrify(query)`. In `create_column` / `convert_column`
> helpers a plain `str` column type is now an identifier: pass `SQL('numeric(16,2)')`. Import
> `Query` from `odoo.models` (`from odoo.models import Query, TableSQL`), never `odoo.tools`.

### SQL View Models

`_table_query` is gone. Override the `_table_sql` property; a model that still sets
`_table_query` is created as a real table.

```python
class MyReport(models.Model):
    _name = 'my.report'
    _description = 'My Report'
    _auto = False

    partner_id = fields.Many2one('res.partner', readonly=True)
    total = fields.Float(readonly=True)

    @property
    def _table_sql(self) -> SQL:
        return SQL("""(
            SELECT MIN(id) AS id, partner_id, SUM(amount_total) AS total
              FROM sale_order GROUP BY partner_id
        )""")
```

### Flush and Invalidate

Before SQL queries, flush pending data:

```python
# Flush all records of a model
self.env['model'].flush_model(['field1', 'field2'])

# Flush specific recordset
records.flush_recordset(['field1', 'field2'])
```

After SQL modifications, invalidate cache:

```python
# Invalidate all records of a model
self.env['model'].invalidate_model(['field1', 'field2'])

# Invalidate specific recordset
records.invalidate_recordset(['field1', 'field2'])

# Notify field modification
records.modified(['field1', 'field2'])
```

`env.flush_query` no longer exists; `execute_query` flushes what the query reads by itself.

---

## Caching

`ormcache` is an LRU cache for methods. Never return a recordset from a cached method.

```python
from odoo import api, models

class MyConfig(models.Model):
    _name = 'my.config'
    _description = 'My Config'
    _clear_cache_name = 'default'            # cleared on create/write/unlink
    _clear_cache_on_fields = ('code', 'value')  # None means any field

    @api.model
    @api.ormcache('code')
    def _get_value(self, code):
        return self.search([('code', '=', code)], limit=1).value
```

- Without `_clear_cache_name`, invalidate by hand with `self.env.transaction.invalidate_ormcache()`
  (it signals all workers at commit: use sparingly). `registry.clear_cache()` no longer exists.
- For a small, rarely written table whose fields are read often, inherit `models.CachedModel` and
  set `_cached_data_fields` (and optionally `_cached_data_domain`); the listed fields must not
  depend on other models or the context. Translated fields are allowed since December 2026 (the
  entry holds every language); older 20.0 checkouts forbid them. `get_all()` returns the cached
  records without applying access rows or `active_test`: only call it when every user may see them
  all. `res.currency`, `res.company`, `res.lang`, `res.country`, `website` and `uom.uom` use it, so
  writing one of their cached fields clears a cache shared by all workers.
- Config parameters: `self.env['ir.config_parameter'].sudo().get_str('key')`, also `get_int`,
  `get_float`, `get_bool`; setters `set_str` ... `set_bool`. `get_param` / `set_param` are gone.

---

## Sequences

Number documents with `ir.sequence`, never with `search([], order='id desc', limit=1)` + 1.

```xml
<odoo noupdate="1">
    <record id="seq_my_order" model="ir.sequence">
        <field name="name">My Order</field>
        <field name="code">my.order</field>
        <field name="prefix">MO/%(range_year)s/</field>
        <field name="padding">5</field>
        <field name="use_date_range" eval="True"/>
        <field name="company_id" eval="False"/>
    </record>
</odoo>
```

```python
name = fields.Char(default=lambda self: self.env._("New"), copy=False, readonly=True)

@api.model_create_multi
def create(self, vals_list):
    for vals in vals_list:
        if vals.get('name', self.env._("New")) == self.env._("New"):
            vals['name'] = self.env['ir.sequence'].with_company(
                vals.get('company_id')
            ).next_by_code('my.order', sequence_date=vals.get('date')) or self.env._("New")
    return super().create(vals_list)
```

- `next_by_code` picks the sequence of `env.company` first, then the one without a company, and
  returns `False` when there is none (only a debug log): keep the `or` fallback.
- `implementation='standard'` (default) uses a PostgreSQL sequence: fast, but a rolled back
  transaction leaves a gap. `'no_gap'` locks the row with `NOWAIT`, so concurrent transactions fail
  and retry: only when the law requires it.
- Prefix and suffix placeholders: `%(year)s`, `%(y)s`, `%(month)s`, `%(day)s`, `%(doy)s`, `%(woy)s`,
  `%(h24)s`, `%(min)s`, `%(sec)s`, `%(isoyear)s`, `%(isoweek)s`..., each also as `range_...` (start of
  the date range) and `current_...` (now).
- `noupdate="1"` matters: without it an upgrade resets the sequence settings.

---

## Inheritance

### Classical Inheritance

Create new model from existing one:

```python
class Inheritance1(models.Model):
    _name = 'inheritance.1'
    _description = 'Inheritance One'

    name = fields.Char()

class Inheritance2(models.Model):
    _name = 'inheritance.2'
    _inherit = ['inheritance.1']
    _description = 'Inheritance Two'

    # Inherits name field from inheritance.1
    # Adds new fields/methods
```

### Extension

Extend existing model in-place:

```python
class Extension0(models.Model):
    _name = 'extension.0'
    _description = 'Extension zero'

    name = fields.Char(default="A")

class Extension0(models.Model):
    _inherit = 'extension.0'

    description = fields.Char(default="Extended")
```

### Delegation

Delegate fields to child records:

```python
class Screen(models.Model):
    _name = 'delegation.screen'

    size = fields.Float(string='Screen Size')

class Laptop(models.Model):
    _name = 'delegation.laptop'

    _inherits = {
        'delegation.screen': 'screen_id',
    }

    name = fields.Char(string='Name')
    screen_id = fields.Many2one('delegation.screen', required=True, ondelete="cascade")

# Can access size directly on laptop
laptop.size
```

---

## References

- Source: [Odoo 20 documentation: `orm.rst`](https://github.com/odoo/documentation/blob/20.0/content/developer/reference/backend/orm.rst)
