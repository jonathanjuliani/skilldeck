# Practices

A ledger of interface practices, distilled from external design skills and written in this pack's words. Each entry is a rule, how firmly it applies, where it applies, and how to check it. Nothing here is quoted, and no source's values, curves, scales, or setup are copied: those stay in their repositories.

Snapshot date: 2026-12-15. This is a reading of the sources on that date, not their text. When a source changes, re-read it, update the rows that moved, and change the date.

## How to use it

Four skills reach this ledger through `design-inspiration`: `design-brief` after the one-sentence read, so the proposal says which conventions it follows and which opinions it offers; `frontend-craft` before handing over UI, where a missed standard or convention is not done; `design-review` after the heuristic table, where a missed standard or convention is a scored finding; and `design-inspiration` itself when it reads a reference.


Filter by the read, never read the whole ledger. Take the one-sentence read from design-brief (surface kind, audience, dials, domain), open only the axis files the task touches, and keep the entries whose scope matches. `any` matches everything.

Then apply each matching entry by its strength:

| Strength | What it means | How a skill applies it |
| --- | --- | --- |
| `standard` | WCAG, a platform guideline, or a browser behaviour that is not a matter of taste | Always applies, at every dial. A miss is a finding |
| `convention` | Two independent sources agree, or one source whose check shows a visible failure (a clip, an overlap, a broken mirror, a hidden control) | The default. Follow it unless the project or the read says otherwise, and say so when departing. A miss is a finding |
| `opinion` | One source's judgement, with no failure to point at | Offered, never applied silently. Name it, say why it might fit this read, and wait for a yes. Never a review finding |

The project always outranks the ledger. An existing token, curve, face, scale, or library is used, and an entry that conflicts with it yields. Where `frontend-craft`'s design defaults give a number for the same thing, that number is the one to use.

## Entry fields

Every entry carries these fields, in this order, and the validator checks them:

- **Rule:** the practice, in this pack's words.
- **Strength:** `standard`, `convention`, or `opinion`.
- **Scope:** `any`, or the read it applies to, in design-brief's vocabulary: surface kind, the motion, density and variance dials, motion complexity, and domain tags from [taxonomy.md](taxonomy.md).
- **Check:** what shows the rule was followed or missed, in code or on screen. An entry with no observable check does not belong here.
- **Yields to:** what outranks it. Optional; the project always does.
- **Sources:** the source ids below. Two ids from different authors are what make a `convention`.

## Sources

The four skill sources are MIT licensed. Read 2026-12-15, `SKILL.md` files plus the reference files noted.

| Id | Repository and skill | Read | Good for |
| --- | --- | --- | --- |
| `emil` | [emilkowalski/skills](https://github.com/emilkowalski/skills), `animate` | `SKILL.md`, `RECIPES.md` | Whether to animate, easing, interruption, component motion recipes |
| `elaya` | [elayadesign/ai-design-skills](https://github.com/elayadesign/ai-design-skills), `landing-page-design` | `SKILL.md` | Landing page strategy, section order, conversion copy. Its visual system is one house style and credits taste-skill, so it is not independent of that source |
| `meng` | [MengTo/Skills](https://github.com/MengTo/Skills), `build-awwwards-quality-sites` | `SKILL.md` | Cinematic marketing builds: asset honesty, scroll engines, WebGL discipline |
| `wcag` | [WCAG 2.2](https://www.w3.org/TR/WCAG22/), cited by success criterion in the entry | The criteria named | What is not a matter of taste. Only `standard` entries cite it |
| `krehel` | [jakubkrehel/skills](https://github.com/jakubkrehel/skills), `better-layout`, `better-typography`, `better-colors`, `better-motion`, `better-interface` | The five `SKILL.md` files only; their reference files are not yet read | Failure-based review of layout, type, colour and motion, with a ranked verdict |

Second readers that could promote an `opinion` to `convention`, not yet read for this ledger: `educlopez/ui-craft`, `Leonxlnx/taste-skill`, `nextlevelbuilder/ui-ux-pro-max-skill`, and the `better-ui` and `better-accessibility` skills in `jakubkrehel/skills`.

## Axes

- [practices-motion.md](practices-motion.md), when anything moves.
- [practices-type.md](practices-type.md), when text is set or a face is chosen.
- [practices-layout.md](practices-layout.md), when judging grouping, spacing, resize, translation, or mirroring.
- [practices-colour.md](practices-colour.md), when colour, tokens, or a theme are involved.
- [practices-landing.md](practices-landing.md), when the surface kind is a marketing page.
- [practices-interface.md](practices-interface.md), for states, feedback, and how a review reports.

## Where sources disagree

Recorded, not resolved. The project, then the read, decides.

- **Spring bounce.** `emil` allows a small bounce for drag-to-dismiss and playful moments. `krehel` sets bounce to zero everywhere. Default to none, and offer bounce only where the read is playful.
- **Choosing a typeface.** `elaya` carries a fixed list of approved and banned faces. `krehel` never proposes a new face unless the task asks for a type change. This ledger follows `krehel`, and a face is only ever a candidate in `frontend-craft`'s design defaults when no face is settled.
- **Built-in easing keywords.** `emil` and `elaya` reject the browser's built-in curves for deliberate motion. `krehel` keeps whatever curves the project has. Both agree the project's tokens win; a custom curve is an offer only when none exist.
- **Reduced motion on scroll stories.** `emil` and `krehel` keep an opacity fade under reduced motion. `meng` shows final states at once for smooth scroll and scrubbed timelines. These do not conflict: fade a state change, but skip a scroll choreography entirely.

## Left out on purpose

Read, and deliberately not distilled, because each is a value, a recipe, a vendor choice, or one product's house style:

- Exact curves, durations, scale values, stagger intervals, spring settings, and the per-component recipes (`emil`, `krehel`).
- A fixed type scale, named text styles, spacing tokens, radius values, a dark background palette, hero gradient text, a floating navigation style, and a mandatory tagline-reveal section (`elaya`).
- Font allow and ban lists, no italics, and no hyphens in copy (`elaya`). Taste, not failures.
- GSAP as the primary system, the choice between named smooth-scroll libraries, a specific icon set, an image service, and a word-by-word heading reveal (`meng`).
- Cut on review, 2026-12-15: will-change tuning (a `perf-audit` concern), shared alignment edges (no observable check), matching the colour notation (the project already wins), and search indexing of campaign pages (not a design decision).
- Motion library API detail: shared layout ids, presence modes, lazy feature bundles (`krehel`). Library-specific, so it belongs with whichever library the project resolved.
