# Odoo 20 Reports Guide

## Coding Conventions

Use focused report/template filenames and stable descriptive XML IDs.

Guide for creating QWeb reports in Odoo 20: PDF/HTML reports, templates, and paper formats.

## Table of Contents

- [Report Basics](#report-basics)
- [Report Declaration](#report-declaration)
- [Report Templates](#report-templates)
- [Custom Reports](#custom-reports)
- [Paper Formats](#paper-formats)
- [Translatable Reports](#translatable-reports)
- [Barcodes](#barcodes)
- [QWeb Tips](#qweb-tips)

---

## Report Basics

Reports are written in HTML/QWeb. PDF rendering is done by a PDF engine that
ships as an addon: `base_report_wkhtmltox` (wkhtmltopdf) or
`base_report_paper_muncher`. `base` has no engine: the generic `qweb-pdf` type
uses the engine set in the `report.pdf_engine_default` system parameter and
renders HTML when none is installed. Install an engine addon on any database
that prints PDFs.

Reports consist of:

1. A **report action** (`ir.actions.report`)
2. A **QWeb template** for the report content

---

## Report Declaration

### No `<report>` Shortcut

Odoo 20 has no `<report>` tag (the XML loader only accepts `record`, `template`,
`menuitem`, `function`, `delete` and `asset`); a `<report .../>` element fails validation.
Always declare an `ir.actions.report` record.

### Using record Tag

```xml
<record id="my_report" model="ir.actions.report">
    <field name="name">My Report</field>
    <field name="model">my.model</field>
    <field name="report_type">qweb-pdf</field>
    <field name="report_name">my_module.my_template</field>
    <field name="print_report_name">'My Report - %s' % (object.name)</field>
    <field name="binding_model_id" ref="model_my_model"/>
    <field name="paperformat_id" ref="base.paperformat_euro"/>
</record>
```

### Report Attributes

| Attribute           | Description                               |
| ------------------- | ----------------------------------------- |
| `id`                | External identifier of the record         |
| `name`              | Report name                               |
| `model`             | Model for the report                      |
| `report_type`       | `qweb-pdf`, `qweb-html`, `qweb-text`; engine addons add `qweb-pdf-wkhtmltopdf` / `qweb-pdf-paper-muncher` to force an engine |
| `report_name`       | Technical name: XML id of the QWeb template |
| `print_report_name` | Python expression for filename            |
| `paperformat_id`    | Paper format (labelled "Paper Size")      |
| `binding_model_id`  | Model to show in Print menu               |
| `group_ids`         | Groups allowed to use report              |
| `multi`             | If True, don't show on form view          |
| `save_as_attachment`| Save the printed report as an attachment  |
| `attachment_use`    | Generate once, reprint from stored        |
| `attachment`        | Python expression for the attachment name |

`report_file` no longer exists: a `<field name="report_file">` fails the
install. Core reports keep `qweb-pdf` (for example `sale.action_report_saleorder`).

---

## Report Templates

### Template Variables

Report templates always have access to:

| Variable            | Description                                   |
| ------------------- | --------------------------------------------- |
| `docs`              | Records for the current report                |
| `doc_ids`           | List of ids for `docs`                        |
| `doc_model`         | Model name for `docs`                         |
| `time`              | Python `time` module                          |
| `user`              | User printing the report                      |
| `res_company`       | Current user's company                        |
| `web_base_url`      | Base URL for webserver                        |
| `context_timestamp` | Function to convert datetime to user timezone |

### Minimal Template

```xml
<template id="report_invoice">
    <t t-call="web.html_container">
        <t t-foreach="docs" t-as="o">
            <t t-call="web.external_layout">
                <div class="page">
                    <h2>Invoice</h2>
                    <p>Customer: <span t-field="o.partner_id.name"/></p>
                    <p>Total: <span t-field="o.amount_total"/></p>
                </div>
            </t>
        </t>
    </t>
</template>
```

### External Layout

Calling `web.external_layout` adds default header and footer. Pass the layout
inputs as attributes of the `t-call`, after setting them before the call:
`<t t-set>` children of a `t-call` do not reach the layout.

```xml
<t t-set="address">
    <div t-field="doc.partner_id" t-options='{"widget": "contact", "no_marker": True}'/>
</t>
<t t-call="web.external_layout" company="doc.company_id.sudo()" address="address">
    <div class="page">
        <!-- Your content here -->
    </div>
</t>
```

Without `company`, the layout takes it from `o.company_id` or `res_company`
(`o` falls back to `doc`). Core reports also pass `layout_document_title`,
`information_block` and `forced_vat` (see `sale.report_saleorder_document`).

#### Layout Variants

`web.external_layout` renders the layout chosen on the company
(`external_report_layout_id`), `web.external_layout_standard` by default.

| Layout                            | Description          |
| --------------------------------- | -------------------- |
| `web.external_layout_standard`    | Standard (default)   |
| `web.external_layout_wave`        | Wave                 |
| `web.external_layout_bubble`      | Bubble               |
| `web.external_layout_folder`      | Folder               |
| `web.external_layout_center`      | Centered             |
| `web.external_layout_dual`        | Dual                 |
| `web.external_layout_lines`       | Lines                |
| `web.external_layout_compact`     | Compact              |

`web.internal_layout` is the layout for internal reports.

---

## Custom Reports

For custom reports, create a report class that overrides `_get_report_values`:

```python
from odoo import models

class MyReport(models.AbstractModel):
    _name = 'report.my_module.my_template'
    _description = 'My Custom Report'

    def _get_report_values(self, docids, data=None):
        docs = self.env['my.model'].browse(docids)

        return {
            'doc_ids': docids,
            'doc_model': 'my.model',
            'docs': docs,
            'data': data,
            'my_custom_value': self._compute_custom(docs),
        }

    def _compute_custom(self, docs):
        # Custom computation
        return sum(doc.amount for doc in docs)
```

Use custom values in template:

```xml
<template id="my_template">
    <t t-call="web.html_container">
        <t t-foreach="docs" t-as="o">
            <t t-call="web.external_layout">
                <div class="page">
                    <h2>My Report</h2>
                    <p>Total: <span t-out="my_custom_value"/></p>
                </div>
            </t>
        </t>
    </t>
</template>
```

---

## Paper Formats

### Built-in Paper Formats

| Format                  | Size   |
| ----------------------- | ------ |
| `base.paperformat_euro` | A4     |
| `base.paperformat_us`   | Letter |

For another size (e.g. `Legal`), define a `report.paperformat` record with that `format`.

### Custom Paper Format

```xml
<record id="paperformat_my_format" model="report.paperformat">
    <field name="name">My Custom Format</field>
    <field name="default" eval="True"/>
    <field name="format">A4</field>
    <field name="page_height">297</field>
    <field name="page_width">210</field>
    <field name="orientation">Portrait</field>
    <field name="margin_top">40</field>
    <field name="margin_bottom">20</field>
    <field name="margin_left">7</field>
    <field name="margin_right">7</field>
    <field name="header_line" eval="False"/>
    <field name="header_spacing">35</field>
    <field name="dpi">90</field>
</record>
```

### Format Attributes

| Attribute        | Description                             |
| ---------------- | --------------------------------------- |
| `format`         | Paper size (A4, Letter, etc.) or Custom |
| `page_height`    | Page height in mm                       |
| `page_width`     | Page width in mm                        |
| `orientation`    | Portrait or Landscape                   |
| `margin_top`     | Top margin in mm                        |
| `margin_bottom`  | Bottom margin in mm                     |
| `margin_left`    | Left margin in mm                       |
| `margin_right`   | Right margin in mm                      |
| `header_line`    | Show header line                        |
| `header_spacing` | Header spacing in mm                    |
| `dpi`            | Resolution (default: 90)                |

---

## Translatable Reports

### Two-Template Approach

1. Main template (wrapper)
2. Translatable document template

```xml
<!-- Main template -->
<template id="report_saleorder">
    <t t-call="web.html_container">
        <t t-foreach="docs" t-as="doc">
            <t t-call="sale.report_saleorder_document" t-lang="doc.partner_id.lang"/>
        </t>
    </t>
</template>

<!-- Translatable template -->
<template id="report_saleorder_document">
    <!-- Re-browse with partner language -->
    <t t-set="doc" t-value="doc.with_context(lang=doc.partner_id.lang)" />
    <t t-call="web.external_layout">
        <div class="page">
            <div class="row">
                <div class="col-6">
                    <strong>Invoice address:</strong>
                    <div t-field="doc.partner_invoice_id" t-options='{"widget": "contact", "no_marker": True}'/>
                </div>
            </div>
        </div>
    </t>
</template>
```

### Language Attribute

Use `t-lang` to set language for a template section:

```xml
<t t-call="my.template" t-lang="'fr_FR'">
    <!-- Will be rendered in French -->
</t>

<t t-call="my.template" t-lang="doc.partner_id.lang">
    <!-- Will be rendered in partner's language -->
</t>
```

**Note**: `t-lang` is a Python expression (quote a literal code) and is only accepted on a
`t-call` node.

---

## Barcodes

### Embed Barcode

```xml
<img t-attf-src="/report/barcode/QR/{{ o.name }}?width=200&amp;height=200" alt="QR Code"/>
```

### Barcode Controller Parameters

| Parameter       | Values                                           |
| --------------- | ------------------------------------------------ |
| `barcode_type`  | `QR`, `Code128`, `EAN13`, `EAN8`, `UPCA`, ... (path segment, or query parameter with `/report/barcode/`) |
| `value`         | Barcode value (path segment, or query parameter) |
| `width`         | Width in pixels                                  |
| `height`        | Height in pixels                                 |
| `humanreadable` | `1` or `0` (show text below)                     |
| `quiet`         | `1` (default) or `0` (white margins)             |
| `barLevel`      | QR error correction: `L` (default), `M`, `Q`, `H` |
| `mask`          | Name of a QR mask drawn on top (from `get_available_barcode_masks`) |

An EAN code with a wrong check digit is printed as Code128. `width * height` over 1,200,000
raises an error. To embed the image in the document instead of calling the route, use the
`barcode` converter below.

### Example

```xml
<div class="page">
    <h2>Product: <span t-field="o.name"/></h2>
    <img
        t-attf-src="/report/barcode/?barcode_type=EAN13&amp;value={{ o.barcode }}&amp;width=600&amp;height=100&amp;humanreadable=1"
        alt="Barcode"/>
</div>
```

---

## QWeb Tips

### Directives

| Directive   | Description                                           |
| ----------- | ----------------------------------------------------- |
| `t-out`     | Escape and output value (`t-esc` / `t-raw` are removed) |
| `t-field`   | Output field value (formatted)                        |
| `t-if`      | Conditional display                                   |
| `t-elif`    | Else if condition                                     |
| `t-else`    | Else condition                                        |
| `t-foreach` | Loop over collection                                  |
| `t-as`      | Variable name for foreach                             |
| `t-set`     | Set variable                                          |
| `t-call`    | Call another template; parameters are attributes (`x="expr"`, `x.f="text {{expr}}"`, `x.translate="Text"`, `t-args`) |
| `t-lang`    | Set language for template                             |

`t-esc` and `t-raw` are unknown directives in Odoo 20: the value is not
rendered. Use `t-out`.

### Field Converters

`t-field` uses the converter of the field type; `widget` selects another one, and `t-out`
takes any value when `widget` is given:

```xml
<span t-field="o.date" t-options='{"format": "dd MMM yyyy"}'/>
<span t-out="total" t-options='{"widget": "monetary", "display_currency": o.currency_id}'/>
<div t-field="o.partner_id" t-options='{"widget": "contact", "fields": ["address", "phone"], "no_marker": True}'/>
<span t-field="o.hours" t-options-widget="'duration'" t-options-unit="'hour'" t-options-round="'minute'"/>
```

| Widget | Input | Options |
| ------ | ----- | ------- |
| `integer` | number | `format_decimalized_number` (`12.3k`), `precision_digits` |
| `float` | number | `precision`, `min_precision`, `decimal_precision` (name of a `decimal.precision`) |
| `monetary` | number | `display_currency` (record), `from_currency` + `date` + `company_id` (convert first), `decimal_places`, `label_price` (small decimals) |
| `float_time` | hours | None: `1.5` gives `01:30` |
| `time` | hours, 0 to 24 | `format`: `1.5` gives `1:30 AM` |
| `duration` | number | `unit` (of the value, default `second`), `round` (default `second`), `digital` (`01:30`), `format` (`long`, `short`, `narrow`), `add_direction` |
| `date` | date, datetime | `format` (LDML pattern such as `dd/MM/yyyy`) |
| `datetime` | datetime | `format`, `tz_name`, `date_only`, `time_only`, `hide_seconds` |
| `relative` | datetime | `now` (reference; required with `t-out`): "in 2 days" |
| `text` | string | None: line breaks become `<br>` |
| `html` | html | None: output as markup, not escaped |
| `selection` | key | `selection` (dict; required with `t-out`) |
| `many2one`, `many2many`, `one2many` | records | None: display names, comma-separated, read with sudo |
| `contact` | partner | `fields` (`name`, `address`, `phone`, `email` by default; also `city`, `country_id`, `website`, `vat`), `separator`, `no_marker`, `no_tag_br`, `phone_icons`, `country_image`, `null_text` |
| `image` | binary | `max_width`, `max_height`, `class`, `style`, `width`, `height`, `alt`, `preview_image` (other field), `qweb_img_raw_data` (embed instead of a `/web/image` URL) |
| `image_url` | URL | As `image`, without resizing |
| `barcode` | ASCII string | `symbology` (default `Code128`), `width`, `height`, `humanreadable`, `quiet`, `mask`, `img_style`, `img_class` ... |
| `qweb` | many2one to `ir.ui.view` | `values` (dict): renders that view |

- An unknown `widget` name falls back to plain escaped text, without an error.
- `t-field` is refused on `<t>`, on table parts except `<th>` (`table`, `thead`, `tbody`,
  `tfoot`, `tr`, `td`) and on list elements (`ul`, `ol`, `li`, `dl`, `dt`, `dd`): put a
  `<span>` inside.
- `t-options` must be on a node with `t-field`, `t-out` or `t-call`.
- A new converter is an `AbstractModel` named `ir.qweb.field.<name>` that inherits
  `ir.qweb.field` and overrides `value_to_html(value, options)`.

---

## References

- Source: [Odoo 20 documentation: `reports.rst`](https://github.com/odoo/documentation/blob/20.0/content/developer/reference/backend/reports.rst)
