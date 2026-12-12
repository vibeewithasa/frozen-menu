# Accessibility review

This is a manual review guide, not a claim of WCAG certification.

## Keyboard

1. Navigate from the top of the page using only Tab and Shift+Tab.
2. Check that the navigation, category controls, search field and flavor buttons can be reached.
3. Confirm a visible focus indicator is present on interactive elements.
4. Activate flavor selections with Enter or Space as appropriate.
5. Confirm focus remains usable after filtering or changing the preview.

## Focus visibility on catalog controls

The app-wide CSS in `src/styles/globals.css` defines a `:focus-visible` outline, but `FlavorExplorer.tsx` adds Tailwind `focus-visible:outline-none` to the search field, flavor buttons and preview-close control. These local classes may override the shared focus indication. The search field changes its border on focus; the catalog buttons do not define a comparable explicit focus ring in their own class lists.

- [ ] Starting with a mouse-free reload, use Tab and Shift+Tab to focus **Todos**, each category chip, **Buscar sabor**, a flavor result, and **Cerrar vista del sabor** after selecting one.
- [ ] Verify that **every** focused control has a high-contrast, unambiguous visible indicator against its selected, dimmed, and normal backgrounds.
- [ ] Repeat with browser zoom and the high-contrast/forced-colors mode where supported. Do not rely on a mouse hover state as the keyboard focus style.
- [ ] If the outline is absent, fix the component styles and rerun the browser checks in a separately reviewed change; the current source inspection alone does not establish the rendered result.

## Skip link and mobile navigation checks

The `index.html` skip link targets `#main` in `src/App.tsx`, and `Nav.tsx` controls its mobile navigation with a button that exposes `aria-expanded` and `aria-controls="mobile-menu"`. The menu code also handles Escape by closing the menu and returning focus to its toggle.

Review these source-backed behaviors manually:

1. Reload at the top of the page, press Tab, and verify `Saltar al contenido` becomes visible and leads to the main content.
2. At a mobile viewport, open the navigation using the keyboard; verify the toggle's accessible name and expanded state.
3. Press Escape with the menu open; verify the panel closes and focus returns to the toggle.
4. Open it again, follow a navigation anchor, and check that the panel closes without obscuring the destination.
5. Verify that links hidden from navigation due to missing business data are not offered as dead anchors.

These are regression steps, not evidence of a completed keyboard or screen-reader audit.

## Anchor destinations beneath the fixed header

`Nav.tsx` uses a `fixed inset-x-0 top-0` header for both desktop links and the mobile menu; section links target hashes such as `#sabores` and `#destacados`. The document also has a skip link to `#main`. A successful hash change **does not guarantee** that the destination heading remains visible beneath the fixed header, particularly when text wraps at 200–400% browser zoom. The header height changes with viewport and navigation content, so a static screenshot at 100% is insufficient evidence.

- [ ] At 100%, 200% and 400% zoom, follow each available navigation anchor; verify the targeted section heading is not hidden behind the header and remains readable.
- [ ] Tab to `Saltar al contenido`, activate it and confirm that keyboard focus and the first useful content are discoverable without visually searching for the destination.
- [ ] Open the mobile menu, choose a section, and repeat after orientation or viewport-width changes. Ensure the menu closes and the fragment destination remains visible.
- [ ] Record browser, zoom, viewport, target URL fragment and observed focus. If needed, fix anchor offset or focus management in a separately reviewed UI change; these cases have **not** been executed by this documentation update.

## Screen reader basics

- Check meaningful names for the search input and flavor controls.
- Check that product images have useful alternative text or are intentionally decorative.
- Check that headings follow a comprehensible hierarchy.
- Check that empty search results and selection changes remain understandable.

## Dynamic catalog announcements

`FlavorExplorer.tsx` sets `aria-live="polite"` on the selected-flavor preview container, while its empty-search message is an animated `<p>` without an explicit status role. Category chips and flavor buttons report selection visually (flavor buttons also have `aria-pressed`). The markup does not, by itself, prove that a screen reader announces **the right amount** of updated content or the **zero-results message**.

- [ ] With a screen reader, focus one flavor result and activate it twice; check whether the chosen flavor, category and availability are announced coherently without repeating an entire card unnecessarily.
- [ ] Type a query with no matches and confirm that the empty state can be discovered without leaving the search field; record whether an automatic status announcement is missing.
- [ ] Move between `Todos` and an individual category using keyboard navigation, then inspect the selected state and result count accessibility.
- [ ] Clear the preview and confirm the `Cerrar vista del sabor` button is removed from the focus order and focus stays predictable.

Log the actual browser/screen-reader pairing and findings; any ARIA adjustment should be followed by a separate accessibility review, not guessed from source inspection.

## Review stars and spoken ratings

If real reviews are enabled, `Reviews.tsx` renders the **visible star count using `Math.round(r.rating)`** while the `aria-label` reports the **unrounded** numeric `r.rating` (for example, 4.4 displays four filled stars yet announces `4.4 de 5 estrellas`). The catalog's content guide already restricts ratings to finite values from 1 to 5, but **fractional values can still communicate different precision visually and audibly**. The reviews array is empty today, so this has not been exercised with live content.

- [ ] In a local, temporary review fixture, compare a fractional rating, an integer rating and an omitted rating with a screen reader and visual inspection.
- [ ] Confirm the announced count and the graphic represent the same rating convention approved by the business; if partial stars or a textual rating are needed, review the rendering in a separate UI change.
- [ ] Remove all test reviews before committing or deploying; never invent customer testimonials to fill the empty section.

## Motion preferences

`src/hooks/useReducedMotion.ts` wraps Framer Motion's reduced-motion preference, and `src/utils/a11y.ts` contains a media-query helper.

Test with `prefers-reduced-motion: reduce` enabled in browser or operating-system settings. Verify that essential content remains available without depending on animation.

## Decorative marquee and motion preferences

`FlavorMarquee.tsx` continuously scrolls a duplicated list of flavor names with the Tailwind `animate-marquee` class, and marks its entire `<section>` as `aria-hidden="true"`. The global `src/styles/globals.css` media query changes animation duration and iteration counts when `prefers-reduced-motion: reduce` is active. These safeguards have **different purposes**: hiding decorative duplicates from assistive technology does not stop visual motion, and disabling motion does not make the marquee a usable catalog control.

- [ ] With reduced motion disabled, check that the moving ribbon does not make the page unreadable or trap attention, particularly at 200% zoom.
- [ ] Enable reduced motion in the OS/browser, reload and confirm that the continuous ribbon **actually stops moving**. Record browser and device; the CSS rule is not proof of a completed browser test.
- [ ] With a screen reader, verify that the duplicate marquee items are absent from the reading order and that flavors remain discoverable through the **real interactive explorer**.

A failed check calls for a reviewed visual or accessibility fix; do not remove `aria-hidden` merely to expose the decorative duplicates.

## Known mobile preview scroll gap

In `src/sections/FlavorExplorer.tsx`, selecting a flavor below 1024 px schedules `scrollIntoView({ behavior: "smooth", block: "center" })` even when the reduced-motion hook returns `true`. This is an observed **source-code gap**, not a claim that browser behavior was tested.

To reproduce, enable reduced motion in the browser/OS, use a viewport narrower than 1024 px, select a flavor, and inspect how the preview moves into view. Desired behavior: honor the motion preference (or avoid animated scrolling) while keeping the selected preview visible. A future code fix should have a dedicated browser check; the current document does not imply that the gap is fixed.

## Touch scrolling and accidental flavor selection

The flavor tiles in `FlavorExplorer.tsx` use native `<button onClick={...}>` handlers; there is **no custom touch-gesture discrimination** in the current component. Browsers normally suppress clicks after a true scroll gesture, but the project itself does not guarantee that a near-tap while moving a finger cannot select a flavor. The mobile selection also requests smooth scrolling to the preview (see the reduced-motion gap above).

On a physical touch device, drag through the grid with slow and quick gestures, stop a drag near a button, and check whether selection and automatic scrolling occur unexpectedly. Repeat a deliberate tap to make sure selection still works. Record device/browser and touch behavior; a desktop mouse test alone cannot establish this interaction is safe. This is a manual test recommendation, not a verified defect.

## Visual legibility

Review text/background contrast, zoom to 200%, narrow viewport reflow and focus visibility in the current **light, cream-colored appearance**. The application does not presently implement a separate dark theme; do not report dark-mode accessibility tests as passing unless such a theme is added and actually exercised.

When fixing an issue, record the browser, assistive technology (if used), reproduction steps and expected behavior.

## Focus after closing a flavor preview

The preview's close button calls `setActive(null)` and is removed when no flavor is selected; it does not explicitly restore focus to the selected result. Test keyboard activation of a flavor followed by keyboard dismissal, then press Tab and Shift+Tab and record the new focus location. Repeat after filtering the selected flavor out of the list. Any focus-restoration change should handle a missing original control. This is a source-derived scenario, not a confirmed browser failure.

## Combined selected and unavailable states

The explorer uses `aria-pressed` for the active flavor button, and unavailable flavors remain selectable with reduced opacity. Verify that a selected unavailable flavor is distinguishable without relying only on color and that the preview's `Agotado` badge communicates availability. Test with enlarged text and a screen reader; do not infer that dimming announces stock status.
