# Judging layout

Read this when a review turns on grouping, alignment, spacing, resize, translation, or mirroring. The layout practices themselves are in `design-inspiration`'s ledger, reached by the practices step in [SKILL.md](SKILL.md); this page is how to judge them without turning taste into findings. Nielsen scores stay in [heuristics.md](heuristics.md).

## A finding is a visible failure

A spacing value that differs from a default, or from what you would have chosen, is not a finding. These are:

- **A clip or an overlap:** text cut off, a control under another, content past the viewport edge.
- **A misread group:** related items that read as separate, or unrelated ones that read as one.
- **A broken mirror:** in a right-to-left language, something points or sits the wrong way.
- **A hidden control:** an action pushed out by zoom, resize, or the on-screen keyboard, or content off-screen with no cue.
- **A control that reads as text:** nothing marks it as clickable.

Score each against the heuristic it hurts and cite the practice id. A deliberate project convention is not a finding, even where the ledger would choose differently; the same thing done two ways inside the project is.

## Stress it before judging it

Layout fails at the edges, so look there first:

- the narrowest supported width, 320 CSS pixels, and 200% zoom;
- the widest supported width, where a layout stretches or leaves a gap;
- a long-string locale, or doubled copy, in every button and label;
- the right-to-left mirror, where the product supports one;
- real data: the longest name, an empty list, a value with no spaces.

## From source, and from a run

Without a running screen, check what source can show: physical left and right where logical start and end belong, fixed heights on text, flex children holding text without a zero minimum width, icons and avatars allowed to shrink, visual order that differs from source order, and sticky headers without scroll padding. Anything that depends on rendering stays not verified.

With a running screen, resize through the widths above, switch the language and direction, and tab through the page to see that focus never lands under sticky chrome.
