# Odoo 20 Documentation - AI Agents Setup

Setup guide for using Odoo 20 documentation with AI coding assistants (Cursor, Claude Code, Windsurf, Aider, etc.).

## Quick Start

### Install via skills.sh (Recommended)

```bash
# Add Odoo 20 skill to your project
npx skills add unclecatvn/agent-skills
```

Visit [https://skills.sh/](https://skills.sh/) for more installation options.

### Cursor IDE - Remote Rule

Configure once in Cursor settings:
- `Settings` → `Rules` → `Add Remote Rule`
- Source: `Git Repository`
- URL: `git@github.com:unclecatvn/agent-skills.git`
- Branch: `main`
- Subfolder: `skills/odoo-20.0/`

---

## Guide Reference

| File | Purpose | When to Use |
|------|---------|-------------|
| `SKILL.md` | Master index for all guides | Find the right guide for your task |
| `references/odoo-20-actions-guide.md` | Actions (window, URL, server, cron) | Creating actions, menus, scheduled jobs |
| `references/odoo-20-controller-guide.md` | HTTP controllers, routing | Writing endpoints |
| `references/odoo-20-data-guide.md` | XML/CSV data files, records | Creating data files |
| `references/odoo-20-decorator-guide.md` | @api decorators usage | Using @api decorators |
| `references/odoo-20-development-guide.md` | Module structure, wizards | Creating new modules |
| `references/odoo-20-field-guide.md` | Field types, parameters | Defining model fields |
| `references/odoo-20-manifest-guide.md` | __manifest__.py reference | Configuring module manifest |
| `references/odoo-20-mixins-guide.md` | mail.thread, activities, mixins | Adding messaging, activities |
| `references/odoo-20-model-guide.md` | ORM methods, CRUD, domains | Writing model methods |
| `references/odoo-20-migration-guide.md` | Porting from 19, migration scripts | Upgrading modules |
| `references/odoo-20-owl-guide.md` | OWL 3 components, hooks, plugins | Building OWL UI |
| `references/odoo-20-performance-guide.md` | Performance optimization | Fixing slow code |
| `references/odoo-20-reports-guide.md` | QWeb reports, templates | Creating reports |
| `references/odoo-20-security-guide.md` | `ir.access`, groups, field access | Configuring security |
| `references/odoo-20-testing-guide.md` | Test classes, decorators, mocking | Writing tests |
| `references/odoo-20-transaction-guide.md` | Database transactions, error handling | Savepoints, UniqueViolation |
| `references/odoo-20-translation-guide.md` | Translations, localization, i18n | Adding translations |
| `references/odoo-20-view-guide.md` | XML views, actions, menus | Writing view XML |

---

## AI Agent Configuration

### Cursor IDE

Globs patterns used by Cursor:

| File | globs Pattern |
|------|---------------|
| `SKILL.md` | `**/*.{py,xml,csv,js,ts,css,scss}` |
| `references/odoo-20-actions-guide.md` | `**/*.{py,xml}` |
| `references/odoo-20-controller-guide.md` | `**/controllers/**/*.py` |
| `references/odoo-20-data-guide.md` | `**/*.{xml,csv}` |
| `references/odoo-20-decorator-guide.md` | `**/models/**/*.py` |
| `references/odoo-20-development-guide.md` | `**/*.{py,xml,csv,js,ts,css,scss}` |
| `references/odoo-20-field-guide.md` | `**/models/**/*.py` |
| `references/odoo-20-manifest-guide.md` | `**/__manifest__.py` |
| `references/odoo-20-mixins-guide.md` | `**/models/**/*.py` |
| `references/odoo-20-model-guide.md` | `**/models/**/*.py` |
| `references/odoo-20-migration-guide.md` | `**/migrations/**/*.py` |
| `references/odoo-20-owl-guide.md` | `static/src/**/*.{js,xml}` |
| `references/odoo-20-performance-guide.md` | `**/*.{py,xml}` |
| `references/odoo-20-reports-guide.md` | `**/report/**/*.xml` |
| `references/odoo-20-security-guide.md` | `**/security/**/*.{csv,xml}` |
| `references/odoo-20-testing-guide.md` | `**/tests/**/*.py` |
| `references/odoo-20-transaction-guide.md` | `**/models/**/*.py` |
| `references/odoo-20-translation-guide.md` | `**/*.{py,js,xml}` |
| `references/odoo-20-view-guide.md` | `**/views/**/*.xml` |

### Claude Code

Claude Code reads:
- `CLAUDE.md` - Project overview and quick reference
- `SKILL.md` - Master index for all guides
- Individual guides in `references/` - Detailed information

### Other Agents

| Agent | Setup |
|-------|-------|
| Windsurf | Same as Cursor (uses `.mdc` files) |
| Continue | Place `CLAUDE.md` or `SKILL.md` in root |
| Aider | Place `CLAUDE.md` or add to prompt |
| OpenCode | Copy skill folder to project - no additional config needed |

---

## Cursor / Claude Skills Folder

After installing via `npx skills add unclecatvn/agent-skills`, the skill is placed at:

```
.cursor/skills/
└── odoo-20/
    └── SKILL.md

.claude/skills/
└── odoo-20/
    └── SKILL.md
```

---

## Key Odoo 20 Changes

| Change | Odoo 19 | Odoo 20 |
|--------|-----|-----|
| Access rights | `ir.model.access.csv` + `ir.rule` | `security/ir.access.csv` (`ir.access`) |
| QWeb output | `t-out` (`t-esc` deprecated) | `t-out` only |
| `t-call` parameters | `<t t-set>` children | attributes on the `t-call` node |
| Icons | FontAwesome `fa fa-*` | Material Symbols `<i class="oi" data-icon="..."/>` |
| OWL | 2.8, `static props`, `useState` | 3.0, `useProps`, `proxy`, `this.` in templates |
| Config parameters | `get_param` | `get_str` / `get_int` / `get_bool` |
| Test tags default | `at_install` | `post_install` |
| Unit of measure | `product_uom`, `product_uom_id` | `uom_id` in stock, purchase and mrp |

The full list, with the `odoo-bin upgrade_code` scripts that rewrite most of it, is in
`references/api-highlights.md`.

## Coding Conventions

Before writing code, run the `odoo-workflow` skill if it is installed (trace the real
source, Context Brief with `file:line`, definition of done); install it alongside this pack.

Read `references/api-highlights.md` before writing code and apply its Quick review
checks: the ❌ items are what not to use in Odoo 20.

Apply the Coding Conventions section in the guide you open. Odoo 20 runtime
behavior takes precedence, followed by the surrounding addon style; keep
convention-only changes focused. The Odoo 20 source ships Odoo's own house rules
in `<odoo_root>/skills/` (`odoo-guidelines`, `odoo-web-guidelines`,
`odoo-security`): read the matching section when the checkout has it.

- Use the development guide for module layout, asset, JavaScript, CSS, and
  SCSS conventions.
- Use the data, action, report, security, and view guides for XML formatting
  and external IDs.
- Use the model, field, decorator, performance, transaction, and translation
  guides for Python, recordsets, context, database work, and i18n.
