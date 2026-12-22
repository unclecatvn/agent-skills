# Odoo 20 Performance Guide

## Coding Conventions

Prefer batch-aware ORM operations; do not commit Odoo's ambient transaction (the exception is a cron batch, which commits through `_commit_progress`).

Guide for optimizing Odoo 20 code: preventing N+1 queries, reducing database queries, and using profiler.

## Table of Contents

- [Profiling](#profiling)
- [Batch Operations](#batch-operations)
- [Algorithmic Complexity](#algorithmic-complexity)
- [Indexes](#indexes)
- [Performance Pitfalls](#performance-pitfalls)

---

## Profiling

Odoo provides an integrated profiling tool to record SQL queries and stack traces.

### Enable from User Interface

1. Enable developer mode
2. Toggle **Enable profiling** button
3. Choose expiry time
4. Toggle **Enable profiling** again to start session profiling

Options:

- **Record sql** - Saves all SQL queries with stack trace
- **Record traces** - Saves stack trace periodically (default: 10ms interval)

### Enable from Python Code

```python
from odoo.tools.profiler import Profiler

# Basic profiling
with Profiler():
    do_stuff()

# With custom collectors
with Profiler(collectors=['sql', PeriodicCollector(interval=0.1)]):
    do_stuff()

# In tests
with self.profile():
    do_stuff()
```

### Collectors

| Collector          | Key            | Description                                      |
| ------------------ | -------------- | ------------------------------------------------ |
| SQL collector      | `sql`          | Saves SQL queries with stack trace               |
| Periodic collector | `traces_async` | Saves stack trace periodically (separate thread) |
| QWeb collector     | `qweb`         | Saves QWeb directive execution                   |
| Sync collector     | `traces_sync`  | Saves every function call/return (high overhead) |

### Execution Context

Add context to identify calls in speedscope:

```python
for index in range(max_index):
    with ExecutionContext(current_index=index):
        do_stuff()
```

### Performance Pitfalls

- Randomness can lead to different results (garbage collector, etc.)
- Blocking calls may cause unexpected long frames
- Cache state affects results (view/assets in cache)
- Profiler overhead can impact performance (especially SQL collector)
- Large profiles may cause memory issues

---

## Batch Operations

### Avoid Loop Queries

**BAD**: Search in loop (N queries)

```python
def _compute_count(self):
    for record in self:
        domain = [('related_id', '=', record.id)]
        record.count = other_model.search_count(domain)
```

**GOOD**: Use `_read_group` (1 query)

> **Changed in 20**: the 19 dict-returning `read_group(domain, fields, groupby, lazy=...)` is removed. In Python
> use `_read_group(domain, groupby, aggregates)` (tuples, many2one values are records). The new public
> `read_group(domain, groupby, aggregates, having, offset, limit, order)` returns the same tuples with ids
> instead of records; `formatted_read_group()` (web addon) returns dicts for the web client.

```python
def _compute_count(self):
    domain = [('related_id', 'in', self.ids)]
    counts_data = other_model._read_group(domain, ['related_id'], ['__count'])
    mapped_data = {
        related.id: count
        for related, count in counts_data
        if related
    }
    for record in self:
        record.count = mapped_data.get(record.id, 0)
```

### Batch Creates

**BAD**: Create in loop

```python
for name in ['foo', 'bar']:
    model.create({'name': name})
```

**GOOD**: Batch create

```python
create_values = [{'name': name} for name in ['foo', 'bar']]
records = model.create(create_values)
```

### Prefetch Records

**BAD**: Browse one at a time

```python
for record_id in record_ids:
    record = model.browse(record_id)
    record.foo  # One query per record
```

**GOOD**: Browse all together

```python
records = model.browse(record_ids)
for record in records:
    record.foo  # One query for entire recordset
```

### Disable Prefetching (when needed)

```python
for values in values_list:
    message = self.browse(values['id']).with_prefetch(self.ids)
```

---

## Algorithmic Complexity

### Reduce Nested Loops

**BAD**: O(n²) complexity

```python
for record in self:
    for result in results:
        if result['id'] == record.id:
            record.foo = result['foo']
            break
```

**GOOD**: Use dictionary (O(n))

```python
mapped_result = {result['id']: result['foo'] for result in results}
for record in self:
    record.foo = mapped_result.get(record.id)
```

### Use Set Operations

**BAD**: List-like `in` check (quadratic)

```python
invalid_ids = self.search(domain).ids
for record in self:
    if record.id in invalid_ids:  # O(n) for each record
        ...
```

**GOOD**: Use set (O(n) total)

```python
invalid_ids = set(self.search(domain).ids)
for record in self:
    if record.id in invalid_ids:
        ...
```

**ALTERNATIVE**: Recordset operations

```python
invalid_ids = self.search(domain)
for record in self - invalid_ids:
    ...
```

---

## Indexes

Database indexes speed up search operations.

```python
name = fields.Char(string="Name", index=True)
```

**Warning**: Don't index every field - indexes consume space and impact INSERT/UPDATE/DELETE performance.

### Using Indexes

```python
# Field-level index
name = fields.Char(index=True)
records = self.search([('name', '=', 'value')])  # Uses index scan
```

### Declarative Index (Odoo 20)

For composite indexes, use `models.Index` as a model attribute:

```python
class MyModel(models.Model):
    _name = 'my.model'

    name = fields.Char()
    code = fields.Char()

    _name_code_idx = models.Index('(name, code)')
```

---

## Performance Pitfalls

### N+1 Query Problem

Occurs when you:

1. Fetch a list of records
2. Loop through them
3. Execute a query for each record

**Detection**: Use `--log-sql` CLI parameter or profiler

**Solution**: Fetch related data in one query using:

- `_read_group()`
- `search_fetch(domain, field_names)`: search and load only the fields you need
- `fetch(field_names)`: load fields for an existing recordset
- `mapped()`

> **Changed in 20**: `fetch()` also computes non-stored computed fields and loads in chunks. Prefetch is
> no longer capped at 1000 records (`PREFETCH_MAX` is gone): a recordset smaller than
> `BIG_RECORDSET_SIZE` (10 000) prefetches all its records, a bigger one only the field asked
> (context `prefetch_fields` overrides this).

### Large Recordsets

Processing large recordsets can cause memory issues.

**Solution**: Process in batches

```python
def _process_large_dataset(self):
    limit = 1000
    offset = 0
    while True:
        records = self.search([], limit=limit, offset=offset)
        if not records:
            break
        records.process()
        offset += limit
```

When an `IN` list may be huge, split it with `split_every(IN_MAX, ids)` (`from odoo.tools import split_every`,
`from odoo.tools.constants import IN_MAX`, 1000). `cr.split_for_in_conditions()` no longer exists.

### Cron Batches

Commit each batch with `_commit_progress`; it returns the seconds left before the cron's time budget
ends (`inf` outside a cron), so stop when it reaches 0. Use `_rollback_progress()` when a batch fails.

```python
@api.model
def _cron_process(self):
    todo = self.search([('state', '=', 'todo')])
    remaining = len(todo)
    for batch in split_every(100, todo.ids):
        try:
            self.browse(batch).process()
        except Exception:
            self.env['ir.cron']._rollback_progress()
            raise
        remaining -= len(batch)
        if not self.env['ir.cron']._commit_progress(len(batch), remaining=remaining):
            break
```

### Computed Field Dependencies

Missing dependencies cause recomputation at wrong time.

**BAD**: Missing dotted dependency

```python
@api.depends('partner_id')
def _compute_email(self):
    for record in self:
        record.email = record.partner_id.email  # N queries!
```

**GOOD**: Include dotted path

```python
@api.depends('partner_id.email')
def _compute_email(self):
    for record in self:
        record.email = record.partner_id.email  # 1 query for all
```

### Context Pollution

Excessive context changes can cause issues.

```python
# BAD: Too many with_context calls
records.with_context(lang='fr').with_context(active_test=False).with_context(...)
```

**Solution**: Consolidate context changes

```python
# GOOD: Single with_context call
records.with_context(lang='fr', active_test=False)
```

### Unnecessary Cache Invalidation

`invalidate_cache()` does not exist. Invalidating too often defeats the record cache.

**Solution**: Only invalidate fields that actually changed

```python
# GOOD: Invalidate only changed fields
records.invalidate_recordset(['field1', 'field2'])
```

The `ormcache` is a separate cache. `self.env.transaction.invalidate_ormcache()` signals all workers at
commit, so call it sparingly, or let the model do it with `_clear_cache_name` /
`_clear_cache_on_fields`. `registry.clear_cache()` is removed.

### ormcache Pitfalls

- `@api.ormcache('code')`: import `ormcache` from `odoo.api`; list every key argument, `skiparg=` is
  silently ignored in 20 (all calls would share one entry).
- Never cache recordsets; cache ids or plain values. Read the context inside the key expression
  (`'self.env.context.get("lang")'`), not in the body.
- For small, rarely written tables read everywhere, inherit `models.CachedModel` and list
  `_cached_data_fields` instead of hand-rolling a cache. `browse()`, `exists()` and reads of these fields
  then cost no query, translated fields included (since December 2026).

### Read-only Cursors

`self.env.registry.cursor(readonly=True)` opens a second, read-only cursor for a heavy report. It goes to the
replica (`db_replica_host`) when there is one and to the primary database otherwise; either way a
write fails. It does not see what the current transaction has not committed.

---

## Query Count Testing

Use `assertQueryCount` in tests to establish query limits.

```python
with self.assertQueryCount(11):
    do_something()
```

Combine with profiler for analysis:

```python
with self.profile():
    with self.assertQueryCount(__system__=1211):
        do_stuff()
```

---

## Good Practices Summary

| Practice                   | Description                                   |
| -------------------------- | --------------------------------------------- |
| **Batch operations**       | Accumulate operations, execute in batch       |
| **Use \_read_group**       | Replace search/search_count in loops          |
| **Prefetch records**       | Browse all records together                   |
| **Reduce complexity**      | Use dictionaries/sets instead of nested loops |
| **Add indexes**            | On frequently searched fields                 |
| **Use fetch/search_fetch** | For targeted data loading                     |
| **Profile first**          | Use profiler before optimizing                |
| **Test query counts**      | Use assertQueryCount in tests                 |

---

## References

- Source: [Odoo 20 documentation: `performance.rst`](https://github.com/odoo/documentation/blob/20.0/content/developer/reference/backend/performance.rst)
