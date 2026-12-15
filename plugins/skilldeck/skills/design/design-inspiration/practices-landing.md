# Practices: landing

Part of the [practices](practices.md) ledger. Read when the surface kind is a marketing page. The archetypes to choose between are in [patterns.md](patterns.md); these entries are what goes inside whichever archetype was chosen.

## Strategy

### landing-one-offer
- **Rule:** A landing page is one offer, for one audience, with one primary action. It is not a homepage. Nothing above the fold competes with that action.
- **Strength:** convention
- **Scope:** surface marketing page
- **Check:** one primary action above the fold
- **Sources:** elaya, meng

### landing-above-the-fold
- **Rule:** The first screen carries the outcome for this audience, a line on what it is, the one action, one proof, and a real product image or the brief's focal asset.
- **Strength:** convention
- **Scope:** surface marketing page
- **Check:** at a 390px width, the action and one proof are visible without scrolling
- **Sources:** elaya, meng

### landing-close-with-the-same-action
- **Rule:** The page ends with the same action it opened with, and the full page is built (navigation, the sections between, a final action, a footer), not a hero on its own.
- **Strength:** convention
- **Scope:** surface marketing page
- **Check:** the last action matches the first
- **Sources:** elaya, meng

### landing-objection-and-proof
- **Rule:** The middle of the page answers the main objection in its own section, with proof placed beside the claim it supports. For a high-friction offer, questions move earlier.
- **Strength:** opinion
- **Scope:** surface marketing page
- **Check:** each major claim has evidence next to it
- **Sources:** elaya

### landing-message-match
- **Rule:** When a visit comes from an ad, the headline repeats the ad's promise and tone.
- **Strength:** opinion
- **Scope:** surface marketing page reached from paid traffic
- **Check:** the headline matches the campaign copy
- **Sources:** elaya

### landing-risk-reversal
- **Rule:** Offer at least one way to lower the risk of acting (a free tier, a trial, cancel anytime, a guarantee), if the business actually has one.
- **Strength:** opinion
- **Scope:** surface marketing page selling a product
- **Check:** a risk reducer sits near the action, and it is true
- **Sources:** elaya

### landing-index-on-purpose
- **Rule:** Campaign and time-bound pages are kept out of search indexes; evergreen offers whose intent matches the promise are indexed, with a clear title and description.
- **Strength:** opinion
- **Scope:** surface marketing page
- **Check:** an ad-only page carries a noindex directive
- **Sources:** elaya

## Copy

### landing-specific-copy
- **Rule:** Lead with the benefit, then the feature. Be concrete rather than vague, and drop filler verbs that promise nothing specific.
- **Strength:** opinion
- **Scope:** surface marketing page
- **Check:** each benefit states an outcome the reader could verify
- **Sources:** elaya

### landing-action-labels
- **Rule:** An action label says what the person gets, as a verb and an object, never a generic word like submit or learn more.
- **Strength:** convention
- **Scope:** surface marketing page, onboarding flow
- **Check:** no generic button labels
- **Sources:** elaya, krehel

## Honest assets

### landing-no-invented-facts
- **Rule:** On a real product, prices, guarantees, statistics, customer counts, testimonials, logos, and awards come from the person or a real source. A missing one stays a marked placeholder.
- **Strength:** convention
- **Scope:** surface marketing page for a real product
- **Check:** every number and quote has a source, or is a visible placeholder
- **Sources:** elaya, meng

### landing-no-fake-proof
- **Rule:** No logo wall of companies that are not customers, and no generated or stock faces presented as real customers, staff, or endorsers. With no honest proof, leave the proof out.
- **Strength:** convention
- **Scope:** surface marketing page for a real product
- **Check:** every logo and face shown is a real, consenting customer or person
- **Sources:** meng, elaya

### landing-real-product-image
- **Rule:** Show the product itself. A CSS or SVG drawing standing in for the product, or a copied mockup, is not a product image. Icons, brand marks, and data graphics are fine.
- **Strength:** opinion
- **Scope:** surface marketing page
- **Check:** the hero visual is a real screenshot, video, photo, or the brief's chosen asset
- **Sources:** meng

### landing-media-handled
- **Rule:** Every image has a deliberate aspect ratio and crop, alt text where it carries meaning, lazy loading below the fold, and a fallback when it fails to load.
- **Strength:** convention
- **Scope:** surface marketing page, editorial, portfolio
- **Check:** no layout shift when images load; meaningful images have alt text
- **Sources:** meng, elaya

## Before it ships

### landing-ship-basics
- **Rule:** A skip link, semantic landmarks, a branded not-found page, legal links in the footer, social preview tags, and a working target for every link. A link to nowhere is linked or visibly disabled.
- **Strength:** convention
- **Scope:** surface marketing page
- **Check:** no link points at a bare hash; a skip link is the first focusable element
- **Sources:** elaya, meng
