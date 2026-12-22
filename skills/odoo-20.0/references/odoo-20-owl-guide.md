# Odoo 20 OWL Guide

Guide for building OWL components in Odoo 20. Odoo 20 ships OWL `3.0.0-beta.2`
(`addons/web/static/lib/owl/owl.js`). Write native OWL 3 in new code. Short paths below are
relative to `addons/web/static/src/`.

## Table of Contents

- [OWL Overview](#owl-overview)
- [Component Structure](#component-structure)
- [Hooks](#hooks)
- [Plugins and Services](#plugins-and-services)
- [State Management](#state-management)
- [QWeb Templates](#qweb-templates)
- [Registries](#registries)
- [Custom Views](#custom-views)
- [Client Actions](#client-actions)
- [Bus Messages](#bus-messages)
- [Translations](#translations)
- [Examples](#examples)
- [Tests and Tours](#tests-and-tours)
- [Best Practices](#best-practices)
- [Migrating from 19](#migrating-from-19)

---

## OWL Overview

OWL is a JavaScript framework for building web UI components in Odoo.

### Key Concepts

| Concept       | Description                                           |
| ------------- | ----------------------------------------------------- |
| **Component** | Reusable UI building block                            |
| **Props**     | Declared with `useProps` and a `t.*` schema           |
| **State**     | `proxy({...})` objects, `signal(value)`, `computed()` |
| **Hooks**     | Lifecycle and reactive functions called in `setup`    |
| **Plugin**    | Shared singleton, replaces services (`usePlugin`)     |
| **Template**  | QWeb template, members addressed with `this.`         |

All of these are imported from `@odoo/owl`: `Component`, `proxy`, `signal`, `computed`,
`t`, `useProps`, `useEffect`, `useOnChange`, `useListener`, `usePlugin`, `onWillStart`,
`onMounted`, `onWillUnmount`, `onWillPatch`, `onPatched`, `onWillDestroy`, `onError`,
`Plugin`, `providePlugins`, `useConfig`, `useScope`, `asyncComputed`, `Portal`, `EventBus`,
`markup`, `markRaw`, `untrack`, `xml`. `useState`, `useRef`, `reactive`, `useEnv`,
`useSubEnv` and `useExternalListener` are not exported any more.

---

## Component Structure

### Basic Component

Props are declared by calling `useProps` in a class field, with the `t` type builders.
`static props` and `static defaultProps` are not used in Odoo 20: the compatibility layer
throws if a component defines them
(`addons/web/static/src/owl2/owl3_compatibility_layer.js:38-47`).

```javascript
import { Component, signal, t, useProps } from "@odoo/owl";

export class MyComponent extends Component {
    static template = "my_module.MyComponent";
    props = useProps({
        title: t.string().optional(),
        value: t.string().optional("Hello"),
        onChange: t.function().optional(() => () => {}),
        slots: t.object().optional(),
    });
    rootRef = signal.ref();

    setup() {
        // Component setup
    }
}
```

Shape copied from `addons/web/static/src/core/checkbox/checkbox.js:22-35`. A default goes
inside `.optional(default)`; a default that is a function value is wrapped in a factory
(`() => () => {}`). Builders in `owl.d.ts`:

| Kind | Builders |
| --- | --- |
| Values | `t.string`, `t.number`, `t.boolean`, `t.any`, `t.literal`, `t.selection([...])` |
| Containers | `t.array`, `t.object`, `t.strictObject` (no extra key), `t.record`, `t.tuple`, `t.map`, `t.set` |
| Code | `t.function`, `t.promise`, `t.component`, `t.constructor`, `t.instanceOf` |
| Reactive | `t.signal(type)`, `t.ref` |
| Combine | `t.or([...])`, `t.and([...])`, `t.customValidator(type, fn)` |

`useProps()` without a schema accepts everything. A wrong or missing prop throws
`Invalid component props (Name)`, but only in debug or test mode (`dev` in `env.js:122`), so
run new components with `?debug=1`.

Reading `this.props.x` is reactive: `useEffect`, `computed` and the template follow it.
`onWillUpdateProps` still exists but is `@deprecated` in `owl.d.ts`: use `computed` for a derived
value, `useOnChange` for a side effect, or pass a signal and declare it with `t.signal(...)`.

### Props shared across components

A schema is a plain object of builders, so it can be spread and reused
(`addons/web/static/src/views/fields/char/char_field.js:12-23`):

```javascript
export const charFieldProps = {
    ...standardFieldProps,
    placeholder: t.string().optional(),
};
// props = useProps(charFieldProps);
```

A subclass that must change the schema sets `static propsSchema` and the parent reads it
with `useProps(this.constructor.propsSchema)` (`core/dialog/dialog.js:64-66`). Core calls this
a temporary measure; prefer composition.

### Child components

```javascript
static components = { CheckBox };
```

```xml
<CheckBox value="this.state.done" onChange.bind="this.onToggle">Done</CheckBox>
```

A method passed as a prop loses `this`; add a suffix to the prop name:

| Suffix | Effect |
| --- | --- |
| `.bind` | Binds the function to the parent component |
| `.translate` | The value is plain text to translate: `label.translate="Save"` |
| `.alike` | The prop is not compared: a new inline arrow does not update the child |

Any other suffix throws `Invalid prop suffix`.

---

## Hooks

### Setup Hook

Called when the component is created. Hooks only work inside `setup()` or a class field
initialiser:

```javascript
setup() {
    this.state = proxy({ count: 0 });
    this.orm = usePlugin(ORM);
    this.notification = usePlugin(NotificationPlugin);
}
```

### Lifecycle Hooks

| Hook                  | When                                  |
| --------------------- | ------------------------------------- |
| `setup()`             | Component creation                    |
| `onWillStart()`       | Before first render (async)           |
| `onMounted()`         | After first render, in the DOM        |
| `onWillPatch()`       | Before update                         |
| `onPatched()`         | After update                          |
| `onWillUnmount()`     | Before removal from the DOM           |
| `onWillDestroy()`     | Component destroyed (cleanup)         |
| `onError()`           | A child threw during render or hooks  |

`onRendered` and `onWillRender` are not exported by OWL 3; `onWillUpdateProps` is deprecated.

### Reactive Hooks

| Hook                          | Use                                                       |
| ----------------------------- | --------------------------------------------------------- |
| `useEffect(fn)`               | Side effect; runs at setup, re-runs when what it reads changes |
| `useOnChange(() => [deps], cb)` | Run `cb` only when the listed values change             |
| `useListener(target, evt, fn, options)` | Listener removed on destroy; target is a DOM node, an `EventBus` or a ref |

`useEffect` takes no dependency list (a second argument is ignored). It first runs during
setup, before the component is in the DOM, so read elements through `signal.ref()` and
expect `null` on the first run; it runs again once the ref is set. Use `useOnChange` when only
some values should trigger it: only the dependency function is tracked, not the callback
(`addons/web/static/src/core/user_switch/user_switch.js:21-24`). It also runs at setup unless you
pass `{ initialRun: false }` as third argument. Both callbacks may return a cleanup function.

### Example

```javascript
setup() {
    onWillStart(async () => {
        // Load data before first render
    });
    useOnChange(
        () => [this.props.recordId],
        (recordId) => this.load(recordId)
    );
    useListener(window, "resize", () => this.onResize());
    onWillUnmount(() => {
        // Cleanup
    });
}
```

### Odoo Hooks

Read the JSDoc at the given file for every option. `ref` is a `signal.ref()`, never a string.

| Hook | Import (`@web/...`) | Use |
| --- | --- | --- |
| `useAutofocus({ ref, selectAll, mobile })` | `core/utils/hooks` | Focus on mount; skipped on touch devices unless `mobile` |
| `useOwnedDialogs()` | `core/utils/hooks` | Returns `addDialog(Component, props, options)`; dialogs close with the component |
| `useBus(bus, "EVT", cb)` | `core/utils/hooks` | Older form of `useListener(bus, "EVT", cb)` |
| `useService(name)` | `core/utils/hooks` | Plugin or legacy service by name |
| `useHotkey("alt+k", cb, options)` | `core/hotkeys/hotkey_hook` | Shortcut while mounted; `global`, `bypassEditableProtection`, `area`, `isAvailable` |
| `usePopover(Component, options)` | `core/popover/popover_hook` | `{ open(target, props), close(), isOpen }`; `position`, `onClose`, `closeOnClickAway` |
| `useDropdownState({ onOpen, onClose })` | `core/dropdown/dropdown_hooks` | `{ isOpen, open(), close() }`, passed as `<Dropdown state="this.dropdown">` |
| `useDropdownCloser()` | `core/dropdown/dropdown_hooks` | Close the dropdown from its content: `close()`, `closeAll()` |
| `useSetupAction({ ... })` | `search/action_hook` | `beforeLeave`, `beforeUnload`, `getLocalState`, `getGlobalState` of a view or client action |
| `usePager(getProps)` | `search/pager_hook` | Control panel pager: `{ offset, limit, total, onUpdate }` |
| `useDebounced(cb, delay, options)` | `core/utils/timing` | Cancelled on destroy; `execBeforeUnmount`, `immediate`, `trailing` |
| `useThrottleForAnimation(fn)` | `core/utils/timing` | At most once per frame (scroll, resize) |
| `useSortable({ ref, elements, handle, onDrop })` | `core/utils/sortable_owl` | Drag to reorder; `elements` and `handle` are selectors, `onDrop({ element, previous, next })` |
| `useFileUploader()` | `core/utils/files` | Returns `async (route, { ufile, ... })`; checks the size, gives `null` when too big |
| `useDropzone(ref, onDrop)` | `core/dropzone/dropzone_hook` | Overlay to drop files on an element |
| `useCommand(name, action, options)` | `core/commands/command_hook` | Entry in the command palette while mounted |
| `useDateTimePicker(params)` | `core/datetime/datetime_picker_hook` | Picker bound to your own inputs |
| `useChart(getConfig)` | `core/utils/chart_hook` | Chart.js chart: `{ ref, instance }` |
| `useInputField({ ref, getValue, parse })` | `views/fields/input_field_hook` | Text input of a field widget |
| `useSpecialData((orm, props) => ...)` | `views/fields/relational_utils` | Cached extra data for a field widget: `{ data }` |
| `useModel(ModelClass, params, options)` | `model/model` | Model of a view controller |

`useRecordObserver` is `@deprecated` (`model/relational_model/utils.js:761`): read
`this.props.record.data` in a `computed` or `useEffect`.

---

## Plugins and Services

Global services became plugins in Odoo 20: classes extending `Plugin`, registered in the
`services` resource, and read with `usePlugin(Class)`
(`addons/web/static/src/core/services.js`).

### Common Plugins

| Plugin               | Import                                                  | Description          |
| -------------------- | ------------------------------------------------------- | -------------------- |
| `ORM`                | `@web/core/orm_plugin`                                  | Database operations  |
| `ActionPlugin`       | `@web/webclient/actions/action_plugin`                  | Execute actions      |
| `DialogPlugin`       | `@web/core/dialog/dialog_plugin`                        | Show dialogs         |
| `NotificationPlugin` | `@web/core/notifications/notification_plugin`           | Show notifications   |
| `UIPlugin`           | `@web/core/ui/ui_plugin`                                | `isSmall()`, `size()`, `block({ message })`, `unblock()` |
| `PopoverPlugin`      | `@web/core/popover/popover_plugin`                      | `add(target, Component, props, options)`; prefer `usePopover` |
| `OverlayPlugin`      | `@web/core/overlay/overlay_plugin`                      | `add(Component, props, { onRemove, sequence })` |
| `EffectPlugin`       | `@web/core/effects/effect_plugin`                       | `add({ type: "rainbow_man", message })` |
| `HotkeyPlugin`       | `@web/core/hotkeys/hotkey_plugin`                       | `add(hotkey, cb, options)`; prefer `useHotkey` |
| `TitlePlugin`        | `@web/core/browser/title_plugin`                        | Tab title: `setParts({ key: "text" })` |
| `DebugModePlugin`    | `@web/core/debug_mode_plugin`                           | `isActive()`, `isActive("assets")`; `env.debug` throws |
| `OfflinePlugin`      | `@web/core/offline/offline_plugin`                      | `isOffline()`        |
| `GlobalBusPlugin`    | `@web/core/global_bus_plugin`                           | `.bus`, the web client `EventBus` |
| `BusPlugin`          | `@bus/services/bus_plugin`                              | Server push, see [Bus Messages](#bus-messages) |

State on a plugin is a signal: `usePlugin(UIPlugin).isSmall()`. The `useService("ui")` wrapper
exposes the same state as plain properties (`ui.isSmall`), so do not mix the two.

Still legacy services, reached only with `useService(name)`: `menu`, `command`, `file_upload`,
`field`, `name`, `tooltip`, `datetime_picker`, `pwa`, `http`.

Not services: `rpc` (an imported function), `user` (`@web/core/user`), `router`
(`@web/core/browser/router`). There is no `rpc`, `user` or `company` service.
`user` gives `userId`, `partnerId`, `name`, `lang`, `tz`, `context`, `isAdmin`, `isSystem`,
`activeCompany`, `activeCompanies`, and the async `hasGroup("module.group")` and
`checkAccessRight(model, "write")`.

### Use a Plugin

```javascript
import { ORM } from "@web/core/orm_plugin";
import { ActionPlugin } from "@web/webclient/actions/action_plugin";
import { DialogPlugin } from "@web/core/dialog/dialog_plugin";
import { NotificationPlugin } from "@web/core/notifications/notification_plugin";

setup() {
    this.orm = usePlugin(ORM);
    this.action = usePlugin(ActionPlugin);
    this.dialog = usePlugin(DialogPlugin);
    this.notification = usePlugin(NotificationPlugin);
}
```

`useService("orm")` (`@web/core/utils/hooks`) still works through a temporary shim
(`core/legacy_service_starter.js`, marked "to remove when all service are converted").
Existing code uses it; new code uses `usePlugin`.

### Custom Plugin

```javascript
import { Plugin, signal } from "@odoo/owl";
import { services } from "@web/core/services";

export class CounterPlugin extends Plugin {
    count = signal(0);

    increment() {
        this.count.set(this.count() + 1);
    }
}

services.add(CounterPlugin);
```

Shape from `addons/web/static/src/core/browser/title_plugin.js`. The legacy form
`registry.category("services").add(name, { dependencies, start(env, deps) })` is still
validated but is the shim path, not the target.

A plugin that must live in one component subtree is not added to `services`: the parent calls
`providePlugins([MyPlugin], { mode: "edit" })` in `setup`, the plugin reads the value with
`mode = useConfig("mode", t.string())`, and children call `usePlugin(MyPlugin)`
(`core/debug/debug_context.js`). `usePlugin` of a plugin that nobody started throws.

### ORM

```javascript
// Search (ids)
const ids = await this.orm.search("my.model", [["active", "=", true]], { limit: 10 });

// Search and read
const rows = await this.orm.searchRead("my.model", [], ["name", "value"], { limit: 10 });

// Read (ids must be an array of numbers)
const data = await this.orm.read("my.model", ids, ["name", "value"]);

// Create (takes an ARRAY of value dicts, returns the ids)
const [id] = await this.orm.create("my.model", [{ name: "Test" }]);

// Write
await this.orm.write("my.model", [id], { name: "Updated" });

// Unlink
await this.orm.unlink("my.model", [id]);
```

Signatures from `addons/web/static/src/core/orm_plugin.js:148-271`; arguments are checked
with `assertType`. One call for many records, never a call per record in a loop.

```javascript
await this.orm.call("my.model", "action_done", [ids], { context: { from_ui: true } });
const count = await this.orm.searchCount("my.model", [["state", "=", "draft"]]);
const groups = await this.orm.formattedReadGroup("my.model", [], ["state"], ["__count"]);
const [saved] = await this.orm.webSave("my.model", [id], { name: "New" }, { specification: { name: {} } });

await this.orm.silent.call("my.model", "ping", []);        // no loading indicator
await this.orm.cache({ type: "disk", update: "always", callback: (result, hasChanged) => {} })
    .call("my.model", "get_dashboard", []);                // cached answer first, then the fresh one
```

`usePlugin(ORM)` in a component is bound to it: pending calls stop when the component is
destroyed. `orm.unscoped` is for a call that must outlive it. x2many values are built with
`x2ManyCommands` from the same file (`x2ManyCommands.link(id)`).

### RPC

`rpc` is an imported function, not a service:

```javascript
import { rpc } from "@web/core/network/rpc";

const result = await rpc("/my/controller", { param: "value" });
```

### Actions

```javascript
await this.action.doAction({
    type: "ir.actions.act_window",
    res_model: "my.model",
    views: [
        [false, "list"],
        [false, "form"],
    ],
});
```

### Dialogs

```javascript
this.dialog.add(ConfirmationDialog, {
    title: _t("Delete"),
    body: _t("Are you sure?"),
    confirm: () => this.remove(),
    cancel: () => {},
});
```

`ConfirmationDialog` is in `@web/core/confirmation_dialog/confirmation_dialog`; its props
are listed in `confirmation_dialog.js:14-25`. `add(Component, props, options)` returns a
function that closes the dialog.

### Notifications

```javascript
this.notification.add(_t("Success!"), { type: "success" });
```

`add(message, options)` is the only method (there is no `notify`). `type` is one of
`warning` (default), `danger`, `success`, `info` (`notification_plugin.js:7-24`). Other options:
`title`, `sticky`, `autocloseDelay`, `onClose`, `buttons: [{ name, onClick, primary }]`.

---

## State Management

### proxy

```javascript
setup() {
    this.state = proxy({
        count: 0,
        name: "",
    });
}

increment() {
    this.state.count++;
}
```

Reading a property while rendering or inside `useEffect` / `computed` subscribes to it.
Nested objects and arrays are reactive too.

### signal

```javascript
count = signal(0);

increment() {
    this.count.set(this.count() + 1);
}
```

A signal is read by calling it and written with `.set(value)`. Helpers: `signal.ref()`
for elements, and `signal.Array`, `signal.Object`, `signal.Map`, `signal.Set` for collections that
change in place. `signal.trigger(sig)` notifies after a mutation OWL cannot see.

### computed

Derived state is a `computed`, not a getter; it recomputes only when what it reads changes:

```javascript
double = computed(() => this.state.count * 2);
// template: this.double()
```

Shape from `webclient/settings_form_view/settings/settings_page.js:58`.

### asyncComputed

Loads data and reloads it when a value read before the first `await` changes. Marked
`@experimental` in `owl.d.ts`, but core uses it
(`addons/hr/static/src/components/department_chart/department_chart.js:16`):

```javascript
partners = asyncComputed(
    ({ abortSignal }) => this.orm.searchRead("res.partner", [["parent_id", "=", this.props.id]], ["name"]),
    { initial: [] }
);
```

Read it with `this.partners()`; `loading()` and `error()` tell the state, `refresh()` reloads and
returns a promise. After an error the last good value is kept and nothing is thrown, so show
`error()`. To wait for it before the first render: `onWillStart(() => this.partners.currentPromise())`
(`search/cog_menu/cog_menu.js:48-49`).

### Refs

```javascript
input = signal.ref();       // or signal.ref(HTMLInputElement) for a typed ref

focus() {
    this.input()?.focus();
}
```

```xml
<input t-ref="this.input"/>
```

(`core/signature/name_and_signature.js:29`.) `t-ref` on a child component throws: give the child a
callback prop, or pass it a `signal.ref()` declared as `t.signal(...)`.

---

## QWeb Templates

Component members are addressed with `this.`. A bare name only reads the template scope
(`t-set`, `t-foreach`, slot scope) and gives `undefined` for a component member.

### Basic Template

```xml
<?xml version="1.0" encoding="UTF-8"?>
<templates xml:space="preserve">
    <t t-name="my_module.MyComponent">
        <div class="my_component">
            <h1 t-out="this.props.title"/>
            <p t-out="this.state.message"/>
        </div>
    </t>
</templates>
```

No `owl="1"` attribute. What happens to the old directives:

| Directive | Result in OWL 3 | Use |
| --- | --- | --- |
| `t-esc` | Works, warns as deprecated | `t-out` |
| `t-raw` | Throws on an element, ignored with a warning on `<t>` | `t-out` with a `markup` value |
| `t-slot` | Same as `t-raw` | `t-call-slot` |
| `t-portal` | Same as `t-raw` | `<Portal target="'body'">` |
| `t-ref="name"` | Throws: the value is an expression | `t-ref="this.nameRef"` |
| `t-call` on an element | Throws | `<t t-call="..."/>` |

An ignored directive renders nothing and only leaves a console warning: check the console after a
port.

### Event Handlers

```xml
<button t-on-click="this.increment">Increment</button>
<input t-on-change="this.onChange"/>
<button t-on-click="() => this.select(record.id)">Select</button>
<div t-custom-click="(ev, isMiddleClick) => this.open(record, isMiddleClick)"/>
```

`t-custom-click` is Odoo's own directive (`env.js:47`): it also handles middle click and ctrl+click,
so the action can open in a new tab with `doAction(action, { newWindow: isMiddleClick })`.
Modifiers: `.stop`, `.prevent`, `.capture`, `.synthetic`.

### Loops and Conditions

```xml
<!-- Loop -->
<div t-foreach="this.state.records" t-as="record" t-key="record.id">
    <span t-out="record.name"/>
</div>

<!-- Condition -->
<div t-if="this.state.show">Visible when true</div>
<div t-else="">Visible when false</div>
```

### Signals and computed in templates

```xml
<span t-out="this.count()"/>
<span t-if="this.selectedModule()" t-out="this.selectedModule().name"/>
```

### t-model

`t-model` needs a reactive target: a signal, or a proxy property with the `.proxy` modifier
(`core/autocomplete/autocomplete.xml:18`, `core/emoji_picker/emoji_picker.xml:157`):

```xml
<input t-model.proxy="this.state.value"/>   <!-- state = proxy({value: ""}) -->
<input t-model="this.searchTerm"/>          <!-- searchTerm = signal("") -->
```

Other modifiers: `.trim` and `.lazy` (both write on `change`), `.number`. A plain proxy property
without `.proxy` throws. `t-model` works on `input`, `select` and `textarea` only.

### Slots

The component renders a slot with `t-call-slot`; the caller fills it with `t-set-slot`
(`core/dialog/dialog.xml:15-23`, `core/confirmation_dialog/confirmation_dialog.xml:7`):

```xml
<main class="modal-body"><t t-call-slot="default"/></main>
<footer><t t-call-slot="footer" close="() => this.data.close()"/></footer>
```

```xml
<Dialog title="'My Dialog'">
    Body content
    <t t-set-slot="footer">
        <button class="btn btn-primary" t-on-click="this.confirm">Ok</button>
    </t>
</Dialog>
```

### t-call

```xml
<t t-call="my_module.Row" record="record" label.translate="Total"/>
```

In OWL the called template sees `this` and the variables of the caller (`t-set` above the call,
`t-foreach`), plus the attributes. A `<t t-set>` **inside** the `t-call` body does not reach it: that
body is only what `<t t-out="0"/>` prints. Pass attributes anyway, so the template states what it
needs. `t-call-context="expr"` replaces the whole scope, `this` included.

`<Portal target="'body'">...</Portal>` (from `@odoo/owl`, listed in `static components`) renders its
content elsewhere (`core/user_switch/user_switch.xml:24`). Prefer the dialog and popover plugins.

### Icons

FontAwesome is gone. Use Material Symbols through the `oi` class and `data-icon`, with a
role and a label or `aria-hidden`:

```xml
<i class="oi" data-icon="person" role="img" aria-label="Customer"/>
<i class="oi oi-filled" data-icon="star" role="img" aria-hidden="true"/>
<i class="oi" t-attf-data-icon="{{ this.isOpen ? 'expand_less' : 'expand_more' }}" role="img" aria-hidden="true"/>
```

---

## Registries

All registries come from `registry.category(name)` in `@web/core/registry`.

| Category            | Entry                                                          |
| ------------------- | -------------------------------------------------------------- |
| `fields`            | Field widget definition (`widget="..."` on `<field>`)          |
| `views`             | View definition (`Controller`, `Renderer`, `Model`, ...)       |
| `actions`           | Client action component, matched by `tag`                      |
| `view_widgets`      | `{ component }` for `<widget name="..."/>`; props `standardWidgetProps` (`readonly`, `record`) from `@web/views/widgets/standard_widget_props` |
| `main_components`   | Component mounted once at the root of the web client           |
| `systray`           | `{ Component, isDisplayed(env) }`; low sequence is far right   |
| `user_menuitems`    | Function returning a user menu item                            |
| `cogMenu`, `favoriteMenu` | `{ Component, groupNumber, isDisplayed({ config, searchModel }) }`, item of the gear or Favorites menu |
| `error_dialogs`     | Dialog component, key = Python exception (`odoo.exceptions.UserError`) |
| `error_notifications` | `{ title, message, type, sticky }`, same key as `error_dialogs` |
| `error_handlers`    | `(env, error, originalError) => boolean`; `true` stops the chain |
| `formatters`        | `(value, options) => string`, key = field type or widget       |
| `parsers`           | `(string) => value`, throws on bad input                       |
| `debug`             | Debug menu items, in sub-categories (`.category("form")`)      |
| `lazy_components`   | Component of a lazy bundle, rendered by `LazyComponent`        |
| `action_handlers`   | Handler of a custom `ir.actions.*` type, key = `action.type`   |
| `public_components` | Component mounted in a server page: `<owl-component name="key" t-att-props="json.dumps(props)"/>`, script in `web.assets_frontend` |
| `public.interactions` | Frontend `Interaction` class (website and portal pages)      |
| `web_tour.tours`    | Tour definition                                                |

```javascript
import { registry } from "@web/core/registry";

registry.category("systray").add("my_module.menu", { Component: MyMenu }, { sequence: 30 });

registry.category("user_menuitems").add("my_module.help", () => ({
    type: "item",
    id: "my_module_help",
    description: _t("My Help"),
    callback: () => window.open("/my/help", "_blank"),
    sequence: 25,
}));

registry.category("formatters").add("my_code", (value) => (value ? `#${value}` : ""));
```

`add(key, value, { sequence, force })`: the default sequence is 50, and an existing key throws
unless `force: true`. Entries are checked against `t.*` schemas (`addValidation(t.object({...}))`)
in debug mode only. Functions of `user_menuitems`, `error_handlers`, `action_handlers` and the
`isDisplayed` of `systray` run in a scope where `useService` and `usePlugin` work.

### Gear menu item

Shape from `addons/hr_work_entry/static/src/export_cog_menu/export_cog_menu.js`:

```javascript
export class RecomputeCogMenu extends Component {
    static template = "my_module.RecomputeCogMenu";
    static components = { DropdownItem };       // @web/core/dropdown/dropdown_item
    orm = usePlugin(ORM);

    async recompute() {
        const { root } = this.env.model;
        const ids = root.selection?.length ? root.selection.map((r) => r.resId) : [root.resId];
        await this.orm.call("my.model", "action_recompute", [ids]);
        await root.load();
    }
}

registry.category("cogMenu").add("my_module.recompute", {
    Component: RecomputeCogMenu,
    groupNumber: 40,
    isDisplayed: ({ config, searchModel }) =>
        searchModel.resModel === "my.model" && ["form", "list"].includes(config.viewType),
});
```

```xml
<t t-name="my_module.RecomputeCogMenu">
    <DropdownItem onSelected.bind="this.recompute">Recompute</DropdownItem>
</t>
```

### patch

```javascript
import { patch } from "@web/core/utils/patch";

patch(PortalHomeCounters.prototype, {
    getCountersAlwaysDisplayed() {
        return super.getCountersAlwaysDisplayed(...arguments).concat(["invoice_count"]);
    },
});
```

(`addons/account/static/src/interactions/account_portal.js`.) Odoo's own rules discourage
`patch` inside core; it is fine from an extension addon. Prefer an extension point when one
exists.

### Frontend interactions

jQuery and `publicWidget` are removed. Frontend behaviour is an `Interaction` registered in
`public.interactions`, with a `static selector`, a `dynamicContent` map and `setup()`
(`addons/web/static/src/public/caps_lock_warning.js`):

```javascript
import { Interaction } from "@web/public/interaction";
import { registry } from "@web/core/registry";

export class MyInteraction extends Interaction {
    static selector = ".o_my_block";
    dynamicContent = {
        ".o_my_button": {
            "t-on-click": this.onClick,
            "t-att-class": () => ({ "d-none": !this.visible }),
        },
    };

    setup() {
        this.visible = true;
    }

    onClick(ev) {
        this.visible = false;
    }
}

registry.category("public.interactions").add("my_module.my_interaction", MyInteraction);
```

Load it in `web.assets_frontend`. `Interaction` also provides `waitFor`, `waitForTimeout`,
`debounced`, `throttled`, `locked` (blocks double clicks), `addListener`, `registerCleanup`,
`renderAt` and `mountComponent` (`public/interaction.js`). `willStart()` may be async; wrap every
later `await` in `this.waitFor(promise)` so nothing runs after the interaction is destroyed.

---

## Custom Views

`js_class` on the arch selects an entry of `views`. Spread the base view and replace only the parts
you change; modelled on `addons/crm/static/src/views/crm_list/crm_list_view.js`:

```javascript
import { usePlugin } from "@odoo/owl";
import { ORM } from "@web/core/orm_plugin";
import { registry } from "@web/core/registry";
import { ListController } from "@web/views/list/list_controller";
import { listView } from "@web/views/list/list_view";

export class MyListController extends ListController {
    setup() {
        super.setup();
        this.myOrm = usePlugin(ORM);
    }

    async onClickApprove() {
        const ids = this.model.root.selection.map((record) => record.resId);
        await this.myOrm.call("my.model", "action_approve", [ids]);
        await this.model.root.load();
    }
}

registry.category("views").add("my_list", {
    ...listView,
    Controller: MyListController,
    buttonTemplate: "my_module.MyList.Buttons",
});
```

```xml
<t t-name="my_module.MyList.Buttons" t-inherit="web.ListView.Buttons" t-inherit-mode="primary">
    <xpath expr="." position="inside">
        <button type="button" class="btn btn-secondary" t-on-click="this.onClickApprove">Approve</button>
    </xpath>
</t>
```

```xml
<list js_class="my_list">...</list>
```

`kanbanView` (`@web/views/kanban/kanban_view`) and `formView` (`@web/views/form/form_view`) work the
same way. Replaceable keys: `Controller`, `Renderer`, `ArchParser`, `Model`, `Compiler` (form, kanban),
`ControlPanel`, `SearchModel`, `buttonTemplate`, `props`. To add child components, spread the parent
list: `static components = { ...ListController.components, MyButton }`. A field widget for one view
only is registered as `<js_class>.<widget>` or `<viewType>.<widget>` (`list.my_widget`).

---

## Client Actions

A client action is a component, or a function, in the `actions` registry:

```javascript
import { Component, onWillStart, proxy, usePlugin, useProps } from "@odoo/owl";
import { _t } from "@web/core/l10n/translation";
import { ORM } from "@web/core/orm_plugin";
import { registry } from "@web/core/registry";
import { Layout } from "@web/search/layout";
import { standardActionServiceProps } from "@web/webclient/actions/action_plugin";

export class MyDashboard extends Component {
    static template = "my_module.MyDashboard";
    static components = { Layout };
    static path = "my-dashboard";               // URL: /odoo/my-dashboard
    static displayName = _t("My Dashboard");    // title when opened by URL, else "Unnamed"
    props = useProps(standardActionServiceProps);
    orm = usePlugin(ORM);
    state = proxy({ data: {} });
    display = { controlPanel: {} };

    setup() {
        onWillStart(async () => {
            this.state.data = await this.orm.call("my.model", "get_dashboard_data", []);
        });
    }
}

registry.category("actions").add("my_module.dashboard", MyDashboard);
```

```xml
<t t-name="my_module.MyDashboard">
    <Layout display="this.display">
        <t t-set-slot="control-panel-buttons">
            <button class="btn btn-primary">Refresh</button>
        </t>
        <div class="container-fluid" t-out="this.state.data.total"/>
    </Layout>
</t>
```

```xml
<record id="action_my_dashboard" model="ir.actions.client">
    <field name="name">My Dashboard</field>
    <field name="tag">my_module.dashboard</field>
</record>
```

`static target = "fullscreen"` hides the navbar. `params` and `context` of the server action are in
`this.props.action`. A function entry is `(env, action, options) => nextAction`: `useService` works in
it, and a returned action runs next. Python methods return the ready-made ones
(`webclient/actions/client_actions.js`): `display_notification` (params `title`, `message`, `type`,
`sticky`, `links`, `next`), `soft_reload` (reload the current view), `reload` (whole page).

---

## Bus Messages

Python sends with `record._bus_send("my_module/progress", payload)` (see the mixins guide). The
client subscribes in a plugin, modelled on `addons/bus/static/src/simple_notification_plugin.js`:

```javascript
import { onWillDestroy, Plugin, signal, usePlugin } from "@odoo/owl";
import { BusPlugin } from "@bus/services/bus_plugin";
import { services } from "@web/core/services";

export class ProgressPlugin extends Plugin {
    bus = usePlugin(BusPlugin);
    done = signal(0);

    setup() {
        const unsubscribe = this.bus.subscribe("my_module/progress", (payload, { id }) => {
            this.done.set(payload.done);
        });
        this.bus.start();
        onWillDestroy(unsubscribe);
    }
}

services.add(ProgressPlugin);
```

- Depend on `bus` in the manifest. The current user, their partner and their groups are subscribed by
  the server (`addons/bus/models/ir_websocket.py:21-35`): `self.env.user._bus_send(...)` needs no channel.
- Another channel needs `this.bus.addChannel(name)` and a server check in `_build_bus_channel_list`;
  call `deleteChannel(name)` on destroy.
- In a component, subscribe in `setup` and pass the returned function to `onWillDestroy`.
- Messages can be lost or arrive after a reload: treat them as a hint to refresh, not as the data.

---

## Translations

### Translate in JavaScript

```javascript
import { _t } from "@web/core/l10n/translation";

this.message = _t("Hello World");
```

### Translate with Parameters

```javascript
this.message = _t("Hello %(name)s", { name: "John" });
```

### Translate in Template

```xml
<!-- Static text in OWL templates is extracted and translated; there is no translate() helper -->
<span>Hello World</span>
```

---

## Examples

### Counter Component

```javascript
import { Component, proxy } from "@odoo/owl";

export class Counter extends Component {
    static template = "my_module.Counter";

    setup() {
        this.state = proxy({ count: 0 });
    }

    increment() {
        this.state.count++;
    }

    decrement() {
        this.state.count--;
    }
}
```

```xml
<templates xml:space="preserve">
    <t t-name="my_module.Counter">
        <div class="counter">
            <button class="btn btn-secondary" t-on-click="this.decrement">-</button>
            <span t-out="this.state.count"/>
            <button class="btn btn-secondary" t-on-click="this.increment">+</button>
        </div>
    </t>
</templates>
```

### Data Loading Component

```javascript
import { Component, onWillStart, proxy, usePlugin } from "@odoo/owl";
import { ORM } from "@web/core/orm_plugin";

export class DataComponent extends Component {
    static template = "my_module.DataComponent";

    setup() {
        this.orm = usePlugin(ORM);
        this.state = proxy({
            records: [],
            loading: true,
        });

        onWillStart(this.loadData.bind(this));
    }

    async loadData() {
        this.state.records = await this.orm.searchRead("my.model", [], ["name"], {
            limit: 10,
        });
        this.state.loading = false;
    }
}
```

### Field Widget

A field component receives the standard field props and is registered in `fields`
(`addons/web/static/src/views/fields/char/char_field.js:12-131`):

```javascript
import { Component, signal, t, useProps } from "@odoo/owl";
import { _t } from "@web/core/l10n/translation";
import { registry } from "@web/core/registry";
import { standardFieldProps } from "@web/views/fields/standard_field_props";
import { useInputField } from "@web/views/fields/input_field_hook";

export class UpperCharField extends Component {
    static template = "my_module.UpperCharField";
    props = useProps({
        ...standardFieldProps,
        placeholder: t.string().optional(),
    });
    input = signal.ref();

    setup() {
        useInputField({
            ref: this.input,
            getValue: () => this.props.record.data[this.props.name] || "",
            parse: (value) => value.toUpperCase(),
        });
    }
}

export const upperCharField = {
    component: UpperCharField,
    displayName: _t("Uppercase Text"),
    supportedTypes: ["char"],
    extractProps: ({ placeholder }) => ({ placeholder }),
};

registry.category("fields").add("upper_char", upperCharField);
```

```xml
<t t-name="my_module.UpperCharField">
    <span t-if="this.props.readonly" t-out="this.props.record.data[this.props.name]"/>
    <input t-else="" class="o_input" t-att-id="this.props.id"
           t-att-placeholder="this.props.placeholder" t-ref="this.input"/>
</t>
```

Use it with `<field name="name" widget="upper_char"/>`.

---

## Tests and Tours

QUnit is removed; JS unit tests use Hoot (`@odoo/hoot`) and live in `static/tests/**/*.test.js`,
loaded by the `web.assets_unit_tests` bundle. Templates written with `xml` in a test also
need `this.`. Shape from `addons/web/static/tests/core/checkbox.test.js`:

```javascript
import { expect, test } from "@odoo/hoot";
import { check } from "@odoo/hoot-dom";
import { Component, xml } from "@odoo/owl";
import { mountWithCleanup } from "@web/../tests/web_test_helpers";

import { CheckBox } from "@web/core/checkbox/checkbox";

test("call onChange prop when some change occurs", async () => {
    let value = false;
    class Parent extends Component {
        static components = { CheckBox };
        static template = xml`<CheckBox onChange="this.onChange" />`;
        onChange(checked) {
            value = checked;
        }
    }

    await mountWithCleanup(Parent);
    await check("input");

    expect(value).toBe(true);
});
```

Field and view tests use `mountView`, `defineModels`, `models`, `fields`, `onRpc`, `contains`
from `@web/../tests/web_test_helpers` (`tests/views/fields/char_field.test.js`). The fake
server only knows the models you define: a module that depends on `mail` (or on any addon that
does) must also call `defineMailModels()`, otherwise the test fails with
`Cannot find a definition for model "discuss.channel"`. Shape from
`addons/hr/static/tests/hr_org_chart.test.js`:

```javascript
import { defineMailModels } from "@mail/../tests/mail_test_helpers";
import { expect, test } from "@odoo/hoot";
import { defineModels, fields, models, mountView } from "@web/../tests/web_test_helpers";

class Thing extends models.Model {
    _name = "x.thing";
    name = fields.Char();
    _records = [{ id: 1, name: "First" }];
}

defineModels([Thing]);
defineMailModels();

test("widget shows the value", async () => {
    await mountView({
        type: "form",
        resModel: "x.thing",
        resId: 1,
        arch: `<form><field name="name" widget="upper_char"/></form>`,
    });
    expect(".o_field_widget input").toHaveValue("First");
});
```

The test file does not import the widget: the `web.assets_unit_tests` bundle already loads the
module's `web.assets_backend` code.

Tours are registered in `web_tour.tours` and loaded by `web.assets_tests`
(`addons/web/static/tests/tours/cloc.tour.js`):

```javascript
import { registry } from "@web/core/registry";

registry.category("web_tour.tours").add("my_module_tour", {
    steps: () => [
        { trigger: ".o_my_button", run: "click" },
        { trigger: ".o_my_result" },
    ],
});
```

Run it from Python with `self.start_tour("/odoo", "my_module_tour", login="admin")`.

---

## Best Practices

### Use Reactive Hooks for Side Effects

```javascript
setup() {
    useEffect(() => {
        document.title = this.state.title;
    });
}
```

Use `onMounted` / `onPatched` only for work on the DOM after a render, such as a measure.

### Cleanup Resources

```javascript
setup() {
    onWillDestroy(() => {
        // Cleanup here
    });
}
```

`useListener` and `useEffect` clean up on their own; an effect may return a cleanup function.

### Avoid Direct DOM Manipulation

Use templates, reactive state and `signal.ref()` instead.

### Other Rules

- Keep components small: one responsibility each.
- Prefer a plain function or `computed` over a getter for derived values.
- Sort comparators end on `id`; batch RPCs; do not call `orm` in a loop.
- Use `window` members directly (`setTimeout`, `localStorage`), not `browser.`; import
  `location` from `@web/core/browser/browser`.
- Order overlapping calls with `KeepLast` / `Mutex` from `@web/core/utils/concurrency`.

---

## Migrating from 19

A 19 addon does not load on 20 as is. The upgrade script covers part of it:
`odoo-bin upgrade_code --script owl3-migration --addons-path=<core>,<custom>`
(`odoo/upgrade_code/owl3-migration.py`).

| 19 | 20 |
| --- | --- |
| `static props = {...}`, `static defaultProps` | `props = useProps({ x: t.string().optional(default) })` (manual) |
| `useState({...})`, `reactive` | `proxy({...})` |
| `useRef("x")`, `t-ref="x"` | `x = signal.ref()`, `t-ref="this.x"` (manual) |
| `t-model="state.x"` | `t-model.proxy="this.state.x"` (manual) |
| `useExternalListener` | `useListener` (manual) |
| `onWillUpdateProps` | `computed`, `useOnChange` or a signal prop (manual) |
| `t-portal="'body'"` | `<Portal target="'body'">` (manual) |
| `env.debug`, `env.isSmall` | `usePlugin(DebugModePlugin).isActive()`, `usePlugin(UIPlugin).isSmall()`; the old keys throw (`env.js:16-24`) |
| `state.x`, `props.x`, `t-on-click="inc"` | `this.state.x`, `this.props.x`, `t-on-click="this.inc"` |
| `t-esc` | `t-out` |
| `t-slot` | `t-call-slot` |
| `<t t-set>` inside `<t t-call>` | attributes on the `t-call` |
| `useService("orm")` | `usePlugin(ORM)` (shim still works) |
| `useService("rpc")`, `this.rpc(...)` | `import { rpc } from "@web/core/network/rpc"` |
| `notification.notify({...})` | `notification.add(message, {type})` |
| `orm.create(model, {...})` | `orm.create(model, [{...}])` |
| `publicWidget`, jQuery | `Interaction` in `public.interactions` |
| QUnit | Hoot |
| `fa fa-*` | `<i class="oi" data-icon="...">` |

The script targets an older state of the compatibility layer, so part of its output does not run on
current core. After it, search the addon for these and convert by hand:

| Script output | Why it fails |
| --- | --- |
| `useRef`, `useComponent`, `onRendered`, `useExternalListener`, `useChildSubEnv` from `@web/owl2/utils` | Not exported there: `undefined` at import (`owl2/utils.js:9-16`) |
| `t-custom-ref`, `t-custom-model` | `Custom directive "ref" is not defined`; only `t-custom-click` and `t-custom-portal` exist |
| `usePlugin(ActionManagerPlugin)` | The class is `ActionPlugin` |
| `@web/core/util/sortable_plugin` | The folder is `core/utils/` |

Odoo 20 core still loads a temporary compatibility layer from `addons/web/static/src/owl2/`
(`useLayoutEffect`, `useEnv`, `useSubEnv`, `onWillRender`, `t-custom-portal`). It exists
for code not yet migrated and is being removed: do not use it in new code. Note that
`useEffect` changed meaning in OWL 3 (no dependency list, runs at setup); the script maps
the old hook to `useLayoutEffect` to keep the old behaviour, so convert it by hand to
`useEffect` or `useOnChange`.

---

## References

- OWL 3 types: `addons/web/static/lib/owl/owl.d.ts`
- Odoo 20 web core: `addons/web/static/src/core/`
- Odoo 20 web guidelines: `skills/odoo-web-guidelines/` in the Odoo 20 source
