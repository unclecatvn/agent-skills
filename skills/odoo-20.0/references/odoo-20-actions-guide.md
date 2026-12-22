# Odoo 20 Actions Guide

## Coding Conventions

- Name window/server/report actions `action_<model>_<purpose>` and menus
  `menu_<model>_<purpose>`; define actions before menus that reference them.
- Use explicit `list,form` view modes and stable descriptive XML IDs; keep the
  action's target model and binding fields together.

Guide for working with Odoo 20 actions (`ir.actions.*`), scheduled jobs (cron), and action bindings.

## Table of Contents
- [Action Types](#action-types)
- [Window Actions](#window-actions)
- [Server Actions](#server-actions)
- [Report Actions](#report-actions)
- [Client Actions](#client-actions)
- [URL Actions](#url-actions)
- [Scheduled Actions (Cron)](#scheduled-actions-cron)
- [Embedded Actions](#embedded-actions)
- [Action Bindings](#action-bindings)
- [Saved Filters](#saved-filters)

---

## Action Types

Actions define the behavior of the system in response to user actions: login, action button, selection of records, etc.

Actions can be stored in the database or returned directly as dictionaries. All actions share two mandatory attributes:

| Attribute | Type | Description |
|-----------|------|-------------|
| `type` | string | The category of the current action |
| `name` | string | Short user-readable description |

A client can get actions in 4 forms:
- `False` - closes any open action dialog
- A string - client action tag or number
- A number - database identifier or external ID
- A dictionary - client action descriptor

---

## Window Actions

`ir.actions.act_window` - The most common action type, used to present visualizations of a model through views.

### Key Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `res_model` | string | Model to present views for |
| `views` | Json | List of `(view_id, view_type)` pairs (computed from `view_ids` / `view_mode` for stored actions) |
| `res_id` | int | If default view is `form`, specifies the record to load |
| `search_view_id` | Many2one | Specific search view (`ir.ui.view`) |
| `target` | string | `current`, `fullscreen`, `new`, or `main` |
| `context` | dict | Additional context data |
| `domain` | list | Filtering domain |
| `limit` | int | Number of records to display (default: 80) |
| `group_ids` | Many2many | Groups that see the action in the Action menu |
| `path` | string | URL slug (`/odoo/<path>`): lowercase letters, digits, `_`, `-`; unique over all action types; not `new`, no `m-` or `action-` prefix |
| `help` | html | Text of the empty view; passed through `get_empty_list_help` of the model |
| `mobile_view_mode` | string | First view on small screens (default `kanban`) |
| `cache` | boolean | Cache the list, kanban and form data to load faster (default True) |

### Example: Opening customers

```python
{
    "type": "ir.actions.act_window",
    "res_model": "res.partner",
    "views": [[False, "list"], [False, "form"]],
    "domain": [["customer_rank", ">", 0]],
}
```

### Example: Opening specific product in dialog

```python
{
    "type": "ir.actions.act_window",
    "res_model": "product.product",
    "views": [[False, "form"]],
    "res_id": a_product_id,
    "target": "new",
}
```

Python code that needs the default action of a record uses
`record.get_record_default_action()` (renamed from `get_formview_action`).

### In-Database Fields

When defining actions from XML data files:

| Attribute | Description |
|-----------|-------------|
| `view_mode` | Comma-separated list of view types (e.g., `list,form`) |
| `view_ids` | One2many to view objects (`ir.actions.act_window.view`, via `act_window_id`) |
| `view_id` | Specific view to add to views list |

### Using ir.actions.act_window.view

```xml
<record model="ir.actions.act_window.view" id="test_action_tree">
   <field name="sequence" eval="1"/>
   <field name="view_mode">list</field>
   <field name="view_id" ref="view_test_tree"/>
   <field name="act_window_id" ref="test_action"/>
</record>
```

---

## Server Actions

`ir.actions.server` - Allow triggering complex server code from any valid action location.

### Key Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `id` | int | In-database identifier |
| `model_id` | ref | Odoo model linked to the action |
| `state` | string | Type of action: `code`, `object_create`, `object_write`, `object_copy`, `webhook`, `multi` |
| `code` | string | Python code to execute |
| `group_ids` | Many2many | Groups allowed to run it. Without groups, the user needs write access on the model and on the records |
| `child_ids` | One2many | Actions run by a `multi` action |
| `sequence` | int | Order in the Action menu and among the children (default 5) |

Apps add more states: `mail` adds the activity, email and follower ones, `sms` the SMS one.
`name` is computed from the state when it is left empty. An action whose computed `warning`
is set (see webhook and multi below) raises an error instead of running.

### State: code

```xml
<record model="ir.actions.server" id="print_instance">
    <field name="name">Res Partner Server Action</field>
    <field name="model_id" ref="model_res_partner"/>
    <field name="state">code</field>
    <field name="code">
        raise UserError(record.name)
    </field>
</record>
```

### Returning next action

```xml
<record model="ir.actions.server" id="open_form">
    <field name="name">Open Form Action</field>
    <field name="model_id" ref="model_res_partner"/>
    <field name="state">code</field>
    <field name="code">
        if record.some_condition():
            action = {
                "type": "ir.actions.act_window",
                "view_mode": "form",
                "res_model": record._name,
                "res_id": record.id,
            }
    </field>
</record>
```

### State: object_create

| Attribute | Description |
|-----------|-------------|
| `crud_model_id` | Model in which to create a new record (default: `model_id`) |
| `value` | Name of the new record: the action calls `name_create(value)`. Not evaluated as Python |
| `link_field_id` | Field of the current record that receives the new one (set on a many2one, linked on an x2many) |

To set other fields on the new record use a `code` action. `object_copy` works the same way
but duplicates the record given in `resource_ref`.

### State: object_write

Updates the current record(s). `update_path` names the field; a path such as
`partner_id.name` writes on the linked record.

| `evaluation_type` | New value |
|-------------------|-----------|
| `value` (default) | `value` as is (an id for a relational field); `update_boolean_value` (`true` / `false`), `selection_value` or `html_value` for those field types; `update_m2m_operation` (`add`, `remove`, `set`, `clear`) for x2many |
| `equation` | `value` evaluated as Python with the [evaluation context](#evaluation-context) |
| `sequence` | Next number of `sequence_id` (char and text fields only) |

### State: webhook

```xml
<record id="action_order_webhook" model="ir.actions.server">
    <field name="name">Notify the warehouse</field>
    <field name="model_id" ref="model_my_order"/>
    <field name="state">webhook</field>
    <field name="webhook_url">https://example.com/hook</field>
    <field name="webhook_field_ids" eval="[Command.link(ref('my_module.field_my_order__name'))]"/>
</record>
```

Sends one JSON `POST` per record with `_model`, `_id`, `_action` (`"<name>(#<id>)"`; the field
help says `_name`, which is not sent) and the values of `webhook_field_ids`. It is sent after
the commit, with a 1 second timeout, no retry, and failures only logged: use a cron with a
queue when delivery matters. Fields restricted by `groups` are refused.

### State: multi

Runs the `child_ids` in `sequence` order, each with the same context and its own group check.
The result is the last non-empty action returned by a child. Children must have the same
model (and the same `group_ids`, when set) as the parent; one created with `parent_id` gets
both from it. A child belongs to one parent only (`parent_id` is a Many2one).

### Evaluation Context

Available variables in server actions:
- `model` - Model object linked to the action
- `record`/`records` - Record/recordset on which the action is triggered
- `env` - Odoo Environment; `uid`, `user`
- `datetime`, `dateutil`, `time` - Python modules
- `timezone` - `zoneinfo.ZoneInfo` (not a module, and not `pytz`)
- `float_compare`, `b64encode`, `b64decode`, `BinaryBytes`, `Command`
- `log(message, level='info')` - Writes a line in `ir.logging`; `_logger` writes to the server log
- `UserError` - Exception to raise (there is no `Warning`)

A server action whose `state` is not `code` or `multi` is skipped with a warning
when the context `active_model` differs from the action's model while
`active_id` / `active_ids` are set: run it from records of its own model.

---

## Report Actions

`ir.actions.report` - Triggers the printing of a report.

### Key Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `name` | string | Used as file name if `print_report_name` not specified |
| `model` | string | Model your report will be about |
| `report_type` | string | `qweb-pdf`, `qweb-html`, `qweb-text`; PDF engine addons add `qweb-pdf-wkhtmltopdf` / `qweb-pdf-paper-muncher` |
| `report_name` | string | Technical name: XML id of the qweb template (there is no `report_file` field) |
| `print_report_name` | string | Python expression for report name |
| `group_ids` | Many2many | Groups allowed to view/use the report |
| `multi` | boolean | If True, not displayed on form view |
| `paperformat_id` | Many2one | Paper format to use (labelled "Paper Size") |
| `save_as_attachment` | boolean | Save the printed report as an attachment |
| `attachment_use` | boolean | Generate once, then reprint from stored report |
| `attachment` | string | Python expression for attachment name |

### Print Menu Integration

If you define your report through a `<record>` and want it in the Print menu:

```xml
<record id="my_report" model="ir.actions.report">
    <field name="name">My Report</field>
    <field name="model">my.model</field>
    <field name="report_type">qweb-pdf</field>
    <field name="report_name">my_module.my_template</field>
    <field name="binding_model_id" ref="model_my_model"/>
</record>
```

---

## Client Actions

`ir.actions.client` - Triggers an action implemented entirely in the client.

### Key Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `tag` | string | Client-side identifier of the action |
| `params` | Json | Additional data to send to the client |
| `target` | string | `current`, `fullscreen`, `new`, or `main` |

| Tag | Params |
|-----|--------|
| `display_notification` | `message`, `title`, `type` (`info` by default, `success`, `warning`, `danger`), `sticky`, `links` (`[{"label", "url"}]`, for `%s` in the message), `next` (action to run afterwards) |
| `soft_reload` | Reloads the current view without reloading the page |
| `reload` | Reloads the page; `menu_id` or `action_id` to open instead |

A button method that returns nothing closes the dialog it was in. To notify and close, return
`display_notification` with `"next": {"type": "ir.actions.act_window_close"}`.

```python
{
    "type": "ir.actions.client",
    "tag": "pos.ui"
}
```

Tells the client to start the Point of Sale interface.

---

## URL Actions

`ir.actions.act_url` - Allow opening a URL (website/web page).

### Key Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `url` | string | The address to open |
| `target` | string | `new`, `self`, or `download` |

```python
{
    "type": "ir.actions.act_url",
    "url": "https://odoo.com",
    "target": "self",
}
```

---

## Scheduled Actions (Cron)

`ir.cron` - Actions triggered automatically on a predefined frequency.

### Key Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `name` | string | Name of the scheduled action |
| `interval_number` | int | Number of interval_type units between executions |
| `interval_type` | string | `minutes`, `hours`, `days`, `weeks`, `months` |
| `model_id` | ref | Model on which this action will be called (delegated from the linked server action) |
| `state` | string | `code` for a Python cron |
| `code` | string | Code content of the action (delegated) |
| `user_id` | ref | User the job runs as |
| `active` | boolean | Set `False` to ship the job disabled |
| `nextcall` | datetime | Next planned execution date |
| `priority` | int | Priority when executing multiple actions |

```xml
<record id="my_cron" model="ir.cron">
    <field name="name">My Module: process ready records</field>
    <field name="model_id" ref="model_my_model"/>
    <field name="state">code</field>
    <field name="code">model._cron_do_something()</field>
    <field name="user_id" ref="base.user_root"/>
    <field name="interval_number">1</field>
    <field name="interval_type">days</field>
</record>
```

### Writing cron functions

When writing cron functions, batch the progress to avoid blocking workers:

```python
def _cron_do_something(self, *, limit=300):
    domain = [('state', '=', 'ready')]
    records = self.search(domain, limit=limit)
    records.do_something()
    # notify progression
    remaining = self.search_count(domain) if len(records) == limit else 0
    self.env['ir.cron']._commit_progress(len(records), remaining=remaining)
```

`_commit_progress(processed=0, *, remaining=None, deactivate=False)` commits and returns the
seconds left for this run (`0` when the time is over; `inf` outside a cron, where it still
commits). Without `remaining`, `processed` is subtracted from the last value. `deactivate=True`
disables the cron once it is done. `_rollback_progress()` is the matching rollback.
`_notify_progress` is deprecated since 19.0.

What the worker does after each call of the function:

| Outcome | Next step |
|---------|-----------|
| Returned, `remaining` is 0 or progress never reported | Done: next run at `nextcall` or at the next trigger |
| Returned, some processed and some remaining | Called again, until both 10 runs and 120 seconds are over; then rescheduled as soon as possible |
| Returned, nothing processed but some remaining | Rescheduled as soon as possible |
| Exception after committed progress with some remaining | Called again |
| Any other exception | Failed: counted, next run at `nextcall` |

So a wrong `remaining=0` leaves the rest of the queue for the next interval. The context of a
job holds `cron_id`, `lastcall` and `cron_end_time`.

### Managing resources between batches

```python
def _cron_do_something(self):
    assert self.env.context.get('cron_id'), "Run only inside cron jobs"
    domain = [('state', '=', 'ready')]
    records = self.search(domain)
    self.env['ir.cron']._commit_progress(remaining=len(records))

    with open_some_connection() as conn:
        for record in records:
            record = record.try_lock_for_update().filtered_domain(domain)
            if not record:
                continue
            try:
                with self.env.cr.savepoint():
                    record.do_something(conn)
                if not self.env['ir.cron']._commit_progress(1):
                    break
            except (UserError, ValidationError) as error:
                _logger.warning("Cron record %s failed: %s", record, error)
```

### Running cron functions

Do not call cron functions directly. Use:
- `cron.method_direct_trigger()` - "Run Manually" and tests; own transaction, `UserError` when
  the job is already running
- `cron._trigger(at=None, *, coalesce=0)` - run soon, or at one or several datetimes. Creates
  `ir.cron.trigger` records (returned), precise to the minute; workers are notified after the
  commit. `coalesce=15` moves each trigger to the end of its 15-minute window. An immediate
  trigger on an inactive cron is skipped. Override `_trigger_list`, not `_trigger`

```python
self.env.ref('my_module.my_cron')._trigger()
self.env.ref('my_module.my_cron')._trigger(at=fields.Datetime.now() + timedelta(hours=1))
```

`write` and `unlink` on a cron raise `UserError` while it runs. `toggle(model, domain)`
activates it only when a record matches; it does nothing on a neutralized database.

### Security Measures

- After **3 consecutive timeouts** without any progress, the next run is skipped and counted as one failure
- If it fails **5 consecutive times** over **7 days**, it is deactivated and notifies the DB admin;
  the admin is also warned earlier, once half of those thresholds are reached
- A job is stopped by the server option `--limit-time-real-cron` (default: `--limit-time-real`,
  120 seconds; `0` for no limit)

---

## Embedded Actions

`ir.embedded.actions` adds tabs in the control panel of a window action opened from a record
(for example the Tasks of a project), each opening another action for the same record.

```xml
<record id="project_embedded_action_orders" model="ir.embedded.actions">
    <field name="parent_action_id" ref="project.act_project_project_2_project_task_all"/>
    <field name="parent_res_model">project.project</field>
    <field name="name">Orders</field>
    <field name="sequence">50</field>
    <field name="python_method">action_view_my_orders</field>
    <field name="groups_ids" eval="[Command.link(ref('base.group_user'))]"/>
</record>
```

| Field | Use |
|-------|-----|
| `parent_action_id`, `parent_res_model` | Required: the window action, and the model of its `active_id` |
| `action_id` or `python_method` | Exactly one. The method is called on the active record, returns an action, and needs a `name` |
| `parent_res_id` | Only for this record; empty for all |
| `domain` | Shown only when the active record matches |
| `groups_ids`, `user_id` | Limit to groups (note the spelling) or one user; empty `user_id` shares it |
| `default_view_mode`, `context`, `filter_ids` | View to open first, extra context, saved filters |

Tabs are hidden when the context has no `active_id`. Records that come from a data file
cannot be deleted by users, and each user can hide or reorder the tabs.

---

## Action Bindings

Actions can be bound to models to appear in contextual menus.

### Binding Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `binding_model_id` | Many2one | Model whose menu shows the action. On a server action set it too: `model_id` alone does not bind |
| `binding_type` | string | `action` (default) or `report` |
| `binding_view_types` | string | Comma-separated list: `list`, `form`, or `list,form` (default) |

`group_ids` hides a bound action from other users; one with a `res_model` is also hidden from
users who cannot read that model.

### Binding Type: action

Action appears in the **Action** contextual menu.

### Binding Type: report

Action appears in the **Print** contextual menu.

---

## Saved Filters

`ir.filters` stores saved search filters: `name`, `model_id` (model name), `domain`, `context`,
`sort`, `user_ids` (users it is shared with; empty means everyone), `is_default`, `action_id`,
`active`. In Odoo 20, copying a filter no longer appends " (copy)" to its name, and `default_*`
keys are stripped from the `context` of a filter shared with other users (on create and write).

---

## References

- Source: [Odoo 20 documentation: `actions.rst`](https://github.com/odoo/documentation/blob/20.0/content/developer/reference/backend/actions.rst)
