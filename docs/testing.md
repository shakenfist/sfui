# Linting and testing

sfui's contract is that no npm and no JavaScript toolchain is
ever required -- for consumers, and for this repository's own
development. The tooling honours that: linting is a single
static binary, and the tests are Python.

## Linting

`pre-commit run --all-files` runs everything: shellcheck over
`tools/`, actionlint over the workflows, Biome over the
JavaScript and CSS, the consistency checker, the source size
ratchet, and `tools/verify-vendor-deps.sh`, which hashes the
vendored Lit and morphdom bundles against the digests pinned in
its own source (see [vendoring.md](vendoring.md)). Install
pre-commit with `pip install pre-commit` and enable it with
`pre-commit install`.

Biome (https://biomejs.dev) lints and format-checks the
JavaScript and CSS. `tools/run-biome.sh` fetches the pinned,
checksum-verified standalone binary on first use (no npm), and
with no arguments runs `biome ci .` -- the check CI runs. To
apply formatting fixes:

    tools/run-biome.sh format --write .

The configuration lives in `biome.json`. The vendored
`lit-core.min.js` and `morphdom-umd.js` are excluded: upstream
files are never modified. `sf-theme.js` carries a small override
block: it deliberately uses `document.cookie` and pre-arrow
function style (it is page infrastructure that must run as a
classic script), so the rules that would rewrite that are off
for that one file.

## The consistency checker

`tools/consistency-check.py` (Python, standard library only)
mechanises the design-system rules in
[consistency-audit.md](consistency-audit.md): token parity
across the two palettes, `var()` fallbacks matching the dark
values, no color literals outside `tokens.css`, `sf-` name
prefixes, component import and API purity, `--sf-brand` staying
in page chrome, and demo.html rendering every primitive. It runs
as a pre-commit hook and in CI, and prints one line per finding.

## The source size ratchet

`tools/source-size-ratchet.py` is copied verbatim from
shakenfist/development's `templates/source-size-ratchet/` and
must stay byte-identical to it: fix it there and re-sync, so
that one review of the template is a review of every copy. It
counts the lines of every tracked source file -- JavaScript,
CSS, Python and shell here -- and fails when one is longer than
more than 5% past its entry in `tools/source-size-baseline`, or
crosses 1,500 lines with no entry at all. An entry is a floor, not
the file's exact length, so modest growth needs no edit.

The baseline is empty today, because no file here is over 1,500
lines. When one gets there, the pull request that takes it over
adds its line, sorted by path, and says in its description why
the file should grow rather than split; a later pull request
that takes it past its 5% headroom raises the entry the same way. That hand
edit is the point of the baseline: growth that only shows up
across fifty diffs is invisible to a review scoped to one, and
a one-line baseline diff is not. Shrinking needs no edit --
`tools/source-size-ratchet.py --update` lowers entries and drops
files that fell under the threshold, and never raises one.

`tools/source-size-exclude` holds the vendored bundles, which
nobody reviews here and which therefore owe no reason for their
length. Exclude generated and vendored trees and nothing else: a
hand-written file that is merely long belongs in the baseline,
where its length is visible.

The tool has a second pass over line-comment blocks: a run of
more than 15 comment lines is oversize. Blank lines inside a run
neither count towards it nor end it, so stanzas separated only
by blank lines are measured as one block. It reads files with a
`#` or `//` line comment, so `.css` (whose banners are `/* */`,
and which `sf.css` is full of) is measured by the length ratchet
only, while the workflows, `.pre-commit-config.yaml` and
`.vscode/review-scope.toml` are in scope. Each file's total of
oversize blocks and its longest block are tracked as a pair in
`tools/comment-block-baseline`, with exclusions in
`tools/comment-block-exclude`. That half is enforced here:
lengthening an oversize block, or adding one, fails the check until
its file's entry is raised by hand, with the reason in the pull
request description. `--update` lowers entries as blocks shrink,
`--report` lists the blocks, and `--init` takes `both`, `comments`
or `length` to choose which baseline to write.

`comment-block-exclude` holds `morphdom-umd.js` and the files
imported verbatim from shakenfist/development
(`tools/source-size-ratchet.py`, `tools/ci-prune-reviews.sh`,
`tools/review-tracking.sh` and the copied workflows): their comments can only be shortened upstream.
The local scripts with oversize blocks (`tools/vendor.sh` and
`tools/verify-vendor-deps.sh`) take baseline entries, not exclusions.

## The test suite

The tests are pytest, with Playwright driving the real files in
a real Chromium -- ES modules do not load from `file://`, so a
fixture serves the repository root over HTTP, the same way
demo.html is viewed. To run them:

    python3 -m venv /tmp/venv-sfui
    /tmp/venv-sfui/bin/pip install pytest playwright
    /tmp/venv-sfui/bin/playwright install chromium
    /tmp/venv-sfui/bin/pytest tests/

Without Playwright installed the browser tests skip and only the
checker and vendoring tests run -- except under CI (the `CI`
environment variable is set), where a missing Playwright fails
the run outright: CI installs it explicitly, so its absence there
means the install step degraded, and skipping would report a
green run that exercised no browser contracts.

CI does not run for a pull request that touches only `docs/` or
the review-tracking files (`REVIEWS.md` and the `.vscode` review
marks), so such a pull request gets neither the lint and test
lanes nor the automated review. `docs/vendoring.md` is the
exception: the consistency checker reads it, so a change to it
runs CI as usual. Run `pre-commit run --all-files` locally before
pushing a documentation-only change.

What is covered:

- `tests/test_theme.py`: the `sf-theme.js` contract -- the auto
  state following the operating system scheme, cookie semantics
  of `sfTheme.set()`, rejection of unknown preferences, live
  restamping on OS theme changes, and the documented host-page
  wiring of `<sf-theme-toggle>` to `window.sfTheme`.
- `tests/test_components.py`: the components against their file
  header contracts -- rendering, ARIA semantics, selection by
  click and arrow key (including wrap-around and focus), badge
  variants, events firing on user action and staying silent on
  programmatic property sets, and the toggle never touching
  cookies or the document element. For the data table: cell
  descriptor rendering (parts, tones, links, badges, ribbons,
  numeric alignment), the sort cycle back to natural order with
  `aria-sort` and sort events, missing keys sorting last, sort
  surviving row replacement, the hint marking a sortable header
  and the colors separating it from the applied sort, the
  declared natural order (named on first paint, reordering
  nothing, its two-state cycle, and on a column the viewer
  cannot click), and action events with disabled buttons staying
  silent. Also loads `demo.html` in both themes
  and asserts zero console errors.
- `tests/test_page_styles.py`: the `sf.css` primitives that have
  behaviour, in both palettes. `.sf-dialog` opened with
  `showModal()` is modal over a backdrop that is sf.css's rather
  than the user agent's, the backdrop stays visible when `--sf-bg`
  does not resolve in it, Escape closes it, and Enter in a field
  submits the primary button rather than Cancel. An
  `aria-invalid="true"` `.sf-input` takes `--sf-red` as its border,
  and keeps it under keyboard focus.
- `tests/test_vendor.py`: `tools/vendor.sh` round-trip into a
  temporary directory, `.sfui-commit` stamping, and `--check`
  drift detection for edited, added and deleted files.
- `tests/test_consistency.py`: the consistency checker against a
  synthetic repository, breaking each rule in turn, plus a clean
  run against the real tree.
- `tests/test_verify_vendor_deps.py`:
  `tools/verify-vendor-deps.sh` against a fixture copy of the
  vendored bundles -- clean, byte-modified and missing -- plus
  the re-derivation property, that stripping each recorded
  provenance header leaves a payload hashing to the recorded
  upstream digest.

The browser test pages live in `tests/pages/`; they play the
host-page role from the component contract, handing components
data through properties and recording the events they emit.

CI runs all of this on every pull request (the "Functional
tests" workflow), and the automated reviewer only runs once the
tests pass.
