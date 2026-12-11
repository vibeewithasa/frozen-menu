# Updating menu content

The catalog data is maintained in `src/data/flavors.ts`.

## Add or edit a flavor

1. Find `rawFlavors` and add or edit a flavor entry.
2. Keep `id` unique and stable; use its category's `id` as `categoryId`.
3. Set a supported `theme` from the `FlavorTheme` union.
4. Optionally set `description`, `featured`, `available`, `isNew` or `season`.
5. Place the corresponding image at `public/images/flavors/<categoryId>/<id>.jpg`, or set an explicit `image` path.
6. Check category filtering, search results and the larger image preview.

The **explorer preview** shows a visual fallback when an image fails to load; still verify assets before deployment. The **featured section does not have the same network-error fallback**: `Featured.tsx` renders an `<img>` when its `image` path is nonempty, and `resolveImage()` supplies a nonempty default path for every catalog flavor. A missing featured image may therefore render broken even when the explorer preview looks acceptable. Check a newly featured flavor's image in **both** places. An omitted `available` field defaults to true.

## Availability, featured items, and seasonal notes

These flags control different behavior in the current UI:

- A **category** with `available: false` is omitted from the category tabs. `getVisibleCategories()` also omits categories that have no flavors at all. **However, this flag does not hide the category's products from `Todos` or name search**: the explorer filters the `flavors` list without checking the parent category's `available` flag. Do not use the category setting as a publication embargo.
- A **flavor** with `available: false` stays in the explorer results and can still be previewed: its selection is dimmed and the preview shows an `Agotado` badge. This is **not** a mechanism for hiding a flavor from the catalog.
- `featured: true` adds a flavor to the separate featured section. If no flavors are marked, that section and its navigation link are omitted.
- `isNew: true` displays a new-item badge; `season` is currently descriptive data and does not automatically schedule visibility.

After changing these flags, check both the explorer and navigation links, not just the main flavor grid. If a product must disappear completely, plan and review that behavior separately rather than assuming `available: false` hides it.

### Where sold-out flavors still appear

The current `FlavorMarquee.tsx` renders the full `flavors` array, including entries with `available: false`, in a decorative ribbon. The `Hero.tsx` flavor count also uses `flavors.length`, not a count of available items. The `Featured.tsx` section uses `featuredFlavors` and does not filter by `available`, so a flavor that is both featured and sold out may still have a featured card.

This matters when publishing availability changes: review explorer results, marquee, featured cards and hero count together. Do not interpret the homepage count as the number currently in stock; hiding unavailable products in these secondary surfaces would require a separate, tested code change.

## How shoppers can find a new flavor

The current explorer search matches **only the flavor's visible `name`**, after converting to lowercase and removing diacritics. It does **not** index `description`, `season`, flavor `id`, category label or informal synonyms. The selected category and entered query are combined, so a matching name in a different category will still be excluded until the visitor returns to `Todos`. A descriptive paragraph such as “sin azúcar” or a seasonal note does not make those words searchable.

When naming or renaming a flavor, confirm the **owner-approved product name**, keep stable IDs for existing items and verify searches with the intended spelling and without accents. Do not add misleading keywords to customer-facing names to game search. If the business needs descriptions, dietary tags or synonyms to be searchable, that requires a deliberate, tested search feature; it cannot be achieved by filling fields that the existing filter ignores. See [Troubleshooting](troubleshooting.md#search-finds-fewer-flavors-than-expected) for diagnosis.

## Edit categories

Categories are defined in the `categories` array with stable IDs, display names, ordering and an `available` flag. If you rename an ID, update references in flavors and the relevant asset folder.

## Update business details

Edit `src/config/site.ts` for brand details, social links, business hours, gallery, reviews and SEO content. Values intentionally left null or empty suppress unsupported sections. Confirm real business information with its owner before publishing.

When entering `site.hours`, use a distinct, understandable `days` label for each row: both `Visit.tsx` and `Footer.tsx` use `h.days` as the React list key, so duplicate day labels can cause unstable rendering or warnings. Confirm ranges and hours with the business, including closures and holidays, rather than inventing schedule information. Test the Visit section and footer together; either can appear when hours are the only available visit data.


## Replacing the hero artwork

`src/sections/Hero.tsx` uses a decorative logo composition when `site.hero.image` is `null`. Supplying a nonempty URL switches to a real `<img>` and uses `site.hero.imageAlt` (or `""` when absent). Unlike the flavor explorer, the hero does **not** have a network-error fallback: a broken custom URL does not automatically restore the decorative composition.

For an approved hero photograph, verify its rights and public URL, inspect cropping at phone and desktop widths, and supply a concise, accurate `hero.imageAlt` when the photograph conveys content. Only use an empty alt when the image is genuinely decorative and the adjacent text already conveys the information. If the image cannot be verified, keep `site.hero.image: null` rather than publishing a broken URL. This is a content review instruction, not a claim that these browser checks have run.

## Pre-publication data integrity checks

Before adding a batch of flavors, compare every new `id` against the existing `rawFlavors` entries. IDs are used for lookup and default image paths, so duplicate IDs can cause the wrong item to be selected. Confirm each `categoryId` exists in `categories`, and avoid renaming existing IDs unless the corresponding images and references are updated together.

For each new flavor, open its resolved image URL in a browser (the convention uses a `.jpg` extension). A working fallback does not establish that the intended photograph was uploaded. Check the menu with both the new category selected and `Todos` selected, then search for the flavor by its visible name. These checks are manual; this repository does not currently declare an automated test script.

## Enabling the map and visit section

`hasVisitInfo()` makes the `Visítanos` section available when **any** of `site.address`, `site.mapsUrl` or `site.hours` exists. The link labeled `Cómo llegar` appears only with `site.mapsUrl`; `Visit.tsx` also displays the literal label `Abrir ubicación en Google Maps`, regardless of the map provider in the URL. Therefore supply a verified Google Maps destination if keeping that label, or review the UI copy separately before choosing another provider. Confirm the pin/route leads to the actual store with its owner, rather than merely testing that the URL opens.

An address without a map link still displays the address section, and a map link without written hours still creates `Visítanos`. Verify each intended combination before publishing so visitors are not sent to an invented or incorrect location.

## Validate social handles and order links

`src/config/site.ts` stores **handles, not complete social URLs**. The `instagramUrl()` and `facebookUrl()` helpers prepend the relevant hostname; pasting `https://...` into `site.instagram` or `site.facebook` would construct a malformed destination. Set only the exact approved profile handle or page path. `site.whatsapp` must contain the full international number **as digits only**, without `+`, spaces or dashes: `whatsappUrl()` inserts it into `https://wa.me/` and URL-encodes any optional prefilled text.

After changing these fields, click the actual links on desktop and mobile, verify the destination profile/number with the business owner, and check that `Pedir por WhatsApp` contains the intended prefilled message. A working social domain is not proof that it is the correct account.

## Changing a flavor's palette

A flavor's `theme` selects colors from `src/lib/flavorTheme.ts`. Inspect the small swatch, the selected button's text and background, and the large preview after changing a theme. Include an unavailable flavor if it uses the palette, because the grid dims that button. The flavor name and availability label should remain readable without relying on the swatch.

## Review checklist

- Names, spelling and category assignments are correct.
- Image paths exist, and descriptions/alt text are appropriate.
- Unavailable products are clearly represented.
- No invented addresses, opening hours or customer reviews were added.

## Gallery image descriptions

`GalleryImage` requires `src` and `alt` in `src/config/site.ts`. For new approved photos, use a brief description of what is visible and relevant to the business rather than a filename, repeated brand name or marketing claim. Review the actual image and its description together. If a photo is intended to be decorative, explicitly review the rendering component before deciding whether empty alternative text is suitable.

## Business-hours entry labels

`Footer.tsx` maps `site.hours` using the `days` field as the React list key. When adding approved business hours, use distinct day or range labels and avoid conflicting overlapping schedules. Verify the footer and visit section show the same intended schedule; this is a static display, not a calculation of whether the shop is open right now.

## Featured-card stock messaging

A featured flavor may be unavailable. The Featured card displays the category and optional `Nuevo` badge, but does not display the explorer preview's `Agotado` badge. When editing featured and availability flags, compare both surfaces with approved business expectations. A consistent stock badge would require a reviewed implementation change.
