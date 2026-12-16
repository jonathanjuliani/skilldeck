# Reviewing a change

Read this when the target is a diff, a branch, a pull request, or uncommitted work rather than a whole screen. The heuristics, the rubric, and the table are the same as for any review; what changes is which findings judge the change.

## Mark every finding

Each row carries one of three marks (practice `review-change-scope` in `design-inspiration`'s ledger):

- **Introduced:** the change added it.
- **Regression:** it worked before the change and does not now.
- **Already there:** it predates the change.

Judge the change by the first two. A change whose only findings are already there passes. List at most three pre-existing findings, the highest impact first, and say how many more were left out. A review that buries the change under the backlog has stopped reviewing the change.

## Read what was removed

A deletion is where a regression hides, because the diff shows it as tidying. Read the removed lines for:

- an accessible name, a label, or alt text;
- a focus style, or an outline removed without a replacement;
- a reduced-motion branch, or a hover gate;
- an empty, loading, or error branch;
- a confirmation or undo on a destructive action.

Any of these gone with nothing in its place is a regression.

## A new component is not done at hover

A component the change adds is incomplete if it has hover and pressed states but no loading, error, or empty state where it fetches, no disabled state where it can be disabled, or no layout at a narrow width (practice `interface-every-state`). Record that as introduced, not as polish.

## Stay read-only

A review of a change does not edit the change. Report the table; fix only if the person also asked for the fixes (practice `review-read-only`).

## Say what you could not see

A diff read from source has not run. Mark each rendering claim verified, from a screenshot or a run, or not verified. Never imply the screen was seen.
