# Architecture

sfui is a deliberately small design system: CSS design tokens, a
theme boot script, a brand asset, and Lit web components, shipped
as plain files with no build step. The `docs/` directory
documents the system itself (tokens, theming, page styles, the
component contract, and the consistency audit); this file only
describes the repository around it.

## Repository layout

The repository root *is* the distributable: `tokens.css`,
`sf.css`, `sf-theme.js`, `shakenfist-logo.svg`,
`lit-core.min.js`, `morphdom-umd.js`, `components/`, and
README.md are what consumers vendor. The rest is
repository-only:

- `tools/` -- `vendor.sh` (copies the distributable set into a
  consumer's static assets, stamps `.sfui-commit`, and offers a
  `--check` drift mode), `run-biome.sh` (fetches the pinned
  Biome binary and lints the JavaScript and CSS),
  `consistency-check.py` (the mechanical design-system rules),
  `verify-vendor-deps.sh` (hashes the vendored Lit and morphdom
  bundles against pinned digests, gating both the pre-commit run
  and `vendor.sh`), `source-size-ratchet.py` (stops a file in
  `source-size-baseline` growing more than 5% past its entry, or a
  new source file crossing 1,500 lines, without a reviewed edit to
  that baseline, and a second ratchet holds long comment blocks to
  `comment-block-baseline` with no headroom; an import from
  shakenfist/development's template, so re-synced rather than
  edited here).
- `tests/` -- pytest suite: Playwright browser tests for the
  components and theme script, vendor.sh round-trip tests, and
  tests for the consistency checker and the dependency pinning.
  `tests/pages/` holds the browser test harness pages. See
  `docs/testing.md`.
- `docs/` -- the specification, testing guide, and plan
  documents under `docs/plans/`.
- `demo.html` -- the primitive gallery, rendered for review in
  both palettes; not distributable.
- `.github/workflows/` -- CI (see below).
- `biome.json`, `.pre-commit-config.yaml`, `renovate.json`,
  `PUSH-AUDIT.md` -- tooling configuration and the pre-push
  runbook.

## Distribution model

Consumers vendor a copy rather than depending on a package: the
files are served from each consumer's own static assets, so a
consumer needs no JavaScript toolchain and no network dependency
at build or run time. `.sfui-commit` in each vendored copy
records provenance, and the `sfui-vendor` consistency audit (in
shakenfist/development) catches vendored copies that were edited
in place or have fallen behind. There are two consumers:
private-ci's conductor dashboard, and kerbside's admin UI.

## Continuous integration

All CI runs on self-hosted runners, following the
shakenfist/development workflow standards:

- `functional-tests.yml` -- pre-commit (shellcheck, actionlint,
  Biome, the consistency checker) and the pytest/Playwright
  suite on every pull request, then the shared automated
  reviewer once they pass.
- `gitleaks.yml` -- repository secret scanning on pull requests
  and pushes to `develop`.
- `codeql-analysis.yml` -- GitHub CodeQL over the JavaScript,
  with the vendored Lit and morphdom bundles excluded.
- `pr-re-review.yml` and `pr-retest.yml` -- the
  `@shakenfist-bot` developer automations, copied verbatim from
  the shared templates.
- `prune-reviews.yml` -- drops review marks in `REVIEWS.md` and
  `.vscode/*.weaudit-shas.json` whose file has changed since it
  was reviewed, driving `tools/ci-prune-reviews.sh`; both are
  copied verbatim from shakenfist/development.
- `export-repo-config.yml` -- the daily export of the
  repository's own GitHub configuration.

Dependency updates are not a workflow here. Renovate reaches this
repository from the fleet runner in shakenfist/development, which
discovers it because `renovate.json` exists at the root, and
applies the policy in that repository's `renovate-fleet.json`
preset rather than anything local -- so `renovate.json` holds only
the `extends` that reaches the preset. A copy of the per-repository
workflow here would race the runner, two Renovate instances over
one repository producing duplicate or half-written pull requests,
so there is none. What Renovate bumps in this repository is the
GitHub Actions references and the pre-commit hook revisions -- the
preset turns on Renovate's opt-in `pre-commit` manager, and carries
the versioning rule the four-component `shellcheck-py` tags need.
Everything else is pinned by hand: Biome in `tools/run-biome.sh`,
the vendored Lit and morphdom bundles by digest in
`tools/verify-vendor-deps.sh`, and gitsign in
`tools/ci-prune-reviews.sh`, which is a verbatim import and so is
bumped upstream in shakenfist/development rather than here.

The conductor in shakenfist/private-ci dispatches the fleet runner
about once an hour, and the preset's own `schedule` decides when
pull requests are actually opened. Proposed and pending updates
are listed on the Dependency Dashboard issue in this repository.
A bump that never appears, or a preset that fails to resolve, does
not reach an issue here: look at the `renovate-fleet.yml` run log
in shakenfist/development.

The no-toolchain constraint shapes the CI choices: Biome is a
single pinned, checksum-verified binary rather than an npm
package, and the browser tests are Python driving Chromium via
Playwright rather than a node test runner.
