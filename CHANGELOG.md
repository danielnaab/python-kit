# Changelog

python-kit (formerly python-starter) is two things, and each entry says which one changed:

- **Template**: what `copier copy` / `copier update` puts in a generated project.
- **Exported docs**: what a repo that pins python-kit reads in `.patterns/python-kit/` (`scions/python-kit/`
  before v5.0.0): from v3.0.0 the whole
  repository, as a git submodule; the docs it links to are `docs/architecture`, `docs/decisions`, `docs/guides`,
  `docs/reference`, and the `src/` and `tests/` they cite. (Before v3.0.0, graft copied the `.gitattributes`
  export only.)

Generated projects with `graft_docs` pin python-kit to the release they came from: from v3.0.0 the
`.patterns/python-kit` submodule's commit, at a release tag (before, an input in their `flake.nix`). The
python-kit-upgrade PR moves it with each `copier update`; tuteur's weekly PR doesn't.

## v5.0.0 - 2026-11-27

For [tuteur](https://github.com/danielnaab/tuteur) 0.3.0, which drops graft's names: a project with `graft_docs`
keeps its patterns in tuteur's folder, `.patterns/` (was graft's `scions/`). A new major because the generated
links point into `.patterns/`: a project moves its folder with the update (below). A project generated with
`graft_docs: false` has nothing to move.

### Template

- **BREAKING: the patterns are in `.patterns/`.** The links from `TEMPLATE_STATUS.md`, `README.md`,
  `docs/README.md` and `docs/agents.md` point into `.patterns/python-kit` and
  `.patterns/knowledge-base-kit`; `pyproject.toml`'s ruff `extend-exclude` is `[".patterns"]`; python-kit-upgrade
  moves `.patterns/python-kit` (its comments and PR text say so). A new project's copy tasks `tuteur add` into
  `.patterns/`.
- `flake.nix` (new projects only; it is the project's) takes tuteur v0.3.0, with no `dir`: tuteur's default
  folder, `.patterns/`.
- tuteur's workflows (new projects; tuteur-upgrade moves them in existing ones) are tuteur v0.3.0's: the weekly
  branch is `patterns/upgrade` (was `tuteur/upgrade`), and they no longer look for graft's folder marker.
  `TEMPLATE_STATUS.md` names the new branch.
- A migration (v5.0.0) rewrites the `scions/python-kit`, `scions/knowledge-base-kit`, `scions/README.md` and
  `` `scions/` `` mentions in `README.md`, `docs/README.md` (which `_skip_if_exists`'s `README.md` matches too) and
  `docs/agents.md`, which the update skips, once `.patterns/python-kit` exists. Without it, it prints what to do
  and changes nothing.
- The copier question keeps its name, `graft_docs` (as in v4.0.0); its help text names `.patterns/`.

### Upgrading

python-kit-upgrade never takes a new major, so its weekly run only warns. Do these steps by hand, in the
project's top directory, on a branch.

Projects generated with `graft_docs: false`: `copier update --trust --vcs-ref v5.0.0`, check the result, commit.

With `graft_docs: true`:

1. Take tuteur 0.3.0 by its own steps (its CHANGELOG's v0.3.0 Upgrading), choosing to move the folder:
   `git mv scions .patterns` (git moves each submodule and its path in `.gitmodules`), delete `dir = "scions";`
   from `mkFlake { … }` in `flake.nix`, `nix run .#tuteur upgrade tuteur@v0.3.0`, then `nix run .#tuteur sync`.
   A project already on `.patterns/` (no `dir`) only takes tuteur 0.3.0. Commit: copier refuses a dirty tree.
2. `copier update --trust --vcs-ref v5.0.0`. If your `pyproject.toml` changed the ruff `extend-exclude` line,
   resolve its conflict to `[".patterns"]`. The migration moves the links in `README.md`, `docs/README.md` and
   `docs/agents.md`.
3. `nix run .#tuteur upgrade python-kit@v5.0.0`.
4. Change what else names the old folder: `git grep -n 'scions/'` (your own docs, `AGENTS.md`, `flake.nix`'s
   comments, a `justfile`'s `import? "scions/kits.just"`), leaving history such as dated notes and CHANGELOGs as
   it is. `.gitmodules` keeps the submodules' names (`[submodule "scions/python-kit"]`): git names them so, and
   their `path` is what moved.
5. `nix flake check`, `nix run .#tuteur check`, `uv run pytest`, `uv run ruff check .`; commit.

## v4.0.0 - 2026-11-27

For [tuteur](https://github.com/danielnaab/tuteur) 0.1.0 and later, graft's successor: a project with `graft_docs` runs
tuteur by its own names, which tuteur 0.3.0 requires (it drops graft's app name, `nix run .#graft`).

### Template

- **BREAKING: python-kit-upgrade runs `nix run .#tuteur`** (`upgrade python-kit@vX.Y.Z`, `check --committed`), so a
  project must be on tuteur 0.1.0 or later before it takes this version: on graft v2 the workflow fails. Its PR
  text says `tuteur check`.
- **BREAKING: tuteur's workflows replace graft's**: a new project gets tuteur v0.2.0's `tuteur-check.yaml` and
  `tuteur-upgrade.yaml` (their `_skip_if_exists` entries move with them) instead of `graft-check.yaml` and
  `graft-upgrade.yaml`. An existing project's workflows are `tuteur sync`'s to rename, not the update's.
- `flake.nix` (new projects only; it is the project's) takes tuteur v0.2.0 as the input `tuteur`, and names the
  folder: `mkFlake { inherit inputs; dir = "scions"; }`. The folder keeps graft's name, `scions/`, which every
  generated link points into; tuteur's default is `.patterns/`, and 0.3.0 no longer finds `scions/` without `dir`.
- A new project's copy tasks run `nix run .#tuteur -- add`, and take knowledge-base-kit at v3.0.0 (was v2.2.0;
  v3.0.0 is on tuteur's names, and its tools skip tuteur's folder). Links to knowledge-base-kit on GitHub (`graft_docs: false`) cite v3.0.0.
- `TEMPLATE_STATUS.md` and `docs/agents.md` (new projects): tuteur's words and commands.
- **Kept, for compatibility:**
  - The copier question `graft_docs` keeps its name: every project's `.copier-answers.yml` records it, and an
    update that met a renamed question would ask it again (or, with `--defaults` as python-kit-upgrade runs it,
    take the default whatever the project had answered). Its help text says tuteur.
  - python-kit-upgrade opens its PR with the Actions secret `TUTEUR_PR_TOKEN`, else `GRAFT_PR_TOKEN` (the order
    tuteur-upgrade reads them in). A new project sets `TUTEUR_PR_TOKEN`; an existing one's `GRAFT_PR_TOKEN`,
    which graft-upgrade read, keeps working with nothing to change. `TEMPLATE_STATUS.md` says so.

### Upgrading

1. Move the project to tuteur 0.1.0 first, if it isn't (tuteur's
   [Move from graft v2](https://github.com/danielnaab/tuteur/blob/v0.1.0/docs/guides/move-from-graft.md)): after
   it, `.forgejo/workflows/` holds `tuteur-check.yaml` and `tuteur-upgrade.yaml`.
2. `copier update --trust --vcs-ref v4.0.0` (a breaking version: python-kit-upgrade warns and does not take it),
   then `nix run .#tuteur upgrade python-kit@v4.0.0`.
3. Optional, recommended before tuteur 0.3.0: in `flake.nix`, `mkFlake { inherit inputs; dir = "scions"; }`
   (silences `tuteur check`'s line about the folder), and rename the input `graft` to `tuteur` (`inputs.tuteur.url
   = …`, `inputs.tuteur.lib.mkFlake`, then `XDG_CACHE_HOME=$(mktemp -d) nix flake lock`).
4. `nix flake check`, `nix run .#tuteur check`, the tests; commit.

## v3.0.1 - 2026-11-14

### Template

- Fixed: `flake.nix` pins graft v2.13.1: graft v2.13.0 can't be a flake input. A project generated from v3.0.0
  moves `inputs.graft.url` to `github:danielnaab/graft/v2.13.1` and runs `nix flake update graft`.

## v3.0.0 - 2026-11-13

For graft v2.13.0, which pins scions with git submodules instead of copies: a project with `graft_docs` moves to
both at once, by hand (below). A project generated with `graft_docs: false` has nothing to move.

### Template

- `flake.nix` is graft v2.13.0's consumer flake: `inputs.self.submodules = true`, graft's `mkFlake`, and no
  scion inputs (the `python-kit` and `knowledge-base-kit` inputs are gone). `scions/python-kit` and
  `scions/knowledge-base-kit` are git submodules, each at a release tag, so the pin is the submodule's commit and
  `flake.lock` pins graft alone. Needs Nix 2.27 or later.
- A new project's copy tasks graft them with `nix run .#graft -- add`: python-kit at the tag the project is
  generated from (its newest release, with a note, when generated from an untagged commit), knowledge-base-kit
  at v2.2.0. Links from a generated `README.md`, `TEMPLATE_STATUS.md` and `docs/` are unchanged: the same paths
  exist in the whole repositories.
- python-kit-upgrade moves `scions/python-kit` to the tag it updated to (`nix run .#graft upgrade
  python-kit@vX.Y.Z`, which records the new commit without cloning the submodule) instead of rewriting
  `flake.nix`. It commits first and runs `nix flake check`, `graft check --committed` and the tests on the commit,
  because Nix reads a clean git flake's scions at the commits it records; the result goes in the commit message
  as before. Its major-version warning names both steps.
- graft's workflows (`graft-check`, `graft-upgrade`) are graft v2.13.0's. They are in `_skip_if_exists`, so an
  update doesn't change them in an existing project: `nix run .#graft sync` does.
- `docs/agents.md` (new projects; `_skip_if_exists`): ask before editing a scion, fix it in the provider, and
  build with a scion's uncommitted edits through `nix run .#graft -- try NAME` / `try --stop`.
- Links that don't graft (`graft_docs: false`) point at knowledge-base-kit v2.2.0 (were v2.0.0).
- The v2.2.0 migration (move `flake.nix`'s python-kit pin) does nothing in a flake with no python-kit input and
  `submodules` in it, so an update from before v2.2.0 straight to v3 doesn't fail on a flake you already moved.

### Upgrading

python-kit-upgrade never takes a new major, so its weekly run only warns. Do these steps by hand, in the
project's top directory, on a branch, and commit them as one change: v3's workflows expect the scions as
submodules, so a `copier update` to v3.0.0 merged without the graft move (steps 3 to 6) breaks the project's
checks.

Projects generated with `graft_docs: false` (no `flake.nix`, no `.forgejo/`): run
`copier update --trust --vcs-ref v3.0.0`, check the result, commit. Nothing else.

With `graft_docs: true`:

1. Check that Nix is 2.27 or later: `nix --version`.
2. Update the template, from a clean tree (copier refuses a dirty one): `copier update --trust --vcs-ref
   v3.0.0`. Resolve conflicts, if any. Don't commit yet.
3. Remove the copied scions: `git rm -r -q scions`.
4. Replace `flake.nix` with the shape below. Keep your own `description`, and any outputs you added to
   `mkFlake` (its `outputs = { ... };` argument stays as it was). Delete the `python-kit` and
   `knowledge-base-kit` inputs.

   ```nix
   {
     description = "Your project";
     inputs.self.submodules = true;
     inputs.graft.url = "github:danielnaab/graft/v2.13.0";
     outputs = inputs: inputs.graft.lib.mkFlake { inherit inputs; };
   }
   ```

5. Graft the two scions as submodules:

   ```bash
   nix run github:danielnaab/graft/v2.13.0 -- add https://github.com/danielnaab/python-kit@v3.0.0
   nix run github:danielnaab/graft/v2.13.0 -- add https://github.com/danielnaab/knowledge-base-kit@v2.2.0
   ```

6. Re-lock graft and refresh graft's README and workflows: `nix flake update graft`, then
   `nix run .#graft sync`.
7. Fix your own references to the old copies, if any: a `PYTHONPATH=scions/knowledge-base-kit/src` in CI keeps
   working once the CI checkout fills the submodules (GitHub's `actions/checkout` needs `submodules: true`).
   In a repo rule that said never to edit `scions/`, say instead that a scion is a git submodule: fix it as a
   change to its own repository, then `nix run .#graft upgrade NAME`.
8. Verify: `nix flake check`, `nix run .#graft check` (every scion clean and at a release tag), and the tests
   (`uv run pytest`).
9. Commit everything (`flake.nix`, `flake.lock`, `.gitmodules`, `scions/`, `.forgejo/`, the update) together,
   then push. From then on the weekly bots work as before: python-kit-upgrade moves `scions/python-kit`, and
   graft-upgrade moves graft and `scions/knowledge-base-kit`.

A clone made before or after this change gets empty `scions/` folders until `git submodule update --init` (or
`nix run .#graft sync`). Nix fetches them itself, so `nix flake check` works without it.

## v2.3.0 - 2026-11-11

### Template

- `include_github_actions` works. `.github` was also in `_exclude` unconditionally, so the option generated
  nothing, whatever the answer. With it, a project gets `.github/workflows/lint.yml` (`ruff check`,
  `ruff format --check`) and `test.yml` (`pytest`; exit 5, no tests collected, passes), both on
  `actions/checkout@v7` and `astral-sh/setup-uv@v10.3.3` (it has no major-version tag) at the project's
  `python_version`, with read-only `contents` permission. The old
  workflows, never rendered until now, would not have worked: GitHub's `${{ ... }}` expressions, which Jinja
  read as its own, uv's old install path, and a Codecov upload of a `coverage.xml` that pytest doesn't write.
- `include_github_actions` defaults to `false`, which is what every project got before.
- A new project passes `ruff format --check`, as the lint workflow requires: `README.md`'s code examples
  and `Entity.__repr__` in `domain/entity.py` are formatted. Both files are in `_skip_if_exists`, so an update
  doesn't touch them in an existing project.

Upgrading: nothing changes for a project whose `.copier-answers.yml` has `include_github_actions: false`. With
`true` recorded (the old default), `copier update` adds the two workflows; to keep them out, run
`copier update -d include_github_actions=false`. On GitHub they run on push and pull requests to `main`; on
Forgejo, only if the project has no `.forgejo/workflows/` (one with `graft_docs` has).

## v2.2.0 - 2026-11-11

### Template

- `flake.nix` is the project's: it is in `_skip_if_exists`, so `copier update` no longer rewrites it (an update
  that moved the python-kit pin conflicted in every project whose `flake.nix` had changed, as graft-upgrade
  changes it). python-kit-upgrade moves the python-kit input, and nothing else in the file, to the commit of
  the tag it updated to (a `url = "github:danielnaab/python-kit/..."` line, whatever its layout; the run fails
  if there isn't exactly one), then runs `nix run .#graft` as before. graft-upgrade still moves graft and the
  other pins. The PR job is unchanged: it runs none of the branch's code.
- `docs/agents.md` is generated once: `_exclude` lists it during an update (`_copier_operation == 'update'`),
  so an update neither changes it nor recreates it after you delete it. It stays in `_skip_if_exists` too, so
  `copier recopy` (which runs as a copy) doesn't overwrite it.
- `_min_copier_version` is 9.10.3. Older copier doesn't apply the new template's `_exclude` to its render of
  the old one, so a file this release newly excludes looks removed from the template and the update deletes
  it: with 9.10.2, a v2.1.0 to v2.2.0 update deletes `docs/agents.md`, `tests/conftest.py` and
  `tests/fakes/fake_repository.py`.
- python-kit-upgrade counts pytest's exit 5 ("no tests ran") as passing, so a project without example code
  and without tests of its own no longer gets every PR titled `[checks failing]`.
- With `include_example_code: false`, the example code is not generated at all. Before, its files rendered as
  docstring-only stubs (`domain/entity.py`, `errors.py`, `repository.py`, `adapters/in_memory_repository.py`,
  `services/example_service.py`, `cli/commands/example.py`, `tests/conftest.py`, `tests/fakes/fake_repository.py`,
  `tests/unit/test_entity.py`, `test_example_service.py`, `tests/integration/test_in_memory_repository.py`), and
  being in `_skip_if_exists`, which only protects files that exist, every `copier update` recreated the ones a
  project had deleted, as did the weekly python-kit-upgrade PR. `copier.yml` `_exclude` now lists them under
  `{% if not include_example_code %}`, and the example entries of `_skip_if_exists` (including `tests/unit/*.py`
  and `tests/integration/*.py`) apply only with example code, so without it an update respects deleted files
  such as `tests/unit/__init__.py`. Nothing imported the stubs: the `__init__.py` exports, `services/context.py`
  and `cli/main.py` are unchanged and keep their skeleton comments.
- `TEMPLATE_STATUS.md` lists the example files as protected only with example code, and says what happens
  without it.
- The generated `docs/README.md` drops its `**Version**: <commit>` line (`TEMPLATE_STATUS.md` and
  `.copier-answers.yml` record the version): it changed with every release, so every update conflicted in a
  project that had rewritten `docs/README.md` (copier 9.10.3 marks the conflict; later copier keeps your file).

### Exported docs

- The example templates in `src/` and `tests/` lose their `{% else %}` stub branches.

### Migration

`copier update --trust --vcs-ref v2.2.0` (copier 9.10.3 or later: an older one deletes `docs/agents.md` and,
without example code, `tests/conftest.py` and `tests/fakes/fake_repository.py`). The update leaves `flake.nix` alone, and
its v2.2.0 migration moves the python-kit pin to v2.2.0's commit (the python-kit-upgrade workflow running this
update is still v2.1.0's, which doesn't); if it finds no single python-kit `url` line it stops and says so,
and you set the pin by hand. Then `nix run .#graft`, `nix flake check`, and commit `flake.nix`, `flake.lock`,
`scions/` and `.forgejo/workflows/python-kit-upgrade.yaml`. The weekly PR does this too, except that it
changes a workflow, so it is pushed for you to open.

By hand: the comment above `flake.nix`'s python-kit input says `copier update` moves it. Now python-kit-upgrade
(or, this once, the v2.2.0 migration) moves it, and the update never touches `flake.nix` again, so edit that
comment to say so.

With a copier older than 9.15.1 (seen with 9.10.3), a project that rewrote `docs/README.md` gets one conflict there: v2.1.0's render
still has the `**Version**` line this release drops. Keep your version. Copier 9.15.1 or later keeps it without a
conflict. It happens only on this update.

Nothing is deleted: stub example files a project without example code still has stay, and are yours to
delete; an update won't bring them back, or `docs/agents.md`.

## v2.1.0 - 2026-11-11

### Template

- With `graft_docs`: a `.forgejo/workflows/python-kit-upgrade.yaml` workflow, modeled on graft-upgrade. Weekly
  (Mondays 06:41 UTC) it runs `copier update` to python-kit's newest tag in the project's major, then
  `nix run .#graft`, `nix flake check` and the tests, pushes the result to `python-kit/upgrade` and opens a PR
  quoting this CHANGELOG. Conflicts and failing checks are pushed and named in the PR's title; a new major is
  not taken (the run warns). The update runs in a job with only the job token; the PR job, with the
  `GRAFT_PR_TOKEN` secret, runs none of the branch's code, and leaves a branch that changes `.forgejo/` or
  `.github/` workflows for you to open. copier, uv and Python come from nixpkgs `nixos-26.05`.
- `copier.yml` `_migrations` are real: the v2.0.0 migration renames `scions/python-starter/` to
  `scions/python-kit/` and `scions/meta-knowledge-base/` to `scions/knowledge-base-kit/` in the project's own
  tracked files (not `scions/` or CHANGELOG.md), the step v2.0.0's Migration left by hand; the v2.1.0
  migration makes this release's ruff fixes in the example files the update skips, where they still read as
  generated. The placeholder v0.2.0 migration is gone. `_min_copier_version` is 9.3.0, for the
  `command`/`when` form.
- `TEMPLATE_STATUS.md`: after `copier update`, `nix run .#graft`; and what the weekly update PR does.
  `docs/copier/template-design.md` (the template's own docs): `graft_docs`' files, migrations, the workflow.
- graft's workflows (`.forgejo/workflows/graft-check.yaml`, `graft-upgrade.yaml`) are in `_skip_if_exists`:
  a new project still gets them, and from then on graft-upgrade alone moves them with graft's pin, so a
  python-kit update neither conflicts with nor reverts them (and its PR is refused only when
  `python-kit-upgrade.yaml` itself changes).
- The generated code is `ruff check` clean: `entity.id` for `getattr(entity, "id")` (B009), `T | None` for
  `Optional[T]` (UP045), and `raise typer.Exit(code=1) from e` in the example CLI commands (B904). `tests`
  imports are an isort block of their own (`known-local-folder`): a package named after "tests"
  alphabetically got I001. With `graft_docs`, ruff skips `scions/` (graft output; it reported
  knowledge-base-kit's import order).

### Exported docs

- `docs/architecture/architecture.md` and `docs/decisions/003-protocol-di.md`: the `Repository` protocol
  examples use `T | None`.

### Migration

In a generated project: `copier update --trust --vcs-ref v2.1.0` (from v1.x, first set `_src_path` as in
v2.0.0's Migration). With `graft_docs`: `nix run .#graft`, `nix flake check`, and commit `flake.nix`,
`flake.lock`, `scions/` and `.forgejo/workflows/python-kit-upgrade.yaml`. From then on the weekly PR does
this; on a private Forgejo repo it needs the `GRAFT_PR_TOKEN` secret, as graft-upgrade does.

The update and its v2.1.0 migration make the ruff fixes; in example code you have changed, `ruff check`
shows what is left (`--fix` takes B009 and UP045; B904 needs `from e` by hand).

## v2.0.1 - 2026-11-11

### Template

- `TEMPLATE_STATUS.md` names the template's canonical URL as its repository (it showed Copier's temporary clone
  directory, which changed on every update and caused a conflict), and says "generated from **python-kit**".

## v2.0.0 - 2026-11-11

**Renamed:** python-starter is now **python-kit**: a kit you generate a project from and keep upgrading, with
`copier update` for the structure and graft for the pattern docs, moving together. Old GitHub URLs redirect;
the old Forgejo SSH URL does not.

### Template

- `.copier-answers.yml` records `_src_path: https://github.com/danielnaab/python-kit` whatever path the project
  was generated from, so `copier update` works from any checkout (a `.graft/…` or `../` path only resolved where
  it was first run).
- With `graft_docs`: the flake grafts `python-kit` (was `python-starter`) and knowledge-base-kit v2.0.0 (was
  meta-knowledge-base v1.0.1) into `scions/`, uses graft v2.9.0's `mkFlake` (was v2.4.1's `mkGraft` with `deps`),
  and carries graft v2.9.0's two workflows. Links in README, TEMPLATE_STATUS and `docs/` follow the new paths.
- The generated README's install step says `cd <your-project>` (it said `cd python-starter`).

### Exported docs

- The project's own name throughout; links to the conventions point at knowledge-base-kit v2.0.0.

### Migration

In a generated project:

1. `.copier-answers.yml`: set `_src_path: https://github.com/danielnaab/python-kit` (by hand, this once).
2. `copier update --vcs-ref v2.0.0` and resolve conflicts. With `graft_docs`, the update rewrites `flake.nix`;
   then `nix run .#graft` (`scions/python-starter/` becomes `scions/python-kit/`, `scions/meta-knowledge-base/`
   becomes `scions/knowledge-base-kit/`) and commit `flake.nix`, `flake.lock`, `scions/` and the workflows.
3. Your own files that link into `scions/python-starter/` or `scions/meta-knowledge-base/` (the update doesn't
   touch files it skips, such as README.md and docs/agents.md): change the paths.

In a repo that grafts python-starter's docs (not generated from it): rename the input to
`python-kit = { url = "github:danielnaab/python-kit/v2.0.0"; flake = false; };`, `nix run .#graft`, and update
links from `scions/python-starter/` to `scions/python-kit/`.

### Also in this release (unreleased since v1.3.0)

#### Added
- CHANGELOG.md, covering every tag from v1.0.0. It is exported (graft's scions get it) and
  excluded from generated projects (`copier.yml` `_exclude`).

#### Changed
- Template: `TEMPLATE_STATUS.md`'s "Before updating" step links this file instead of "the
  changelog (if available)".

#### Fixed
- Template: with `graft_docs`, generating a project runs `nix run .#graft` before the first
  commit. That commit used to have no `scions/`, so its README and docs links were broken; a
  link-checking commit hook rejected it, and Copier then deleted the new project.

## v1.3.0 - 2026-11-04

### Changed
- Template: the rendered `flake.nix` pins graft to the tag `v2.4.1` instead of the `v2` branch.
  graft-upgrade leaves an input pinned to a branch alone, so the old pin never moved; a tag pin
  lets the weekly PR move graft itself to newer tags in its major.
- Template: `.forgejo/workflows/graft-check.yaml` and `graft-upgrade.yaml` are graft v2.4.1's.
  Both start with `# managed by graft`, and graft-upgrade replaces a workflow carrying that line
  with the copy each new graft version ships; delete the line to keep local edits. Their steps
  are now `nix run .#graft-ci -- check`, `-- upgrade` and `-- pr` at the pinned graft version.
  `graft-upgrade.yaml` is two jobs: `upgrade` (job token only) and `pr` (opens or updates the PR
  from the default branch's graft, with `GRAFT_PR_TOKEN`).
- Template: `TEMPLATE_STATUS.md` says the weekly PR covers graft as well as meta-knowledge-base,
  stays within a major, is gated by the whole `nix flake check`, and quotes the provider's
  CHANGELOG; and what the `# managed by graft` line does.
- Exported docs: unchanged.

### Upgrading

In a project generated with `graft_docs`: `copier update --trust`, then `nix flake lock` (the
`graft` input's URL changed from `v2` to `v2.4.1`), `nix flake check`, and commit `flake.nix`,
`flake.lock` and `.forgejo/workflows/`. A workflow you want to keep edited needs its
`# managed by graft` line deleted, or the next graft upgrade replaces it.

## v1.2.0 - 2026-11-03

### Changed
- Template: `graft-upgrade.yaml` is graft v2.2.2's. It opens the PR with the Actions secret
  `GRAFT_PR_TOKEN`, falling back to the job token, which Forgejo refuses for opening a PR on a
  private repo. If opening the PR fails, the run fails with the HTTP status and a compare link
  for the pushed `graft/upgrade` branch (and, on a 404, names the missing secret).
- Template: `TEMPLATE_STATUS.md` says to set `GRAFT_PR_TOKEN` (a `write:repository` token for a
  bot user), and that a user-level secret covers every repo you own.
- Exported docs: unchanged.

### Upgrading

`copier update --trust`. On a private Forgejo repo, set the `GRAFT_PR_TOKEN` Actions secret
(user-level or repo-level) or the weekly run will push `graft/upgrade` but fail to open the PR.

## v1.1.0 - 2026-11-03

### Added
- Template: with `graft_docs`, generated projects get graft's workflows (from graft v2.2.1) in
  `.forgejo/workflows/`: `graft-check.yaml` checks on every PR and push to `main` that
  `scions/` matches `flake.lock`; `graft-upgrade.yaml` runs weekly (Mondays 06:23 UTC) and opens
  a PR from `graft/upgrade` when a tag-pinned scion has a newer tag.
- Template: `TEMPLATE_STATUS.md` has a "Keeping the grafted docs current" section on the two
  workflows and the manual `nix run .#graft-outdated` / `nix run .#graft-upgrade`.

### Changed
- Template: new projects pin meta-knowledge-base `v1.0.1` (was `v1.0.0`).
- Exported docs: unchanged.

## v1.0.1 - 2026-11-03

### Changed
- Template: grafted copies live in `scions/` instead of `vendor/` (graft v2.1's directory):
  the generated README, `TEMPLATE_STATUS.md`, `docs/README.md`, `docs/agents.md`, `flake.nix`
  comments and the `graft_docs` question all say `scions/`.
- `docs/copier/dependency-pattern.md` (the template's own doc, not exported) says `scions/`.
- Exported docs: only `copier.yml`'s `graft_docs` help text (`vendor/` to `scions/`).

### Upgrading

In a project generated from v1.0.0 with `graft_docs`: `copier update --trust`, then
`nix flake update graft` (scions/ needs graft 2.1 or later), `git mv vendor scions`,
`nix run .#graft`, and commit. `README.md` and `docs/agents.md` are
`_skip_if_exists`, so copier leaves them as they are: replace `vendor/` with `scions/` in their
links yourself. Done when `grep -rn 'vendor/' README.md docs/` finds nothing and `nix flake check`
passes.

## v1.0.0 - 2026-11-02

The first tagged release, and the first that is a graft v2 provider. Before it, the template
was used from untagged commits.

### Added
- Exported docs: `.gitattributes` exports the pattern docs (`docs/architecture`,
  `docs/decisions`, `docs/guides`, `docs/reference`), the `src/` and `tests/` they cite,
  `copier.yml` and `pyproject.toml.jinja`. The rest of the repo is export-ignored.
- Template: a `graft_docs` question (default yes; needs Nix). With it, a generated project gets a
  `flake.nix` that grafts meta-knowledge-base `v1.0.0` and python-starter at the exact commit the
  project was generated from (`_copier_conf.vcs_ref_hash`) into `vendor/`, so the docs match the
  code. With it off, the same links point at GitHub at that commit.

### Changed
- Template: generated docs link into the grafted copies (or GitHub). Before, `docs/agents.md`
  and `docs/README.md` linked a sibling `../python-starter` checkout,
  `../.graft/meta-knowledge-base/AGENTS.md` and an ungenerated `knowledge-base.yaml`, and the
  generated README linked `docs/decisions/`, `docs/guides/` and the like, which copier never
  generates (12 broken links per project).
- `docs/copier/dependency-pattern.md` describes the graft-based pattern instead of
  knowledge-base imports from a sibling checkout.

### Removed
- graft v1: `graft.yaml`, `graft.lock`, `.gitmodules` and the `.graft/meta-knowledge-base`
  submodule.
- `docs/knowledge-base.yaml` no longer imports `.graft/meta-knowledge-base`.

### Upgrading

From a project generated from an earlier, untagged commit:

1. Commit your work, then `copier update --trust` and answer `graft_docs` (yes needs Nix).
2. With `graft_docs`: `nix run .#graft`, then commit `flake.nix`, `flake.lock` and the grafted
   directory (`vendor/` at v1.0.0, `scions/` from v1.0.1; update straight to the newest tag
   and take `scions/`).
3. `README.md` and `docs/agents.md` are `_skip_if_exists`, so copier doesn't touch them. Fix
   their links by hand, using the freshly generated `docs/README.md` as the model:
   `../python-starter/docs/` becomes `../scions/python-starter/docs/` in `docs/`;
   `docs/decisions/`, `docs/guides/`, `docs/architecture/`, `docs/reference/` in `README.md`
   become `scions/python-starter/docs/...`; links to `../.graft/meta-knowledge-base/AGENTS.md`
   become `../scions/meta-knowledge-base/README.md`; drop links to `knowledge-base.yaml`.
   Without `graft_docs`, point them at
   `https://github.com/danielnaab/python-starter/blob/<_commit>/docs/...` instead (`_commit` is
   in `.copier-answers.yml`).
4. If the project carries graft v1 files from the template (`graft.yaml`, `graft.lock`, a
   `.gitmodules` entry or directory for `.graft/meta-knowledge-base`), remove them.

Done when `grep -rn -e '\.\./python-starter' -e '\.graft/' -e 'knowledge-base.yaml' README.md docs/`
finds nothing and, with `graft_docs`, `nix flake check` passes.
