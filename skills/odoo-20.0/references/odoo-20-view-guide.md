# Odoo 20 View Guide

## Coding Conventions

- Use model-first IDs such as `my_model_view_list` and matching dotted names
  such as `my.model.list`; name inherited views after the model and feature.
- Use `<list>` and `list,form` in normal Odoo 20 examples. Keep field order
  task-oriented and use direct modifier expressions rather than `attrs`.

Guide for creating views in Odoo 20: list, form, search, kanban, calendar, graph, pivot, and QWeb templates.

## Table of Contents

- [View Types](#view-types)
- [List Views](#list-views)
- [Form Views](#form-views)
- [Search Views](#search-views)
- [Kanban Views](#kanban-views)
- [Calendar Views](#calendar-views)
- [Graph Views](#graph-views)
- [Pivot Views](#pivot-views)
- [Settings Views](#settings-views)
- [Field Widgets](#field-widgets)
- [View Widgets](#view-widgets)
- [View Inheritance](#view-inheritance)
- [QWeb Templates](#qweb-templates)

---

## View Types

| Type     | Tag          | Description                    |
| -------- | ------------ | ------------------------------ |
| List     | `<list>`     | Table view (formerly `<tree>`) |
| Form     | `<form>`     | Single record view             |
| Search   | `<search>`   | Search/filter view             |
| Kanban   | `<kanban>`   | Card-based view                |
| Card     | `<card>`     | Card template record a kanban (`card_id`) or calendar popover can reference |
| Calendar | `<calendar>` | Calendar view                  |
| Graph    | `<graph>`    | Chart view                     |
| Pivot    | `<pivot>`    | Pivot table view               |
| Activity | `<activity>` | Activity view                  |
| QWeb     | `<template>` | HTML/PDF template              |

Icons: FontAwesome is gone. Use Material Symbols with
`<i class="oi" data-icon="person" role="img" aria-label="Customer"/>`
(`oi-filled` for the filled variant, `t-att-data-icon` when dynamic). In a view
arch, an icon needs a `title` / `aria-label` / `aria-labelledby` (on itself or a
parent), or text right next to it; otherwise the install logs `A <i> with data-icon
attribute (...) must have title in its tag, parents, descendants or have text`
(`odoo/addons/base/models/ir_ui_view.py:2379`). `aria-hidden="true"` alone does not
satisfy it: use it only on an icon that sits next to visible text. On buttons
use `icon="person"` (name only) and optionally `icon_class="oi-filled"`.
`fa fa-*` classes render blank.

Schema check: list, calendar, graph, pivot, search and activity archs are validated against
`odoo/addons/base/rng/*.rng`, so an unknown attribute there (even `data-*` on a list field)
makes the view invalid. Form, kanban, card and the x2many sub-views inside a form have no
schema: a misspelled attribute is silently ignored. A few attributes the web client reads are
still refused by the schema: `no_open` on a standalone `<list>`, `depth` and `icon_class` on
a search panel field.

Root attributes shared by most views: `js_class` (key of a view in the JS `views` registry),
`create` / `edit` / `delete` (default true), and `sample="1"` (list, kanban, graph, pivot:
show fake data behind the help text when there is no record).

---

## List Views

### Basic List View

```xml
<record id="my_model_view_list" model="ir.ui.view">
    <field name="name">my.model.list</field>
    <field name="model">my.model</field>
    <field name="arch" type="xml">
        <list>
            <field name="name"/>
            <field name="code"/>
            <field name="date"/>
        </list>
    </field>
</record>
```

### List View Options

```xml
<list editable="bottom" multi_edit="1" limit="80">
    <field name="name"/>
    <field name="code"/>
</list>
```

| Attribute | Effect |
| --------- | ------ |
| `editable` | `top` or `bottom`: inline editing; new rows are added there |
| `open_form_view` | With `editable` only: adds a button on each row to open the form |
| `multi_edit` | Edit a field on all selected rows; ignored when `edit` is false |
| `create`, `edit`, `delete`, `duplicate` | Default true; `duplicate` also needs `create` |
| `import`, `export_xlsx` | Default true; `0` hides Import records / Export All |
| `default_order` | `"date desc, id"`; without it a `widget="handle"` field gives the order |
| `default_group_by` | Comma-separated group-bys applied when the search has none |
| `expand` | Python expression (evaluated with the context): open the groups on load |
| `limit`, `groups_limit` | Records / groups per page (80 when nothing is set) |
| `count_limit` | Highest total counted before the pager shows `10000+` (default 10000) |
| `group_create`, `group_edit`, `group_delete` | Default true; creating a group also requires the list to be grouped by a many2one that is the first `default_group_by` |
| `action` + `type` | Clicking a row runs this action or method instead of opening the form |
| `decoration-*` | Row style (see [Decoration](#decoration)) |
| `string` | Deprecated, has no effect |

Column attributes: `optional`, `column_invisible` (hides the whole column; `invisible` only
empties the cell), `width="80px"`, `nolabel="1"` (no header text), `sum="Total"` / `avg="..."`
(footer value; the text is its tooltip), `readonly`, `widget`, `decoration-*`.

Other children of `<list>`:

| Child | Use |
| ----- | --- |
| `<header>` | Buttons above the list, shown when rows are selected; `display="always"` keeps one visible |
| `<control>` | In an x2many list: `<create string="Add a note" context="{...}"/>` rows and `<button>` replace the default "Add a line" |
| `<groupby name="partner_id">` | Fields and buttons shown on the group row when grouped by that many2one |
| `<button>`, `<widget>` | An extra column; consecutive buttons share one column |

### Stacked Columns

`<column>` stacks several fields in one list column (`name`, `string`,
`column_invisible`, `width`; at least one `<field>` child):

```xml
<list>
    <column string="Customer">
        <field name="partner_id"/>
        <field name="phone" optional="show"/>
    </column>
    <field name="date"/>
</list>
```

### Decoration

```xml
<list>
    <field name="state" decoration-success="state == 'done'"
                       decoration-warning="state == 'pending'"
                       decoration-danger="state == 'cancelled'"/>
    <field name="name"/>
</list>
```

| Decoration           | Description   |
| -------------------- | ------------- |
| `decoration-success` | Green         |
| `decoration-warning` | Yellow/Orange |
| `decoration-danger`  | Red           |
| `decoration-info`    | Blue          |
| `decoration-primary` | Primary color |
| `decoration-muted`   | Grey          |
| `decoration-bf`      | Bold font     |
| `decoration-it`      | Italic font   |

### Optional Fields

```xml
<list>
    <field name="name"/>
    <field name="description" optional="show"/>
    <field name="notes" optional="hide"/>
</list>
```

---

## Form Views

### Basic Form View

```xml
<record id="view_my_model_form" model="ir.ui.view">
    <field name="name">my.model.form</field>
    <field name="model">my.model</field>
    <field name="arch" type="xml">
        <form string="My Model">
            <sheet>
                <group>
                    <group>
                        <field name="name"/>
                        <field name="code"/>
                    </group>
                    <group>
                        <field name="active"/>
                        <field name="date"/>
                    </group>
                </group>
                <notebook>
                    <page string="Description">
                        <field name="description"/>
                    </page>
                    <page string="Notes">
                        <field name="notes"/>
                    </page>
                </notebook>
            </sheet>
        </form>
    </field>
</record>
```

### Form Attributes

```xml
<form string="My Model" create="false" edit="false" delete="false">
    ...
</form>
```

| Attribute | Effect |
| --------- | ------ |
| `create`, `edit`, `delete`, `duplicate` | Default true; hide the action when false |
| `disable_autofocus` | Do not focus the first field on opening |
| `dialog_size` | `sm`, `md`, `lg` or `xl` when the form opens in a dialog (an action context uses `small` ... `extra-large` instead) |

### Form Layout

| Element | Behavior |
| ------- | -------- |
| `<group col="4" string="Title">` | Grid, 2 columns by default; a labelled field takes 2. `colspan` on a child, `<newline/>` to break the row |
| `<separator string="..."/>` | Title over the full width of the group |
| `<label for="field_or_name"/>` | Required `for`; pair it with `nolabel="1"` on the field for custom layouts |
| `<div class="oe_button_box" name="button_box">` | Its buttons become stat buttons; not shown in a dialog |
| `<page name="..." string="..." autofocus="autofocus">` | `autofocus` opens this page first; `invisible` works on pages |
| `<footer>` | Dialog buttons, replacing Save/Discard; `replace="0"` keeps the default ones too |

### Field Attributes in a Form

| Attribute | Effect |
| --------- | ------ |
| `readonly`, `required`, `invisible` | Python expressions; without them the Python field attribute applies |
| `force_save="1"` | Save the value even though the field is readonly in the view |
| `default_focus="1"` | Focus this field on opening |
| `nolabel`, `colspan`, `placeholder`, `help` | Label, width, empty text, tooltip |
| `options` | Python dict read by the widget (see [Field Widgets](#field-widgets)) |
| `can_create`, `can_write` | On many2one / tags: allow creating or editing the target record |
| `mode="list,kanban"` | x2many: which sub-view to use; with both, list on desktop and kanban on mobile |
| `context`, `domain` | Passed to searches and to records created through the field |

### Buttons

```xml
<button name="action_done" type="object" string="Done" class="btn-primary" data-hotkey="d"
        confirm="Mark this record as done?" confirm-title="Confirm"
        confirm-label="Mark as Done" cancel-label="Keep Open"/>
```

| Attribute | Effect |
| --------- | ------ |
| `type` + `name` | `object` calls a public method of the model, `action` runs an action (id or `%(xmlid)d`) |
| `special` | `save` or `cancel` (labelled Discard by default) in a dialog; no method call |
| `confirm`, `confirm-title`, `confirm-label`, `cancel-label` | Confirmation dialog and its texts |
| `icon`, `icon_class` | Material Symbol name and its extra classes |
| `context`, `args` | Extra context; `args` is a JSON-like list appended to the method arguments |
| `data-hotkey` | Keyboard shortcut letter, used with the overlay key |
| `block-ui`, `debounce`, `help` | Block the screen while running, delay in ms, tooltip |

The view install fails when an `object` method does not exist, starts with `_` or is
`@api.private`.

### Chatter

`<chatter/>` must be a direct sibling of `<sheet>`, not a wrapper around it:

```xml
<form string="My Model">
    <sheet>
        <!-- Form content -->
    </sheet>
    <chatter/>
</form>
```

### Statusbar

```xml
<form string="My Model">
    <header>
        <button name="action_confirm" string="Confirm" type="object" invisible="state != 'draft'"/>
        <button name="action_done" string="Done" type="object" invisible="state != 'confirmed'"/>
        <field name="state" widget="statusbar" statusbar_visible="draft,confirmed,done"/>
    </header>
    <sheet>
        <!-- Form content -->
    </sheet>
</form>
```

---

## Search Views

### Basic Search View

```xml
<record id="view_my_model_search" model="ir.ui.view">
    <field name="name">my.model.search</field>
    <field name="model">my.model</field>
    <field name="arch" type="xml">
        <search string="Search My Models">
            <field name="name"/>
            <field name="code"/>
            <filter string="Active" name="active" domain="[('active','=',True)]"/>
            <filter string="Date" name="date" date="date"/>
            <separator/>
            <group>
                <filter string="State" name="state" context="{'group_by': 'state'}"/>
            </group>
        </search>
    </field>
</record>
```

### Date Filters

A `<filter>` with `date` renders a period picker; `end_date` names the end
field of a range and requires `date`. Both must be searchable date or datetime
fields. `default_period` preselects a period (`year`, `month`, `month-1`,
`first_quarter` ... `fourth_quarter`, `today`, `this_week`, `this_month`,
`this_quarter`, `this_year`, or `custom_<name of a child filter>`). Child
filters define a custom period list. `start_month`, `end_month`, `start_year`
and `end_year` are removed and rejected by the RNG
(`odoo-bin upgrade_code --script 20.0-00-search-date-filters` strips them).
A `<filter>` needs `name` or `string`; a filter without either is an RNG error.
Offsets such as `month-1` or `year+1` and comma-separated lists are accepted; without
`default_period` the current month is used.

```xml
<filter string="Deadline" name="date_deadline" date="date_deadline" default_period="this_month">
    <filter name="overdue" string="Overdue" domain="[('date_deadline', '&lt;', 'today')]"/>
</filter>
```

### Custom Filters

```xml
<search string="Search My Models">
    <field name="name"/>
    <field name="partner_id"/>

    <!-- Simple filter -->
    <filter string="Active" name="active" domain="[('active','=',True)]"/>

    <!-- Advanced filter -->
    <filter string="My Partners" name="my_partners" domain="[('partner_id.user_id', '=', uid)]"/>

    <!-- Separator -->
    <separator/>

    <!-- Group by (no string/expand: not in the 20 RNG) -->
    <group>
        <filter string="State" name="state" context="{'group_by': 'state'}"/>
        <filter string="Partner" name="partner_id" context="{'group_by': 'partner_id'}"/>
    </group>
</search>
```

### Search Fields and Default Values

`<field>` in a search view: `operator` (`ilike`, `child_of`, ...), `filter_domain`
(`"['|', ('name', 'ilike', self), ('code', 'ilike', self)]"`, wins over `operator`),
`domain` and `context` as usual. Turn an item on from an action context with
`search_default_<name>`: `1` for a filter, a value or id for a field, a number for a
group-by (its order), a comma-separated list of periods for a date filter.

### Search Panel

```xml
<searchpanel view_types="list,kanban">
    <field name="category_id" icon="folder" enable_counters="1"/>
    <field name="state" select="multi" enable_counters="1" expand="1"/>
</searchpanel>
```

`view_types` defaults to `kanban,list`; only one `<searchpanel>` is allowed.

| Attribute | Applies to | Effect |
| --------- | ---------- | ------ |
| `select="multi"` | - | Checkbox filter; without it the field is a single-choice category |
| `enable_counters` | both | Record count per value; disabled on categories when a filter has a `domain` |
| `expand` | both | Also show values that have no record |
| `limit` | both | Highest number of values (default 200, `0` for no limit) |
| `icon`, `color`, `string` | both | Header of the section |
| `hierarchize` | category | Parent/child tree (default 1) |
| `domain`, `groupby` | filter | Restrict the values / group them; `domain` on a category is an install error |

---

## Kanban Views

### Basic Kanban View

```xml
<record id="view_my_model_kanban" model="ir.ui.view">
    <field name="name">my.model.kanban</field>
    <field name="model">my.model</field>
    <field name="arch" type="xml">
        <kanban default_group_by="state">
            <field name="name"/>
            <field name="state"/>
            <templates>
                <t t-name="card">
                    <strong><field name="name"/></strong>
                    <field name="state"/>
                </t>
            </templates>
        </kanban>
    </field>
</record>
```

The whole card opens the record unless `can_open="0"`. The `oe_kanban_global_click` class
of older versions has no effect.

| Attribute | Effect |
| --------- | ------ |
| `default_group_by`, `default_order`, `limit`, `count_limit` | As for a list |
| `quick_create`, `quick_create_view` | Create in the column (default true, needs `create`); form view (XML id) used for it |
| `on_create` | `quick_create`, or an action XML id run by the New button |
| `group_create`, `group_edit`, `group_delete` | Column actions, default true |
| `records_draggable`, `groups_draggable` | Drag cards / columns, default true |
| `can_open` | `0`: clicking a card does nothing |
| `action` + `type` | Clicking a card runs this action or method |
| `highlight_color` | Integer field that colors the card |

`<progressbar field="kanban_state" colors='{"done": "success", "blocked": "danger"}'
sum_field="amount_total" help="..."/>` adds the bar in the column header. `colors` is JSON.

### Kanban with Colors

```xml
<kanban default_group_by="state" highlight_color="color">
    <field name="name"/>
    <field name="color"/>
    <field name="state"/>
    <templates>
        <t t-name="card">
            <field name="name"/>
        </t>
    </templates>
</kanban>
```

### Separate Card View

A kanban can point at a `<card>` view of the same model with `card_id`; the
`<card>` arch holds the `<field>` list and `<templates>` (`menu`, `card`). The
inline `<t t-name="card">` form above stays valid.

```xml
<record id="my_model_view_card" model="ir.ui.view">
    <field name="name">my.model.card</field>
    <field name="model">my.model</field>
    <field name="arch" type="xml">
        <card>
            <field name="name"/>
            <templates>
                <t t-name="card">
                    <field name="name"/>
                </t>
            </templates>
        </card>
    </field>
</record>

<record id="my_model_view_kanban_card" model="ir.ui.view">
    <field name="name">my.model.kanban.card</field>
    <field name="model">my.model</field>
    <field name="arch" type="xml">
        <kanban card_id="%(my_model_view_card)d"/>
    </field>
</record>
```

---

## Calendar Views

### Calendar View

```xml
<record id="view_my_model_calendar" model="ir.ui.view">
    <field name="name">my.model.calendar</field>
    <field name="model">my.model</field>
    <field name="arch" type="xml">
        <calendar string="My Calendar" date_start="date_start" date_stop="date_stop">
            <field name="name"/>
            <field name="user_id"/>
        </calendar>
    </field>
</record>
```

| Attribute | Effect |
| --------- | ------ |
| `date_start` | Start field, required |
| `date_stop` | End field (default: `date_start`) |
| `all_day` | Boolean field: show the event as all-day |
| `color` | Field that gives the event color |
| `create_name_field` | Field filled by the quick-create title (default: the record name) |
| `scales`, `mode` | Allowed scales out of `day,week,month,year`; scale on opening (default `week`) |
| `event_open_popup` | Open the event in a dialog instead of the form page |
| `form_view_id`, `quick_create_view_id` | Form view ids for editing and for quick creation |
| `quick_create` | Default true; `0` opens the full form on click |
| `multi_create_view` | Form view used to create records on several days at once (month scale, desktop) |
| `aggregate` | `field` or `field:sum`: total shown next to each side-panel filter |
| `schedule` | Side panel with unscheduled records to drag onto the calendar (needs `edit`) |
| `event_limit` | Events per day before "+ more" (default 5) |
| `hide_date`, `hide_time`, `show_unusual_days` | Hide the date / time; grey out non-working days |
| `month_overflow`, `show_date_picker` | Default true: days of adjacent months; mini calendar |

Side-panel filters come from the `<field>` children:

```xml
<field name="user_id" filters="1" color="color" avatar_field="avatar_128"/>
<field name="partner_ids" write_model="my.calendar.filter" write_field="partner_id"
       filter_field="is_checked" avatar_field="avatar_128"/>
```

`write_model` / `write_field` store the values each user added, `filter_field` whether each
one is ticked.

`date_delay` is removed (RNG error); there is no `date_end` attribute. A
`<popover card_id="%(xmlid)d">` child (with `<field>` children and optional
`<templates>`) customises the event popover.

---

## Graph Views

### Graph View

```xml
<record id="view_my_model_graph" model="ir.ui.view">
    <field name="name">my.model.graph</field>
    <field name="model">my.model</field>
    <field name="arch" type="xml">
        <graph string="Sales Analysis" type="bar">
            <field name="date" interval="month" type="row"/>
            <field name="product_id" type="col"/>
            <field name="price_total" type="measure"/>
        </graph>
    </field>
</record>
```

| Attribute | Effect |
| --------- | ------ |
| `type` | `bar` (default), `line` or `pie` |
| `stacked` | Bars stacked (default true) |
| `order` | `ASC` / `DESC`: sort by the measure |
| `cumulated` | Line chart: running total |
| `cumulated_start` | Start the running total from the records before the period filtered on |
| `disable_linking` | Clicking does not open the records |

The last `type="measure"` field is the active measure (record count without one). Fields of
any other `type` are group-bys. `invisible="1"` removes a field from the measure menu.

---

## Pivot Views

### Pivot View

```xml
<record id="view_my_model_pivot" model="ir.ui.view">
    <field name="name">my.model.pivot</field>
    <field name="model">my.model</field>
    <field name="arch" type="xml">
        <pivot string="Sales Analysis">
            <field name="date" interval="month" type="row"/>
            <field name="product_id" type="col"/>
            <field name="price_total" type="measure"/>
        </pivot>
    </field>
</record>
```

Attributes: `default_order="price_total desc"` (sort by a measure), `display_quantity="1"`
(add the Count measure next to the declared ones), `disable_linking="1"` (cells do not open
the records). On a `<field>`: `type` (`row`, `col`, `measure`), `interval`, `widget`,
`invisible="1"` to drop it from the measures.

---

## Settings Views

Settings inherit `base.res_config_settings_view_form` and add an `<app>`:

```xml
<record id="res_config_settings_view_form" model="ir.ui.view">
    <field name="name">res.config.settings.view.form.inherit.my.module</field>
    <field name="model">res.config.settings</field>
    <field name="inherit_id" ref="base.res_config_settings_view_form"/>
    <field name="arch" type="xml">
        <xpath expr="//form" position="inside">
            <app string="My App" name="my_module" groups="my_module.group_manager">
                <block title="Orders" name="orders_block">
                    <setting id="validation" string="Validation" company_dependent="1"
                             help="Orders above the limit need an approval.">
                        <field name="order_validation"/>
                        <div invisible="not order_validation">
                            <label for="order_limit"/>
                            <field name="order_limit"/>
                        </div>
                    </setting>
                </block>
            </app>
        </xpath>
    </field>
</record>
```

| Element | Attributes |
| ------- | ---------- |
| `<app>` | `name` (module; its icon is `/<name>/static/description/icon.png`), `string`, `logo`, `notApp="1"` (not rendered: for technical modules whose app is not installed) |
| `<block>` | `title`, `help` |
| `<setting>` | `string`, `help`, `documentation` (link), `company_dependent="1"` (company icon in a multi-company database), `info`, `title`, `type="header"` |

A `<field>` that is the first child of a `<setting>` goes to the left (usually the checkbox)
and gives the label; its own `string` wins over the one of the setting. Everything else goes
below. The Python side (`config_parameter`, `related`, `implied_group`, `module_*`) is in the
[development guide](./odoo-20-development-guide.md#settings-page).

---

## Field Widgets

`widget="name"` is looked up as `<js_class>.<name>`, then `<view type>.<name>`, then `<name>`.
A widget used on a type it does not support only logs a console warning. Options go in
`options="{'key': value}"`; the entries marked *attr* are attributes of the `<field>`.

| Widget | Field types | Options worth knowing |
| ------ | ----------- | --------------------- |
| `badge` | selection, many2one, char | `color_field` (integer), or `decoration-*` attrs |
| `badges_selection` | selection | `badge_limit`, `icon_mapping`, `allowed_selection_field` |
| `badges_many2one` | many2one | `badge_limit`, `related_icon_field`, `default_icon` |
| `radio` | selection, many2one | `horizontal` |
| `filterable_selection` | selection | `whitelisted_values`, `blacklisted_values`, `whitelist_fname` |
| `label_selection` | selection | `classes`: `{'draft': 'info'}` |
| `state_selection` | selection | `hide_label: False` shows the text; `legend_<value>` fields rename the values |
| `statusbar` | selection, many2one | `clickable` (off unless set), `fold_field`; *attr* `statusbar_visible` |
| `priority` | selection | Stars |
| `boolean_toggle`, `boolean_favorite`, `boolean_icon` | boolean | `boolean_icon`: `icon`, `icon_class` |
| `many2one` | many2one | `no_open`, `no_create`, `no_quick_create`, `no_create_edit`, `create_name_field`, `search_threshold` |
| `many2one_avatar`, `many2one_avatar_user` (mail) | many2one | As `many2one`; avatar next to the name |
| `many2many_tags` | many2many, one2many | `color_field`, `no_create`, `no_quick_create`, `no_create_edit`, `tag_limit`, `on_tag_click` (`edit_color` / `open_form`) |
| `many2many_tags_avatar`, `many2many_avatar_user` (mail) | many2many | As `many2many_tags` |
| `many2many_checkboxes` | many2many | - |
| `many2many_binary`, `many2one_binary` | many2many / many2one to `ir.attachment` | `accepted_file_extensions`; `number_of_files` (many2many) |
| `reference` | reference, char | `hide_model`, `model_field` |
| `statinfo` | numbers, char, many2one, one2many | Stat button value: `label_field`; *attr* `nolabel`, `string` |
| `monetary` | monetary, float, integer | `currency_field`, `no_symbol`, `hide_trailing_zeros` |
| `float`, `integer` | float / integer | `digits` (float), `step`, `human_readable`, `enable_formatting`, `min`, `max` (integer) |
| `float_time` | float | `show_seconds`, `numeric`, `unit` (`hours`, `minutes`, `seconds`) |
| `float_factor`, `float_toggle` | float | `factor`; toggle also `range`, `force_button` |
| `percentage`, `percentpie` | float, integer | `digits`, `no_symbol` (percentage) |
| `progressbar` | integer, float | `max_value` (a field name; 100 without it); *attr* `title` |
| `gauge` | integer, float | `max_field` (a field name; not the `max_value_field` Studio shows), `max_value`, `title` |
| `date`, `datetime` | date, datetime | `min_date`, `max_date`, `min_precision`, `max_precision`, `warning`; datetime: `rounding`, `show_time`, `show_seconds` |
| `daterange` | date, datetime | `start_date_field` or `end_date_field` (the other bound), `always_range` |
| `relative_date` | date, datetime | "In 3 days" (`remaining_days` in 19); `classes` |
| `timezone_mismatch` | selection (timezone) | `tz_offset_field` (default `tz_offset`), `mismatch_title` |
| `image` | binary, many2one | `size: [w, h]`, `preview_image`, `zoom`, `convert_to_webp`, `accepted_file_extensions`, `img_class` |
| `image_url`, `attachment_image` | char / many2one | `image_url`: `size` |
| `signature` | binary | `full_name` (name field), `default_font`, `size`, `preview_image` |
| `binary`, `pdf_viewer` | binary | `accepted_file_extensions`, `allowed_mime_type`; *attr* `filename` (char field) |
| `text`, `char` | text, char | `line_breaks`, `placeholder_field`; *attr* `rows`; char: *attr* `password` |
| `email`, `phone`, `url` | char | `url`: `website_path`, *attr* `text`; `phone`: `formatted_field` |
| `CopyClipboardChar`, `CopyClipboardURL`, `CopyClipboardButton` | char | Button: `btn_class`, `icon`; *attr* `disabled` |
| `ace` / `code` | text, html | `mode` (`xml`, `python`, ...) |
| `domain` | char, text | `model` (a name, or the field holding it), `in_dialog`, `foldable`, `count_limit` |
| `field_selector` | char | `model`, `follow_relations` |
| `color` | char | Hex color input |
| `color_picker`, `kanban_color_picker` | integer | Palette index; the kanban one saves at once |
| `handle` | integer | Drag to reorder; also sets the default order |
| `html` (html_editor) | html | Rich text editor |
| `statusbar_duration`, `kanban_activity`, `list_activity` (mail) | many2one / one2many | Time per stage; next activities |

Renamed or merged since 19: `remaining_days` -> `relative_date`; `selection_badge`,
`selection_badge_icons` and `selection_badge_with_filter` -> `badges_selection`; the
`kanban.*` variants are now `card.*`.

---

## View Widgets

`<widget name="..."/>` adds a component that is not bound to one field:

| Name | Attributes |
| ---- | ---------- |
| `web_ribbon` | `title` (or `text`), `bg_color` (default `text-bg-success`), `tooltip`, `invisible` |
| `attach_document` | `string`, `action` (method called with `attachment_ids`), `highlight`; option `accepted_file_extensions`. Saves the record first |
| `signature` | `string`, `signature_field` (default `signature`), `full_name` (name field), `highlight` |
| `documentation_link` | `path` (URL or documentation path), `label`, `icon` |
| `notification_alert` | None: warns when the browser blocks notifications |
| `week_days` | None: needs the boolean fields `sun` ... `sat` on the model |

```xml
<widget name="web_ribbon" title="Archived" bg_color="text-bg-danger" invisible="active"/>
```

---

## View Inheritance

### Extend View

```xml
<record id="view_my_model_form_inherit" model="ir.ui.view">
    <field name="name">my.model.form.inherit</field>
    <field name="model">my.model</field>
    <field name="inherit_id" ref="view_my_model_form"/>
    <field name="arch" type="xml">
        <xpath expr="//field[@name='name']" position="after">
            <field name="new_field"/>
        </xpath>
    </field>
</record>
```

### Position Options

| Position     | Description       |
| ------------ | ----------------- |
| `inside`     | Inside element    |
| `replace`    | Replace element   |
| `before`     | Before element    |
| `after`      | After element     |
| `attributes` | Modify attributes |
| `move`       | On a child of the above: move an existing node here |

`position="replace" mode="inner"` replaces the content and keeps the node. With the default
(outer) mode, `$0` as the text of an element puts the original node back inside the new one.

### Example: Add Field

```xml
<xpath expr="//field[@name='name']" position="after">
    <field name="new_field"/>
</xpath>
```

### Example: Replace Field

```xml
<xpath expr="//field[@name='name']" position="replace">
    <field name="name" widget="char" required="1"/>
</xpath>
```

### Example: Modify Attributes

```xml
<xpath expr="//field[@name='name']" position="attributes">
    <attribute name="required">True</attribute>
    <attribute name="class" add="fw-bold" remove="text-muted" separator=" "/>
    <attribute name="invisible" add="state == 'done'" separator="or"/>
</xpath>
```

`add` / `remove` keep the rest of the value. On a Python attribute (`invisible`,
`decoration-*`, ...) `separator` must be `and` or `or`; elsewhere it defaults to `,`.

### Example: Move a Field

```xml
<xpath expr="//group[@name='right']" position="inside">
    <xpath expr="//field[@name='date']" position="move"/>
</xpath>
```

---

## QWeb Templates

### Basic Template

```xml
<template id="my_template" name="My Template">
    <div class="my-class">
        <h1>Hello World</h1>
    </div>
</template>
```

### Template Inheritance

```xml
<template id="my_template_inherit" inherit_id="my_template" name="My Template Inherit">
    <xpath expr="//div[@class='my-class']" position="inside">
        <p>This is inherited content</p>
    </xpath>
</template>
```

### QWeb Directives

| Directive   | Description                                     |
| ----------- | ----------------------------------------------- |
| `t-out`     | Escape and output (`t-esc` and `t-raw` are removed) |
| `t-field`   | Output formatted field                          |
| `t-if`      | Conditional                                     |
| `t-elif`    | Else if                                         |
| `t-else`    | Else                                            |
| `t-foreach` | Loop                                            |
| `t-as`      | Loop variable                                   |
| `t-set`     | Set variable                                    |
| `t-call`    | Call template; parameters are attributes        |
| `t-att-*`   | Set attribute                                   |

---

`t-esc` / `t-raw` are unknown directives: ignored (empty output) in templates
and an install error (`Forbidden owl directive used in arch`) in kanban, card,
form and calendar archs. Use `t-out`.

### Calling Templates

Parameters are attributes of `<t t-call>`: `name="python_expr"`,
`name.f="text {{expr}}"` (format string), `name.translate="Literal"`
(translatable text), `t-args="dict"`. `<t t-set>` children no longer reach the
callee; put the `t-set` before the call and pass it by name. The body is still
available as `<t t-out="0"/>`. `t-call` must be on a `<t>` element.

```xml
<t t-set="title" t-value="'Order %s' % doc.name"/>
<t t-call="my_module.my_layout" partner="doc.partner_id" title="title"
   label.translate="Total">
    <p>Body, rendered in the callee with t-out="0"</p>
</t>
```

## References

- Odoo 20 official documentation
