# Practices: interface

Part of the [practices](practices.md) ledger. States and feedback that every surface needs, then how a review reports what it found. The loading, empty and error states in code are `frontend-craft`'s; the scored heuristics are `design-review`'s.

## States and feedback

### interface-every-state
- **Rule:** Every interactive element has hover, pressed, focus, and disabled states, and every surface that loads has loading, empty, and error states. A new component with hover but no loading, error, empty, or narrow-width state is incomplete.
- **Strength:** convention
- **Scope:** any
- **Check:** each state renders, at a narrow width too
- **Sources:** elaya, meng, krehel

### interface-visible-focus
- **Rule:** Every keyboard-reachable control has a visible focus indicator, and everything reachable by pointer is reachable by keyboard.
- **Strength:** standard
- **Scope:** any
- **Check:** tab through the view; focus is always visible and nothing is skipped
- **Sources:** wcag (2.1.1, 2.4.7), elaya, krehel

### interface-accessible-names
- **Rule:** Every interactive control has an accessible name, including icon-only buttons.
- **Strength:** standard
- **Scope:** any
- **Check:** no unnamed button or link in the accessibility tree
- **Sources:** wcag (4.1.2), krehel

### interface-skeleton-not-spinner
- **Rule:** First load reserves the layout with a placeholder shaped like the content, rather than a spinner over a blank or existing page.
- **Strength:** convention
- **Scope:** any surface that fetches
- **Check:** no layout shift when content arrives; no full-page spinner over content already shown
- **Sources:** elaya, krehel

### interface-errors-recover
- **Rule:** An error says what failed and what to do next, inline where it happened, in a calm tone, never as a browser alert.
- **Strength:** convention
- **Scope:** any
- **Check:** each error message names a next step
- **Sources:** elaya, krehel

### interface-destructive-guard
- **Rule:** A destructive action has a confirmation, an undo, or a distinct deliberate gesture such as hold to confirm.
- **Strength:** convention
- **Scope:** any
- **Check:** deleting something cannot happen from one stray click
- **Sources:** krehel, emil

### interface-press-feedback
- **Rule:** A pressed button gives immediate feedback, such as a slight scale or shift. A disabled button never responds to a press, and a component can opt out where motion would distract.
- **Strength:** convention
- **Scope:** any
- **Check:** pressed and disabled states differ
- **Sources:** emil, krehel, elaya

### interface-no-dead-ends
- **Rule:** Every page has a way back, navigation marks the current location, and no control does nothing.
- **Strength:** convention
- **Scope:** any
- **Check:** the current page is marked in navigation; no inert controls
- **Sources:** elaya

### interface-real-copy
- **Rule:** Draft real copy in the product's voice, never placeholder text, and on a demo vary the data so names, numbers, and dates look lived in.
- **Strength:** convention
- **Scope:** any
- **Check:** no lorem ipsum or template headline in the change
- **Sources:** elaya, meng

## How a review reports

### review-failure-not-taste
- **Rule:** A finding is a failure someone can see or reproduce: a clip, a misread, a missing state, a broken flow. A value the reviewer would have chosen differently, or a deliberate project convention, is not a finding.
- **Strength:** convention
- **Scope:** any review
- **Check:** each finding names the failure, not a preference
- **Sources:** krehel

### review-evidence
- **Rule:** Each finding points at a file and line, or a reproduced interaction. Source alone cannot support a finding that depends on how the screen renders, and a check that could not run is reported as not verified, never as a pass.
- **Strength:** convention
- **Scope:** any review
- **Check:** every row has a location; unverified checks are labelled
- **Sources:** krehel, meng

### review-root-cause
- **Rule:** One root cause is one finding, listed with every place it shows up. A fix in a shared token or component outranks the same fix in one leaf.
- **Strength:** opinion
- **Scope:** any review
- **Check:** no two rows share a cause
- **Sources:** krehel

### review-cheapest-fix
- **Rule:** Propose the cheapest fix that works: delete first, then use the platform, then reuse what the project has, then correct a value, and only then add something new.
- **Strength:** opinion
- **Scope:** any review
- **Check:** each proposed fix says why a cheaper step would not do
- **Sources:** krehel

### review-change-scope
- **Rule:** On a diff, mark each finding as introduced by the change, a regression, or already there, and judge the change by the first two.
- **Strength:** convention
- **Scope:** any review of a diff, branch, or uncommitted work
- **Check:** every finding carries one of the three marks, and no change is held back by a defect it did not introduce
- **Sources:** krehel

### review-read-only
- **Rule:** A review does not edit source unless the person also asked for the fixes.
- **Strength:** convention
- **Scope:** any review
- **Check:** the working tree is unchanged after a review-only request
- **Sources:** krehel
