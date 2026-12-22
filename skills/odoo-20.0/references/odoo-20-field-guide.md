# Odoo 20 Field Guide

## Coding Conventions

- Keep fields and their default, compute, inverse, and search helpers together.
- Declare related fields near their source field and use explicit labels only
  when the generated label is not suitable; keep help text user-facing.
- Use `aggregator=` for list/graph aggregation in Odoo 20 (`group_operator=` is
  ignored with a warning) and avoid storing a computed field unless it is searched,
  grouped, or needed for performance.

Guide for defining fields in Odoo 20: field types, parameters, computed fields, and relational fields.

## Table of Contents
- [Field Types](#field-types)
- [Basic Fields](#basic-fields)
- [Advanced Fields](#advanced-fields)
- [Date Fields](#date-fields)
- [Relational Fields](#relational-fields)
- [Computed Fields](#computed-fields)
- [Related Fields](#related-fields)
- [Field Parameters](#field-parameters)

---

## Field Types

### Type Summary

| Category | Types |
|----------|-------|
| **Basic** | Boolean, Char, Float, Integer |
| **Advanced** | Binary, Html, Image, Monetary, Selection, Text |
| **Date** | Date, Datetime |
| **Relational** | Many2one, One2many, Many2many |
| **Pseudo** | Reference, Many2oneReference |

---

## Basic Fields

### Boolean

True/False value.

```python
active = fields.Boolean(string="Active", default=True)
is_company = fields.Boolean("Is Company")
```

### Char

Single-line string. `size=` builds a `varchar(n)` column.

```python
name = fields.Char(string="Name", required=True)
code = fields.Char("Code", size=10)
```

> **Changed in 20**: values are no longer truncated to `size`; an oversized write fails in
> the database. A Char named `name` (or `x_name`) is copied with a `" (copy)"` suffix by
> `copy()`: do not add the suffix again in a `copy_data()` override.

### Float

Floating-point number.

```python
price = fields.Float(string="Price")
weight = fields.Float(digits="Stock Weight")
```

#### Digits

```python
# Using named precision
price = fields.Float(digits="Product Price")

# Custom precision (12 digits, 2 decimal)
amount = fields.Float(digits=(12, 2))
```

### Integer

Whole number.

```python
count = fields.Integer(string="Count")
priority = fields.Integer(default=10)
```

---

## Advanced Fields

### Binary

Binary data (files). Stored as `ir.attachment` by default (`attachment=True`).

```python
file = fields.Binary(string="File")
attachment = fields.Binary("Attachment")
```

The value read from a record is a `BinaryValue` (falsy when empty), not base64:

```python
value = record.file
value.content      # bytes
value.filename     # str, '' when unknown
value.mimetype, value.size, value.checksum
value.to_base64()  # base64 str, for RPC or templates

record.file = base64_str                          # str: decoded as base64
record.file = BinaryBytes(raw_bytes, filename='a.pdf')   # from odoo.tools
record.file = {'content': base64_str, 'filename': 'a.pdf'}
```

> **Changed in 20**: writing `bytes` raises `TypeError` (so `base64.b64encode(data)` fails
> unless you call `.decode()`); use `BinaryBytes(raw)`. The `bin_size` context is gone and
> `ir.attachment.datas` no longer exists (use `raw` or `db_datas`). On an attachment-backed
> Binary, domains, `order` and `groupby` accept `'field.size'` / `'field.filename'`; a domain
> on the field itself only supports `in` / `not in` with `[False]` and raises `ValueError`
> otherwise.

### Html

HTML content (rich text).

```python
description = fields.Html(string="Description")
notes = fields.Html("Notes", sanitize=False)
```

The value is a `Markup`, sanitized on write. Options (`odoo/orm/fields_textual.py`):

| Parameter | Default | Effect |
|-----------|---------|--------|
| `sanitize` | `True` | `False` stores the raw value: only for content no user can write. `'email_outgoing'` keeps what Outlook needs (tags, attributes, conditional comments) |
| `sanitize_overridable` | `False` | Members of `base.group_sanitize_override` skip sanitizing; other users then cannot edit a value that sanitizing would change |
| `sanitize_tags`, `sanitize_attributes`, `sanitize_form` | `True` | Keep only the allowed tags / attributes, drop forms |
| `sanitize_style` | `False` | Clean the `style` attributes |
| `strip_style`, `strip_classes` | `False` | Remove every `style` / `class` attribute |

### Image

Binary for images (same `BinaryValue` rules); resizes on write. The model must keep
`_log_access = True`.

```python
image = fields.Image(string="Image")
logo = fields.Image("Logo", max_width=1024, max_height=1024)
```

### Monetary

Monetary amount with currency.

```python
amount = fields.Monetary(string="Amount", currency_field="currency_id")
```

**Requires** a currency field (default: `currency_id`).

### Selection

Selection from predefined list.

```python
state = fields.Selection([
    ('draft', 'Draft'),
    ('confirmed', 'Confirmed'),
    ('done', 'Done'),
], string="State", default='draft')

# Computed list: a method name or a callable
kind = fields.Selection(selection='_selection_kind')

@api.model
def _selection_kind(self):
    return [('a', self.env._('A')), ('b', self.env._('B'))]
```

**Extending a selection** from another module: use `selection_add`, never a new `selection=`
(it replaces the list and logs a warning). A one-element tuple marks where to insert.

```python
state = fields.Selection(
    selection_add=[('approved', 'Approved'), ('done',)],   # inserted before 'done'
    ondelete={'approved': 'set default'},                  # when this module is uninstalled
)
```

`ondelete` maps each added key to `'set null'` (default), `'set default'`, `'set <key>'`,
`'cascade'` or a callable taking the records. A `required` field refuses `'set null'`, so
extending one without `ondelete` fails when the registry loads.

**Sorting.** `order` and `groupby` follow the declaration order of the keys, through an
`array_position(...)` expression that no index can serve. `order_by_key=True` sorts on the
stored key instead, so an index works again: use it on large tables with keys that already
sort well (`'0'`, `'1'`, `'2'`), as `crm.lead.priority` does. Added to 20.0 in December 2026;
older 20.0 checkouts warn about an unknown parameter.

### Properties

Per-record custom fields defined on a container record. Reading a selection property now
returns its **key** (19 returned the label); pass context `property_selection_get_label=True`
to get the label.

### Company-dependent fields

`company_dependent=True` gives one value per company, stored in a `jsonb` column on the
model's own table:

```python
property_account_id = fields.Many2one('account.account', company_dependent=True, check_company=True)

partner.with_company(company).property_account_id   # value of that company
```

- Allowed types: `char`, `text`, `html`, `integer`, `float`, `boolean`, `date`, `datetime`,
  `selection`, `many2one`. It cannot be `required` or `translate`, and is not copied by default.
- Reading depends on `env.company`: use `with_company()` in crons, controllers and multi-company code.
- A company without a value falls back to `ir.default`; set that fallback with
  `self.env['ir.default'].set('res.partner', 'property_account_id', account.id, company_id=company.id)`.
- In raw SQL the column is a JSON object keyed by company id, not a scalar.

### Text

Long text (unlimited).

```python
description = fields.Text(string="Description")
notes = fields.Text("Notes")
```

---

## Date Fields

### Date

Date without time.

```python
date = fields.Date(string="Date")
deadline = fields.Date(default=fields.Date.context_today)
```

#### Date Methods

```python
from odoo.fields import Date

# Today
today = Date.context_today(self)

# Add/subtract
next_week = Date.add(Date.today(), weeks=1)
last_month = Date.subtract(Date.today(), months=1)

# Start/end of period
start_of_month = Date.start_of(Date.today(), 'month')
end_of_month = Date.end_of(Date.today(), 'month')

# To string
date_str = Date.to_string(Date.today())

# From string
date_obj = Date.to_date('2023-01-01')
```

### Datetime

Date and time.

```python
datetime = fields.Datetime(string="DateTime")
create_date = fields.Datetime(default=fields.Datetime.now)
```

#### Datetime Methods

```python
from odoo.fields import Datetime

# Now
now = Datetime.now()

# Context timestamp (user timezone), a zoneinfo-aware datetime
timestamp = Datetime.context_timestamp(self, Datetime.now())

# Add/subtract
next_hour = Datetime.add(Datetime.now(), hours=1)

# Start/end of period
start_of_day = Datetime.start_of(Datetime.now(), 'day')
end_of_day = Datetime.end_of(Datetime.now(), 'day')

# Convert
date_obj = Datetime.to_datetime('2023-01-01 12:00:00')
date_str = Datetime.to_string(Datetime.now())
```

#### Timezone

Datetime fields are stored as naive UTC. Conversion is client-side.

> **Changed in 20**: `env.tz` and `context_timestamp()` return `zoneinfo.ZoneInfo` objects
> (`pytz` is no longer a requirement). There is no `.localize()`: use
> `dt.replace(tzinfo=tz)` for a naive local time and `dt.astimezone(tz)` to convert. Keep
> datetimes naive in domains; aware ones trigger a warning.

---

## Relational Fields

### Many2one

Many-to-one relation (foreign key).

```python
partner_id = fields.Many2one('res.partner', string="Partner")
user_id = fields.Many2one('res.users', 'User', default=lambda self: self.env.user)
```

#### Parameters

| Parameter | Description |
|-----------|-------------|
| `comodel_name` | Related model name |
| `string` | Field label |
| `required` | Whether required |
| `ondelete` | What to do when related record is deleted (`cascade`, `set null`, `restrict`) |
| `domain` | Domain filter |
| `context` | Context for operations |
| `default` | Default value |
| `index` | Add database index |
| `check_company` | Restrict to records of a compatible company; enforced on create/write when the model sets `_check_company_auto = True` |
| `bypass_search_access` | Searching through the field skips the access domain of the related model (`auto_join` in 18) |

Without `ondelete`, a required Many2one is `restrict` and an optional one `set null` (a
required one from a `TransientModel` to a regular model is `cascade`). `required=True` with
`ondelete='set null'` raises at load. `delegate=True` is only valid together with `_inherits`.

```python
partner_id = fields.Many2one(
    'res.partner',
    string="Customer",
    required=True,
    ondelete='cascade',
    domain=[('is_company', '=', True)],
    default=lambda self: self.env.user.partner_id,
)
```

### One2many

One-to-many relation (inverse of Many2one).

```python
line_ids = fields.One2many('sale.order.line', 'order_id', string="Order Lines")
```

#### Parameters

| Parameter | Description |
|-----------|-------------|
| `comodel_name` | Related model name |
| `inverse_name` | Inverse Many2one field |
| `string` | Field label |

```python
order_id = fields.Many2one('sale.order', 'Order')
line_ids = fields.One2many(
    'sale.order.line',
    'order_id',
    string="Order Lines",
)
```

### Many2many

Many-to-many relation.

```python
tag_ids = fields.Many2many('crm.tag', string="Tags")
category_ids = fields.Many2many('product.category', 'product_category_rel', 'product_id', 'category_id')
```

#### Parameters

| Parameter | Description |
|-----------|-------------|
| `comodel_name` | Related model name |
| `relation` | Relation table name (auto if not specified) |
| `column1` | Column for this model |
| `column2` | Column for related model |
| `string` | Field label |

```python
# Simple (auto relation table)
tag_ids = fields.Many2many('crm.tag', string="Tags")

# Custom relation table
product_ids = fields.Many2many(
    'product.product',
    'my_rel',
    'my_id',
    'product_id',
    string="Products",
)
```

### Commands

Use `Command` class for One2many/Many2many operations:

```python
from odoo.fields import Command

# Create
{
    'line_ids': [
        Command.create({'product_id': 1, 'qty': 10}),
        Command.create({'product_id': 2, 'qty': 5}),
    ]
}

# Update
{
    'line_ids': [
        Command.update(line_id, {'qty': 20}),
    ]
}

# Delete
{
    'line_ids': [
        Command.delete(line_id),
    ]
}

# Clear all
{
    'line_ids': [Command.clear()]
}

# Set (replace all)
{
    'line_ids': [
        Command.set([id1, id2, id3])
    ]
}

# Link (add without deleting existing)
{
    'tag_ids': [
        Command.link(tag_id),
    ]
}

# Unlink
{
    'tag_ids': [
        Command.unlink(tag_id),
    ]
}
```

---

## Computed Fields

Fields computed from other fields.

### Basic Compute

```python
total = fields.Float(compute='_compute_total')

@api.depends('price', 'qty')
def _compute_total(self):
    for record in self:
        record.total = record.price * record.qty
```

### Compute in SQL (`compute_sql`)

New in 20: `compute_sql` gives a computed field a SQL expression, so it is searchable,
sortable and groupable without `store=True`. It needs `compute=` and an explicit
`compute_sudo=` (both missing cases only warn). It takes a method name or a callable
`(self, table) -> SQL`; `table.<field>` yields the column SQL.

```python
is_big = fields.Boolean(
    compute='_compute_is_big', compute_sql='_compute_sql_is_big', compute_sudo=False,
)

@api.depends('amount')
def _compute_is_big(self):
    for record in self:
        record.is_big = record.amount > 1000

def _compute_sql_is_big(self, table):  # SQL is odoo.tools.SQL
    return SQL("%s > %s", table.amount, 1000)
```

A non-stored `related` field gets such an expression automatically. Do not declare both
`related=` and `compute=` (warning), and a stored field must not depend on the context.

### Store and Search

```python
is_late = fields.Boolean(compute='_compute_is_late', search='_search_is_late')

def _search_is_late(self, operator, value):
    if operator != 'in':          # '=' arrives as 'in'; booleans always as in/not in [True]
        return NotImplemented     # the ORM retries with the opposite operator
    return Domain('date_deadline', '<', fields.Date.today()) & Domain('state', '!=', 'done')
```

### Compute options

| Parameter | Effect |
|-----------|--------|
| `store=True` + `readonly=False` | Editable default: recomputed when a dependency changes, kept when the user sets it. The compute must assign every record |
| `precompute=True` | Compute before the `INSERT` instead of an `UPDATE` after it. Stored fields only; skipped when the value or a default is given; not worth it when records are created one by one |
| `compute_sudo` | Run as superuser: default `True` for stored, `False` for non-stored fields |
| `recursive=True` | Required when the field depends on itself on other records (`parent_id.complete_name`) |

Fields computed by the same method must agree on `store`, `compute_sudo` and `precompute`;
a mismatch logs a warning. Split the method when they differ.

### Inverse

Allow setting computed field:

```python
full_name = fields.Char(
    compute='_compute_full_name',
    inverse='_inverse_full_name',
)

@api.depends('first_name', 'last_name')
def _compute_full_name(self):
    for record in self:
        record.full_name = f"{record.first_name} {record.last_name}"

def _inverse_full_name(self):
    for record in self:
        parts = record.full_name.split(' ', 1)
        record.first_name = parts[0]
        record.last_name = parts[1] if len(parts) > 1 else ''
```

---

## Related Fields

Shortcut for computed fields that follow a relation.

```python
partner_name = fields.Char(related='partner_id.name', string="Partner Name")
partner_email = fields.Char(related='partner_id.email', readonly=True)
```

### Store Related

```python
partner_name = fields.Char(
    related='partner_id.name',
    string="Partner Name",
    store=True,
)
```

### Dependencies

```python
# Only recompute when partner_id changes
partner_name = fields.Char(
    related='partner_id.name',
    store=True,
    depends=['partner_id'],
)
```

---

## Field Parameters

### Common Parameters

| Parameter | Description |
|-----------|-------------|
| `string` | Field label |
| `required` | Whether required (create/write) |
| `readonly` | Whether read-only |
| `index` | `True` / `'btree'`, `'btree_not_null'` (column mostly empty), `'trigram'` (`ilike` search) |
| `default` | Default value or callable |
| `help` | Tooltip text |
| `company_dependent` | One value per company (see above) |
| `precompute`, `compute_sudo`, `recursive` | See [Compute options](#compute-options) |
| `group_expand` | Method `(self, values, domain)` returning the groups to show even when empty (kanban columns); `True` on a Selection shows every key |
| `falsy_value_label` | Label of the "empty" group in the web client |
| `exportable` | `False` hides the field from exports; `default_export_compatible=True` adds it to the import-compatible export |
| `user_writeable` | On `res.users` fields only: users may write it on their own record (replaces `SELF_WRITEABLE_FIELDS`) |
| `groups` | Comma-separated group IDs |
| `copy` | Copy on duplicate (default: True). Can be a callable `(record) -> value`, e.g. `copy=mark_as_copy('name')` from `odoo.tools.translate` |
| `init_storage` | Method name or callable that fills NULL values of a newly created column (replaces overriding `_init_column`); a truthy return makes the ORM recompute the field |
| `compute_sql` | SQL expression of a computed field (see above) |
| `aggregator` | Aggregate used by `_read_group` / list footers (`sum`, `avg`, ...); `group_operator` is ignored |
| `tracking` | Track changes in chatter (`mail.thread` models) |

### Examples

```python
name = fields.Char(
    string="Name",
    required=True,
    index=True,
    default='Untitled',
    help="Enter the name",
    copy=True,
    tracking=True,
)
```

---

## Reserved Field Names

| Name | Purpose |
|------|---------|
| `id` | Record identifier |
| `display_name` | Display name |
| `create_date`, `create_uid`, `write_date`, `write_uid` | Access log fields |
| `name` | Default `rec_name` |
| `active` | Global visibility toggle |
| `state` | Lifecycle stages |
| `parent_id` | Tree structure parent |
| `parent_path` | Tree structure path |
| `company_id` | Multi-company field |

---

## References

- Source: [Odoo 20 documentation: `orm.rst`](https://github.com/odoo/documentation/blob/20.0/content/developer/reference/backend/orm.rst)
