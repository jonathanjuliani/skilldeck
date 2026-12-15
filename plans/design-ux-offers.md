# Design, UI and UX: motion gate, landing sequence, review passes, and external offers

Planning date: 2026-12-15. This is a plan only. No skill file has changed yet.

## Goal

Make the `design/` bucket and `frontend-craft` give better UI and UX output without adding a skill, a dependency, or pasted third-party material. Four improvements carry the value: a motion gate that corrects the easing default, a landing-page sequence, two review companions, and named external options offered only when a goal is still open.

## The mechanism for external options

The pack already works this way for libraries: detect what is installed, and only if that is silent recommend one candidate with a reason and wait. External skills and libraries follow the same shape.

- **Each offer is one line**, in the skill that already owns that decision: the goal, the option, why it fits this read, then a stop until the person confirms.
- **A no continues on the platform**: CSS transitions, the project's own type, the heuristic review. Every skill still finishes without the offer.
- **The project wins.** An existing font, easing token, or motion library is used and the offer is not made.
- **Anything that would be installed goes through `dependency-choice` first.**
- **External skills are named by repository in a sentence**, the way `design-inspiration` already names `arvindrk/extract-design-system`. Never `Call the Skill tool with "animate"` or any other name outside this pack. The validator rejects that phrase for an unknown name in a `SKILL.md`, and the convention forbids it in companions too.
- **`docs/pack/inspirations.md` is where each external option is listed**, so the pack still runs without it.
- **Nothing is copied in.** No cubic-beziers, no Geist type scale, no GSAP setup, no `better-*` files.
- **Geist, GSAP and Three.js stay out of `community-defaults.md` and `defaults.yaml`.** That file is what every greenfield JavaScript project is offered. These are design choices and follow the brief's dials.

| Option | Offer it when | Leave it unsaid when | Where the sentence goes |
| --- | --- | --- | --- |
| Emil's curves | Motion is purposeful or cinematic, and the project has no easing tokens | A curve token already exists, the motion dial is minimal, or the action is a keyboard shortcut | Motion section of `frontend-craft/design-defaults.md`. Point at `emilkowalski/skills` (`animate`) |
| Geist | A landing or marketing page, and no typeface is settled | The project has a font, or the read is an internal tool, editorial, or a brand with a voice | Landing section of `design-inspiration/patterns.md`, as one candidate beside keeping the project face |
| GSAP | Motion dial is cinematic, complexity is medium (a timeline or scroll story), and CSS is not enough | Motion is minimal or purposeful, or a motion library is installed | New build paragraph in `design-inspiration/motion.md`, then `dependency-choice`. One library owns scroll |
| Three.js | Cinematic and high complexity, and depth or a shader is the idea | A product screen, or a shader used as background | The same paragraph, with the default that you do not need it unless the scene is the point |
| Krehel's `better-*` | A scored review is done and someone wants a craft pass on layout, type, colour, or motion | A copy change, or the scored table already answered the question | One line in `design-review/SKILL.md`, one row in `inspirations.md` |

## What the repo looks like today

Checked on this branch at `v1.2.4`, so the phases below start from real text.

| Fact | Where | Consequence for the plan |
| --- | --- | --- |
| The Motion table says "Ease-out for entering, ease-in for leaving" | `skills/engineering/frontend-craft/design-defaults.md`, `## Motion` | The easing correction replaces that row; it is a fix, not an addition |
| `frontend-craft` body is 1,314 words (warns above 1,200) | `frontend-craft/SKILL.md` | No net growth. Rewrite the existing line 35 bullet ("Contrast and target size meet the numbers...") so it also names motion |
| `design-brief` body is 1,196 words | `design-brief/SKILL.md` | Phase 2 adds one sentence, phase 4 replaces the `## When the read is genuinely ambiguous` paragraph with a shorter when-link. Net must stay under 1,200 |
| `design-inspiration` body is 1,361 words | `design-inspiration/SKILL.md` | Do not touch it. Phases 1 and 2 edit only `motion.md` and `patterns.md` |
| `design-review` body is 880 words | `design-review/SKILL.md` | Room for two when-links and the Krehel line, but the procedures go in companions |
| `frontend-craft/SKILL.md` already calls `design-inspiration` | line 14 | Do not add a call from `design-inspiration/SKILL.md` to `frontend-craft`: that closes a new cycle the validator rejects |
| `motion.md` already calls `frontend-craft` and `design-brief` | `## Related` | Keep both. The validator builds the call graph from `SKILL.md` only, so the companion call is not a cycle |
| `motion.md` "What does not transfer" lists "Implementation recipes (a named library...)" | `motion.md` | That rule is about captures. The GSAP and Three.js sentence goes in a separate build paragraph, so a capture still records the finding, not the tool |
| Landing archetypes live under `**Landing and marketing**` | `patterns.md`, `## Archetypes to choose between` | The landing sequence goes directly after that list |
| The avoid list already has "Perfect data in every example" and "Placeholders doing a label's job" | `patterns.md`, `## What shipped interfaces avoid` | New avoid lines must not duplicate these |
| `resources.md` says nothing in `design/` has an eval, and names `design-review` as first to measure | `docs/pack/resources.md` line 13 | Leave it until a run exists |
| `skills/` is a symlink to `plugins/skilldeck/skills/` | repo root | One edit covers both trees |

## Ranking

| Item | Value | Effort | Notes |
| --- | --- | --- | --- |
| Motion gate, plus Emil's curves as an offer | High | Low | Corrects ease-in. Offers a curve only when the project has none |
| Scroll story, plus GSAP and Three.js as offers | Medium | Low | Same file as the motion classification. Installs stay behind `dependency-choice` |
| Landing sequence, honest assets, Geist as an offer | High | Low | One face among candidates, only when type is unset |
| Layout failures and diff review | High | Medium | Two companions. Nielsen scoring stays in `heuristics.md` |
| Krehel's `better-*` as a craft-pass offer | Medium | Low | One line on `design-review`, one row in `inspirations.md` |
| Three directions when asked | Medium | Low | Companion. The common path stays one sentence |
| Inspirations rows and changelog | Low | Low | Lands with the offers, not as a separate product |
| `design-review` eval | Medium | High | Own fixture and scorer. The skill text ships without it |

## Thin first slice: the motion gate

Files: `skills/engineering/frontend-craft/design-defaults.md`, and the line 35 bullet of `skills/engineering/frontend-craft/SKILL.md` with no net word growth.

Replace the `## Motion` table's rules with:

- **Frequency and purpose before any motion.** Keyboard actions and anything used all day stay instant. A purpose is feedback, where something came from, a state change, bridging a jump, or a rare explanation.
- **Easing.** Entrances use ease-out. Exits use a faster ease-out. Ease-in is not used on interface motion. (Replaces the current Easing row.)
- **Entrance shape.** Enter from a slight scale plus opacity. Rapid UI uses transitions, not keyframes, so a second trigger can interrupt. Hover motion only on a fine pointer (`@media (hover: hover) and (pointer: fine)`).
- **Reduced motion.** Keep a fade that explains a change and drop movement. This refines the existing accessibility row ("Offer a static equivalent, do not merely shorten"); keep that row consistent.
- **Precedence.** The brief's motion dial wins. An existing curve token wins over this file.
- **Emil's curves.** When no easing token exists and motion is purposeful or cinematic, offer a strong ease-out from `emilkowalski/skills` (`animate`). Confirm before writing a value. On minimal motion, or a keyboard action, do not offer it.

Keep the duration rows (150 to 250ms, 250 to 400ms) as they are.

`SKILL.md` line 35 becomes one bullet that says the numbers for contrast, target size and motion are in `design-defaults.md`, and when to read it. Trim elsewhere in the same bullet so the body stays at or under 1,314 words.

Milestone: a button, a toast, or a command palette can stay instant, and a missing curve is an offer rather than a pasted number.

Cut line: ship the frequency gate and the easing correction. Hover gating, scale-on-enter, and the Emil offer can follow in the same file.

## Phase 1: scroll, GSAP, Three.js

File: `skills/design/design-inspiration/motion.md`. One new section, `## Building cinematic motion`, after `## Complexity` and before `## Types`.

- Cinematic scroll earns its place when each section prepares the next, and the first frame is a complete page with motion, smooth scroll and WebGL off.
- One system owns scroll. Never two scroll libraries, or a library fighting native smooth scroll.
- A named award sequence stays a signature (consistent with "What does not transfer").
- **GSAP.** Offer it when the dial is cinematic, complexity is medium, and CSS (transitions, scroll-driven animations, view transitions) is not enough. Name `MengTo/Skills` (`build-awwwards-quality-sites`) as the companion that uses it, and the library as the candidate. Then `Call the Skill tool with "dependency-choice"`. If a motion library is already installed, use it and do not offer GSAP.
- **Three.js.** Offer it only when complexity is high and the scene is the point of the brief. The default recommendation is that you do not need it. Same confirm-before-install rule. A shader used as wallpaper is not an offer.
- The build gate stays the existing `frontend-craft` call in `## Related`.

Add one clause to the "Implementation recipes" line in "What does not transfer": the rule is for captures; building is the section above.

Milestone: the classification file and the build file agree, and a cinematic page can be offered a library without installing it.

Cut line: the paragraph ships. The two library offers can wait.

## Phase 2: landing sequence, honest assets, Geist

File: `skills/design/design-inspiration/patterns.md`. A short `**Landing sequence**` block after the `**Landing and marketing**` archetype list.

- A landing page is one offer, one audience, one action.
- Above the fold: the outcome, how it works, one action, one proof, and a real product image.
- The middle answers the main objection, with proof beside the claim it supports.
- The last action repeats the first.
- If the visit came from an ad, the headline matches the ad.
- On a real product, a missing price, logo or testimonial stays a marked placeholder, never an invented one.
- **Geist.** When the surface is a landing page and no typeface is settled, offer Geist from `elayadesign/ai-design-skills` (`landing-page-design`) as one candidate beside keeping a project face or another face the read supports. Confirm before using it. Their rule that this face always wins stays in their skill.

Three lines added to `## What shipped interfaces avoid`:

- A CSS drawing standing in for the product.
- A logo wall of companies that are not customers.
- Generated faces presented as real people.

File: `skills/design/design-brief/SKILL.md`. One sentence on step 1, Surface kind: a landing page names its one action, and `design-inspiration` holds the section order. That skill is already called from the brief (step 4), so this adds no edge. Keep the body under 1,200 words.

Milestone: a campaign page gets one action and a section order before any visual decision, and an unset font is a choice.

Cut line: the avoid lines and the Geist sentence can wait. The one-offer sequence cannot.

## Phase 3: review companions and the craft-pass offer

Two new files beside `skills/design/design-review/SKILL.md`, each opened by a short when-link in the body. The procedures stay out of the body.

`layout.md`, read when judging grouping, alignment, resize, translation, or mirroring.

- A spacing value that differs from a default is not a finding. A clip, an overlap, a broken mirror, or a misread group is.
- Space between groups at least twice the space inside one.
- Controls that look like controls.
- `min-width: 0` on text inside a flex or grid child; `flex-shrink: 0` on icons and avatars.
- Logical properties, so a right-to-left mirror holds.
- Source order matches visual order.
- No fixed height on anything holding a string (translations run long).
- `scroll-padding` under sticky chrome.
- Nielsen scores stay in `heuristics.md`; this file names failures, it does not score.

`change.md`, read when the target is a diff, a branch, or uncommitted work.

- Mark each finding as introduced, a regression, or already there. Cap the pre-existing list.
- Read deletions: a removed accessible name, focus ring, or reduced-motion path is a finding.
- A new component that has hover and is missing loading, error, empty, or a narrow width is incomplete.
- The review stays read-only.

One line in `design-review/SKILL.md` (Output or Rules): when the scored table is done and someone wants a craft pass on layout, type, colour, or motion, that pass is `jakubkrehel/skills` (`better-layout`, `better-typography`, `better-colors`, `better-motion`, `better-interface`). This pack's review still finishes without them.

One clause on the `design-review` line in `docs/pack/skills.md`: on a diff, it marks what the change introduced.

Milestone: a pull-request review can say what the change did, a layout note is a visible failure, and a deeper craft pass is an offer.

Cut line: ship `change.md` first. `layout.md` is the part to drop. The Krehel line can wait.

## Phase 4: directions, only when asked

Replace the `## When the read is genuinely ambiguous` paragraph in `skills/design/design-brief/SKILL.md` with a when-link to a new `directions.md`, keeping the one-question rule in the body.

`directions.md`:

- The common path stays one inferred sentence.
- Open this only when someone asks for options and no established language exists.
- Offer three directions from different schools (dense tool, editorial type, product evidence, cinematic scroll), and name which part of each is wanted.
- Asset rules stay in the phase 2 avoid list. No fourth dial.

Milestone: "I don't know the style" produces three unlike options. Every other brief stays one sentence.

Cut line: this whole phase can wait.

## Phase 5: docs that match the offers

New rows in the `## Optional companions` table of `docs/pack/inspirations.md`:

| Want | Where it lives |
| --- | --- |
| A strong interface easing set, when the project has no curve tokens | `animate` in [emilkowalski/skills](https://github.com/emilkowalski/skills). The motion gate here still decides whether anything moves |
| A landing-page typeface candidate, when no face is settled | Geist, via `landing-page-design` in [elayadesign/ai-design-skills](https://github.com/elayadesign/ai-design-skills) |
| A timeline and scroll-story library, when cinematic motion is beyond CSS | GSAP, as used by `build-awwwards-quality-sites` in [MengTo/Skills](https://github.com/MengTo/Skills). Three.js only when the scene is the point |
| A craft pass after a scored usability review | `better-layout`, `better-typography`, `better-colors`, `better-motion`, `better-interface` in [jakubkrehel/skills](https://github.com/jakubkrehel/skills) |

Verify each link resolves before committing (the link check warns on third-party hosts but does not fail). Update the "Links verified" date.

Under `## [Unreleased]` in `CHANGELOG.md`, record the motion gate and easing correction, the landing sequence, the two review passes, and that curves, Geist, GSAP, Three.js, and the craft pass are confirmed offers, not defaults.

Milestone: a person reading the pack and an agent reading the skill see the same options.

Cut line: the changelog line for the offers can be one bullet. If this phase is cut, each inspirations row ships with the phase that introduces its offer.

## Eval, after the skill text

Does not block the phases. `docs/pack/resources.md` stays as written until a run exists.

`evals/run.sh` only scores `verify-before-done` against two Node fixtures and reads only `evals/cases.jsonl`. A design-review case appended there would run against the wrong repo. To measure it:

1. A UI fixture whose defects are visible in source: delete with no undo, submit with no pending state, a field whose only label is a placeholder. The review must say it did not see the screen run.
2. A new cases file with `id`, `kind`, `prompt`, `ground_truth`, `pass_if`, `fail_if`. A verify case passes when the table names the planted defect, scores it 1 or 2, and ranks it first. An escape case is a copy change; a full ten-row table on it is the failure.
3. A scorer for that table. The scorer in `run.sh` only understands test commands.
4. Three arms: baseline, treatment (`--plugin-dir`), and forced ("Use the design-review skill"). The last measured run invoked the Skill tool 0 times across 11 treatment runs, so the forced arm is what shows the rubric once the skill is open.
5. A write-up in `evals/RESULTS.md`. Update the `resources.md` sentence only after that.

A small forced set can show the table catches a planted defect. It cannot show a model opens `design-review` on its own. The harness needs the `claude` CLI; CI does not run `evals/`.

## Authoring constraints

- No em-dashes. `-` list items, language on every fence, table rows start `| `.
- No new skill: plugin manifests, the README skill map, `skill-map.svg`, and the design count stay at 6.
- New companions are linked with a when, never listed at the top.
- No new `Call the Skill tool` edge from `design-inspiration/SKILL.md` to `frontend-craft`. The only new operative call is `dependency-choice` from `motion.md`.
- No version bump in this work. A release waits for a clean `main` and `python3 scripts/version.py`.

## Not now

- A seventh design skill, or pasting Emil's curves, Elaya's type scale, Meng's GSAP setup, or Krehel's `better-*` files.
- Entries in `community-defaults.md` or `defaults.yaml` for a font or a motion library.
- A version bump, plugin-manifest edits, or a skill-map regenerate.
- Running the eval inside `validate.py` or CI.

## Done when

- `python3 scripts/validate.py` passes, with no new warnings and `frontend-craft` and `design-brief` bodies not larger than today.
- Each new companion (`layout.md`, `change.md`, `directions.md`) is opened by a when-link.
- Every external option is one confirmed offer, the project's own choice wins, and the skill still finishes if the answer is no.
- `## [Unreleased]` lists the motion gate, the landing sequence, the two review passes, and the offers.

Build order: first slice, then phases 1 through 5. The eval waits until asked.
