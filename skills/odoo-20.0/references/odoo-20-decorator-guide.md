# Odoo 20 Decorator Guide

## Coding Conventions

- Keep field declarations and their default, compute, inverse, search, and
  constraint helpers together; name helpers after the field and operation.
- Use `@api.model_create_multi` for `create()` overrides, declare complete
  dotted dependencies for computed fields, and keep constraints batch-safe.
- Use `@api.ondelete(at_uninstall=False)` for deletion validation; do not use
  onchange methods to perform persistence or business-side effects.

Guide for using `@api` decorators in Odoo 20: computed fields, validation, onchange, and more.

## Table of Contents

- [Method Decorators](#method-decorators)
- [@api.depends](#apidepends)
- [@api.constrains](#apiconstrains)
- [@api.ondelete](#apiondelete)
- [@api.onchange](#apionchange)
- [@api.model](#apimodel)
- [@api.model_create_multi](#apimodel_create_multi)
- [@api.autovacuum](#apiautovacuum)
- [@api.readonly](#apireadonly)
- [@api.private](#apiprivate)
- [@api.returns](#apireturns)

---

## Method Decorators

Decorators in Odoo 20 are in `odoo.api` module:

```python
from odoo import api, models

class MyModel(models.Model):
    _name = 'my.model'

    @api.depends('field')
    def _compute_method(self):
        pass
```

---

## @api.depends

For computed fields. Specifies dependencies that trigger recomputation.

### Basic Usage

```python
total = fields.Float(compute='_compute_total', store=True)

@api.depends('value', 'tax')
def _compute_total(self):
    for record in self:
        record.total = record.value + record.value * record.tax
```

### Dotted Paths

Can use dotted paths for relational fields:

```python
@api.depends('partner_id.email')
def _compute_email(self):
    for record in self:
        record.email = record.partner_id.email
```

### Multiple Fields

Compute multiple fields:

```python
discount_value = fields.Float(compute='_apply_discount')
total = fields.Float(compute='_apply_discount')

@api.depends('value', 'discount')
def _apply_discount(self):
    for record in self:
        discount = record.value * record.discount
        record.discount_value = discount
        record.total = record.value - discount
```

### Search on Computed Field

```python
upper_name = fields.Char(compute='_compute_upper', search='_search_upper')

@api.depends('name')
def _compute_upper(self):
    for record in self:
        record.upper_name = record.name.upper() if record.name else False

def _search_upper(self, operator, value):
    if operator == 'like':
        operator = 'ilike'
    return [('name', operator, value)]
```

### Inverse Method

Allow setting computed field:

```python
document = fields.Char(compute='_get_document', inverse='_set_document')

@api.depends('document_path')
def _get_document(self):
    for record in self:
        with open(record.document_path) as f:
            record.document = f.read()

def _set_document(self):
    for record in self:
        if not record.document:
            continue
        with open(record.document_path, "w", encoding="utf-8") as f:
            f.write(record.document)
```

---

## @api.constrains

For validation. Called on create and write.

### Basic Usage

```python
@api.constrains('email')
def _check_email(self):
    for record in self:
        if record.email and not tools.email_normalize(record.email):
            raise ValidationError("Invalid email")
```

### Multiple Fields

```python
@api.constrains('date_start', 'date_end')
def _check_dates(self):
    for record in self:
        if record.date_end and record.date_start and record.date_end < record.date_start:
            raise ValidationError("End date must be after start date")
```

### No Dotted Paths

Unlike `@api.depends`, **cannot use dotted paths** (they are ignored, so the check never fires).
The check only runs when a declared field is part of the `create` / `write` call:

```python
# BAD: dotted path not supported
@api.constrains('partner_id.email')
def _check_email(self):
    pass

# GOOD: use simple field name
@api.constrains('partner_id')
def _check_email(self):
    for record in self:
        if record.partner_id.email and not tools.email_normalize(record.partner_id.email):
            raise ValidationError("Invalid email")
```

---

## @api.ondelete

For delete validation. `at_uninstall` is keyword-only and required.
Name the method `_unlink_if_<condition>` or `_unlink_except_<not_condition>`.

```python
@api.ondelete(at_uninstall=False)
def _unlink_if_not_draft(self):
    if any(rec.state != 'draft' for rec in self):
        raise UserError("Cannot delete non-draft records")
```

### Parameters

| Parameter      | Description                                            |
| -------------- | ------------------------------------------------------ |
| `at_uninstall` | `False`: the method is skipped only while the module that defines it is being uninstalled (it is checked against `registry.uninstalling_modules`). `True`: it also runs during uninstall |

### Why Use @api.ondelete?

- **Better than overriding `unlink()`**: Doesn't break module uninstall
- **Clear intent**: Explicitly for delete validation
- **Automatic**: Called before deletion

> **Changed in 20**: the skip no longer depends on a context flag. `MODULE_UNINSTALL_FLAG`
> is now `'force_delete'` (kept for backward compatibility only); do not hard-code `'_force_unlink'`.

### Unlink Override (Anti-pattern)

```python
# BAD: breaks module uninstall
def unlink(self):
    if any(rec.state != 'draft' for rec in self):
        raise UserError("Cannot delete non-draft records")
    return super().unlink()
```

---

## @api.onchange

For form UI updates when field values change.

### Basic Usage

```python
@api.onchange('partner_id')
def _onchange_partner_id(self):
    if self.partner_id:
        self.email = self.partner_id.email
        self.phone = self.partner_id.phone
```

### Multiple Fields

```python
@api.onchange('country_id', 'state_id')
def _onchange_location(self):
    if self.country_id:
            # Update zip format
            pass
```

Like `@api.constrains`, it accepts only simple field names; dotted names are ignored.

### No CRUD Operations

**Important**: `onchange` methods should **not** perform CRUD operations.

```python
# BAD: create in onchange
@api.onchange('field1')
def _onchange_field1(self):
    self.env['another.model'].create({'name': 'test'})

# GOOD: only modify current record
@api.onchange('field1')
def _onchange_field1(self):
    self.field2 = 'computed value'
```

### Return Warning

```python
@api.onchange('amount')
def _onchange_amount(self):
    if self.amount < 0:
        return {
            'warning': {
                'title': "Warning",
                'message': "Amount cannot be negative",
            }
        }
```

---

## @api.model

For model-level methods that don't depend on `self`.

### Usage

```python
@api.model
def get_default_values(self):
    return {
        'field1': 'value1',
        'field2': 'value2',
    }
```

### Can be called on any recordset

```python
# Can call on any recordset (self may be empty)
record = self.env['my.model'].browse([1, 2, 3])
defaults = record.get_default_values()
```

---

## @api.model_create_multi

For handling batch create operations.

```python
@api.model_create_multi
def create(self, vals_list):
    # Add default values
    for vals in vals_list:
        vals.setdefault('field', 'default')
    return super().create(vals_list)
```

### Why Use It?

Odoo 17+ creates records in batches by default. This decorator ensures proper handling.

---

## @api.autovacuum

For methods run by the daily vacuum cron (`ir.autovacuum`). The method name must start with `_`.

```python
@api.autovacuum
def _gc_entries(self):
    # Clean old records
    limit = fields.Datetime.now() - timedelta(days=90)
    self.search([('create_date', '<', limit)]).unlink()
```

---

## @api.readonly

Marks a method that never writes, so that an RPC call to it may run on a read-only cursor (a
replica when one is configured). `/json/2` and `call_kw` read the flag.

```python
@api.readonly
@api.model
def get_dashboard_data(self):
    return self.env['my.model']._read_group([], ['state'], ['__count'])
```

A write inside it is retried on a read/write cursor with a warning. With a read-only API key there
is no retry: the call fails. Overrides keep the flag of the method they extend.

---

## Decorator Decision Tree

```
Need to define field behavior?
├── Field computed from other fields → @api.depends
│   └── CAN use dotted paths
├── Validate data → @api.constrains
│   └── CANNOT use dotted paths
├── Prevent record deletion → @api.ondelete
└── Update form UI → @api.onchange
    └── NO CRUD operations allowed

Need to define method behavior?
├── Method-level, doesn't depend on self → @api.model
├── Mark method as non-RPC callable → @api.private
└── Normal record method → no decorator needed
```

---

## @api.private

Marks a method as **not callable via RPC** (external API). Also available in Odoo 18.

### Usage

```python
from odoo import api, models

class MyModel(models.Model):
    _name = 'my.model'

    @api.private
    def compute_totals(self):
        """Public name, but cannot be called via XML-RPC/JSON-RPC."""
        return self._do_heavy_work()

    def public_action(self):
        """This method CAN be called via RPC."""
        return self.compute_totals()
```

### When to Use

- Methods that should only be called internally (not via API/button)
- Public (non-`_`) method names that must not be exposed, e.g. kept for backward compatibility
- ORM override methods that you don't want exposed

### @api.private vs Underscore Convention

```python
# Underscore prefix: refused over RPC by get_public_method (odoo/orm/models.py, also
# importable from odoo.models). It also refuses classmethods, staticmethods and
# names in _UNSAFE_ATTRIBUTES.
def _do_stuff(self):
    pass

# @api.private: same RPC refusal for a method whose name has no underscore
@api.private
def compute_sensitive_data(self):  # Name doesn't need underscore
    pass
```

---

## @api.returns

**Removed since Odoo 19.** `odoo.api` does not export `returns` (it existed up to 18), so
`@api.returns(...)` fails when the module is imported. Drop the decorator and return the
recordset directly; overrides such as `copy()` or `message_post()` need no decorator.

---

## @api.ormcache and @api.depends_context

Import `ormcache` from `odoo.api` (importing it from `odoo.tools` warns in 20). Use
`@api.depends_context('key')` on non-stored computed fields that read the context; for an
`ormcache`d method put context reads in the key expressions. Never cache a recordset.

```python
@api.model
@api.ormcache('code')
def _get_id_by_code(self, code):
    return self.search([('code', '=', code)], limit=1).id
```

> **Changed in 20**: `skiparg=` is silently ignored (the key shrinks to model + method),
> `tools.ormcache_context` is gone, and `@api.deprecated` no longer exists: use
> `from odoo.tools.func import deprecated`. Invalidate with
> `self.env.transaction.invalidate_ormcache()` or set `_clear_cache_name` on the model
> (see the model guide).

---

## Common Patterns

### Computed Field with Inverse

```python
total = fields.Float(compute='_compute_total', inverse='_inverse_total', store=True)

@api.depends('subtotal', 'tax')
def _compute_total(self):
    for record in self:
        record.total = record.subtotal + record.tax

def _inverse_total(self):
    for record in self:
        record.subtotal = record.total - record.tax
```

### Validation with Constraints

```python
@api.constrains('age')
def _check_age(self):
    for record in self:
        if record.age < 18:
            raise ValidationError("Must be 18 or older")
```

### Delete Validation

```python
@api.ondelete(at_uninstall=False)
def _unlink_if_not_cancelled(self):
    if any(rec.state != 'cancel' for rec in self):
        raise UserError("Only cancelled records can be deleted")
```

### Onchange for Defaults

```python
@api.onchange('partner_id')
def _onchange_partner_id(self):
    if self.partner_id:
        self.lang = self.partner_id.lang
        self.user_id = self.partner_id.user_id
```

---

## References

- Source: [Odoo 20 documentation: `orm.rst`](https://github.com/odoo/documentation/blob/20.0/content/developer/reference/backend/orm.rst)
