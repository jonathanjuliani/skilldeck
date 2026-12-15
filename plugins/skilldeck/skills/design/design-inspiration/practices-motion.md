# Practices: motion

Part of the [practices](practices.md) ledger. Read the entries whose scope matches the read. Durations stay in `frontend-craft`'s design defaults; nothing here gives a number.

## Whether to move at all

### motion-frequency-gate
- **Rule:** How often an action happens decides whether it animates. Keyboard actions and anything done many times a day change instantly; occasional surfaces get standard motion; rare moments are where expressive motion goes.
- **Strength:** convention
- **Scope:** any
- **Check:** no animation on a keyboard shortcut, a keystroke result, a row hover, or a command palette opening
- **Yields to:** the brief's motion dial
- **Sources:** emil, krehel

### motion-needs-a-purpose
- **Rule:** Every animation has a nameable job: feedback, showing where something came from, a state change, bridging a jump, or a rare explanation. If no job can be named, do not build it, and offer the static alternative instead.
- **Strength:** convention
- **Scope:** any
- **Check:** each animation in the change can be paired with one job; none exists only because it looks good
- **Sources:** emil, krehel

### motion-not-the-only-signal
- **Rule:** A state change carried by motion also leaves a static cue (colour, icon, or label), so it still reads when the animation does not run.
- **Strength:** convention
- **Scope:** any
- **Check:** with motion disabled, every state change is still visible
- **Sources:** krehel

### motion-menu-open-instant
- **Rule:** A menu opened many times a day (context menu, command menu) skips its opening animation and animates only on close.
- **Strength:** opinion
- **Scope:** product screen, internal tool, dashboard
- **Check:** frequent menus appear on the frame they are triggered
- **Sources:** krehel

## Easing and timing

### motion-ease-out
- **Rule:** Entrances and exits decelerate (ease-out). Ease-in is not used on interface motion, because it spends its slow part at the moment the person is watching. Movement across the screen may ease in and out; continuous progress is linear.
- **Strength:** convention
- **Scope:** motion purposeful or cinematic
- **Check:** no ease-in on an interface transition
- **Yields to:** an existing easing token
- **Sources:** emil, krehel, elaya

### motion-custom-curve
- **Rule:** Deliberate motion uses a defined ease-out curve rather than the browser's built-in keywords. Where the project has no curve token, offer one as a candidate and confirm before writing a value.
- **Strength:** convention
- **Scope:** motion purposeful or cinematic, and no easing token exists
- **Check:** easing comes from a token, not from a scattered literal or a bare keyword
- **Yields to:** an existing easing token
- **Sources:** emil, elaya

### motion-duration-by-size
- **Rule:** Duration grows with the size and travel of the element: small popups are quickest, large panels and drawers slowest. Interface motion stays short; only large surfaces and explanatory marketing motion run long.
- **Strength:** convention
- **Scope:** any
- **Check:** a tooltip is never slower than a modal; a long duration has a stated reason
- **Sources:** emil, krehel

### motion-exit-shorter
- **Rule:** An exit runs shorter and travels less than its entrance. Remove an element instantly where its leaving tells the person nothing.
- **Strength:** opinion
- **Scope:** any
- **Check:** exit duration below entrance duration
- **Sources:** krehel

### motion-feel-check-slowed
- **Rule:** Before calling motion done, replay it slowed down and step through it, then check it again at full speed.
- **Strength:** convention
- **Scope:** any surface where motion was added or changed
- **Check:** the hand-over says the slowed replay was done, or marks it not verified
- **Sources:** emil, krehel

## How it moves

### motion-compositor-properties
- **Rule:** Animate transform, opacity, filter, and clip-path. Do not animate layout properties (width, height, margin, padding, position offsets); measured height for a disclosure is the one tolerated exception.
- **Strength:** convention
- **Scope:** any
- **Check:** no transition or animation on a layout property other than a measured height
- **Sources:** emil, krehel, elaya

### motion-name-the-properties
- **Rule:** A transition names the exact properties it changes, never all of them.
- **Strength:** convention
- **Scope:** any
- **Check:** no transition on `all`
- **Sources:** emil, krehel

### motion-enter-from-near
- **Rule:** Things enter from a slightly reduced scale with opacity, never from nothing. Larger surfaces start closer to full size than small ones.
- **Strength:** convention
- **Scope:** any
- **Check:** no entrance from zero scale
- **Sources:** emil, krehel

### motion-origin-at-trigger
- **Rule:** A popover, dropdown, menu, or tooltip grows from the control that opened it. A centred modal keeps its centre.
- **Strength:** convention
- **Scope:** any
- **Check:** anchored popups set a transform origin toward the trigger
- **Sources:** emil, krehel

### motion-interruptible
- **Rule:** Anything that can be triggered again before it finishes (toasts, toggles, rapid UI) uses transitions or springs, which retarget from where they are. Keyframes, which restart, are for sequences that run once.
- **Strength:** convention
- **Scope:** any
- **Check:** reversing a toggle mid-flight does not jump
- **Sources:** emil, krehel

### motion-direction-shows-origin
- **Rule:** Movement travels only as far as needed to show direction, and leaves the way it came: a panel exits toward the side it entered from.
- **Strength:** convention
- **Scope:** any
- **Check:** enter and exit paths are consistent for the same element
- **Sources:** emil, krehel

### motion-stagger-rarely
- **Rule:** Stagger only infrequent entrances where order carries hierarchy, keep it brief, and never let it block interaction. Never stagger routine interactions or lists scrolled past all day.
- **Strength:** convention
- **Scope:** any
- **Check:** no stagger on a frequently seen list; controls are usable while a stagger plays
- **Sources:** emil, krehel

### motion-no-mount-animation-for-state
- **Rule:** A component showing its default state on first render does not animate into it. Intentional entrances are the exception.
- **Strength:** opinion
- **Scope:** any
- **Check:** reloading a page does not animate toggles or tabs into their initial state
- **Sources:** krehel

### motion-hover-fine-pointer
- **Rule:** Hover motion runs only on a device with a fine pointer that can hover, since touch fires a false hover on tap. Press feedback needs no such gate.
- **Strength:** opinion
- **Scope:** any
- **Check:** hover animations sit inside a hover-and-fine-pointer media query
- **Sources:** emil

### motion-theme-switch
- **Rule:** Turn transitions off for the instant a theme switches, so every colour transition does not fire at once.
- **Strength:** opinion
- **Scope:** any surface with a theme toggle
- **Check:** switching theme does not smear
- **Sources:** krehel

### motion-will-change-sparingly
- **Rule:** Add a will-change hint only after a visible stutter at the start or end of an animation, for the one property that animates, and never on everything.
- **Strength:** opinion
- **Scope:** any
- **Check:** no will-change on all properties or on an element that never animates
- **Sources:** krehel

## Reduced motion

### motion-reduced-keeps-meaning
- **Rule:** Under a reduced-motion preference, drop movement and keep a short opacity change wherever motion explained a change. Ship this with the animation, not later.
- **Strength:** standard
- **Scope:** any
- **Check:** every transform or filter animation has a reduced-motion branch that fades instead
- **Sources:** wcag (2.3.3), emil, krehel, elaya

### motion-reduced-skips-scroll
- **Rule:** Under a reduced-motion preference, smooth scrolling, scrubbed timelines, and pinned sequences are bypassed and their final state is shown at once.
- **Strength:** standard
- **Scope:** motion cinematic
- **Check:** with reduced motion on, scrolling is native and no section waits on scroll position to show its content
- **Sources:** wcag (2.3.3), meng, emil

## Cinematic builds

### motion-cheapest-tool
- **Rule:** Use the cheapest tool that does the job: CSS for hover, press and state toggles, then the platform's animation API, then a library only for springs, gestures, layout changes, or timelines. Never install a library for a fade.
- **Strength:** convention
- **Scope:** any
- **Check:** each library-driven animation could not have been a CSS transition
- **Yields to:** a motion library the project already uses
- **Sources:** emil, meng

### motion-one-scroll-owner
- **Rule:** One system owns scroll, and one system owns each animated property. Never run two smooth-scroll engines, and never let two systems drive the same property.
- **Strength:** convention
- **Scope:** motion cinematic
- **Check:** a single smooth-scroll setup; no property set by both CSS and a timeline
- **Sources:** meng

### motion-first-frame-complete
- **Rule:** The first frame is a complete, usable page with scripting, media, WebGL, and motion unavailable. Navigation, the message, and the main action are usable before any intro finishes.
- **Strength:** convention
- **Scope:** surface marketing page or portfolio, motion cinematic
- **Check:** with scripting disabled the page reads and the main action works
- **Sources:** meng

### motion-reveal-once
- **Rule:** A scroll reveal fires once, through an intersection observer, and does not replay on the way back up. Reveals belong on marketing surfaces, not product screens.
- **Strength:** convention
- **Scope:** surface marketing page, editorial, portfolio
- **Check:** no reveal on scroll back; no unthrottled scroll listener
- **Sources:** emil, elaya

### motion-split-text-accessible
- **Rule:** Text split into words or letters for animation keeps one unsplit accessible name, hides the decorative pieces from assistive technology, and never splits a link.
- **Strength:** standard
- **Scope:** any surface with kinetic text
- **Check:** a screen reader reads the heading once, as a sentence
- **Sources:** wcag (1.3.1, 4.1.2), meng

### motion-3d-when-the-scene-is-the-point
- **Rule:** Use 3D or a shader only when depth, texture, or pointer response is the idea of the brief. Give it one job, keep it beneath the content, and never use it as background texture.
- **Strength:** opinion
- **Scope:** motion cinematic, complexity high
- **Check:** removing the canvas would remove the concept, not just decoration
- **Sources:** meng

### motion-3d-discipline
- **Rule:** A 3D canvas caps pixel density, pauses offscreen and in a hidden tab, ships a static poster for reduced motion and failure, and releases every resource when it unmounts.
- **Strength:** convention
- **Scope:** any surface with a WebGL canvas
- **Check:** a hidden tab stops rendering; a lost context leaves the page readable
- **Sources:** meng
