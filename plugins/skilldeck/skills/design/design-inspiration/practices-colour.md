# Practices: colour

Part of the [practices](practices.md) ledger. Read when colour, tokens, or a theme are involved. Contrast ratios stay in `frontend-craft`'s design defaults; building the token system is `design-tokens`.

## The system

### colour-roles-not-values
- **Rule:** Primitive colours are named by hue and never used in a component. Components use semantic tokens named for their job, which point at primitives, so a theme change repoints tokens instead of rewriting components.
- **Strength:** convention
- **Scope:** any
- **Check:** no hue-named token or colour literal in a component where a role token exists
- **Yields to:** the project's token system
- **Sources:** krehel, elaya

### colour-token-in-its-role
- **Rule:** Use a token only for its own role. Borrowing one because its value happens to match today breaks the day that role changes. If a role has no token, add one.
- **Strength:** opinion
- **Scope:** any
- **Check:** no border token used as text colour, no text token used as a background
- **Sources:** krehel

### colour-few-ramps
- **Rule:** One neutral ramp, one accent ramp, and only the status ramps the product actually shows. Each step exists because a role uses it. A second accent earns its place only when two things must be told apart at a glance.
- **Strength:** opinion
- **Scope:** any surface starting a palette
- **Check:** every ramp and step is referenced by a role
- **Sources:** krehel

### colour-even-ramps
- **Rule:** A ramp keeps one perceived hue from end to end and steps evenly in perceived lightness. Build it with a colour library in a perceptual space, not by eye.
- **Strength:** opinion
- **Scope:** any surface starting a palette
- **Check:** no ramp built by changing lightness alone in HSL
- **Sources:** krehel

### colour-match-notation
- **Rule:** Keep the project's colour notation. One notation used consistently beats a mix. A new system may start in a perceptual space as an offer.
- **Strength:** opinion
- **Scope:** any
- **Check:** one colour notation across the token file
- **Yields to:** the project's notation
- **Sources:** krehel

## Meaning

### colour-not-alone
- **Rule:** Colour never carries meaning by itself. Pair it with an icon, a label, or a shape.
- **Strength:** standard
- **Scope:** any
- **Check:** in greyscale every state is still readable
- **Sources:** wcag (1.4.1), krehel

### colour-one-meaning
- **Rule:** A colour means one thing across the interface. The danger hue is never used on a harmless action, and a status hue sits clearly apart from the accent.
- **Strength:** convention
- **Scope:** any
- **Check:** the destructive colour appears only on destructive actions
- **Sources:** krehel

### colour-one-filled-action
- **Rule:** When a filled colour marks the primary action, exactly one action per view gets it and its peers stay neutral. Colour goes on the background, not the label, since accent text on a neutral button reads as a link.
- **Strength:** convention
- **Scope:** any
- **Check:** one accent-filled button per view
- **Sources:** krehel, elaya

### colour-flat-backgrounds
- **Rule:** Backgrounds are flat unless a gradient carries a decision. A gradient wash standing in for a direction is the common generated default.
- **Strength:** convention
- **Scope:** any
- **Check:** each background gradient has a stated purpose
- **Sources:** elaya, meng

## Contrast and themes

### colour-measure-rendered-pair
- **Rule:** Measure text against the background it actually renders on, including opacity and any image beneath, in both themes. Report a failing pair with its value and the threshold; changing the colours is a design decision made when asked.
- **Strength:** standard
- **Scope:** any
- **Check:** contrast measured on the rendered pair, not the page background
- **Sources:** wcag (1.4.3, 1.4.11), krehel

### colour-fix-with-lightness
- **Rule:** A contrast fix changes lightness, which is what contrast responds to, not hue alone.
- **Strength:** convention
- **Scope:** any
- **Check:** a contrast fix moves perceived lightness
- **Sources:** krehel

### colour-dark-is-designed
- **Rule:** A dark theme is designed, not the light ramp reversed: lower the accent's intensity, widen the dark end, and measure every pair again.
- **Strength:** convention
- **Scope:** any surface with a dark theme
- **Check:** dark tokens are not the light ramp in reverse order
- **Sources:** krehel, elaya

### colour-one-theme-switch
- **Rule:** Switch themes with one mechanism, either the system preference or a class, used throughout.
- **Strength:** opinion
- **Scope:** any surface with a theme toggle
- **Check:** colour tokens are not set under both a media query and a class
- **Sources:** krehel

### colour-wide-gamut-fallback
- **Rule:** A colour beyond sRGB is declared after an sRGB fallback, inside a wide-gamut media query.
- **Strength:** convention
- **Scope:** any web surface using wide-gamut colour
- **Check:** every out-of-gamut value has an sRGB value before it
- **Sources:** krehel
