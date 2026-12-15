# Practices: type

Part of the [practices](practices.md) ledger. Read the entries whose scope matches the read. Sizes, line heights, and measure ranges stay in `frontend-craft`'s design defaults.

## Faces and hierarchy

### type-keep-the-face
- **Rule:** Do not propose a new typeface unless the task is a type change or no face is settled. When none is, a face is a candidate offered with a reason, not a pick.
- **Strength:** convention
- **Scope:** any
- **Check:** a change that was not about type introduces no new font family
- **Sources:** krehel, elaya

### type-few-faces-weights-sizes
- **Rule:** Use few faces, few weights, and few sizes. Size and weight carry hierarchy, and each extra one weakens it. Two faces should differ clearly; two near-identical sans-serifs read as a mistake.
- **Strength:** convention
- **Scope:** any
- **Check:** count families, weights and sizes in the change; each one has a role
- **Sources:** krehel, elaya

### type-on-a-scale
- **Rule:** Every size comes from one scale, with its line height and weight paired to it, so a text role is one decision. No one-off sizes.
- **Strength:** convention
- **Scope:** any
- **Check:** no font size outside the project's scale or tokens
- **Yields to:** the project's type scale
- **Sources:** krehel, elaya

### type-headings-descend
- **Rule:** A heading is never larger than the heading above it, and never smaller than body text unless it is a deliberate overline.
- **Strength:** opinion
- **Scope:** any
- **Check:** declared size per heading level descends within each section
- **Sources:** krehel

### type-load-real-weights
- **Rule:** Load every weight and style the design uses, so the browser never fakes a bold or an italic.
- **Strength:** convention
- **Scope:** any web surface
- **Check:** each weight in the styles has a matching loaded face
- **Sources:** krehel

### type-thin-only-large
- **Rule:** Light and thin weights are for large display text only. Small text stays at regular weight or heavier.
- **Strength:** convention
- **Scope:** any
- **Check:** no weight below regular on body or interface text
- **Sources:** krehel, elaya

## Setting text

### type-unitless-line-height
- **Rule:** Line height is unitless so it scales with size: tight for display, looser for headings, loosest for body. Text that wraps to three or more lines is never set tight.
- **Strength:** convention
- **Scope:** any
- **Check:** no pixel or rem line height; no tight leading on multi-line text
- **Sources:** krehel

### type-cap-the-measure
- **Rule:** Long-form text has a maximum line length. Labels and table cells are exempt.
- **Strength:** convention
- **Scope:** any surface with prose
- **Check:** paragraphs have a max width in characters or an equivalent
- **Sources:** krehel, elaya

### type-wrap-deliberately
- **Rule:** Balance the wrap of headings and short descriptions; keep a lone word off the last line of paragraphs; let long words, links and ids break instead of escaping; keep labels and badges on one line.
- **Strength:** convention
- **Scope:** any
- **Check:** balanced wrapping on headings only, never on paragraphs
- **Sources:** krehel, elaya

### type-start-aligned
- **Rule:** Interface text aligns to the start edge. Centred or justified body text is for specific editorial layouts only.
- **Strength:** convention
- **Scope:** any
- **Check:** no justified text in application UI; no centred paragraphs
- **Sources:** krehel

### type-tabular-numbers
- **Rule:** Numbers that change or line up in columns (timers, counters, prices, table figures) use tabular figures so they do not jitter. Numbers in prose stay proportional.
- **Strength:** convention
- **Scope:** any surface with live or tabular numbers
- **Check:** a ticking counter does not shift width
- **Sources:** krehel

### type-tracking-by-size
- **Rule:** Large headings may tighten slightly; small uppercase labels loosen; body stays at default. Tracking is set in em so it scales.
- **Strength:** opinion
- **Scope:** any
- **Check:** no letter spacing in pixels
- **Sources:** krehel

### type-case-in-css
- **Rule:** Source text keeps its natural case, and uppercase is applied in CSS, so a redesign never means rewriting copy. Headings and buttons use sentence case.
- **Strength:** convention
- **Scope:** any
- **Check:** no all-caps strings in source for display-only casing
- **Sources:** krehel, elaya

### type-typographic-characters
- **Rule:** Rendered text uses real quotes, the ellipsis character and proper dashes. Code keeps straight quotes.
- **Strength:** opinion
- **Scope:** any
- **Check:** no three-period ellipsis or doubled hyphen in rendered strings
- **Sources:** krehel

## Platform and accessibility

### type-sizes-in-rem
- **Rule:** Font sizes are in rem so the reader's browser setting still applies, and long-form body starts at the browser default.
- **Strength:** standard
- **Scope:** any web surface
- **Check:** no pixel font sizes on body text; text is usable at 200% zoom
- **Sources:** wcag (1.4.4), krehel

### type-mobile-input-size
- **Rule:** Inputs on mobile web are at least 16px, because iOS Safari zooms the page into smaller ones. Either size them up on small screens or keep the size and scale the rendering; ask which the design wants.
- **Strength:** convention
- **Scope:** any web surface used on phones
- **Check:** no input below 16px on a small viewport without an override
- **Sources:** krehel

### type-language-and-direction
- **Rule:** Set the language on the document and wherever it changes, set direction where it changes, and isolate mixed-direction values instead of reordering them by hand.
- **Strength:** standard
- **Scope:** any
- **Check:** the root has a lang attribute; mixed-direction values are isolated
- **Sources:** wcag (3.1.1, 3.1.2), krehel

### type-text-stays-text
- **Rule:** Decorative type (gradient fills, outlines, drop caps) is built in CSS so it stays selectable and searchable, and selection is only disabled on drag or gesture surfaces.
- **Strength:** convention
- **Scope:** any
- **Check:** no text baked into images; no selection disabled on a layout root
- **Sources:** krehel
