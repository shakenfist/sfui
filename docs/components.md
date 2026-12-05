# Components and page infrastructure

## Page infrastructure

Not everything in sfui is a component. `sf-theme.js` is page-level
infrastructure: a small classic (non-module) script that pages
include with a synchronous `<script>` tag in `<head>`, before the
tokens stylesheet. It reads the `sf-theme` preference cookie,
resolves the "auto" state against `prefers-color-scheme`, and
stamps a concrete `data-theme` on the document element before
first paint, so there is no flash of the wrong theme. It exposes
`window.sfTheme` (`preference`, `set()`) for pages to wire theme
controls to; the contract is documented in the file header.

The distinction matters for the component contract below:
infrastructure may touch cookies and the document element
precisely because components never do. A component that wants to
change the theme emits an event; the page calls `sfTheme.set()`.

## Polling and morphing a live page

Two consumers refresh a page in place rather than reloading it,
both with the vendored morphdom: private-ci's conductor dashboard
(`conductor/templates/dashboard.html`) and kerbside's admin UI
(`kerbside/api/templates/includes/poll.html`). Neither uses an
sfui helper for it, and there is deliberately none to use.

### Why there is no `sf-poll.js`

From a distance the two loops look like the same thing written
twice. In detail they share almost nothing:

| | conductor dashboard | kerbside admin |
|---|---|---|
| Interval | 10 s | 30 s |
| Fetches | JSON from `/api/state` | its own page, `Accept: text/html` |
| Paints | ~20 render functions build HTML strings, one morph per panel | one morph of the `#kb-content` wrapper |
| Short-circuit | per panel, against that panel's last string | once, against the whole wrapper's last HTML |
| Live state | `getNodeKey` keyed matching; no `onBeforeElUpdated` | `onBeforeElUpdated` for open disclosures and an armed two-step button; no keying |
| On failure | "Update failed, retrying..." | pins "stale since *last success*" |
| Hidden tab | polls anyway; visibility only sets `?attentive=1`, a hint about how much work the server should do | skips the tick entirely |

The differences are not incidental. They follow from what each
page is: one renders a server-computed document and needs to
protect the operator's own state from it, the other renders from
data it holds and needs element identity to track list items
across repaints. A helper spanning both would be a bag of eight
or so options with almost no body of its own -- each consumer's
judgement handed back to it as configuration, which is the same
code with an indirection in front. So the loop stays per
consumer, and what sfui offers instead is the list below.

Revisit this if a third consumer appears whose loop is genuinely
the same shape as one of these two, rather than merely also a
loop. Two consumers that differ in every particular are evidence
against the abstraction, not for it.

### What a polling page has to get right

Both consumers arrived at these independently, and both paid to
learn them:

1. **Never attach a listener to morphed content.** A morph keeps
   live nodes alive, so a listener added to rendered content
   after a tick survives into the next one and the page collects
   one duplicate handler per tick. Attach one delegated listener
   at startup to a container *outside* the morphed region --
   kerbside delegates above `#kb-content`, the dashboard on each
   panel container -- and never inside a render function.
2. **An `sf-data-table` is the exception to that, because of
   shadow DOM.** A delegated `click` listener cannot see an
   in-table button: the shadow boundary retargets the event, so
   `closest()` on `event.target` never reaches it. The component
   dispatches `sf-data-table-action` instead, and the container
   carries one listener for that event, attached once. Handlers
   read `event.detail` and nothing else, so optimistic UI (a
   disabled "Cancelling..." label) has to be driven from data --
   set a pending marker and re-render -- rather than by reaching
   for the button.
3. **A component's data does not travel in the morphed string.**
   The string holds the bare element, so it never changes and
   the morph is skipped every tick. Set `columns`, `rows` and
   the rest as properties after every render, unconditionally,
   whatever the morph reported: gate them on "did the panel
   change" and the table never updates. Element identity
   surviving the morph is what lets the component keep the
   viewer's chosen sort order, which is also why an empty state
   belongs in `emptyText` rather than in a div painted in the
   element's place.
4. **Compare before morphing.** Most ticks change nothing. Hold
   the last rendered string and skip the morph when it matches,
   so an unchanged page is left strictly alone. Prefer
   `childrenOnly: true` so the container, and everything
   delegated on it, stays out of the diff.
5. **Key anything whose identity matters.** Unkeyed, morphdom
   pairs children by position, so a list that loses its first
   row has the old first row rewritten to carry the second row's
   content -- along with whatever it held, such as hover or a
   button disabled mid-request, now on the wrong item. Give such
   rows a `data-morph-key` and a `getNodeKey` that reads it.
   Keys are looked up across the whole morphed region, not per
   list, so a key must be unique within it.
6. **Protect live state the server cannot know about.** Open
   disclosures, a half-confirmed two-step button, anything the
   operator did that the markup does not describe. That is the
   `onBeforeElUpdated` hook; see the morphdom entry in
   [vendoring.md](vendoring.md) for what a morph keeps on its
   own and what it overwrites.
7. **Keep dialogs out of the morphed region** -- see the dialog
   section of [page-styles.md](page-styles.md).

## Component contract

Components are standard Web Components built with Lit, and every
one of them follows these rules:

1. **Data in, events out.** Input arrives through properties
   (complex values as properties, not attributes); output leaves as
   `CustomEvent`s. Components never fetch, never read or write
   `location`, `history` or storage, and never contain application
   judgement. What a badge *means*, which panel a tab *shows*, what
   is *actionable* -- that is host-page policy, computed by the
   page and handed to the component as data. This split is what
   makes a component reusable across dashboards whose semantics
   differ.
2. **Names are namespaced.** Elements are `sf-*` (one component per
   file, the file named after the element), and dispatched events
   are `sf-*` too.
3. **Shadow DOM, styled by tokens.** Components render into shadow
   DOM and take all colors from design tokens (with matching
   fallbacks, per the token rules). Corner radii work the same
   way: `var(--sf-radius, 6px)` rather than a literal, with the
   fallback matching `sf.css`'s value exactly, so a component
   follows the page's radius scale where one is loaded and looks
   unchanged where it is not. Other sizing and spacing may be
   local, but should stay visually consistent with the existing
   components.
4. **The contract is documented in the file header:** properties,
   events, and anything the host page is expected to do. A reader
   should be able to use the component without reading its
   implementation.
5. **Accessible by default.** Appropriate ARIA roles and keyboard
   operation are part of the component, not the host page's
   problem.
6. **No dependencies beyond Lit** (and other sfui components). A
   component that needs a library is a design smell to discuss
   first.

## Components

- `sf-data-table`: data table built from column and cell
  descriptors, with optional per-column sorting, in-cell action
  buttons, and tones, badges and sparkline ribbons for cell
  content. A sortable header advertises itself with a muted
  double arrow, and a page handing over pre-sorted rows declares
  which column they are sorted by, so the first paint names the
  order the viewer is looking at rather than leaving them to
  guess. Named `sf-data-table` rather than `sf-table` because
  a class must never share a name with an sfui custom element,
  and the CSS-only `.sf-table` (see page-styles.md) serves
  server-rendered pages. See the file header in
  `components/sf-data-table.js` for the contract.
- `sf-tabs`: tab strip with notification badges. More tabs than
  fit the viewport scroll within the strip rather than widening
  the page, and the selected tab is scrolled into view, so a
  consumer need not handle overflow itself. The CSS-only `.sf-nav`
  link strip (see page-styles.md) scrolls the same way. See the
  file header in `components/sf-tabs.js` for the contract.
- `sf-theme-toggle`: three-state (auto/light/dark) theme
  preference control, wired by the host page to `sf-theme.js`.
  See the file header in `components/sf-theme-toggle.js` for the
  contract.

## Content Security Policy (CSP)

sfui needs no dangerous CSP directives, but two of its
properties do constrain the policy a host page can write.

- **No `unsafe-eval`.** Neither the vendored Lit runtime nor
  the components evaluate code at runtime: there is no `eval()`
  and no `new Function()` in any shipped file.
- **Styles: usually no `unsafe-inline`, sometimes a nonce.**
  Component styles are adopted as Constructable Stylesheets
  where the browser has them (Chrome 73+, Firefox 101+, Safari
  16.4+), and `style-src` does not govern those at all. Where
  it does not -- an engine without `adoptedStyleSheets` -- Lit
  falls back to inserting a `<style>` element, which is exactly
  what `style-src` does govern, and that path needs
  `'unsafe-inline'` or a nonce. For the nonce, set
  `window.litNonce` before loading any component and Lit stamps
  it onto the element it inserts:

      <script nonce="{{ nonce }}">
        window.litNonce = '{{ nonce }}';
      </script>

- **Trusted Types.** The Lit runtime creates a Trusted Types
  policy named `lit-html`. A page enforcing
  `require-trusted-types-for 'script'` must allow it with
  `trusted-types lit-html`, otherwise no component renders.
- **Module scripts.** Components are plain ES modules, served
  from the host's own static assets in the vendoring model, so
  `script-src 'self'` covers them; serving them from another
  origin means naming that origin.

A policy that covers a page using a vendored copy of sfui:

    default-src 'self';
    script-src 'self';
    style-src 'self';
    img-src 'self' data:;

Add `'nonce-{{ nonce }}'` to `style-src`, and set
`window.litNonce` to the same value, if the page must support
browsers without Constructable Stylesheets.
