# Odoo 20 Testing Guide

Guide for testing Odoo 20: Python unit tests, JS tests, and tours (integration tests).

## Table of Contents
- [Test Types](#test-types)
- [Python Tests](#python-tests)
- [Test Classes](#test-classes)
- [Test Decorators](#test-decorators)
- [Test Selection](#test-selection)
- [JS Tests](#js-tests)
- [Integration Tests (Tours)](#integration-tests-tours)
- [Performance Testing](#performance-testing)
- [Best Practices](#best-practices)

---

## Test Types

Odoo has three kinds of tests:

| Type | Purpose |
|------|---------|
| **Python unit tests** | Test model business logic |
| **JS unit tests** | Test JavaScript code in isolation |
| **Tours** | Integration testing (Python + JS together) |

---

## Python Tests

### Test Structure

Create a `tests` sub-package in your module:

```
your_module/
├── ...
├── tests/
│   ├── __init__.py
│   ├── test_bar.py
│   └── test_foo.py
```

**Important**: Import test modules from `tests/__init__.py`; the file must be named
`test_*.py` and the test class must be defined in it. Test methods inherited from a parent
test class are not collected unless the class sets `allow_inherited_tests_method = True`.

```python
# tests/__init__.py
from . import test_foo, test_bar
```

### Test Methods

Test methods must start with `test_`:

```python
class TestModelA(TransactionCase):
    def test_some_action(self):
        record = self.env['model.a'].create({'field': 'value'})
        record.some_action()
        self.assertEqual(record.field, expected_value)
```

---

## Test Classes

### TransactionCase

Most common test class. Each test runs in its own transaction, rolled back at the end.

```python
from odoo.tests import TransactionCase

class TestMyModel(TransactionCase):
    def test_create_record(self):
        record = self.env['my.model'].create({'name': 'Test'})
        self.assertTrue(record.id)
        self.assertEqual(record.name, 'Test')
```

`TransactionCase` creates shared records once in `setUpClass`; each test then runs in a
savepoint that is rolled back:

```python
class TestMyModel(TransactionCase):
    @classmethod
    def setUpClass(cls):
        super().setUpClass()
        cls.partner = cls.env['res.partner'].create({'name': 'Shared partner'})
```

`SingleTransactionCase` (one transaction for all tests, order-dependent) was removed in
Odoo 20: use `TransactionCase` with `setUpClass`.

### BaseCommon

For tests in your own addons start from `BaseCommon` (`odoo.addons.base.tests.common`), with
mail side effects switched off. **Changed in 20:** `setUpClass` still runs as the superuser, but
every test method runs as `cls._test_user`, a user created with the groups in
`_test_user_groups` (default `('base.group_user',)`: a plain internal user, who cannot even
create a `res.partner`). `self.env` and every recordset attribute are rebound to that user before
each test (`odoo/addons/base/tests/common.py:16`, `_callSetUp`). List the groups the flow needs;
`_test_user_groups = None` keeps the superuser, which core uses only as a temporary FIXME. The
`TransactionCaseWithUserDemo` / `HttpCaseWithUserDemo` variants in the same module add the
demo users (only available when demo data is loaded).

```python
from odoo.addons.base.tests.common import BaseCommon

class TestMyModel(BaseCommon):
    _test_user_groups = ('base.group_user', 'base.group_partner_manager', 'my_module.group_manager')

    @classmethod
    def setUpClass(cls):
        super().setUpClass()
        cls.thing = cls.env['my.model'].create({'name': 'A'})  # created as superuser

    def test_create(self):
        record = self.env['my.model'].create({'name': 'B'})  # runs as cls._test_user
        self.assertEqual(record.create_uid, self._test_user)
```

### HttpCase

For web-related tests. Starts a browser (headless Chrome by default).

```python
from odoo.tests import HttpCase

class TestWebsite(HttpCase):
    def test_homepage(self):
        self.url_open('/hello')
```

---

## Test Decorators

### tagged

Add or remove tags from test classes.

```python
from odoo.tests import TransactionCase, tagged

@tagged('-standard', 'nice')
class NiceTest(TransactionCase):
    pass
```

### Default Tags

- `standard` - Default tag (selected by `--test-tags`)
- `post_install` - Run after all modules are installed (default in Odoo 20)
- `at_install` - Run right after the module is installed (opt-in)

Every test class gets `standard` and `post_install`; `@tagged('-at_install', 'post_install')`
is therefore redundant. Opt into `at_install` only when the test must run before later
modules are loaded, and say why:

```python
@tagged('at_install', '-post_install')
class TestBeforeOtherModules(TransactionCase):
    def test_something(self):
        pass
```

A class that is both or neither of `at_install` / `post_install` only logs a warning, and an
`HttpCase` that is not `post_install` also warns. Tags are inherited by subclasses.

---

## Test Selection

### By Tag

```bash
# Run only nice tests
odoo-bin --test-tags nice

# Run nice and standard tests
odoo-bin --test-tags nice,standard

# Run standard except slow
odoo-bin --test-tags standard,-slow
```

### By Module

```bash
# Run only sale module tests
odoo-bin --test-tags /sale

# Run sale module but not slow tests
odoo-bin --test-tags '/sale,-slow'

# Run stock or slow tests
odoo-bin --test-tags '-standard, slow, /stock'
```

### By Specific Test

```bash
# Run specific test function
odoo-bin --test-tags .test_supplier_invoice

# Equivalent (full path)
odoo-bin --test-tags /account:TestAccount.test_supplier_invoice
```

### Tag Format

```
[-][tag][/module][:class][.method]
```

| Prefix | Meaning |
|--------|---------|
| `-` | Deselect/remove tag |
| `+` | Select/add tag (implicit, optional) |
| `/module` | Specific module |
| `:class` | Specific class |
| `.method` | Specific method |

---

## Test Utilities

### browse_ref

Browse an external ID:

```python
record = self.browse_ref('base.user_admin')
self.assertEqual(record.login, 'admin')
```

### ref

Get database ID from external ID:

```python
user_id = self.ref('base.user_admin')
```

### Form

Helper for testing form views (`odoo.tests.Form`; the old `odoo.tests.common.Form` attribute
was removed):

```python
from odoo.tests import Form

with Form(self.env['sale.order']) as form:
    form.partner_id = self.partner
    form.date_order = '2023-01-01'
    with form.order_line.new() as line:
        line.product_id = self.product
        line.product_uom_qty = 10

order = form.save()
```

### Assertions and capture helpers

All in `odoo.tests.common`; `TransactionCase` provides the methods.

| Helper | Use |
|--------|-----|
| `self.assertRecordValues(records, [{...}, ...])` | Compare a recordset with a list of dicts, in order. x2many as list of ids, many2one as id, `None` for empty |
| `RecordCapturer(self.env['my.model'], domain)` | `with ... as capture:` then `capture.records` holds the records created inside the block |
| `self.assertQueryCount(n)` / `self.assertQueries([...])` | Number, or text, of the SQL queries |
| `self.assertXMLEqual(a, b)` / `assertHTMLEqual` | Compare markup, ignoring formatting |
| `self.debug_mode()` | Run as in developer mode (`base.group_no_one`) |
| `@users('login1', 'login2')` | Run the test once per user |
| `can_import('lib')` | With `unittest.skipUnless`, for an optional dependency |
| `self.make_jsonrpc_request(route, params)` | `HttpCase`: call a `type='jsonrpc'` route, returns the result, raises `JsonRpcException` |

```python
from odoo.tests.common import RecordCapturer

with RecordCapturer(self.env['mail.message'], [('model', '=', 'my.model')]) as capture:
    self.record.action_confirm()
self.assertRecordValues(self.record, [{'state': 'confirmed', 'user_id': self.user.id}])
self.assertEqual(len(capture.records), 1)
```

- Assert on the records the test created, not on table totals: other modules and demo data add rows.
- Never name a test method `test_sequence`, `test_tags` or `test_module`: Odoo reads these attributes to
  order and select tests, and the whole run stops with a `TypeError`.
- `self.url_open(url, json={})` sends a `GET`, because the body is empty: pass `method='POST'`.

---

## JS Tests

Odoo uses Hoot for JS unit testing (QUnit and the `web.qunit_suite_tests` bundle are gone).
Test files go in `static/tests/`, are named `*.test.js`, and are loaded through the
`web.assets_unit_tests` bundle:

```python
'assets': {
    'web.assets_unit_tests': [
        'your_module/static/tests/**/*.test.js',
    ],
},
```


```
your_module/
└── static/
    └── tests/
        └── my_test.test.js
```

```javascript
import { describe, expect, test } from "@odoo/hoot";
import { defineModels, fields, models } from "@web/../tests/web_test_helpers";

class MyModel extends models.Model {
    name = fields.Char();
}

defineModels([MyModel]);

describe("My Module", () => {
    test("my test", async () => {
        expect(true).toBe(true);
        // Test code here
    });
});
```

Notes: pair every "absence" assertion with a positive one so the test cannot pass on an
empty page; use `freezeTime()` / `advanceTime()` from `@odoo/hoot` for debounced or timed
code; templates written with `xml` in tests follow the OWL 3 rule and name component members
with `this.` (`t-on-click="this.onClick"`).

**Running them (new in 20).** `--test-tags /your_module` also runs the module's hoot tests:
`web`'s `WebSuite` and `MobileWebSuite` are `odoo.tests.CrossModule` tests that receive the
selected modules and filter the suite to them (`addons/web/tests/test_js.py:191-217`). They
need Chrome and the Python package `websocket-client`; without it each one logs
`websocket-client module is not installed`, is skipped, and still counts in the
`0 failed, 0 error(s) of N tests` summary. Grep the log for that warning before calling the
JS tests green. In a browser: `/web/tests?id=<module hash>` or the module filter in the hoot UI.

---

## Integration Tests (Tours)

Tours simulate real user scenarios in the browser.

### Tour Structure

```
your_module/
├── static/
│   └── tests/
│       └── tours/
│           └── my_tour.js
├── tests/
│   ├── __init__.py
│   └── test_my_tour.py
└── __manifest__.py
```

### Register Tour (JavaScript)

```javascript
import { registry } from "@web/core/registry";
import { stepUtils } from "@web_tour/tour_utils";

registry.category("web_tour.tours").add("my_tour", {
    url: "/odoo",
    steps: () => [
        // Step 1: Show apps menu
        stepUtils.showAppsMenuItem(),
        // Step 2: Click on app
        {
            trigger: '.o_app[data-menu-xmlid="my_module.menu_root"]',
            run: "click",
        },
        // Step 3: Fill form
        {
            trigger: 'input[name="name"]',
            run: "edit My record",
        },
        // Step 4: Verify
        {
            trigger: ".o_data_row:first",
            run() {
                // Assertions here
            },
        },
    ],
});
```

`steps` is a function returning the array. A step that triggers a full page load needs
`expectUnloadPage: true`. A step without `run` only waits for its trigger to exist.
Triggers use hoot selectors (CSS plus `:contains()`, `:first`, `:eq()`, `:text()`...), not jQuery.

### Add to Manifest

```python
'assets': {
    'web.assets_tests': [
        'your_module/static/tests/tours/my_tour.js',
    ],
},
```

### Start Tour (Python)

```python
from odoo.tests import HttpCase

class TestMyTour(HttpCase):
    def test_my_tour(self):
        self.start_tour("/odoo", "my_tour", login="admin")
```

### Tour Step Options

| Option | Description |
|--------|-------------|
| `trigger` | Selector/element to run action on |
| `run` | Action to perform (see helpers below) |
| `isActive` | Array of conditions (mobile, enterprise, auto/manual) |
| `content` | Tooltip content |
| `tooltipPosition` | `top`, `right`, `bottom`, or `left` |
| `timeout` | Wait time in ms (default: 10000) |
| `expectUnloadPage` | `true` when the step reloads or navigates the page |

### Run Actions

| Action | Description |
|--------|-------------|
| `click` | Clicks the element |
| `dblclick` | Double-clicks the element |
| `drag_and_drop {target}` | Drags to target |
| `edit {content}` | Clears and fills |
| `editor {content}` | WYSIWYG editor fill |
| `fill {content}` | Fills the element |
| `hover` | Hovers over element |
| `press {content}` | Keyboard input |
| `range {content}` | Range slider value |
| `select {value}` | Select by value |
| `selectByIndex {index}` | Select by index |
| `selectByLabel {label}` | Select by label |
| `check` | Checks checkbox |
| `uncheck` | Unchecks checkbox |
| `clear` | Clears input |

### Run Tour from Browser

```javascript
odoo.startTour("tour_name", { mode: "manual" });
```

Load the page with the `?debug=tests` URL parameter (for example `/odoo?debug=tests`) so
test tours are registered.

### Debug Tours

```python
# Watch mode (opens Chrome window)
self.start_tour("/odoo", "my_tour", watch=True)

# Debug mode (opens devtools)
self.start_tour("/odoo", "my_tour", debug=True)
```

### Onboarding Tours

Onboarding tours are interactive guides for users.

Create a `web_tour.tour` record (fields: `name`, `url` defaulting to `/odoo`, `sequence`,
`rainbow_man_message`):

```xml
<record id="my_tour" model="web_tour.tour">
    <field name="name">my_tour</field>
    <field name="sequence">10</field>
    <field name="rainbow_man_message">Great job!</field>
</record>
```

Register the steps with `registry.category("web_tour.tours")` as above and add to manifest:

```python
'data': [
    'data/my_tour.xml',
],
'assets': {
    'web.assets_backend': [
        'your_module/static/src/tours/my_tour.js',
    ],
},
```

---

## Performance Testing

### Query Count Testing

Use `assertQueryCount` in dedicated performance tests, decorated with `@warmup` so caches
are populated first (counts from a cold run are not stable):

```python
from odoo.tests import warmup

@warmup
def test_query_count(self):
    with self.assertQueryCount(11):
        do_something()
```

### Per-System Limits

```python
with self.assertQueryCount(__system__=1211):
    do_something()
```

---

## Best Practices

### Regression and error-path coverage

Every reproducible bug fix should include a test that fails before the fix and passes afterward. New behavior should cover its success path and important error paths.

### Lowest practical permissions

Use `new_test_user()` and `@users` to exercise access-sensitive flows as the least privileged user that should be allowed to perform them. This avoids false positives from tests that run as an administrator.

```python
from odoo.tests import new_test_user

user = new_test_user(self.env, login='x_user', groups='base.group_user,my_module.group_user')
record.with_user(user).check_access('write')
```

`new_test_user(env, login='', groups='base.group_user', context=None, **kwargs)` takes a
comma-separated string of group xmlids (`odoo/tests/common.py:268`); extra kwargs go to `create`.

Render a report in a test with
`html, _fmt = self.env['ir.actions.report']._render_qweb_html('my_module.report_my_model', record.ids)`:
`html` is `bytes`, and no PDF engine is needed
(`odoo/addons/base/models/ir_actions_report.py:757`).

### Deterministic, isolated fixtures

Create the data needed by the test instead of relying on demo records. Run `subTest` cases without sharing mutable state: database changes are not rolled back between `subTest` cases, so use unique fixtures or explicitly reset state for each case.

Records stored on a class or test instance retain their original `.env` (including user, context, cursor, and sudo state). After changing the test environment, use `record.with_env(self.env)` before asserting access behavior.

Use fixed dates instead of `datetime.now()` or `datetime.today()` in assertions. Odoo 20 provides the helper through `odoo.tests.common`:

```python
from datetime import datetime
from odoo.tests import TransactionCase
from odoo.tests.common import freeze_time

class TestSomething(TransactionCase):
    @freeze_time("2024-01-01 10:10:10")
    def test_request_time(self):
        self.assertEqual(datetime.now(), datetime(2024, 1, 1, 10, 10, 10))
```

`freeze_time` only freezes Python's clock. `create_date` and `write_date` come from the
database cursor time (`cr.now()`), which it does not change. To assert on them, freeze both
clocks with `mock_datetime_and_now` (a context manager on `TransactionCase`):

```python
class TestSomething(TransactionCase):
    def test_creation_time(self):
        with self.mock_datetime_and_now("2024-01-01 10:10:10"):
            partner = self.env["res.partner"].create({"name": "Foo"})
        self.assertEqual(partner.create_date, datetime(2024, 1, 1, 10, 10, 10))
```

### Mock external services by default

`requests` calls to the outside are blocked during tests. Mock them with `MockHTTPClient`, which matches on
method, URL (what you leave out matches anything) or a `matcher(request)` function, and records the calls:

```python
from odoo.tests.common import MockHTTPClient

with MockHTTPClient(url='https://api.example.com/v1/items', method='POST', return_json={'id': 7}) as mock:
    self.record.action_push()
mock.assert_called_once()
```

Use `return_status=500` or a `side_effect` that raises to cover the error path.

Use `self.patch()`, `self.classPatch()`, or `self.startPatcher()` to isolate network and other external services. If a live integration test is necessary, keep it out of the standard test selection with an explicit test tag such as `external`. Use `mute_logger` (from `odoo.tools`) around code that is expected to log errors.

### Treat coverage drops as a test signal

When coverage decreases after a change, inspect the uncovered paths and add tests where the behavior is meaningful rather than lowering the expectation.

---

## Running Tests

Enable tests when starting Odoo:

```bash
# Enable tests
odoo-bin --test-enable

# With specific tags
odoo-bin --test-tags post_install

# Specific module: --test-tags /module enables tests on its own
odoo-bin -d test_db -i my_module --test-tags /my_module --stop-after-init

# Update and test
odoo-bin -u my_module --test-enable
```

Odoo 20 creates new databases **without** demo data unless `--with-demo` is passed, so a
fresh `-d test_db -i my_module --test-enable` run has no demo records and no `demo` /
`portal` users. Create fixtures in `setUpClass` (e.g. `new_test_user()`) instead of
referencing demo XML IDs.

---

## Screenshot and Screencast

When `HttpCase.browser_js` tests fail:

- Screenshot saved to: `{screenshots}/{db_name}/screenshots/`, where `--screenshots` defaults to `odoo_tests` in the system temporary directory

CLI options:

```bash
odoo-bin --screenshots /tmp/screenshots
odoo-bin --screencasts /tmp/screencasts
```

---

## Special Tags Reference

| Tag | Description |
|-----|-------------|
| `standard` | Default tag for BaseCase subclasses |
| `post_install` | Run after all modules installed (default) |
| `at_install` | Run right after module installation (opt-in, with `-post_install`) |
| `-standard` | Remove from default |
| `-post_install` | Don't run post-install (use with `at_install`) |

---

## References

- Source: Odoo 20 source: `odoo/tests/common.py`, `odoo/tests/loader.py`, `addons/web_tour/static/src/`
