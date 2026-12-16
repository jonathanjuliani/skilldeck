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

## References as checkable practices

Naming a repository in an offer only helps when that skill is installed. To get value from the references whether they are installed or not, read each one, write down in our own words what it teaches, mark how general that teaching is, and turn it into something a skill can check. This is the alternative to both bans in "Not now": no seventh skill, no pasted files, and no font or library in the greenfield defaults. Instead, a ledger of practices and a table of candidates, each keyed to the read.

### The practices ledger

A new companion, `skills/design/design-inspiration/practices.md`. It belongs in `design-inspiration` because that skill already owns "which patterns are conventions rather than one product's signature", and `frontend-craft`, `design-brief` and `design-tokens` already call it. `design-review` gets one new call to it (no cycle: nothing `design-inspiration` reaches leads back to `design-review`).

Each entry is one practice, written in our words, never quoted:

```markdown
### motion-ease-out
- **Rule:** Entrances and exits decelerate (ease-out). Ease-in is not used on interface motion.
- **Strength:** convention
- **Scope:** motion purposeful or cinematic
- **Check:** no ease-in on an interface transition
- **Yields to:** an existing easing token
- **Sources:** emil, krehel, elaya
```

The fields that matter:

- **Strength** is what makes general and specific cases different, and it decides how the rule is used:

| Strength | Meaning | How a skill applies it |
| --- | --- | --- |
| `standard` | WCAG, platform HIG, or a browser spec | Enforced at every dial. Review scores a miss. (Most of these already live in `design-defaults.md`; the ledger only points at them) |
| `convention` | Two independent sources agree, or one source whose check shows a visible failure (a clip, an overlap, a broken mirror, a hidden control) | Default. Follow it unless the project or read says otherwise, and say so when departing |
| `opinion` | One source's taste or signature | Offered, never applied. The skill names it and waits for a yes |

- **Scope** uses the brief's own vocabulary: surface kind, the three dials (variance, motion, density), motion complexity, and domain tags from `taxonomy.md`. `any` means general. A narrow scope is how a landing-only practice stays off a dense operations table.
- **Check** is the observable test, in code or on screen. A practice with no check is an opinion, whatever its sources say.
- **Yields to** names what outranks it. The project always does.
- **Sources** names short ids declared in the index's Sources table (repo, skill, what was read, the date), plus `wcag` with the criterion for a `standard`. Two sources can back one practice; that is what promotes `opinion` to `convention`. A conflict between sources is recorded under the practice ("Sources disagree: ..."), not resolved silently.

Starting sources, read and distilled in phase 0: `emilkowalski/skills` (motion and interaction), `elayadesign/ai-design-skills` (landing pages and type), `MengTo/Skills` (cinematic build), `jakubkrehel/skills` (`better-*`: layout, type, colour, motion, interface). The prior-art rows already in `inspirations.md` (`educlopez/ui-craft`, `Leonxlnx/taste-skill`, `nextlevelbuilder/ui-ux-pro-max-skill`, `julianoczkowski/designer-skills`) are the second readers that can promote a practice to `convention`.

Size: the first draft passed 300 lines, so it is split from the start: `practices.md` is the index (strengths, fields, sources, disagreements, what was left out) and `practices-motion.md`, `-type.md`, `-layout.md`, `-colour.md`, `-landing.md`, `-interface.md` hold the entries.

### Who reads it, and when

The ledger is read with the read in hand, filtered by scope, never in full.

| Skill | Moment | What it does with the ledger |
| --- | --- | --- |
| `design-brief` | After the one-sentence read | One sentence calls `design-inspiration` for the matching practices, so the proposal says which conventions it follows and which opinions it offers. Its existing call sits in the references step, so it would not fire without a reference |
| `design-inspiration` | When called with a read | One when-link in `SKILL.md`: "with a read and no reference, filter `practices.md` by scope". Trim the same number of words elsewhere, since the body is over budget |
| `frontend-craft` | Before handing over UI | The rewritten design-defaults bullet (first slice) also says the matching `convention` rows are part of done. No net body growth |
| `design-review` | After the heuristic table | A short "Practices" pass: each matching row is pass, miss, or not assessable, citing its id. Misses of a `convention` row join the ranked table. `opinion` rows appear only as offers, never as findings |

### The candidates table, instead of community defaults

`community-defaults.md` answers "what does a greenfield project use" without asking what the interface is. A font or a motion library needs the read, so those choices go in a new `## Candidates by read` section of `frontend-craft/design-defaults.md`, which is already "the design counterpart to the community defaults" and is outranked by the project the same way.

| Decision | Read that opens it | Candidate | Why it fits that read | What wins instead |
| --- | --- | --- | --- | --- |
| Typeface | Landing or marketing page, no face settled | Geist, or another face the read supports | Neutral, legible at display and body sizes | A project face, a brand voice, editorial reads |
| Easing set | Purposeful or cinematic motion, no curve token | A strong ease-out set, as in `emilkowalski/skills` | Interface motion feels faster when it decelerates | An existing easing token |
| Timeline or scroll library | Cinematic, medium complexity, CSS is not enough | GSAP | One library owning a timeline and scroll | An installed motion library; CSS scroll-driven animation where it is enough |
| 3D | Cinematic, high complexity, the scene is the point | Three.js | A real scene graph | Anything else; the default is that you do not need it |

Rules for the table:

- **Every row is an offer.** State the candidate and the reason, then wait. Never written silently.
- **Installs go through `dependency-choice`**, which checks current adoption, so the table never pins a version or claims adoption itself.
- **Snapshot date on the section**, like `community-defaults.md`, and re-checked when the choice matters.
- **No row without a read.** If the "Read that opens it" column would say "any", the choice belongs in `resolve-conventions`, not here.

### Keeping it honest

- **A validator check for ledger entries.** `scripts/validate.py` checks every `### ` entry in a `practices-*.md` file: kebab-case unique id; `Rule`, `Strength`, `Scope`, `Check`, `Sources` present and in order (`Yields to` optional); strength is one of the three; every source id is declared in the index; a `standard` cites `wcag`; an `opinion` does not; and every axis file is linked from the index. This is the only validator change, and it needs no new dependency.
- **Licence noted per source** in the inspirations row. Distilling ideas in our own words is fine; an unlicensed source (as `feature-sliced/skills` already notes) is still noted.
- **Refresh by date.** Each source carries a "read" date. A refresh re-reads it, changes the rows that moved, and records the date. No crawler: this is a manual pass, confirmed with the user, like curating the capture store.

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
| Practices ledger, read the four sources | High | Medium | Turns the references into checks that work whether or not they are installed. Phase 0 |
| Candidates table in `design-defaults.md` | High | Low | Replaces the community-defaults idea with offers keyed to the read |
| Ledger format check in `validate.py` | Medium | Low | Keeps every row checkable and sourced |
| Motion gate, plus Emil's curves as an offer | High | Low | Corrects ease-in. Offers a curve only when the project has none |
| Scroll story, plus GSAP and Three.js as offers | Medium | Low | Same file as the motion classification. Installs stay behind `dependency-choice` |
| Landing sequence, honest assets, Geist as an offer | High | Low | One face among candidates, only when type is unset |
| Layout failures and diff review | High | Medium | Two companions. Nielsen scoring stays in `heuristics.md` |
| Krehel's `better-*` as a craft-pass offer | Medium | Low | One line on `design-review`, one row in `inspirations.md` |
| Three directions when asked | Medium | Low | Companion. The common path stays one sentence |
| Inspirations rows and changelog | Low | Low | Lands with the offers, not as a separate product |
| `design-review` eval | Medium | High | Own fixture and scorer. The skill text ships without it |

## Phase 0: read the sources and start the ledger

This comes first because every later phase writes or cites ledger rows. The rule examples in this plan are drafts from the transcript; nothing from the four repositories has been read yet.

1. Read each source skill in full: `animate` in `emilkowalski/skills`, `landing-page-design` in `elayadesign/ai-design-skills`, `build-awwwards-quality-sites` in `MengTo/Skills`, and the five `better-*` skills in `jakubkrehel/skills`. Note each licence.
2. For each, list the practices it teaches. Rewrite each in our words with a check. Drop anything that is a signature, a pasted value (curves, a type scale, a timeline setup), or a vendor recipe.
3. Cross-read against the prior-art sources already in `inspirations.md` and the capture store. A practice with two readers, or one reader plus shipped evidence, is `convention`; otherwise `opinion`. Anything WCAG or HIG already says is `standard` and points at `design-defaults.md` instead of repeating it.
4. Write `skills/design/design-inspiration/practices.md`: a short header (what the ledger is, the three strengths, how to filter by scope, the snapshot date), then the entries grouped by axis.
5. Add the ledger check to `scripts/validate.py`.
6. Show the user the draft ledger, grouped by strength, before wiring any skill to it. The opinions are where taste enters, so they get a yes or a cut row by row.

Status, 2026-12-15: steps 1 to 5 done. The `SKILL.md` files of all four sources were read (plus `RECIPES.md` for `emil`; `krehel`'s reference files were not). The draft has 108 entries: 12 `standard`, 67 `convention`, 29 `opinion`. It is not linked from any `SKILL.md` yet, which the validator allows. Step 6 is done: on review, 5 opinions were promoted to convention (two already had two sources; three show a visible failure) and 4 were cut, leaving 104 entries (12 standard, 72 convention, 20 opinion). The ledger is wired into `design-brief`, `design-inspiration`, `frontend-craft` and `design-review`, with every body at or under its previous word count.

What reading changed in this plan:

- **The convention bar.** Two sources agreeing was too strict for layout and CSS mechanics, which `krehel` alone covers and which fail visibly when missed. A single source now makes a `convention` when its check shows a visible failure.
- **Sources disagree in four places** (spring bounce, choosing a typeface, built-in easing keywords, reduced motion on scroll stories). They are recorded in the index, not resolved.
- **More was left out than planned.** It goes beyond the curves and scales: `elaya`'s font allow and ban lists, no italics, no hyphens, the mandatory tagline section, and its dark palette are house style. `meng`'s GSAP default and named scroll libraries are vendor choices. `krehel`'s motion library API detail is library-specific. All of these are listed under "Left out on purpose".
- **`elaya` credits `taste-skill`**, so the two do not count as independent readers.

Milestone: four references become a few dozen sourced, scoped, checkable rows, with none of their text copied.

Cut line: the ledger can ship with the motion and landing axes only. The validator check ships with the first row.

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

Each sourced rule above keeps one short line in `design-defaults.md` and names its ledger id; the source, scope and check live once, in the ledger. Add the `## Candidates by read` section in the same edit, with the easing row first.

`SKILL.md` line 35 becomes one bullet that says the numbers for contrast, target size and motion are in `design-defaults.md`, and when to read it. Trim elsewhere in the same bullet so the body stays at or under 1,314 words.

Milestone: a button, a toast, or a command palette can stay instant, and a missing curve is an offer rather than a pasted number.

Cut line: ship the frequency gate and the easing correction. Hover gating, scale-on-enter, and the Emil offer can follow in the same file.

Status, 2026-12-15: done, nothing cut. The Motion section is a gate of seven rules, each citing its ledger id, above the duration table. The Easing row says ease-out for entering and leaving. The accessibility row now keeps a short fade under reduced motion and gives a scroll story its final state. `## Candidates by read` holds all four rows (easing set, typeface, timeline library, 3D), so phase 1 can point `motion.md` at it rather than restating the GSAP and Three.js offers. The `SKILL.md` bullet already named motion, from the wiring change.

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

Status, 2026-12-15: done, nothing cut. `## Building cinematic motion` sits between Complexity and Types. Each rule cites its ledger id. The GSAP and Three.js offers point at `frontend-craft`'s Candidates by read instead of being restated, and installs go through `dependency-choice`. "What does not transfer" now says its library rule is about captures, and Related names the candidates. MengTo/Skills is named in the candidates table, so `motion.md` does not repeat it.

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

Status, 2026-12-15: done, nothing cut. The `**Landing sequence**` block cites ledger ids. Objection handling, ad matching and risk reversal are opinions in the ledger, so the sequence offers them instead of requiring them. The Geist sentence points at `frontend-craft`'s Candidates by read rather than restating the offer. `design-brief` gained one sentence and stays at 1,196 words: the domain-tag sentence lost its description of the store, which `design-inspiration` owns. The avoid-list line on CSS drawings describes what shipped pages avoid; the matching ledger entry stays an opinion.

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

A Practices pass in `design-review/SKILL.md`, after the heuristic table: Call the Skill tool with "design-inspiration" for the ledger rows that match the read, then mark each pass, miss, or not assessable, citing its id. Misses of a `convention` row join the ranked table; `opinion` rows are offers only. Keep the body under 1,200 words.

One clause on the `design-review` line in `docs/pack/skills.md`: on a diff, it marks what the change introduced, and it checks the practices that match the read.

Milestone: a pull-request review can say what the change did, a layout note is a visible failure, and a deeper craft pass is an offer.

Cut line: ship `change.md` first. `layout.md` is the part to drop. The Krehel line can wait.

Status, 2026-12-15: done, nothing cut. `review-change-scope` was promoted to convention, because `change.md` applies it and its check is a visible failure: a change held back by a defect it did not introduce. `layout.md` points to the ledger's layout entries rather than repeating them, and holds only how to judge layout and how to stress the screen. The Krehel line sits under Output. The `design-review` body is 1,032 words. The `inspirations.md` row for `jakubkrehel/skills` is phase 5.

## Phase 4: directions, only when asked

Replace the `## When the read is genuinely ambiguous` paragraph in `skills/design/design-brief/SKILL.md` with a when-link to a new `directions.md`, keeping the one-question rule in the body.

`directions.md`:

- The common path stays one inferred sentence.
- Open this only when someone asks for options and no established language exists.
- Offer three directions from different schools (dense tool, editorial type, product evidence, cinematic scroll), and name which part of each is wanted.
- Asset rules stay in the phase 2 avoid list. No fourth dial.

Milestone: "I don't know the style" produces three unlike options. Every other brief stays one sentence.

Cut line: this whole phase can wait.

Status, 2026-12-15: done, nothing cut. The ambiguous-read paragraph keeps the one-question rule and links to `directions.md` with a when. The body is 1,195 words. `directions.md` says not to offer a school that cannot serve the audience just to make three, and gives each direction three lines: its read sentence, what it takes from which reference, and what it costs. It ends with one question. Comparing built versions side by side stays `frontend-craft`'s job.

## Phase 5: docs that match the offers

New rows in the `## Optional companions` table of `docs/pack/inspirations.md`:

| Want | Where it lives |
| --- | --- |
| A strong interface easing set, when the project has no curve tokens | `animate` in [emilkowalski/skills](https://github.com/emilkowalski/skills). The motion gate here still decides whether anything moves |
| A landing-page typeface candidate, when no face is settled | Geist, via `landing-page-design` in [elayadesign/ai-design-skills](https://github.com/elayadesign/ai-design-skills) |
| A timeline and scroll-story library, when cinematic motion is beyond CSS | GSAP, as used by `build-awwwards-quality-sites` in [MengTo/Skills](https://github.com/MengTo/Skills). Three.js only when the scene is the point |
| A craft pass after a scored usability review | `better-layout`, `better-typography`, `better-colors`, `better-motion`, `better-interface` in [jakubkrehel/skills](https://github.com/jakubkrehel/skills) |

Each row also says that the ideas are distilled into `design-inspiration/practices.md`, so the pack applies them without the source installed, and names the licence. Add a sentence under the table: the ledger is our reading of these sources on a date, not their text.

Verify each link resolves before committing (the link check warns on third-party hosts but does not fail). Update the "Links verified" date.

Under `## [Unreleased]` in `CHANGELOG.md`, record the motion gate and easing correction, the landing sequence, the two review passes, and that curves, Geist, GSAP, Three.js, and the craft pass are confirmed offers, not defaults.

Milestone: a person reading the pack and an agent reading the skill see the same options.

Status, 2026-12-15: done. The four rows sit in Optional companions, and each says which skill offers it and that nothing is installed without a yes. A paragraph under the table says the ideas are distilled into the ledger and the values stay upstream. In-sandbox `curl` got a 403 from the proxy, so the new links count as checked on the strength of the phase 0 fetches, which loaded all four repo pages with HTTP 200 that day. The older "Links verified 2026-09" date was not touched, because those links were not re-checked. The changelog already had a bullet per offer from the earlier phases.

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
- No new `Call the Skill tool` edge from `design-inspiration/SKILL.md` to `frontend-craft`. The new operative calls are `dependency-choice` from `motion.md` and `design-inspiration` from `design-review/SKILL.md`; neither closes a cycle.
- No version bump in this work. A release waits for a clean `main` and `python3 scripts/version.py`.

## Not now

- A seventh design skill. The ledger in `design-inspiration` and the passes in `design-review` do that job inside the skills that already own those decisions.
- Pasting Emil's curves, Elaya's type scale, Meng's GSAP setup, or Krehel's `better-*` files. Their ideas enter as ledger rows in our words; their values stay in their repos.
- Entries in `community-defaults.md` or `defaults.yaml` for a font or a motion library. Those choices go in `## Candidates by read`, where a read opens each row.
- A version bump, plugin-manifest edits, or a skill-map regenerate.
- Running the eval inside `validate.py` or CI.

## Done when

- `python3 scripts/validate.py` passes, with no new warnings and `frontend-craft` and `design-brief` bodies not larger than today.
- Each new companion (`practices.md`, `layout.md`, `change.md`, `directions.md`) is opened by a when-link.
- Every ledger row has a strength, a scope, a check and a dated source, and the validator enforces it. `design-review` cites ledger ids; `frontend-craft` treats matching `convention` rows as part of done.
- Every external option is one confirmed offer, the project's own choice wins, and the skill still finishes if the answer is no.
- `## [Unreleased]` lists the motion gate, the landing sequence, the two review passes, and the offers.

Build order: phase 0 (with a stop to review the draft ledger), then the first slice, then phases 1 through 5. The eval waits until asked.
