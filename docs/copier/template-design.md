---
title: Copier Template Design
status: stable
owners: [template-team]
---

# Copier Template Design

This repository is a [Copier](https://copier.readthedocs.io/) template. Users run `copier copy` to generate projects from it.

## Template Variables

### User Inputs

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `project_name` | str | "My Python Project" | Human-readable name |
| `package_name` | str | (derived) | Python package name (snake_case) |
| `author_name` | str | "Your Name" | Author |
| `author_email` | str | "you@example.com" | Email (validated) |
| `python_version` | choice | "3.11" | Min Python: 3.10, 3.11, 3.12 |
| `include_example_code` | bool | true | Full working examples |
| `include_github_actions` | bool | false | GitHub Actions lint and test workflows |
| `include_dev_scripts` | bool | true | Setup/test scripts |
| `license` | choice | "MIT" | MIT, Apache-2.0, BSD-3-Clause, GPL-3.0, Proprietary |

### Computed

- `cli_command` — derived from `package_name`
- `module_path` — `<package_name>.cli.main`
- `current_year` — auto-generated

## What Stays Fixed

- Architecture pattern (functional services, protocols, context objects)
- Directory structure (`domain/`, `services/`, `adapters/`, `cli/`)
- Tooling choices (uv, ruff, pytest, Typer)
- Testing strategy (fakes over mocks)

## Conditional Content

Files use `{% if include_example_code %}` to include or omit working examples. When disabled, the shared
files (`__init__.py` exports, `services/context.py`, `cli/main.py`) keep only a skeleton with comments
explaining the pattern, and the example-only modules and tests are not generated at all: `copier.yml` `_exclude`
lists them under `{% if not include_example_code %}` (as docstring-only stubs, every `copier update`
recreated them in a project that had deleted them).

Conditional features:
- `include_github_actions` — `.github/workflows/lint.yml` (ruff check and format) and `test.yml` (pytest,
  where no tests collected passes), both on uv. Off by default: projects on Forgejo run CI there, and Forgejo
  falls back to `.github/workflows/` only when there is no `.forgejo/workflows/`
- `include_dev_scripts` — `scripts/setup.sh` and `scripts/test.sh`
- `graft_docs` (graft's name, kept so existing answer files still apply) — `flake.nix` (tuteur 0.3.0's `mkFlake`,
  which reads tuteur's folder `.patterns/`; it names no pattern) and the Forgejo workflows: tuteur's `tuteur-check` and
  `tuteur-upgrade`, and python-kit's own `python-kit-upgrade`. The copy's tasks add python-kit (at the tag being
  generated from) and knowledge-base-kit into `.patterns/` as git submodules (`tuteur add`)

## Post-Generation

Copier runs automatically after generation:
1. `uv sync` — install dependencies
2. `git init` — initialize repository
3. `git add .`; with `graft_docs`, `nix run .#tuteur add` for `.patterns/python-kit` and
   `.patterns/knowledge-base-kit` (git submodules at release tags)
4. `git commit` — initial commit

## Template Updates

Generated projects can pull template updates:

```bash
copier update
```

`copier update` runs the `_migrations` in `copier.yml` for each version it crosses: commands for what
the update itself can't do, such as renaming paths in the files it skips. Each release's CHANGELOG
"Upgrading" (earlier: "Migration") section says what is left to do by hand. With `graft_docs`, the generated
`python-kit-upgrade` workflow runs the update weekly and opens a PR.

Protected files (`_skip_if_exists`, generated when missing, never overwritten): with example code,
domain/entity.py, example_service.py, in_memory_repository.py, CLI commands and unit/integration tests; always
README.md, docs/agents.md, knowledge-base.yaml, and with `graft_docs` tuteur's two workflows (tuteur-upgrade moves them) and
`flake.nix`. The project owns `flake.nix`: tuteur-upgrade moves tuteur's pin, and python-kit-upgrade moves the
`.patterns/python-kit` submodule to the tag it updated to (`tuteur upgrade python-kit@vX.Y.Z`). `docs/agents.md` is generated once: `_exclude` also lists it when `_copier_operation == 'update'`, so an
update neither changes it nor recreates it after deletion (copier 9.10.3+, the first to apply the new
`_exclude` to the old render: older ones delete a newly excluded file).

## Sources

- [copier.yml](../../copier.yml) — template configuration
- [Copier documentation](https://copier.readthedocs.io/)
- [Dependency pattern](dependency-pattern.md) — template-as-dependency approach
