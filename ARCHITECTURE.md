# Architecture

Strictify ships Python enforcement instructions and assets for Claude Code and
Codex. Both hosts use `.claude-plugin` metadata and the skills under `skills/`.
The agent analyzes a target repo, proposes changes, and applies approved categories.
The sibling coding-conventions skill owns advisory design guidance. Linked project
conventions provide persistent guidance for both hosts; neither skill installs Hookify.

## Codemap

### `.claude-plugin/`

`plugin.json` declares the plugin; `marketplace.json` makes it installable.
Their names must be `strictify`, with exactly one matching marketplace registration.
Versions are synchronized on release; a deliberate plugin-only bump may await release.

### `.github/workflows/` and `tools/`

`checks.yml` runs the full gate on pushes and pull requests. After a successful
push to `main`, `tools/prepare_plugin_release.py` preserves a deliberate version
increase in `.claude-plugin/plugin.json` or bumps its patch version, then
synchronizes the marketplace. Version comparison uses the branch HEAD before the
whole push, so a manual bump in an earlier pushed commit is preserved. CI checks
the synchronized release before committing it.
Source-commit metadata supports retries; stale runs cannot overwrite newer pushes.
The full gate uses the same tool's read-only `--check` to validate manifest identity.

### `commands/strictify.md`

The `/strictify` entry point gathers repo context through shell substitutions and
invokes the skill.

### `skills/strictify/`

- `SKILL.md`: categories and the analyze/propose/apply workflow.
- `references/`: tool configs, Beartype integration, conditional releases,
  and architecture contracts.
- `scripts/`: four standalone hooks.
- `assets/`: behavior-testing directive, which goes in `.claude/`.
- [Advisory migration](skills/strictify/references/advisory-migration.md) owns
  replacement of Hookify reminders and the limits of i-insist integration.

### `skills/coding-conventions/`

`SKILL.md` provides the review and convention-documentation workflow.
References separate module structure, types and boundaries, change workflow,
and preferences and documentation. The skill routes to relevant topics without
loading every guide. Strictify uses these guides for its advisory categories
rather than maintaining another copy.
The documented boundary parser is exercised by `tests/test_shipped_policy.py`.

## Invariants

- The plugin has no application runtime or install dependencies. Agents copy
  assets into target repos, where the configured tools enforce policy.
- The four single-file hooks remain standalone and stdlib-only. The architecture
  checker is a pinned external hook, never copied source.
- Hooks accept filenames, emit a file/line location, message, and remediation, and
  exit nonzero on violations. Exemptions use `# allow: {hook-name}` on the relevant
  line, or in the first five lines for file length. Ruff reports syntax and
  encoding errors. See [hook contracts](skills/strictify/SKILL.md#scripts-and-assets).
- Merge target config without weakening user settings. For a legacy YAML hook
  migration, preserve behavior, verify native `prek.toml`, then remove the old file.
- CI synchronizes both manifests' versions from `.claude-plugin/plugin.json`.

## Repository boundary enforcement

[architecture.toml](architecture.toml) is checked by the pinned
[architecture-boundaries](https://github.com/crypdick/architecture-boundaries)
hook, the sole architecture checker. The policy owns registration, exact public
modules, and dependency directions.

Hooks and repository tools are exact single-module units; tests form a separate
unit. This repo needs no application layers, composition roots, inbound budgets,
or debt baseline.

All scanned sources are stdlib-only. Exact standalone declarations also prohibit
first-party imports for independent scripts and designated test harnesses. The
loader exception permits the public-hook harness only; unused exceptions fail.
Tests exercise single-file hooks with isolated import paths.

Git supplies tracked and non-ignored untracked Python files across the repository
root. Unowned modules, source symlinks, and stale declarations fail. The checker's
[README](https://github.com/crypdick/architecture-boundaries#readme) owns the
schema, installation, baseline format, and AST limitations.

`prek.toml` runs the pinned hook over the whole tree. CI runs the same hook suite. Use `uvx prek install` locally and
`uvx prek run --all-files` to verify. Checks require Python 3.11+ and Git.

## Non-goals

Strictify targets Python repos. This plugin repo has no `pyproject.toml` or
application package, so its gate covers hygiene, Ruff, mypy, architecture, manifest
identity, and unittest regressions rather than every target-repo category.

Update this map when categories or invariants change.
