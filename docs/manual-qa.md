# Manual QA checklist

Use this checklist before releasing catalog or layout changes. Record the browser and viewport used, plus any failures.

## Catalog data

- [ ] All visible categories contain the expected flavors.
- [ ] Selecting a category updates the results.
- [ ] Returning to "Todos" restores the full catalog.
- [ ] Searching for an existing flavor returns the expected item.
- [ ] Searching for an unknown flavor shows an understandable empty state.
- [ ] Names with accents remain searchable.
- [ ] Unavailable flavors are represented correctly if any are configured.
- [ ] Flavor images load or show an intentional fallback.

## Interaction and layout

- [ ] Selecting a flavor updates its preview.
- [ ] Selection is usable with a keyboard.
- [ ] Scrolling on a touch device does not accidentally choose a flavor.
- [ ] Navigation anchors lead to visible sections.
- [ ] Layouts remain readable at narrow mobile and desktop widths.
- [ ] No unintended horizontal overflow occurs.

## Tablet-width flavor selection and navigation boundaries

Two existing responsive decisions have **different thresholds**: `Nav.tsx` switches to desktop navigation at Tailwind `md` (768 CSS pixels by default), while `FlavorExplorer.tsx` calls `previewRef.scrollIntoView({ behavior: "smooth", block: "center" })` whenever `window.innerWidth < 1024`. This means a tablet-width viewport from **768 through 1023 CSS px** can show desktop navigation but still automatically scroll to the flavor preview after selection. Both behaviors are source-backed; whether the combination is desirable needs a real browser review.

- [ ] Test flavor selection at **767, 768, 1023 and 1024 CSS px**, recording whether the navigation changes and whether the preview scroll is triggered.
- [ ] Verify that the fixed header does not cover the preview or cause the visitor to lose context after automatic scrolling at the in-between tablet widths.
- [ ] Repeat with reduced motion enabled, noting the existing smooth-scroll gap documented in [Accessibility](accessibility.md#known-mobile-preview-scroll-gap).

Do not infer these results from viewport presets alone; run them in the browser before modifying breakpoints.

## Resizing while mobile navigation is open

`Nav.tsx` keeps the menu's `open` React state when a viewport changes width. At the `md` breakpoint, the toggle and mobile panel are hidden by responsive CSS rather than clearing that state. **An open mobile menu may therefore reappear** when a phone is rotated or a desktop window is resized below the breakpoint again. The current source also closes the panel on Escape or after choosing a link.

- [ ] Open the menu on a narrow viewport, enlarge past `md`, then shrink below it again **without reloading**. Confirm whether the panel reappears unexpectedly and whether the user can close it.
- [ ] Repeat after following a navigation anchor, after pressing Escape, and after rotating a physical phone. Verify the links remain usable and the page is not obscured.
- [ ] In the accessibility tree, verify the toggle's `aria-expanded` agrees with the visible panel after each resize; do not infer this from the desktop navbar alone.

These are manual reproduction steps for a source-backed state persistence risk, **not** a claim that a browser run has confirmed the behavior.

## Conditional sections and navigation links

`getNavItems()` in `src/lib/sections.ts` derives the top navigation from content flags: `Sabores` requires catalog entries, `Destacados` requires at least one featured flavor, `Nosotros` requires `site.about`, `Galería` requires images, `Opiniones` requires reviews, and `Visítanos` requires an address, map URL **or** hours (`hasVisitInfo()`). These are independent conditions; hiding an empty section should also hide its anchor from the navigation, and enabling it must produce a real matching section ID.

- [ ] On the current empty optional-content configuration, confirm no `#nosotros`, `#galeria`, `#opiniones` or `#visitanos` navigation entries lead to blank sections.
- [ ] In a local disposable content fixture, enable **one** optional section at a time with authorized sample content; confirm its new nav link points to an existing section and is usable on desktop and mobile.
- [ ] Clear the fixture, verify the section and link both disappear, and ensure no **placeholder** address, hour, testimonial or photo gets committed or published.
- [ ] Set a featured flavor temporarily, verify `#destacados` and the `Destacados` section appear together, then restore the original catalog.

This is a manual source-backed regression plan, not evidence that a fixture was created or tested during documentation maintenance.

## Content and links

- [ ] Visible contact links open the expected destinations.
- [ ] Sections without verified business data stay hidden.
- [ ] Page title and metadata reflect the current brand.

## WhatsApp order handoff on phones and desktop

`Nav.tsx` generates the optional `Pedir por WhatsApp` link with `whatsappUrl(ORDER_MESSAGE)`. The helper in `src/config/site.ts` builds `https://wa.me/<digits>?text=<encoded message>` using the configured phone digits and the current brand. It **does not** submit an order from this site; it only opens an external WhatsApp destination. The link is omitted when `site.whatsapp` is `null`.

- [ ] With the owner-approved phone number configured, inspect the link URL and verify its **international digit-only number** and decoded message before opening it. Do not include private customer details in a prefilled message.
- [ ] Open the link on an actual mobile phone with WhatsApp installed, another device without WhatsApp, and a desktop browser. Check whether the offered handoff is understandable; do not claim every device is supported merely because the URL is valid.
- [ ] Do **not send a test message** to a business/customer account without explicit permission. Confirm the destination with the business owner; an apparently working `wa.me` URL might still address the wrong person.
- [ ] In a local-only fixture, set `site.whatsapp: null` and confirm both desktop and mobile order CTAs disappear, then restore the approved value before committing.

These steps document an external handoff, not a payment, checkout or live reservation integration.

## Search updates and pagination after rapid typing

`FlavorExplorer.tsx` keeps the input's immediate `query` state, filters on `useDeferredValue(query)`, and resets visible results to **24** in an effect when the deferred query or selected category changes. This is intended to keep typing responsive, but a normal single-keypress check does not exercise intermediate results, a previously expanded list or quick filter changes.

- [ ] With more than 24 matching flavors, select **Cargar más** and confirm the additional items appear.
- [ ] Type several characters rapidly, then clear the search before results settle. After the UI stabilizes, ensure the displayed list matches the **current input**, not an older query.
- [ ] With an expanded list, switch categories or change the search. Confirm the pagination returns to the first 24 matches and that **Cargar más** reports the appropriate remaining count.
- [ ] Search for no results, remove the query and switch back to `Todos`; check that there are no duplicated entries or stale empty messages.

These steps require a browser test; the documented hooks are not evidence that all transitions already pass.

## Active preview after changing a filter

The selected flavor ID is stored independently of the category and search fields in `useFlavorStore`. The explorer currently changes category/query results without clearing that selection, so the large preview may continue displaying a flavor **not in the filtered grid**. This is a source-backed interaction gap requiring product review, not an observed browser-test result.

- [ ] Select a flavor from `Base de leche`, then switch to `Base de agua`; inspect whether the preview still shows the first flavor.
- [ ] Select a result, then search for a different name or a query with zero matches; check whether the preview stays visible and whether that behavior is understandable.
- [ ] Clear the selection using `Cerrar vista del sabor` and confirm the empty-preview prompt returns.

Do not treat a stale selected preview as evidence that filtering returned the wrong items; review these two states separately before changing the implementation.

## When publishing optional gallery or review sections

`src/config/site.ts` currently leaves `gallery` and `reviews` empty. If approved business content is added, review these safeguards separately:

- [ ] Gallery images come from authorized sources, use distinct `src` values (the React list uses `img.src` as its key), have specific `alt` text, and load at multiple viewport widths.
- [ ] A missing gallery image does not have the explorer's error fallback; test the actual image URLs rather than relying on the empty gallery state.
- [ ] Every review is genuine and approved for display; `author`, `text` and optional `source` identify it accurately.
- [ ] Optional numeric `rating` values are finite and between **1 and 5**. `Reviews.tsx` repeats star characters after rounding without runtime bounds checking; a negative or extreme value can cause a rendering error. Omit a rating when none was provided.
- [ ] Verify the `Galería` and `Opiniones` navigation links only appear when their sections contain real content.

## Before release

Run `npm run typecheck`, `npm run lint` and `npm run build`. Browser checks are still required because these commands cannot validate visual behavior.

## Catalog flag regression scenarios

When changing availability or featured flags in `src/data/flavors.ts`, test each behavior separately:

- [ ] Set one flavor's `available` to `false` temporarily: it remains in explorer results, appears dimmed, and its preview shows `Agotado`.
- [ ] Set one category's `available` to `false` temporarily: its tab disappears; restore the value after checking.
- [ ] Mark one flavor `featured: true` temporarily: it appears in the featured section and the navigation entry becomes available; remove the flag afterward if it was only a test.
- [ ] With no featured flavors, confirm the featured section and navigation entry are absent.
- [ ] Change `season` on a test flavor: confirm this metadata alone does not schedule automatic visibility changes.

Restore all temporary catalog edits before committing or publishing. These are manual scenarios, not assertions that a browser test has already passed.

## Search normalization edge cases

- [ ] Search for an existing display name with leading/trailing spaces, mixed case and its accented/unaccented spelling; compare the settled result set.
- [ ] Search using only spaces and verify that the category filter still applies and the text filter does not exclude results.
- [ ] Use an internal extra space and record whether the name matches; trimming does not normalize internal whitespace. Treat these as source-derived test cases, not a test report.

## Truncated names and badge competition

Explorer result names use `truncate`, while newly marked flavors add a `Nuevo` badge and every result includes a color swatch. Check a long real flavor name at phone widths and enlarged text settings, including entries marked new. Confirm the full name is available in the preview and the result remains distinguishable from similarly named flavors. Record screenshots if the name becomes ambiguous.

## Final page of flavor results

The explorer starts with 24 results and adds 24 per `Cargar más` activation. Test a filtered result set with exactly 24 entries and, where catalog data allows, sets just above and below that boundary. For a partial final page, confirm the remaining count is accurate, no duplicate flavor appears, and the load-more button disappears once all matches are displayed. Record the actual catalog revision and query used.

## Return-to-top navigation

The header and footer brand links both use `#top`, which belongs to the Hero section. Starting at the end of the catalog, activate the footer brand link and confirm the intended top content becomes visible. Repeat via keyboard, with reduced motion and with the mobile menu previously opened. Record focus and the resulting fragment separately.

## Desktop preview at constrained heights

The explorer preview becomes sticky at the large breakpoint (`lg:sticky lg:top-24`). At a wide but short viewport, select a flavor with a description and scroll through the results. Verify that all preview details and the close control can be reached without being covered by the fixed navigation. Repeat with enlarged browser text and record any clipping.

## Recovering from an empty filtered menu

Pick a category and search for a known flavor from a different category. Verify that the search field keeps its text and the grid shows the empty state with no `Cargar más` button. Switch to `Todos` while keeping the same query, then confirm the flavor appears. Clear the search and confirm that the unfiltered grid returns.
