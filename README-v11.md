# Carmen v9 (final build)

Figma design file (frames 01-14): https://www.figma.com/design/2SHa8cOtnNUjhdcjpYJ3bD/Untitled
Open index.html. Fonts, images and vendor files are local.

## What changed from v6.3
- Nav: chocolate-drip band (plum, drips from one tile image), links centered, logo right, CTA left, labels 18px Cairo, no numbering. Mobile menu slides down like melting chocolate.
- Hero: heading under the box, lid lifts, inside lit (glow plus rays), no zoom-in blur.
- Products: one pinned scroller (4 panels, sharp photos, parallax, progress bar) on desktop, stacked reveal on mobile. Replaces the circle reveal. Arabic names and real prices only.
- Cards: Arabic labels, prices from the public menu ("من 90 ج.م", "890 ج.م / نص كيلو", "75 ج.م للكوكيزة").
- Drag rail only on the gallery (اسحبي الكروت).
- طريق البوكس: path drawing kept; a box now travels along the line with a sprinkle trail, the steps light up as it passes, the last step gets a ring.
- Code: tokens and new parts in css/v7.css and js/v7.js; dead per-site nav CSS removed from style.css.

## Measured (headless Chrome, this build)
- axe-core (wcag2a, wcag2aa, wcag21aa, best-practice): 0 violations at 1440 and 390.
- 69 keyboard stops, 0 without a focus indicator.
- No console errors at 390, 768, 1024, 1440. No horizontal scroll at 768, 1024, 1440.
- prefers-reduced-motion: no pin, no travel, everything visible. ?lite=1 supported.
- Not claimed: full WCAG conformance (manual screen-reader testing not done).

## Honest limits
- Figma frames were pasted as editable vectors and text. They are not components, auto-layout or variables, and have no prototype links.
- Photos are AI illustrations (see PLACEHOLDERS.txt). Hours are placeholders.

## v8 additions
- Hero: the box starts closed (lid, ribbon, tag). Scroll, tap, click or Enter opens it: the lid flies off, the front wall drops, glow and rays light up and the photo rises out. Reduced-motion shows it open.
- Marquee: real infinite CSS loop (26s), pauses on hover and focus, static with reduced-motion.
- Menu flipbook: glint sweep, curled corner, "اقلبي" button; all stop after the first interaction.
- Sections after the products: new colour world per section, chocolate-drip edge in the previous section colour, unfold transition into each section (clip-path scrub), and per-section motion (ingredient ticks, drifting outline title, bento cards wave, fanned gallery, popping numbers, envelope flips, growing headline plus pulse ring, opening map, rising footer name).
- Code: css/v8.css and js/v8.js.
- Measured again on v8: axe 0 violations at 1440 and 390, 69 keyboard stops all with focus indicator, no console errors, no horizontal scroll at 768/1024/1440, reduced-motion and lite run clean.

## v9 changes (user round 2)
- Marquee: starts at the right edge, RTL order, seamless loop (5 identical groups, shifts by exactly one group), a small product icon beside each word (cookie, kahk, sable, cups cookie). Pauses on hover and focus, static with reduced-motion.
- Where section: animated delivery map. The pin drops, rings pulse, the route draws on scroll and a gift box travels along it from the boutique to "بيتك". Info rows are cards that slide in.
- Footer: melting drips, giant "اطلبي بوكسك دلوقتي" button (colour wipe on hover), breathing wordmark, cards stagger in, crumbs burst on tap of the wordmark, the button or the top button.
- Numbers section: pinned stage on desktop. Each number gets its own colour world that opens as a circle. The icons are counted in (29 dots, 6 cookies, 4 boxes, 3 filled cookies) while the number counts up. Stacked count-up cards on mobile. Reduced-motion shows all four static.
- Measured: axe 0 violations at 1440 and 390, 69 keyboard stops all with indicator, no console errors, no horizontal scroll at 768, 1024, 1440.

## v10 changes
- #menu (the flipbook, the section right above the footer) redesigned: plum spotlight world, floating cookies, paper pages with bookmark ribbon, bigger rows, book rises on scroll.
- Footer redesigned: outline wordmark loop, pile of 16 cookie/kahk/box icons (drop in, wobble on hover, crumbs on click), compact cards, disclaimer now inside the footer.
- Idle CSS loops so the page bottom is never flat.
Checks: axe 0 violations (desktop+mobile), 69 tab stops / 0 without indicator, no horizontal scroll at 390/768/1024/1440, no console errors. Tested in headless Chrome (lite mode). No WCAG/Lighthouse claim.

## v11 changes
- Signature grid (#sig) now fills the whole grid: 4 more product photos (existing site images; prices only where the menu has them, otherwise "اسألي عن السعر"), no empty area on desktop.
- Footer cards redesigned: each a coloured card with a rotating gradient border, drifting glow, spinning flower, tilt on hover (desktop), staggered entrance. Hours card: animated day dots and a 11 to 6 time bar. Links as chunky pills with arrows. Contact button pulses.
Checked at 1600x900, 1320x800, 390x844 in headless Chrome: no console errors, no horizontal scroll, axe results below if run.
