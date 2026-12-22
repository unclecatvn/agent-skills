# Changelog

All notable changes to this project will be documented in this file.

## [1.0.21]

### Release Description
Adds the Odoo 20 pack, and makes the toolkit Odoo-only. Odoo 20 breaks most 19 addons: `ir.model.access` and `ir.rule` give way to one `ir.access` model that denies by default, OWL 3 replaces `static props` and `useState`, FontAwesome, jQuery, QUnit and `t-esc` are gone, `odoo.http` is a package, `get_param` became typed getters, and many business models and fields were renamed (`product_uom` is `uom_id`, `hr.leave.type` is `hr.work.entry.type`, `stock.scrap` is a `stock.move`). The pack started from the 19 pack, was patched against the Odoo 20.0 community source, and was rechecked at commit `81171d3e8` (2026-12-15). Its samples were run on Odoo 20: a module written by an agent from the pack alone (9 of 9 tests, after three gaps it found were fixed), then an addon made of the newer samples (16 of 16 tests, with the views, a custom list view and a client action opened in Chrome). Receiving bus messages in JavaScript, embedded actions and the report converters were checked against the source only.

### Added
- `skills/odoo-20.0/`: the Odoo 20 pack, made of `SKILL.md`, `CLAUDE.md`, `AGENTS.md`, 18 guides and `api-highlights.md`.
  - `api-highlights.md` lists what changed from 19, with `path:line` evidence, and what each `odoo-bin upgrade_code` script rewrites and leaves to you.
  - The migration guide has tables of the business modules, models and fields renamed or removed since 19. The names were compared with the source of both versions.
  - Security is rewritten for `ir.access`. It warns that the conversion script could grant too much access before December 2026: update the core checkout before running it.
  - OWL is rewritten for OWL 3: plugins, hooks, registries, custom views, client actions, bus messages, and the output of `owl3-migration` that does not run on the current core.
  - New, or much fuller than in the 19 pack: company-dependent fields, compute options, `selection_add`, sequences, the settings page, `odoo-bin` commands, bus notifications, `@api.readonly`, read-only API keys, `user_writeable`, HTTP mocking and record assertions, the attributes of each view type, field and view widgets, cron outcomes, embedded actions and report converters.
  - Claims that were already false on 19 are gone: `message_post_with_view`, `useService("rpc")`, `from odoo.http import redirect`, tour `import tour`, calendar `date_end`, `fields_lines`.
  - Conventions point at the house rules Odoo 20 ships in `<odoo_root>/skills/`. They are referenced, not copied.
- `tests/test-skills.js`: code samples in the 20 pack may not use an API removed in 20 unless the sample is labelled as old or bad. The 20.0 testing guide joins the `freeze_time` check.
- `tests/test_odoo_trace.sh`: an `ODOO_ROOT_20` block covering `CachedModel`, `ir.access.csv` xmlids, generated category xmlids and renamed `res.partner.bank` fields. With the 18, 19 and 20 checkouts it runs 131 checks.
- `tests/evals/odoo-workflow/evals.json`: five Odoo 20 traps (25-29): porting access rights, the config parameter getter, `t-call` parameters, OWL 3 props and the `BaseCommon` test user. They have not been run with agents yet.
- `website/`: a landing page (English and Vietnamese, light and dark): a terminal replaying real `odoo_trace` output on Odoo 18 source, the intro film (`intro.mp4`), the six failures it targets, the workflow, the trace helper, the `x_age_days` comparison, the benchmarks, the toolkit and the three install routes with copy buttons. `.github/workflows/pages.yml` publishes it to GitHub Pages when it changes on `main` (Settings → Pages → Source: GitHub Actions).
- `lib/video/`: the 64-second intro film, as code. `intro.html` draws every frame as a function of time (the HUD, the architecture diagram, the `sale.order` trace graph, the pipeline, the benchmark charts); `score.mjs` synthesizes a 120 BPM score and a sound for every motion on the picture's cues; `render.py` renders both to a 1080p60 MP4 with Playwright and ffmpeg. Every `odoo_trace` line in it is the helper's output on Odoo 18.0 source, every number is from the benchmark. The rendered MP4 is ignored here.

### Changed
- `odoo_trace.py`:
  - Knows `models.CachedModel`: its kind, its `_auto` default and its core class in the MRO.
  - The generated `module_category_*` citation finds the 20.0 `db.py` line.
  - Labels read "Odoo 19+".
- `odoo-workflow`, `definition-of-done.md`, `odoo-code-review`, `odoo-code-tracer`: Odoo 20 is supported.
  - The S1 grep also finds `ir.access.csv` rows.
  - On 20, a model without access logs nothing, so the definition of done checks for a permission row.
  - `--test-tags /<module>` also runs the module's hoot tests through `CrossModule` (they need `websocket-client`, and are skipped but still counted without it).
  - On 20, `db drop` of a missing database exits 1.
  - `read_group`, `_access_domain`, `json2` / `bearer_scope` and the multi-company rule are covered per version.
- `tests/odoo-workflow-greps.sh`: the single-quoted `inherit_id` check passes on 18, 19 and 20.
- `README.md`, `README.vi.md`, `website/index.html` and the plugin descriptions now cover Odoo 16-20.
- `.skillspector-baseline.yaml`: regenerated by SkillSpector 2.9.6. New entries are the same false positives as the 16-19 packs, each with a reason.
- Removed the `slide`, `flow-diagram` and generic `code-review` skill packs and the `planner` agent: the toolkit is now Odoo-only. Odoo review stays with the `odoo-code-review` agent.

## [1.0.20]

### Release Description
`odoo-workflow` now finds the Odoo runtime and traces Python symbols with a bundled read-only helper instead of hand-written greps. Measured on Odoo 18 and 19 source (`tests/evals/odoo-workflow/benchmark.md`): the 1.0.19 recipe answered 12 of 34 trace questions correctly under zsh, the shell Claude Code runs on macOS, because `$ROOTS` does not split there and every lookup came back empty, which reads as NOT FOUND. Under bash it answered 20 of 34, missing fields from mixins and prototype parents, xmlids defined in CSV files, base method signatures, and report models without log fields. The helper answers 34 of 34 with about a tenth of the output. It also finds the Odoo core when the conf lives outside the project, which the 1.0.19 fallback never did in any of the three real projects checked. With Opus agents on the 24 evals, answer quality is at the ceiling for both versions (70/71 vs 71/71 expectations, 0 vs 2 wrong citations); the new version needs 12-18% fewer tool calls and 7-16% less context. Against no skill at all, it passes 23/23 expectations vs 21/23 when the agent is not told where Odoo is, and a blind grader prefers it in 16 of 32 pairs (6 for no skill, 10 ties), at about twice the output tokens. The definition of done was run end to end on scratch databases on 18 and 19 and rewritten from what actually happened. The Odoo 16-19 packs and both agents lose several claims the source disproves.

### Added
- `skills/odoo-workflow/scripts/odoo_trace.py` - stdlib-only, read-only helper: `env`/`roots` (`.claude/odoo.json`, `.claude/launch.json`, conf discovery, `.odoo-version` checked against `release.py`, addons roots in Odoo's own order), `model`, `field` (own, `_inherit` parents, `_inherits`, `base`, magic fields from `_log_access`/`_auto`, dotted paths), `method` (`super()` order, hooks with absolute lines, AMBIGUOUS overrides), `depends`, `xmlid` (loaded XML/CSV records, generated `model_`/`field_`/`selection__`/`module_`/chart-template ids), `unlisted` (files the manifest or `__init__.py` never load). Exit 0 found, 1 NOT FOUND, 2 setup error; long lists are capped, `--all` lifts the cap.
- `skills/odoo-workflow/references/definition-of-done.md` - the Step 5 commands, each run on 18 and 19: one scratch database for install and tests (`--http-port`, `--workers=0`, a summary counting more than 0 tests), upgrade test on an `odoo-bin db duplicate` copy with the migration version rules, `unlisted`, i18n (18 needs `i18n/` first; 19 takes the module before `-l`, `-o` keeps `vi_VN.po`), `msgmerge --no-fuzzy-matching --backup=none`, `odoo-bin db drop`, a security list, and hygiene checks per git repository.
- `tests/test_odoo_trace.sh` + `tests/fixtures/odoo_trace/` - 67 fixture checks in `npm test`, 107 with `ODOO_ROOT_18`/`ODOO_ROOT_19`, under bash and zsh.
- `tests/bench_odoo_workflow.py` - the 1.0.19 grep recipe (zsh and bash) against the helper on real checkouts, plus a core-in-roots check for real project directories.
- `tests/evals/odoo-workflow/` - twelve new evals (mixin field, prototype copy, CSV xmlid, report model create_date, OWL t-inherit, controller override, Odoo 19 i18n export, multi-company model, portal sudo, traceback entry, Odoo 19 constraint, mixin method signature); eval 11 now requires the migration; every reference answer re-checked against source. `benchmark.md` records the agent runs: 1.0.19 vs 1.0.20, and no skill vs 1.0.20 (32 blind-graded pairs).

### Changed
- `skills/odoo-workflow/SKILL.md` - Step 0 resolves the runtime through the helper; Step 1 uses the helper for Python symbols and zsh-safe greps over `$(odoo_trace roots)` for views (including `inherit_id` split over two lines), OWL `t-inherit`, JS `patch()`, routes and controller subclasses, ACLs and rename impact; Brief rules for company rules, schema changes (manifest bump plus migration script), `sudo()` audits, xmlids, magic fields and missing `groups=`; Brief-only and fast paths; the description also triggers on pasted tracebacks and symbol questions. `globs` is dropped: Claude Code skills do not read it.
- `skills/odoo-workflow/templates/CLAUDE.md` - machine-local `.claude/odoo.json`, scratch databases only, migrations for stored-field changes, one commit and PR per repository.
- `agents/odoo-code-tracer.md`, `agents/odoo-code-review.md` - version resolution matches the workflow (no "dominant manifest major", no 19.0 default); pack, roots and helper are passed in or located, else `pack not found`; `read_group` advice per version; `sudo()` needs a stated bypass and a prior access check; multi-company checks; hygiene per repository; invented symbols removed from the tracer's entry-point table and scenarios.
- `skills/odoo-1[6-9].0/` - record rules use `company_ids` (not `user.company_ids`) with the real evaluation context; rule tests use `with_user()`; `check_company` / `_check_company_auto`; Odoo 19 ignores `_sql_constraints` (`models.Constraint` / `Index` / `UniqueIndex`), `@api.private`, `read_group` deprecated; Odoo 18 `check_access` / `has_access`; Odoo 19 `i18n export` argument order and ISO-code file names; `msgmerge` without fuzzy matching; demo defaults per version; no `<report>` tag in 18/19; XML `eval` context; invented translation APIs removed from the 19 guide. Each pack's `SKILL.md`, `CLAUDE.md` and `AGENTS.md` points at `references/api-highlights.md` before writing code.
- `README.md` - rewritten for users: why the toolkit exists, a real task run with and without the skill (same model, blind-graded against the Odoo 18 source) with the aggregate numbers and their cost, installation routes, first run in an Odoo project, how the workflow and its helper work, everyday prompts, runtime and version resolution, limits, and testing.
- `tests/test-skills.js` - the Step 1 greps run on fixtures under bash and zsh; the helper suite runs in `npm test`.
- `tests/odoo-workflow-greps.sh` - the new greps against real source under both shells.
- `.skillspector-baseline.yaml` - regenerated with SkillSpector 2.9.6 after the intentional changes; new entries carry a reason.

### Removed
- `tests/fixtures/odoo_workflow/models.py` - the Python greps it tested are replaced by the helper.

## [1.0.19]

### Release Description
Publishes the CLI to npm again. `@unclecat/agent-skills-cli` stopped at 1.0.9 because no release since then ever ran `npm publish`: the release workflow only tagged and created GitHub releases. `npx @unclecat/agent-skills-cli` therefore still shipped the 1.0.9 pack set, without `odoo-16.0`, `odoo-workflow`, `odoo-commit`, or `flow-diagram`, so the README's CLI commands for those packs failed. Releases now publish through npm trusted publishing. Also replaces the README header with new showcase images.

### Fixed
- `.github/workflows/release.yml` - publish to npm after the GitHub release, through trusted publishing (`id-token: write`, Node 24, npm 11.5.1+), skipped when the version is already on npm.
- `package.json` - add `repository`, which npm trusted publishing and provenance require to match the GitHub repository.

### Changed
- `README.md` - new hero and toolkit overview images; release section says how the CLI reaches npm; contributing section points to the real-source check for `odoo-workflow` grep commands; the workflow skill's version sources match 1.0.18 (`release.py`, short manifest versions ignored).
- `lib/image/` - `hero.png` and `overview.png` replace `header-new.png`; `lib/image/README.md` records the prompts used to generate them.

## [1.0.18]

### Release Description
Hardens the `odoo-workflow` trace against invented Odoo symbols. The Step 1 commands were measured against Odoo 18 and 19 source with an AST ground truth: the old `_inherit` grep missed every multi-line `_inherit` list (9 `mail.thread` extensions per version), the field grep missed annotated definitions such as `res.partner.country_id`, and the view-inheritance grep only matched QWeb templates, never `ir.ui.view` records. The skill now fixes those commands, adds hook, delegation, path, anchor-provenance and rename-impact tracing, and gives the Context Brief explicit `NOT FOUND` / `UNCERTAIN` / `AMBIGUOUS` states with version-checked rules for load order, generated xmlids, magic fields, and Odoo 19's changed `_name` inference.

### Changed
- `skills/odoo-workflow/SKILL.md` - Step 1 rewritten as a quoted command block (multi-line `_inherit`, chained `_name`, annotated fields, `_inherits`, method hooks, `ir.ui.view` and QWeb inheritors in either quote style, anchor nodes, rename impact); class-ownership and name-less class rules; `release.py` version source; Brief cell states and rules for redefined fields, paths, `depends`, override order, generated xmlids, magic fields, and xpath anchors; override the narrowest hook; fresh-install check in the definition of done. Examples no longer overlap the eval traps.
- `skills/odoo-19.0/SKILL.md`, `skills/odoo-19.0/CLAUDE.md` - core references point to `odoo/orm/models.py`, `odoo/orm/fields.py`, `odoo/orm/decorators.py`.

### Added
- `tests/test-skills.js` + `tests/fixtures/odoo_workflow/` - the Step 1 commands must appear verbatim in the skill and flag exactly the tagged fixture lines.
- `tests/odoo-workflow-greps.sh` - runs the Step 1 commands against a real Odoo checkout (`ODOO_ROOT=...`) and checks hand-verified evidence.
- `tests/evals/odoo-workflow/` - twelve anti-hallucination traps with fixture modules (`x_eval`, `x_eval_port`) in skill-creator `evals.json` format.

## [1.0.17]

### Release Description
Makes the Odoo review and tracer agents actually load from the Claude Code plugin. Both lived at `agents/<name>/SKILL.md`, which the plugin loader never scans, and `plugin.json` listed them under an `agents` key that replaces default discovery instead of adding to it - so `claude plugin details agent-skills` reported `Agents (0)` while all ten skills loaded fine. The agents are now flat files next to `planner.md`, discovered the same way.

### Fixed
- `agents/odoo-code-review.md`, `agents/odoo-code-tracer.md` - moved out of per-agent directories (`git mv` from `<name>/SKILL.md`); the plugin loader only reads flat `.md` files in `agents/`.
- `.claude-plugin/plugin.json` - dropped the `agents` key; an explicit list replaces default discovery and did not load these files.

### Changed
- `tests/test-skills.js` - validates flat agent files as well as skill directories.
- `README.md` - agent links and the project-structure tree follow the new paths.

## [1.0.16]

### Release Description
Fixes the Claude plugin marketplace, which could not be added at all in 1.0.15: `agent-skills` is reserved for official Anthropic marketplaces, so `claude plugin marketplace add` refused the manifest even though `claude plugin validate` passed it. The marketplace is now `unclecat-agent-skills`; the plugin id stays `agent-skills`.

### Fixed
- `.claude-plugin/marketplace.json` — marketplace `name` renamed to `unclecat-agent-skills` (reserved-name rejection on `claude plugin marketplace add`).

### Changed
- `README.md` — plugin section now shows the actual `marketplace add` / `install agent-skills@unclecat-agent-skills` commands.

## [1.0.15]

### Release Description
Adds the `odoo-workflow` skill — a mandatory trace-before-code gate for Odoo 16–19 that turns a request into a Context Brief with `file:line` citations from the real addons before any code is written, then closes with a version-aware definition of done (tests, ACL, `.pot`/`.po` regeneration, no `ponytail:` markers, no AI attribution). Alongside it: the `sudo()` naming convention (`<name>_sudo`) across all packs and the review agent, correct Odoo 19 `odoo-bin i18n` commands, and Claude plugin manifests that pass `claude plugin validate`.

### Added
- `skills/odoo-workflow/` — pre-code gate + definition of done, with a project `CLAUDE.md` template (`templates/CLAUDE.md`) that pins the Odoo version and forbids `ponytail:` comments and AI attribution.
- `sudo()` naming convention in the Coding Conventions of every `odoo-1[6-9]-security-guide.md`; one-line detector in the review agent, exercised by `npm test` against `tests/fixtures/sudo_naming.py`.
- `agents/odoo-code-review/SKILL.md` — `_sudo` check under Security and a blocking Hygiene section (ponytail markers, attribution, stale `.pot`).
- `skills/odoo-commit/SKILL.md` — Pull Requests section; explicit list of forbidden attribution lines.
- Odoo 19 translation guide — Quick Checklist with `.pot`/`.po` steps; Odoo 18 checklist split into pot + po items.
- `tests/test-skills.js` — version parity check across `package.json`, `plugin.json`, `marketplace.json`.

### Changed
- `skills/odoo-1[6-9].0/{SKILL,CLAUDE,AGENTS}.md` point to `odoo-workflow` from their Coding Conventions.
- `README.md` — Odoo project setup steps (`.odoo-version`, CLAUDE.md template, `attribution` setting) and the new pack row.

### Fixed
- `.claude-plugin/plugin.json` / `marketplace.json` rewritten to the schema Claude Code loads (`author` object, `repository` string, explicit `agents`, marketplace `name`/`owner`/`plugins`); versions now track `package.json`.
- `skills/flow-diagram/SKILL.md` frontmatter no longer fails YAML parsing (description moved to a folded block).
- Odoo 19 translation guide used the removed `--i18n-export` / `--i18n-import` flags; replaced with `odoo-bin i18n export|import|loadlang`.

## [1.0.14]

### Release Description
Aligned the Odoo 16–19 skill packs with the official Odoo coding guidelines, so the agents now recommend upstream-sanctioned module structure, naming, and formatting instead of ad-hoc conventions — while keeping each version's runtime APIs intact (Odoo 17 stays on `<tree>` / `group_operator` / `_sql_constraints`; Odoo 18/19 use `<list>` / `aggregator`; Odoo 19 keeps `models.Constraint`). Also unblocks CI: the security-scan job now pins SkillSpector instead of tracking upstream `HEAD`, which had silently moved to 2.9.6 and broken the accepted-findings baseline.

### Added
- Coding-convention routing in `skills/odoo-16.0/`, `skills/odoo-17.0/`, `skills/odoo-18.0/`, `skills/odoo-19.0/` (`SKILL.md`, `AGENTS.md`, `CLAUDE.md`) so the agents load guideline coverage alongside the version pack.
- Guideline sections across the per-version reference guides: module structure and filenames, XML IDs and formatting, reports, security, static-asset layout, Python/ORM patterns, translations, and transactions.
- `tests/test-skills.js` — validator coverage for the versioned testing guidance.

### Changed
- `agents/odoo-code-review/SKILL.md` cites the coding guidelines during review.
- `skills/odoo-*/references/odoo-*-testing-guide.md` — reworked versioned testing guidance.
- `.github/workflows/ci.yml` — `skill-security-scan` pins `skillspector@v2.9.6`; regenerating the baseline is documented next to the pin.
- `.skillspector-baseline.yaml` — regenerated in version-2 format for SkillSpector 2.9.6 (101 accepted findings, all static-analysis false positives in reference documentation).

### Removed
- `docs/superpowers/plans/2026-06-20-odoo-16-review-fixes.md` — obsolete planning file.

### Fixed
- CI `skill-security-scan` no longer fails on every run. Installing SkillSpector from an unpinned Git `HEAD` picked up 2.9.6, which rejects version-1 baselines (`unsupported baseline version 1; expected 2`) and re-scored the remaining findings above the gate.

### Notes
- Ships #24.
- Thank you to **Piruin Panichphol** ([@piruin](https://github.com/piruin)) for the Odoo 16–19 coding-guidelines work in #24 — a second contribution after the Odoo Commit skill in 1.0.13.
- Source for the guidelines: [Odoo coding guidelines](https://raw.githubusercontent.com/odoo/documentation/17.0/content/contributing/development/coding_guidelines.rst).
- Bump the SkillSpector pin deliberately from now on; regenerate the baseline in the same commit.

## [1.0.13]

### Release Description
Added two skill packs for day-to-day agent workflows: interactive HTML+SVG flow/architecture diagrams (`flow-diagram`), and Odoo-style commit guidance (`odoo-commit`) so assistants stage, amend, and message commits the way Odoo projects expect. Flow diagrams ship as one self-contained page with zoom/pan, click-to-highlight flows (traveling dots + destination ping), light/dark theme, collision checkers, a layout-patterns guide, and a freight-logistics reference example. Odoo Commit covers amend-vs-new-commit decisions, explicit staging, `[TAG] module:` subjects, and `git commit -F` before opening a PR.

### Added
- `skills/flow-diagram/` — interactive HTML+SVG flow/architecture diagrams: 2-pane layout, zoom/pan, click-to-highlight flows with traveling dots and destination ping, light/dark theme, offline + browser collision checkers, layout-pattern guide, and freight-logistics reference example.
- `skills/odoo-commit/` — Odoo commit workflow: `[TAG] module:` subjects, amend-vs-new-commit decisions, explicit staging, `git commit -F`, and local history cleanup before PRs.

### Changed
- `.claude-plugin/plugin.json` and `README.md` register `flow-diagram` and `odoo-commit`; README inventory, stats, and current-release pointer updated for 1.0.13.
- `.skillspector-baseline.yaml` extended for flow-diagram static-analysis findings accepted for this release.

### Notes
- Ships #21 (`odoo-commit`) and #22 (`flow-diagram`).
- Thank you to **Piruin Panichphol** ([@piruin](https://github.com/piruin)) for contributing the Odoo Commit skill.

## [1.0.12]

### Release Description
Rewrote the README to reflect the current repository: seven skill packs, version-aware Odoo agents (16–19), accurate install paths, and up-to-date project structure.

### Changed
- `README.md` — updated tagline, stats (~57k lines), and skill inventory; removed references to skills no longer in the repo (payment-integration, brainstorming, writing-skills, mcp-builder).
- `README.md` — documented three install methods: Cursor Skills (`npx skills add`), CLI (`@unclecat/agent-skills-cli init`), and Claude Code plugin.
- `README.md` — added Odoo version-targeting section with a 16/17/18+ comparison table; corrected Odoo 16 modifier guidance (`attrs`/`states`, not direct expressions).
- `README.md` — expanded project structure, contributing notes (SkillSpector baseline, changelog guard), and supported IDE matrix.

### Notes
- Documentation-only release; no skill pack or agent logic changes.

## [1.0.11]

### Release Description
Added the `odoo-16.0` skill pack so the Odoo agents resolve 16.0 explicitly instead of applying 17/18/19-only guidance to Odoo 16 code.

### Added
- `skills/odoo-16.0/` — full Odoo 16 reference pack: `SKILL.md`, `AGENTS.md`, `CLAUDE.md`, `references/api-highlights.md`, and version-specific guides for actions, controllers, data files, decorators, development workflow, fields, manifest, migrations, mixins, models, OWL, performance, reports, security, testing, transactions, translations, and views.

### Changed
- `.claude-plugin` metadata and `README.md` register the Odoo 16.0 pack.
- `agents/odoo-code-review/SKILL.md` and `agents/odoo-code-tracer/SKILL.md` are now version-aware for **16 / 17 / 18 / 19** (resolution order and supported-versions list include 16.0).

### Notes
- Supported version matrix: **16.0, 17.0, 18.0, 19.0**.
- Adds #15.

## [1.0.10]

### Release Description
Made the Odoo agents version-aware (17 / 18 / 19) so they load the right reference pack automatically instead of always citing Odoo 18 APIs. Also fixed broken guide paths in `odoo-code-review`.

### Added
- `skills/odoo-17.0/references/api-highlights.md`, `skills/odoo-18.0/references/api-highlights.md`, `skills/odoo-19.0/references/api-highlights.md` — per-version, version-distinguishing rulesets (list tag, attrs syntax, aggregator parameter, optional `_name` in v19, etc.) that the agents load alongside the general checklist.
- Target-version resolution step in `agents/odoo-code-review/SKILL.md` and `agents/odoo-code-tracer/SKILL.md` with a four-level fallback: explicit argument → project config (`.odoo-version`, `.claude/odoo.json`, `package.json`, `pyproject.toml`) → `__manifest__.py` heuristic → default to latest (`19.0`).
- README section "Targeting an Odoo version" documenting the resolution order.

### Changed
- `agents/odoo-code-review/SKILL.md` rewritten version-neutral. Every guide reference now uses `skills/odoo-${ODOO_VERSION}/references/odoo-${ODOO_MAJOR}-*-guide.md` placeholders resolved at invocation time.
- `agents/odoo-code-tracer/SKILL.md` generalised: agent description, "Specific Patterns" section, and "Related Skills" no longer hard-code Odoo 18.
- `README.md` Odoo example comment generalised from "Odoo 18 conventions" to "Odoo conventions (17 / 18 / 19)" since the pattern is identical across supported versions.

### Fixed
- `agents/odoo-code-review/SKILL.md` guide paths: `skills/odoo/18.0/` → `skills/odoo-18.0/`, and `dev/odoo-18-*-guide.md` → `references/odoo-18-*-guide.md` (the original paths did not exist in the repo).

### Notes
- Supported version matrix: **17.0, 18.0, 19.0**. Older versions are out of scope.
- Addresses #7.

## [1.0.9]

### Release Description
Added the `odoo-17.0` skill pack: 18 reference guides plus `SKILL.md`, `CLAUDE.md`, `AGENTS.md`, all verified against the Odoo 17 source tree.

### Added
- New skill pack `skills/odoo-17.0/` covering Odoo 17 development:
  - `SKILL.md`, `CLAUDE.md`, `AGENTS.md` (master index, Claude Code guide, IDE setup)
  - 18 reference guides in `skills/odoo-17.0/references/`: actions, controller, data, decorator, development, field, manifest, migration, mixins, model, owl, performance, reports, security, testing, transaction, translation, view
- Documented v17-specific conventions that differ from v18/v19:
  - `<tree>` list tag (v18 renamed to `<list>`)
  - Direct expression attributes `invisible="state == 'done'"` — v17 removed the legacy `attrs="{...}"` and `states="..."` forms (the view validator raises `ValidationError` since 17.0)
  - `group_operator=` field aggregation (v18 renamed to `aggregator=`)
  - `_sql_constraints` tuple form (v19 introduced `models.Constraint`)
  - `index=True` on fields (v19 introduced `models.Index`)
  - `cr.execute()` with plain SQL as the primary pattern (v18 added `env.execute_query_dict()`)
  - `read_group()` as the public API (v18 deprecated it in favor of `_read_group()` / `formatted_read_group()`)
  - Kanban templates still use `t-name="kanban-box"` (v19 renamed to `t-name="card"`)
  - Explicit `<div class="oe_chatter">` with `message_follower_ids` / `activity_ids` / `message_ids` (v18 introduced the `<chatter/>` shortcut)
  - `res.groups.category_id` (v19 introduced `privilege_id`)
  - `@api.private` decorator and `@api.ondelete(at_uninstall=False)` are available in v17
  - JSONB-based field translations (no `ir.translation` rows for model fields since v16)
  - Module hooks `pre_init_hook(env)` / `post_init_hook(env)` / `uninstall_hook(env)` all take `env`
  - Migration script entry `def migrate(cr, installed_version):` in `migrations/17.0.X.Y.Z/`
  - Module version string format `17.0.X.Y.Z`
  - `web.assets_common` was merged into `web.assets_frontend` before v17 shipped
- Example manifests use `'author': 'UncleCat'` and every module skeleton includes `i18n/` with a `.pot` template.

### Changed
- Updated root `README.md` skills table to list the new `odoo-17.0` pack.

### Build
- Bumped package version in `package.json` from `1.0.8` to `1.0.9`.

## [1.0.8]

### Release Description
Documentation update focused on modernizing Odoo view examples and improving decorator guide accuracy after merging PR #5.

### Changed
- Replaced legacy `oe_chatter` examples with modern `chatter` usage in:
  - `skills/odoo-18.0/references/odoo-18-view-guide.md`
  - `skills/odoo-19.0/references/odoo-19-view-guide.md`
- Corrected decorator reference from `@api_returns` to `@api.returns` in:
  - `skills/odoo-19.0/references/odoo-19-decorator-guide.md`
- Expanded `@api.returns` documentation with clearer usage patterns and examples in Odoo 19 guide.

### Build
- Bumped package version in `package.json` from `1.0.7` to `1.0.8`.

### Contributors
- [@BOKG](https://github.com/BOKG)

## [1.0.7]

### Release Description
This release standardizes the project release process so GitHub Releases are generated directly from `CHANGELOG.md`, with automated semantic version bump support.

### Added
- Added `bin/release-bump.js` to automate release preparation from `CHANGELOG.md`.
- Added npm scripts:
  - `npm run release:bump` to compute and apply the next semantic version.
  - `npm run release:bump:dry` to preview bump type/version without writing files.
- Added root `CHANGELOG.md` as the canonical source for release notes used by CI.

### Changed
- Updated `.github/workflows/github-release.yml` to build release notes from the matching version section in `CHANGELOG.md`.
- Updated `.github/workflows/auto-tag.yml` to create/edit GitHub Releases using `--notes-file` instead of autogenerated notes.
- Release jobs now validate changelog coverage and fail fast if the target version section is missing.
- Updated release flow to support a docs-first process: write notes in-repo, then push once to publish tag and release.

### Build
- Bumped package version to `1.0.7` in `package.json`.

## [1.0.6]

### Release Description
Focused on release-process clarity and documentation cleanup for the `1.0.6` publish cycle.

#### Changed
- Updated release automation workflows in `.github/workflows/auto-tag.yml` and `.github/workflows/github-release.yml` for clearer tagging and publishing behavior.
- Refined project `README.md` release guidance to better explain the publish flow.

#### Build
- Bumped package version in `package.json` from `1.0.5` to `1.0.6`.

#### Reference
- Compare: https://github.com/unclecatvn/agent-skills/compare/v1.0.5...v1.0.6

## [1.0.5]

### Release Description
Release focused on documentation streamlining and release workflow improvements.

#### Changed
- Improved release automation logic in `.github/workflows/auto-tag.yml` and `.github/workflows/github-release.yml`.
- Updated `README.md` for clearer installation and release instructions.
- Refined skill documentation in:
  - `skills/odoo-18.0/SKILL.md`
  - `skills/odoo-18.0/references/odoo-18-data-guide.md`
  - `skills/slide/SKILL.md`

#### Build
- Bumped package version in `package.json` from `1.0.4` to `1.0.5`.

#### Reference
- Compare: https://github.com/unclecatvn/agent-skills/compare/v1.0.4...v1.0.5

## [1.0.4]

### Release Description
Updated all `odoo-19.0` skill files to match the latest Odoo 19 source code. 12 files were updated across references, `CLAUDE.md`, and `SKILL.md`.

#### Added
- `models.Constraint` coverage (UNIQUE/CHECK syntax, migration from `_sql_constraints`, inherited model overrides).
- `models.Index` examples for declarative composite indexes.
- CamelCase model naming note (`_name` can be auto-derived in Odoo 19).
- `@api.private` decorator guidance and comparison with underscore convention.
- Privilege-based security groups (`privilege_id` and `res.groups.privilege`).
- `read_group()` deprecation note and migration guidance.

#### Changed
- Kanban template examples updated from `kanban-box` to `card`.
- Deprecated `t-esc` replaced with `t-out` across multiple guides.
- Removed `t-raw` references from QWeb directive tables.
- Updated `SKILL.md` description to match new Odoo 19 changes.

## [1.0.3]

### Release Description
Refactored Odoo 18/19 skill structure to align with the skill-creator specification.

#### Changed
- Simplified `SKILL.md` frontmatter to standard fields and rewrote descriptions for clearer activation conditions.
- Renamed `dev/` to `references/` and updated all related paths.
- Updated `AGENTS.md` installation flow (`npx skills add`) and corrected repo/branch/path references.
- Updated `CLAUDE.md` to use `references/` consistently.
- Expanded `odoo-18-model-guide.md` with additional ORM patterns.

## [1.0.2]

### Release Description
Improved Odoo 19 skill documentation structure and corrected Odoo 18 aggregation guidance.

#### Changed
- Enhanced Odoo 19 `AGENTS.md` setup instructions for AI IDEs.
- Improved Odoo 19 `SKILL.md` metadata and guide mapping.
- Corrected Odoo 18 `_read_group()` vs `read_group()` documentation and examples.
- Updated Odoo 18 model and performance guides with clearer aggregation best practices.

#### Fixed
- Fixed incorrect `_read_group()` positioning as "internal-only"; clarified real usage in Odoo base.
- Fixed file-count references in documentation.

## [1.0.1]

### Release Description
Focused on Odoo 18 transaction safety and concurrency control.

#### Highlights
- Added record-locking patterns with `SELECT ... FOR UPDATE NOWAIT`.
- Added safe `savepoint(flush=False)` and `LockNotAvailable` handling examples.
- Improved batch-processing recommendations to reduce transaction conflicts.
- Added guidance for choosing locking and savepoint strategies.

## [1.0.0]

### Release Description
First stable release of Agent Skills as a comprehensive knowledge pack for AI coding assistants.

#### Added
- 8 skill packs: Odoo 18.0, Odoo 19.0, DTG Base, Payment Integration, Code Review, Brainstorming, Writing Skills, MCP Builder.
- Expert agents: Odoo Code Review Agent and Planner Agent.
- Intelligence rules: Coding Style and Security guidance.
- Large documentation baseline (100+ markdown files, 10k+ lines).

#### Notes
- Release includes CLI installation flows via `npx` and npm package usage.
- Release provides broad IDE compatibility guidance (Cursor, Claude Code, Windsurf, Aider).
