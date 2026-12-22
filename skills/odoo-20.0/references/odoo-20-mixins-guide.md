# Odoo 20 Mixins Guide

Guide for using Odoo 20 mixins: mail.thread, activities, email aliases, and other useful mixins.

## Table of Contents
- [Messaging Features](#messaging-features)
- [Activities](#activities)
- [Email Aliases](#email-aliases)
- [UTM Mixin](#utm-mixin)
- [Website Mixins](#website-mixins)
- [Rating Mixin](#rating-mixin)
- [Portal Access](#portal-access)
- [Bus Notifications](#bus-notifications)

---

## Messaging Features

### Basic Messaging Integration

Add `mail.thread` mixin to your model:

```python
class BusinessTrip(models.Model):
    _name = 'business.trip'
    _inherit = ['mail.thread']
    _description = 'Business Trip'

    name = fields.Char()
    partner_id = fields.Many2one('res.partner', 'Responsible')
    guest_ids = fields.Many2many('res.partner', 'Participants')
```

Add chatter to form view:

```xml
<form string="Business Trip">
    <!-- Your form fields here -->
    <chatter open_attachments="True"/>
</form>
```

### Chatter Options

| Option | Description |
|--------|-------------|
| `open_attachments` | Shows attachment section expanded |
| `reload_on_attachment` | Reload form on attachment change |
| `reload_on_follower` | Reload form on follower update |
| `reload_on_post` | Reload form on message post |
| `reload_on_activity` | Reload form on activity change |

Examples in core: `<chatter reload_on_post="True"/>` (`crm/views/crm_lead_views.xml`),
`<chatter reload_on_follower="True"/>` (`project/views/project_task_views.xml`).

---

### Posting Messages

#### message_post

Post a new message in an existing thread:

```python
record.message_post(
    body='This is a message',
    subject='Subject',
    message_type='notification',
    subtype_xmlid='mail.mt_comment',
)
```

`message_post` is keyword-only. Signature (`mail/models/mail_thread.py:2271`):
`body='', subject=None, message_type='notification', email_from=None, author_id=None, parent_id=False,
subtype_xmlid=None, subtype_id=False, partner_ids=None, partner_cc_ids=None, outgoing_email_to=False,
incoming_email_to=False, incoming_email_cc=False, attachments=None, attachment_ids=None,
body_is_html=False, tracking_values=None, **kwargs`.

**Parameters**:
- `body` (str | Markup): Message body (escaped if str, use Markup for HTML)
- `subject` (str): Message subject
- `message_type` (str): `notification`, `comment`, `email`, ... (see the `mail.message` selection); `tracking` is reserved for tracking messages
- `subtype_xmlid` / `subtype_id`: Message subtype. The kwarg `subtype` is rejected, as are `model` and `res_id`
- `parent_id` (int): Reply to message
- `partner_ids` (list[int]): Recipients; `partner_cc_ids` (list[int]): recipients in Cc
- `attachments` (list): `(name, content)` or `(name, content, info)` tuples; `attachment_ids` (list[int]) for existing attachments
- `tracking_values`: only with `message_type='tracking'`, otherwise it raises
- `**kwargs`: keys matching `mail.message` fields become message values, the rest go to the notification methods

`mail.thread.cc` no longer exists: do not inherit it, pass Cc partners with `partner_cc_ids`.

#### message_post_with_source

Post a message rendered from a template or a QWeb view (`mail_thread.py:2739`):

```python
record.message_post_with_source(
    'my_module.my_template',        # xmlid str, mail.template or ir.ui.view record
    render_values={'val': value},
    subtype_xmlid='mail.mt_note',
)
```

Signature: `message_post_with_source(source_ref, *, render_values=None, message_type='notification',
subtype_xmlid=False, subtype_id=False, **kwargs)`. `message_post_with_view` and
`message_post_with_template` do not exist; use this method or `template.send_mail(res_id)`.

---

### Receiving Messages

#### message_new

Called when new email arrives for an alias:

```python
def message_new(self, msg_dict, custom_values=None):
    # Extract data from email
    name = msg_dict.get('subject', 'New')
    # Create record
    return super().message_new(msg_dict, {
        'name': name,
        **(custom_values or {}),
    })
```

#### message_update

Called when email reply arrives:

```python
def message_update(self, msg_dict, update_vals=None):
    # Update record from email
    return super().message_update(msg_dict, {
        'description': msg_dict.get('body'),
        **(update_vals or {}),
    })
```

---

### Followers Management

#### message_subscribe

Add partners as followers (`message_subscribe(partner_ids=None, subtype_ids=None)`):

```python
# Subscribe partners
record.message_subscribe(partner_ids=[pid1, pid2])

# With specific subtypes
record.message_subscribe(
    partner_ids=[pid1],
    subtype_ids=[subtype_id],
)
```

#### message_unsubscribe

Remove followers (`message_unsubscribe(partner_ids=None)`):

```python
# Unsubscribe partners
record.message_unsubscribe(partner_ids=[pid1, pid2])

# Unsubscribe current user
record.message_unsubscribe(partner_ids=[self.env.user.partner_id.id])
```

---

### Logging Changes (Tracking)

Value tracking lives in `mail.track.mixin`, which `mail.thread` inherits, so `tracking=` works on any
`mail.thread` model. The value of `tracking` is a sequence: an integer orders the tracked values in the
message (`True` is still accepted). There is no per-subfield tracking.

```python
class MyModel(models.Model):
    _name = 'my.model'
    _inherit = ['mail.thread']

    name = fields.Char(tracking=True)
    state = fields.Selection([
        ('draft', 'Draft'),
        ('done', 'Done'),
    ], tracking=True)

    # Relational field, tracked with an explicit sequence
    partner_id = fields.Many2one('res.partner', tracking=1)
```

Tracking is skipped with `tracking_disable=True` or `mail_notrack=True` in the context.

Overridable hooks (`mail/models/mail_track_mixin.py`, `mail_thread.py`): `_track_get_fields`,
`_track_log` / `_track_log_get_default_body` / `_track_log_get_default_subtype` (logged message),
`_track_set_log_author`, `_track_set_log_message`, `_track_post_template` and
`_track_template_parameters` (template mails). `_track_subtype`, `_track_template`, `_message_track`
and `_track_set_author` no longer exist. `mail.tracking.value` lives in the `mail_tracking` module.

### Suggested subject

Inherit `mail.thread.subject.suggested` instead of `mail.thread` to suggest a subject in the small
composer (`_message_get_suggested_subject`); `crm.lead` does this.

### Blacklist

`mail.thread.blacklist` (already inherits `mail.thread`) adds `email_normalized`, `is_blacklisted` and
`message_bounce` for a model whose email field is named by `_primary_email` (default `'email'`);
`res.partner` uses it.

---

## Activities

### mail.activity.mixin

Add activity support:

```python
class MyModel(models.Model):
    _name = 'my.model'
    _inherit = ['mail.thread', 'mail.activity.mixin']

    name = fields.Char()
```

`mail.activity.mixin` has no `_inherit` of its own: pair it with `mail.thread` to get the chatter.
It adds `activity_ids`, `activity_state`, `activity_user_id`, `activity_plans_ids`, etc.

### Activity Methods

```python
# Schedule activity: activity_schedule(act_type_xmlid='', date_deadline=None, summary='',
# note='', activity_user_id_fname='', **act_values)
record.activity_schedule(
    'mail.mail_activity_data_todo',
    user_id=user.id,      # goes to act_values
    summary='Review this',
)

# Mark as done
activities = record.activity_ids
activities.action_done()

# Feedback
activities.action_feedback(feedback='Completed')

# From the record: activity_feedback / activity_unlink / activity_reschedule
record.activity_feedback(['mail.mail_activity_data_todo'], feedback='Done')
```

---

## Email Aliases

### mail.alias.mixin

Add email alias support:

```python
class MyModel(models.Model):
    _name = 'my.model'
    _inherit = ['mail.alias.mixin', 'mail.thread']

    name = fields.Char()
    # alias_id (required, _inherits mail.alias) is already defined by the mixin: do not redeclare it.

    def _alias_get_creation_values(self):
        values = super()._alias_get_creation_values()
        values['alias_model_id'] = self.env['ir.model']._get_id(self._name)
        if self.id:
            values['alias_defaults'] = str({'name': self.name})
        return values
```

`alias_defaults` is a `Text` holding a Python dict literal (default `'{}'`, validated with
`ast.literal_eval`); core code reads it with `literal_eval(self.alias_defaults or "{}")`.
For an optional alias use `mail.alias.mixin.optional`.

Create alias in data file:

```xml
<record id="my_alias" model="mail.alias">
    <field name="alias_name">my-model</field>
    <field name="alias_model_id" ref="model_my_model"/>
</record>
```

---

## UTM Mixin

### utm.mixin

Add campaign tracking:

```python
class MyModel(models.Model):
    _name = 'my.model'
    _inherit = ['utm.mixin']

    name = fields.Char()
```

The mixin already defines `campaign_id`, `source_id`, `medium_id` (do not redeclare them) and
`utm_reference` (a `Reference` field, also stored in the `odoo_utm_reference` cookie).

---

## Website Mixins

### website.published.mixin

Add website publishing:

```python
class MyModel(models.Model):
    _name = 'my.model'
    _inherit = ['website.published.mixin']

    name = fields.Char()
```

Requires the `website` module. The mixin defines `is_published`, `website_published` and `website_url`.

### website.seo.metadata

Add SEO metadata:

```python
class MyModel(models.Model):
    _name = 'my.model'
    _inherit = ['website.seo.metadata']

    name = fields.Char()
```

The mixin defines `website_meta_title`, `website_meta_description`, `website_meta_keywords`.

---

## Rating Mixin

### rating.mixin

Add customer rating:

```python
class MyModel(models.Model):
    _name = 'my.model'
    _inherit = ['rating.mixin', 'mail.thread']

    name = fields.Char()
```

### Rating Methods

```python
# Send rating request
record.rating_send_request(
    template=self.env.ref('my_module.my_rating_template'),   # a mail.template record
)  # rating_send_request(template, lang=False, force_send=True), from the rating module on mail.thread

# Get rating stats: a dict {'avg': float, 'total': int, 'percent': {1..5: float}}
stats = record.rating_get_stats()  # optional domain=
```

---

## Portal Access

### portal.mixin

Add customer portal access:

```python
class MyModel(models.Model):
    _name = 'my.model'
    _inherit = ['portal.mixin']

    name = fields.Char()
    partner_id = fields.Many2one('res.partner', 'Customer')
```

Override access:

```python
def _compute_access_url(self):
    super()._compute_access_url()
    for record in self:
        record.access_url = '/my/model/%s' % record.id
```

`get_portal_url(suffix=None, report_type=None, download=None, query_string=None, anchor=None,
share_token=True)` builds the URL; pass `share_token=False` to leave out the access token.

---

## Bus Notifications

Push a message from the server to open browsers with `_bus_send` (`bus.listener.mixin`, in the
`bus` addon). `res.users`, `res.partner`, `res.groups` and `mail.message` already inherit it.

```python
self.env.user._bus_send('my_module/progress', {'record_id': self.id, 'done': 40})

# toast in the web client, no JavaScript needed
self.env.user._bus_send('simple_notification', {
    'type': 'success',
    'title': self.env._("Import finished"),
    'message': self.env._("%s records created", len(records)),
})
```

- Messages leave at commit: nothing is sent when the transaction rolls back.
- `partner._bus_send(...)` reaches the active users of the partner, so a partner without a user gets
  nothing. Passing a partner to the low-level `bus.bus._sendone` is deprecated and logs a warning.
- Clients are subscribed to `broadcast`, their groups, their user and their partner. To use another
  record as a channel, inherit `bus.listener.mixin` on its model and add the record in an
  `ir.websocket._build_bus_channel_list` override **after checking access**: the channels in the
  request come from the browser.
- Never call `bus.bus._sendone` with a guessable string channel: anybody could listen to it.
- Payloads are JSON: send ids and let the client read the records with its own access rights.
- Receive them in JavaScript with the bus plugin (see the OWL guide).

---

## References

- Source: `addons/mail/models/` (`mail_thread.py`, `mail_track_mixin.py`, `mail_activity_mixin.py`,
  `mail_alias_mixin.py`), `addons/utm/models/utm_mixin.py`, `addons/portal/models/portal_mixin.py`,
  `addons/rating/models/`
