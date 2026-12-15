# Practices: layout

Part of the [practices](practices.md) ledger. Read when judging grouping, alignment, spacing, resize, translation, or mirroring. The spacing scale and breakpoint guidance stay in `frontend-craft`'s design defaults.

A spacing value that differs from a default is not a finding. A clip, an overlap, a broken mirror, a hidden control, or a group that reads wrongly is.

## Structure

### layout-group-with-space
- **Rule:** Group with space first, background shapes second, and dividing lines last. The gap between groups is clearly larger than the gap inside one.
- **Strength:** opinion
- **Scope:** any
- **Check:** the related items read as one group without relying on lines
- **Sources:** krehel

### layout-controls-look-like-controls
- **Rule:** Every interactive element has a background, border, underline, or a consistent place (a toolbar) that marks it as a control. A control styled like nearby text does not read as one.
- **Strength:** convention
- **Scope:** any
- **Check:** each clickable element is distinguishable from static text at a glance
- **Sources:** krehel

### layout-one-primary-action
- **Rule:** A view has one primary action. Beyond a few secondary actions, the rest move into a menu.
- **Strength:** convention
- **Scope:** any
- **Check:** one visually primary action per view
- **Sources:** krehel, elaya

### layout-importance-order
- **Rule:** The most important content sits near the top and the leading edge; in a row, what identifies the item leads and metadata and actions trail.
- **Strength:** opinion
- **Scope:** any
- **Check:** row content reads identifier first
- **Sources:** krehel

### layout-source-order
- **Rule:** Visual order matches source order. Do not move content out of sequence with flex order, reversed rows, or grid placement.
- **Strength:** standard
- **Scope:** any
- **Check:** tab order follows the visual order
- **Sources:** wcag (1.3.2, 2.4.3), krehel

### layout-shared-edges
- **Rule:** Align to a small set of shared edges, with one spacing step per nesting level.
- **Strength:** opinion
- **Scope:** any
- **Check:** content in a section starts on the same few edges
- **Sources:** krehel

## Hidden and long content

### layout-hidden-content-cue
- **Rule:** Content that is off-screen or collapsed has a visible cue: the next item peeking past the edge, a disclosure control, or the project's own cue.
- **Strength:** convention
- **Scope:** any
- **Check:** a horizontal scroller shows a partial next item or a control
- **Sources:** krehel

### layout-truncation-route
- **Rule:** A truncated value the person needs has a keyboard-reachable way to the full text: expand, a detail view, or a tooltip.
- **Strength:** convention
- **Scope:** any
- **Check:** every truncated identifier or name can be read in full
- **Sources:** krehel

### layout-text-can-grow
- **Rule:** Containers holding text have a max width and a min height, never a fixed width or height, and rows wrap. Translated strings grow, and short labels grow most.
- **Strength:** convention
- **Scope:** any
- **Check:** no fixed height on an element holding text; a long-string locale does not clip
- **Sources:** krehel

## CSS failures to look for

### layout-flex-text-shrinks
- **Rule:** The text child of a flex row or a fractional grid track is allowed to shrink below its content, or long words, URLs, and ids push past the viewport and truncation does nothing.
- **Strength:** convention
- **Scope:** any web surface
- **Check:** text children in flex rows have a zero minimum width; fractional grid tracks have a zero minimum
- **Sources:** krehel

### layout-fixed-items-do-not-shrink
- **Rule:** Icons, avatars, checkboxes, and icon buttons in a flex row do not shrink, or a tight row squashes a circle into a capsule.
- **Strength:** convention
- **Scope:** any web surface
- **Check:** fixed-size flex items opt out of shrinking
- **Sources:** krehel

### layout-viewport-units
- **Rule:** Use the full container width rather than the viewport width (which includes the scrollbar), and the dynamic viewport height for full-height mobile panes.
- **Strength:** convention
- **Scope:** any web surface
- **Check:** no horizontal scroll on desktop from a viewport-width element; mobile panes do not hide under browser chrome
- **Sources:** krehel

### layout-sticky-scroll-padding
- **Rule:** Under a sticky or fixed header, the scroller's top scroll padding equals the header height, so anchors and focused elements never land beneath it.
- **Strength:** standard
- **Scope:** any surface with sticky chrome
- **Check:** tabbing to an element near the top leaves it visible
- **Sources:** wcag (2.4.11), krehel

### layout-safe-areas
- **Rule:** Content bleeds to the edges and controls stay inside the safe areas. Safe-area insets only work when the viewport is set to cover the display.
- **Strength:** convention
- **Scope:** mobile web, React Native
- **Check:** no control under a notch or home indicator
- **Sources:** krehel

### layout-logical-properties
- **Rule:** Anything that should mirror uses logical start and end properties, not left and right. Physical sides are kept for physical geometry.
- **Strength:** convention
- **Scope:** any surface that supports a right-to-left language
- **Check:** in a right-to-left mirror, nothing points or sits the wrong way
- **Sources:** krehel

## Adapting

### layout-breakpoints-from-content
- **Rule:** Keep a layout until its content stops fitting, then change it. Breakpoints come from the content; reusable components adapt to their container, not the viewport.
- **Strength:** convention
- **Scope:** any
- **Check:** no layout switch at a device-named width that the content did not need
- **Sources:** krehel, elaya

### layout-reflow
- **Rule:** At 320 CSS pixels wide and at 200% zoom, nothing is clipped, overlapped, or unreachable, and the main action stays reachable.
- **Strength:** standard
- **Scope:** any
- **Check:** resize to 320px and zoom to 200%
- **Sources:** wcag (1.4.4, 1.4.10), krehel, elaya

### layout-critical-action-in-flow
- **Rule:** A critical action is never placed where resizing, zooming, or the on-screen keyboard can clip it. It stays in normal flow or in stable chrome.
- **Strength:** convention
- **Scope:** any
- **Check:** with the keyboard open on mobile, the submit action is still reachable
- **Sources:** krehel
