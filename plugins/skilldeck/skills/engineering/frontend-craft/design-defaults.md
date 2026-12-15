# Design defaults

Starting values for the decisions an interface needs before anyone has decided them. This is the design counterpart to the community defaults in `resolve-conventions`, and it works the same way: the project outranks it everywhere. Where a design system, a token set, or an existing screen answers one of these, that answer wins and this file is not consulted.

Snapshot date: 2026-09. The accessibility numbers are from WCAG 2.1 AA and the platform human interface guidelines, so they do not drift. Everything else is convention and should be re-checked when it matters.

## The numbers that are not preferences

These come from the standards, not from taste. They hold at every dial setting.

| Property | Requirement | Note |
| --- | --- | --- |
| Text contrast | 4.5:1 | Against its actual background, including over images and gradients |
| Large text contrast | 3:1 | From 24px, or 19px bold |
| Non-text contrast | 3:1 | Control borders, focus rings, icons carrying meaning, chart series |
| Touch target | 44x44pt iOS, 48x48dp Android | Web pointer targets 24x24px minimum, 44px where the surface is used on touch |
| Focus indicator | Visible, 3:1 against adjacent colour | Never remove an outline without replacing it |
| Text resize | Legible and usable at 200% | Avoid fixed heights on anything holding text |
| Motion | Honour `prefers-reduced-motion` | Drop movement rather than merely shortening it. A short fade that explains a change may stay; a scroll story shows its final state |

## Scales

Pick a scale and hold it. Arbitrary values scattered through a codebase are the main reason an interface stops looking designed.

| Convention | Default | Rationale |
| --- | --- | --- |
| Spacing | A 4px base, used in multiples | Enough resolution without inviting arbitrary numbers |
| Type scale | A ratio around 1.2 for UI, up to 1.333 for marketing | Tighter scales suit dense interfaces, wider ones suit pages with few elements |
| Body text | 16px minimum on web, never below 14px | Smaller is a legibility problem before it is a style |
| Line length | 45 to 75 characters | Applies to prose, not to labels or table cells |
| Line height | 1.5 for body, tighter for display | Generosity here does more for readability than font choice |
| Radius | One or two values across the whole interface | Mixed radii read as inconsistency, not variety |
| Breakpoints | Set them where the content breaks | Device-named breakpoints age badly |

## Motion

Decide whether something moves before deciding how. The brief's motion dial outranks this section, and an existing easing token or motion library outranks every value in it. Each rule names its entry in `design-inspiration`'s practices ledger, which holds the sources and the check.

- **Frequency first.** Keyboard actions, keystroke results, row hovers, and anything used all day change instantly. Occasional surfaces (a modal, a drawer, a toast) get standard motion, and expressive motion is for rare moments. (`motion-frequency-gate`)
- **Then a purpose.** Feedback, where something came from, a state change, bridging a jump, or a rare explanation. With no nameable purpose, do not animate, and the state still reads without motion. (`motion-needs-a-purpose`, `motion-not-the-only-signal`)
- **Ease out.** Entrances and exits decelerate. Ease-in is not used on interface motion, because it is slowest at the moment the person is watching. Movement across the screen may ease in and out; progress is linear. (`motion-ease-out`)
- **Enter from near.** A slight scale plus opacity, never from zero scale; anchored popups grow from their trigger, a centred modal from its centre. (`motion-enter-from-near`, `motion-origin-at-trigger`)
- **Interruptible.** Anything that can fire again mid-flight uses a transition, not keyframes, so a second trigger retargets instead of restarting. Name the properties; animate transform and opacity, not layout. (`motion-interruptible`, `motion-name-the-properties`, `motion-compositor-properties`)
- **Hover only where hover exists.** Hover motion sits behind a hover-capable, fine-pointer media query. Press feedback needs no gate. (`motion-hover-fine-pointer`)
- **Reduced motion ships with the animation.** Movement drops and a short fade stays where it explained a change. (`motion-reduced-keeps-meaning`)

| Property | Default | Note |
| --- | --- | --- |
| Interface transitions | 150 to 250ms | Below 100ms reads as instant, above 400ms reads as slow |
| Entrances and larger movement | 250 to 400ms | Longer only when the movement carries meaning, and larger surfaces take longer than small ones |
| Easing | Ease-out for entering and leaving | From the project's easing token. Where none exists, see Candidates by read |

## Candidates by read

Choices that depend on what the interface is, so they are not community defaults. A row opens only when its read applies and the project has not already decided. Every row is an offer: name the candidate and the reason, then wait for a yes. A no continues on the platform (CSS transitions, the project's own type). Anything installed goes through dependency-choice first: Call the Skill tool with "dependency-choice".

Snapshot date: 2026-12. Re-check a candidate when the choice matters.

| Decision | Read that opens it | Candidate | Why it fits that read | What wins instead |
| --- | --- | --- | --- | --- |
| Easing set | Motion purposeful or cinematic, and no easing token | A strong ease-out set, as in `animate` from emilkowalski/skills. Confirm before writing a value, and never invent a curve | Interface motion feels faster when it decelerates hard | An existing easing token. Minimal motion or a keyboard action, where nothing is offered |
| Typeface | Marketing page, and no face settled | Geist, as `landing-page-design` in elayadesign/ai-design-skills uses it, beside keeping a project face or another face the read supports | Neutral and legible at display and body sizes | A project face, a brand with a voice, editorial reads, internal tools |
| Timeline or scroll library | Motion cinematic, complexity medium, and CSS (transitions, scroll-driven animation, view transitions) is not enough | GSAP, as `build-awwwards-quality-sites` in MengTo/Skills uses it | One library owns the timeline and scroll | A motion library already installed. One system owns scroll |
| 3D | Motion cinematic, complexity high, and the scene is the point of the brief | Three.js | A real scene graph, with a static poster when it cannot run | Everything else. The default answer is that you do not need it |

## Colour

- **Semantic before literal.** Name a token for its job (`surface`, `border`, `danger`), not its value (`gray-200`). Literal names are what make a theme change a rewrite.
- **Both themes, from the start.** Define the palette by role so a dark theme is a token swap. Retrofitting is where contrast failures come from.
- **Neutral does most of the work.** A restrained interface is largely neutrals, with colour reserved for state, action, and emphasis. Colour applied everywhere stops carrying meaning.
- **State needs more than hue.** Pair every colour-carried signal with an icon, a label, or a shape, for colour vision deficiency and for greyscale.
