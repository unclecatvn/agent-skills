# Odoo 20 Transaction Guide

## Coding Conventions

- Never call `commit()` or `rollback()` on `self.env.cr`: Odoo owns normal
  request and cron transactions. Re-raise failures or use a savepoint.
- A manual commit or rollback is exceptional and only permitted on a cursor
  explicitly created by the current code. Make the unit restartable and
  document why its independent transaction boundary is safe.
- Prefer a savepoint for recoverable database errors. Catch only exceptions
  that can be handled; re-raise unexpected failures.

Guide for handling database transactions in Odoo 20: errors, savepoints, and serialization failures.

## Table of Contents
- [Transaction Overview](#transaction-overview)
- [Database Errors](#database-errors)
- [Savepoints](#savepoints)
- [Error Handling](#error-handling)
- [Serialization Failures](#serialization-failures)
- [Best Practices](#best-practices)

---

## Transaction Overview

Odoo uses database transactions to ensure data consistency.

### Transaction Properties

| Property | Description |
|-----------|-------------|
| **Atomicity** | All or nothing |
| **Consistency** | Data remains valid |
| **Isolation** | Concurrent transactions don't interfere |
| **Durability** | Committed data persists |

### Transaction Flow

```
Begin Transaction
├── Execute Operations
├── (Commit or Rollback)
└── End Transaction
```

---

## Database Errors

### Common Errors

| Error | When |
|-------|------|
| `UniqueViolation` | Duplicate unique constraint |
| `NotNullViolation` | NULL in NOT NULL column |
| `ForeignKeyViolation` | Invalid foreign key |
| `CheckViolation` | CHECK constraint failed |
| `SerializationFailure` | Concurrent modification |

### Catch Database Errors

```python
from odoo.exceptions import ValidationError, UserError
from psycopg2 import errors

try:
    record.write({'field': 'value'})
except errors.UniqueViolation as e:
    raise ValidationError("Duplicate value!")
except errors.NotNullViolation as e:
    raise ValidationError("Required field missing!")
```

A failed SQL statement aborts the PostgreSQL transaction: any further query fails until you roll
back. To recover and carry on, wrap the risky write in `with self.env.cr.savepoint():` and catch
the error outside the `with`. Re-raising (as above) is fine because the whole transaction is then
rolled back.

---

## Savepoints

Savepoints isolate errors within a transaction.

### Using Savepoints

```python
def process_records(self):
    for record in self:
        try:
            with self.env.cr.savepoint():
                record.process()
        except (ValidationError, UserError) as error:
            _logger.warning("Failed to process %s: %s", record, error)
```

### Savepoint Lifetime

```python
with self.env.cr.savepoint():
    record.process()
# The context manager releases the savepoint on success and rolls it back
# when an exception escapes the block.
```

> **Changed in 20**: `cr.savepoint()` also saves and restores the transaction state (pending
> computes, record cache and ormcache layers), so a rollback to the savepoint discards cache changes
> made inside the block too.

---

## Error Handling

### Retry on Serialization Failure

Do not retry an ambient transaction inside model code. Let Odoo retry the
complete request or cron transaction, or re-raise so its scheduler can do so.
The retried errors are `odoo.sql_db.PG_CONCURRENCY_EXCEPTIONS_TO_RETRY`
(`LockNotAvailable`, `SerializationFailure`, `DeadlockDetected`); the HTTP layer retries with
`odoo.http.retrying.retrying(func, env)` (up to 5 tries, random back-off). The 19 names
`odoo.service.model.retrying` and `PG_CONCURRENCY_ERRORS_TO_RETRY` are gone.

### Handle Validation Errors

```python
from odoo.exceptions import ValidationError

@api.constrains('email')
def _check_email(self):
    for record in self:
        if record.email and not tools.email_normalize(record.email):
            raise ValidationError("Invalid email: %s" % record.email)
```

---

## Serialization Failures

### What is Serialization Failure?

Occurs when two transactions try to modify the same data concurrently.

### Avoid Serialization Failures

```python
# BAD: Loop with search and write
def process(self):
    for record in self.search([('state', '=', 'draft')]):
        record.write({'state': 'done'})

# GOOD: Single write
def process(self):
    self.search([('state', '=', 'draft')]).write({'state': 'done'})
```

### Lock Rows Before Processing

```python
# Raises LockError when another transaction holds any of the rows
self.lock_for_update()

# Or process only the rows nobody else holds
locked = self.try_lock_for_update(limit=100)
locked.process()
```

Both use `SKIP LOCKED`, so they never block and need no savepoint. Use `allow_referencing=True` when you
only change non-identifier values. Prefer them over hand-written `FOR UPDATE` SQL.

---

## Commit and Rollback

### Auto Commit

Odoo commits the transaction once at the end of a successful request or job
(controller call, RPC call, cron job), not immediately after each ORM call. If
an exception is raised before that boundary, the whole transaction is rolled
back, undoing every write made since it started.

```python
from odoo import http
from odoo.http import request

class MyController(http.Controller):
    @http.route('/process', auth='user', type='jsonrpc')
    def process(self, record_id):
        record = request.env['my.model'].browse(record_id)
        record.write({'field': 'value'})
        # No manual commit here: Odoo commits automatically when this
        # request completes successfully.
```

### Recoverable Work

```python
try:
    with self.env.cr.savepoint():
        record1.write({'field': 'value'})
        record2.write({'field': 'value'})
except ValidationError:
    # The savepoint rolls back only this recoverable unit.
    raise
```

Only an explicitly created cursor may be committed or rolled back. Such code
must document why the independently restartable transaction boundary is safe.
The exception is a cron batch: commit through `self.env['ir.cron']._commit_progress(processed)`
and undo a failed batch with `_rollback_progress()` instead of calling `cr.commit()` yourself.

> **Changed in 20**: after `cr.commit()` / `cr.rollback()` the transaction (record cache, pending
> computes, ormcache layers) is reset automatically. `cr.reset()`, `cr.clear()` and the 19 `env.clear()`
> habit are not needed (`Environment.clear()` is deprecated; `env.transaction.clear()` is the
> replacement for tests and internals). Code that builds a registry with `Registry.new(...)` must
> follow it with `cr.rollback()`.

---

## Best Practices

### Batch Operations

```python
# GOOD: Batch create
def create_records(self, values_list):
    return self.create(values_list)

# BAD: Create in loop
def create_records(self, values_list):
    for values in values_list:
        self.create(values)
```

### Use Context for Special Cases

```python
# Skip tracking for bulk update
records.with_context(tracking_disable=True).write({'field': 'value'})
```

### Validate Before Writing

```python
@api.constrains('email')
def _check_email(self):
    # Validate before write
    for record in self:
        if record.email and not tools.email_normalize(record.email):
            raise ValidationError("Invalid email")
```

---

## Common Patterns

### Safe Update Pattern

```python
def safe_update(self, values):
    try:
        self.write(values)
    except errors.UniqueViolation:
        raise UserError("Duplicate entry!")
    except errors.NotNullViolation:
        raise UserError("Required field missing!")
```

### Bulk Processing with Savepoints

```python
def bulk_process(self, records):
    for record in records:
        try:
            with self.env.cr.savepoint():
                record.process()
        except (ValidationError, UserError) as error:
            _logger.warning("Failed: %s", error)
```

---

## References

- PostgreSQL documentation on transactions
- Odoo 20 ORM documentation
