# Odoo 20 Controller Guide

## Coding Conventions

Group related routes in one controller and preserve extensibility by redecorating
overrides and calling `super()` where the parent behavior remains relevant.
Name controller files after the served model or feature (for example,
`controllers/my_model.py`), never a catch-all `my_controller.py`.

Guide for creating HTTP controllers and routes in Odoo 20.

## Table of Contents

- [Controllers](#controllers)
- [Imports](#imports)
- [Routes](#routes)
- [Request](#request)
- [Response](#response)
- [Authentication](#authentication)
- [JSON-RPC](#json-rpc)

---

## Controllers

Controllers provide extensibility similar to models, but with a separate mechanism (since database may not be available).

Controllers are created by inheriting from `odoo.http.Controller`:

```python
from odoo import http

class MyController(http.Controller):
    @http.route('/some_url', auth='public')
    def handler(self):
        return stuff()
```

### Imports

`odoo.http` exports only `Controller`, `Response`, `request`, `request_var` and `route`, plus
its submodules (`dispatcher`, `geoip`, `requestlib`, `response`, `retrying`, `router`,
`routing_map`, `server`, `server_log`, `session`, `stream`). Everything else lives in a submodule:

```python
from odoo import http
from odoo.http import Controller, Response, request, route
from odoo.http.stream import content_disposition, Stream
from odoo.http.requestlib import Request          # type hints only
from odoo.http.session import session_store       # rarely needed
```

`from odoo.http import Request`, `Stream`, `content_disposition`, `Session`, `db_list`,
`dispatch_rpc`, `root`, `serialize_exception` all fail on Odoo 20. `http.route`,
`http.request`, `http.Controller` and `http.Response` stay valid.

### Controller Inheritance

To override a controller, inherit from its class and override methods:

```python
class Extension(MyController):
    @http.route()
    def handler(self):
        do_before()
        return super(Extension, self).handler()
```

**Important**:

- Always re-apply `@http.route()` decorator to keep route visible
- Without decorator, method is "unpublished"
- Decorator arguments override previous ones

### Change Authentication

```python
class Restrict(MyController):
    @http.route(auth='user')
    def handler(self):
        return super(Restrict, self).handler()
```

This changes `/some_url` from public to user (requires login).

---

## Routes

### Route Decorator

`@http.route()` defines routing for controller methods.

```python
@http.route('/hello', auth='public', website=True)
def hello(self):
    return "Hello World!"
```

### Route Parameters

| Parameter | Description                                    |
| --------- | ---------------------------------------------- |
| `route`   | Route path(s) (string or list)                 |
| `auth`    | Authentication type (`public`, `user`, `none`, `bearer`) |
| `bearer_scope` | Token scope; required with `auth='bearer'`, invalid with any other `auth` |
| `methods` | Allowed HTTP methods (`GET`, `POST`, etc.)               |
| `type`    | Request type: `http`, `jsonrpc` or `json2` (`json` is a deprecated alias of `jsonrpc`) |
| `csrf`    | Boolean: CSRF protection (default: enabled for `http`, disabled for `jsonrpc`) |
| `cors`    | Value of the `Access-Control-Allow-Origin` header |
| `readonly` | Bool or `callable(registry, request)`: serve the request on a read-only cursor (a replica when configured). A write is retried on a read/write cursor, with a warning |
| `handle_params_access_error` | `callable(exception) -> Response` for access or missing-record errors while resolving URL parameters |
| `captcha` | Captcha action name; the request is validated against the captcha implementation and fails with a `UserError` |
| `save_session` | Set the `session_id` cookie and save a dirty session (default `True`, `False` for `auth='bearer'`) |
| `website`, `sitemap` | Added by the `website` addon, not by core `odoo.http` |

The `type` of a route cannot be changed by an override. Use `type='jsonrpc'` for browser
calls with a JSON-RPC envelope; `type='json2'` is the dispatcher behind `/json/2` (see
[JSON-RPC](#json-rpc)). `odoo-bin upgrade_code --script 18.1-02-route-jsonrpc` rewrites
`type='json'`.

### Multiple Routes

```python
@http.route(['/hello', '/bonjour'], auth='public')
def hello_bonjour(self):
    return "Hello or Bonjour!"
```

### HTTP Methods

```python
@http.route('/api/data', methods=['GET'], auth='user', type='jsonrpc')
def get_data(self):
    return {'data': 'value'}

@http.route('/api/data', methods=['POST'], auth='user', type='jsonrpc')
def post_data(self, **kwargs):
    return {'result': 'created'}
```

---

## Authentication

### Authentication Types

| Type      | Description                   |
| --------- | ----------------------------- |
| `public`  | No authentication required    |
| `user`    | Requires active user session  |
| `bearer`  | Authenticated via `Authorization: Bearer` API token header; falls back to `user` session if header is absent. Requires `bearer_scope='...'` and defaults to `save_session=False` |
| `none`    | No authentication, no session |

Website routes are not a distinct `auth` value: use `auth='public'` (or `'user'`) together with `website=True`.

### Examples

```python
# Public route
@http.route('/page', auth='public')
def public_page(self):
    return "Everyone can see this"

# User-only route
@http.route('/my-account', auth='user')
def user_page(self):
    return "Only logged users can see this"

# No authentication
@http.route('/api/status', auth='none', type='jsonrpc')
def status(self):
    return {'status': 'ok'}

# API token, only tokens issued for the 'my_scope' scope are accepted
@http.route('/api/orders', auth='bearer', bearer_scope='my_scope', type='jsonrpc')
def orders(self):
    return http.request.env['sale.order'].search_count([])
```

### Current User

```python
@http.route('/profile', auth='user')
def profile(self):
    # Access current user
    user = http.request.env.user
    return f"Hello, {user.name}"
```

---

## Request

The request object is automatically set on `odoo.http.request` at the start of each request.

### Request Properties

| Property      | Description                          |
| ------------- | ------------------------------------ |
| `httprequest` | Original Werkzeug request            |
| `env`         | Odoo environment for current request |
| `db`          | Current database                     |
| `uid`         | Current user id                      |
| `context`     | Request context                      |
| `session`     | Session                              |
| `cr`          | Database cursor                      |
| `registry`    | Model registry (`None` without a database) |
| `params`      | Request parameters                   |
| `best_lang`   | Best language from `Accept-Language` |

`request.lang` only exists with the `website` addon (frontend requests). Other helpers on
`request`: `update_env(user, context, su)`, `update_context(**overrides)`, `csrf_token()`,
`validate_csrf(token)`, `get_http_params()`, `get_json_data()`, `make_response()`,
`make_json_response()`, `not_found()`, `redirect()`, `redirect_query()`, `render()`,
`reroute()`.

### Example

```python
@http.route('/info', auth='user')
def info(self):
    request = http.request
    user = request.env.user
    company = request.env.company
    return f"{user.name} @ {company.name}"
```

### Session

```python
@http.route('/set-value', auth='public', methods=['POST'])
def set_value(self, key, value):
    http.request.session[key] = value
    return "OK"

@http.route('/get-value', auth='public')
def get_value(self, key):
    return http.request.session.get(key, 'not set')
```

Session values are JSON round-tripped on assignment: store only JSON-serialisable values.
`request.session.uid`, `.db`, `.login`, `.context`, `.debug` and `.session_token` are
readable. The old methods `session.authenticate()`, `.logout()`, `.touch()` and
`.finalize()` are gone; use the functions of `odoo.http.session` and pass the session:

```python
from odoo.http import session as http_session

credential = {'type': 'password', 'login': login, 'password': password}
http_session.authenticate(http.request.session, http.request.env, credential)
http_session.logout(http.request.session, keep_db=True)
```

---

## Response

### HTTP Response

A `type='http'` route returns a `str`, `bytes`, `None` or a response object; any other value,
including a `dict`, raises `TypeError`. `odoo.http.Response` is a `werkzeug.wrappers.Response`
subclass (it adds `template`, `qcontext`, `render()`, `flatten()` and `set_cookie(..., cookie_type=)`).
A `type='jsonrpc'` route returns any JSON-serialisable value, wrapped in the JSON-RPC envelope.

```python
# HTML response
@http.route('/html', auth='public', type='http')
def html_response(self):
    return "<h1>Hello</h1>"

# Plain JSON body from an http route
@http.route('/plain-json', auth='public', type='http')
def plain_json(self):
    return http.request.make_json_response({'key': 'value'})

# JSON-RPC response
@http.route('/json', auth='public', type='jsonrpc')
def json_response(self):
    return {'key': 'value'}
```

### Redirect

```python
@http.route('/old-url', auth='public')
def old_url(self):
    return http.request.redirect('/new-url')  # 303 by default, local=True keeps it on this host
```

`request.redirect(location, code=303, local=True)` strips scheme and host when `local` is true;
pass `local=False` for an external URL. `request.redirect_query(location, query)` appends a
query string.

### File Response

```python
@http.route('/download', auth='user')
def download_file(self):
    file_content = b'file data'
    headers = [
        ('Content-Type', 'application/pdf'),
        ('Content-Disposition', 'attachment; filename="file.pdf"'),
    ]
    return http.request.make_response(
        file_content,
        headers
    )
```

For a filename with special characters use `content_disposition(filename)` from
`odoo.http.stream`; large files and attachments can be served with `Stream`.

---

## JSON-RPC

### JSON Controller

```python
@http.route('/api/search', auth='user', type='jsonrpc', methods=['POST'])
def json_search(self, model, domain, fields=None):
    Model = http.request.env[model]
    records = Model.search(domain)
    if fields:
        records = records.read(fields)
    else:
        records = records.read()
    return {'result': records}
```

### Call from JavaScript

```javascript
import { rpc } from "@web/core/network/rpc";

rpc("/api/search", {
  model: "res.partner",
  domain: [["is_company", "=", true]],
  fields: ["name", "email"],
}).then(function (result) {
  console.log(result);
});
```

### External API endpoints

The auto-installed `rpc` addon serves the external API:

| Endpoint | Status |
| --- | --- |
| `/json/2/<model>/<method>` | Preferred. `POST`, `auth='bearer'` with `bearer_scope='rpc'`, `type='json2'` |
| `/jsonrpc` | Deprecated since 19, removal scheduled for Odoo 22 (logs a warning) |
| `/xmlrpc`, `/xmlrpc/2/<service>` | Deprecated like `/jsonrpc` |
| `/web/version`, `/json/version` | Version information, no authentication |

**Read-only API keys** (20.0 since December 2026). A key created with "Create Read-only API Key", or
`self.env['res.users.apikeys']._generate(scope, name, expiration_date, readonly=True)`, starts with
`ro_`. Every request that carries it runs on a read-only cursor, whatever the route or method
declares, and a write fails instead of being retried. `odoo.tools.api_key.is_readonly_api_key(key)`
tells them apart. Give integrations that only read such a key.

On Odoo 20 the legacy endpoints only dispatch the `common` and `object` services; the `db`
service (`db.list`, `db.create`, `db.drop`, `db.dump`...) was removed from them.

---

## Website Routes

### Website Page

```python
class WebsiteController(http.Controller):
    @http.route('/my-page', auth='public', website=True)
    def my_page(self):
        return http.request.render('my_module.my_page_template', {
            'title': 'My Page',
        })
```

### Template

```xml
<template id="my_page_template" name="My Page">
    <t t-call="website.layout">
        <div id="wrap">
            <div class="oe_structure"/>
            <h1 t-out="title"/>
            <div class="oe_structure"/>
        </div>
    </t>
</template>
```

---

## Controllers Best Practices

### Always Return a Value

```python
# BAD: no return
@http.route('/bad', auth='public')
def bad(self):
    pass

# GOOD: return something
@http.route('/good', auth='public')
def good(self):
    return "Response"
```

### Use Proper Authentication

```python
# BAD: public for sensitive data
@http.route('/sensitive', auth='public')
def sensitive(self):
    return secret_data()

# GOOD: user authentication
@http.route('/sensitive', auth='user')
def sensitive(self):
    return secret_data()
```

### CSRF Protection

CSRF is enabled by default for `type='http'` routes and disabled by default for `type='jsonrpc'` routes. Disable with caution:

```python
@http.route('/webhook', auth='public', methods=['POST'], csrf=False)
def webhook(self):
    # External webhook, no CSRF token
    return "OK"
```

---

## References

- Source: Odoo 20 source: `odoo/http/` (`routing_map.py`, `requestlib.py`, `session.py`, `response.py`, `dispatcher.py`) and `addons/rpc/controllers/`
