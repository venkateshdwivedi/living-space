# Lessons for SHOWCASE kitchen/interior builds

This is a flagship portfolio piece: full quality, real photos, real reviews. Not lean mode.
Base it on the copied index.html (it already has the 3D kitchen build, the finish picker,
the progress rail, the section labels and the mobile call bar).

## Showcase animation set (CLAUDE.md allows this; pick from it, don't do all of it)

### Spine — every showcase site gets all five
1. Smooth scroll with Lenis (pin an exact version, ~15kb). Desktop on; phone off or light.
   It is what makes scroll-scrubbing feel buttery. Feature-detect / reduced-motion aware.
2. The scroll-scrubbed 3D KITCHEN build (already in index.html) stays the hero signature,
   with the progress rail. This is the differentiator; keep and polish it.
3. Staged heading reveals: lines clip up once on enter (transform + opacity only).
4. Section sequence labels ("Day 1 · Site visit", "Making", "Handover"). No durations
   unless the client gives them.
5. Number count-ups (e.g. "500+ kitchens", "4.8", years) — count when scrolled into view.
   ONLY with real numbers from the listing/client. No invented metrics (CLAUDE.md).

### Pick 2–3 "wow" effects — these suit interiors specifically
6. Before/after drag slider: bare shell vs finished room, user drags the handle.
   Cheap, interactive, on-brand. Build this one first. Keyboard-operable (arrow keys),
   has a visible handle, works on touch.
7. Clip-path photo reveal on scroll: a finished-room photo wipes in like a curtain as the
   section enters. Needs a real photo.
8. Pinned horizontal gallery: scroll pins the "our work" section and project photos or
   finish swatches slide sideways. Replaces the banned 3-card grid. Give a reduced-motion
   fallback: a normal vertical list.
9. Subtle parallax inside framed photos: foreground/background move at different rates.
   Small (≤ a few %); never move text this way.

### Polish — nearly free, desktop only
10. Magnetic buttons / link-underline wipes, a thin top scroll-progress bar, header that
    shrinks on scroll-down. All transform/opacity. Pointer-based ones are desktop-only.

### Performance budget (how the balance holds)
- transform + opacity only; respect prefers-reduced-motion (reduced = final state, no scrub).
- Lazy-init the 3D scene and any heavy effect (IntersectionObserver).
- One stack: GSAP + ScrollTrigger + Lenis, one Three scene. No second animation/carousel lib.
- No layout shift; every image and placeholder has explicit width/height.
- Phone: smooth scroll off/light, fewer parallax layers, 3D at lower pixel ratio, no
  cursor-based effects.
- Target a smooth feel on a mid-range phone; if an effect stutters there, cut it.

## Keep exactly as is (proven on a real phone)
- Header: `.top{position:sticky}`. Do NOT switch it to position:fixed.
- Call bar: position:fixed bottom + the visualViewport script that keeps it on the
  visible bottom edge. Do NOT remove that script.
- Do NOT add ScrollTrigger.config({ignoreMobileResize:true}).
- Changing only the colour variables inside the header/bar CSS is fine.
Adding Lenis must not touch the call-bar visualViewport script; test the bar on a real phone.

## Photos (full quality for showcase)
- Use only photos the business uploaded itself (credit link "View <business>'s profile",
  a /maps/contrib/ link). Skip customer-credited photos.
- The limited Maps view loads ~10 items; use the owner ones among them (aim for 5–8).
- Flag possible 3D renders. Caption mid-install photos honestly. Crop out phone watermarks
  and identifiable people; list the crop as a client question.
- Furniture may be bought, not made by them (sofas, lamps, art): caption only what they made.
- Export .webp in img/ with explicit width/height. Portraits 900x1125, strip 700x875,
  before/after pair same dimensions. Make img/og-image.jpg (1200x630) from one owner photo.
- If NO owner photo shows a kitchen, use a labelled "photo to come" gap and let the 3D
  build carry it; don't fake one.

## Reviews & facts
- Quote short, exact lines from real Google reviews; first name + initial; keep their spelling.
- Thin listings happen: show it honestly ("5.0 from 1 review", "Hours not listed, please
  call"). Never invent reviews, names, metrics, brands, prices or years.
- Anything not on the listing goes in "Labelled gaps": WhatsApp, Instagram, owner name,
  years, brands, warranty, prices, free site visit, areas served, durations.
- If the listing name and Devanagari name disagree, or the name looks like keywords, put
  "which name to use" in the gaps list.
- Don't put the Google rating into schema aggregateRating. No openingHours if none listed.

## Layout fixes already learned
- A hero photo pushes the quote form a screen down on phones: hide it under 900px, show it
  lower down instead.
- Focus outline must stay visible on dark sections too.
- 3D marble veins stay faint (alpha ≤ .4) or they look like cracks.
- At 320px the brand name must not wrap; shrink it.
- h1: use text-wrap:balance so no single word sits alone.
- Short screens while the build is pinned: desktop ≤880px tall → hide the build sub-line;
  phone ≤700px tall → hide the build section label and set the build h2 to 22px.

## Must look different from earlier sites
- Bhumi: Fraunces + Instrument Sans; cream #F4EEE2, teal #123F3A, saffron #B5461B;
  plywood-edge motif; "Kitchens built to your walls, not a catalogue."
- Mangesh: Bricolage Grotesque + Figtree; marble #F1F0EC, taupe #4E443E, petrol #1D5870,
  amber #F3C975; LED-strip motif; "Bare walls in. A finished home out."
- Harsiddhi: Young Serif + Hanken Grotesk; chalk #EDF0EA, sage #CFDAD2, walnut #2B1D16,
  rose #8C3A45, navy #233041; chevron-seam motif; "Measured once. Fitted room by room."
- PLUS every other site in the parent folder (../*/index.html): read each one's Google Fonts
  link, :root colours and h1 with one grep, and differ from all of them. Also the copied site.
New site needs its own display + body fonts, five new hex values, its own motif and headline.

## Previous client's details (search for these before saying done)
Before editing, read the copied index.html and note the previous client's name, Devanagari
name, phone (all formats), area, PIN and reviewer names. Search for every one at the end;
none may remain in index.html or apps-script.gs.

## Checks before saying done
1. 1366×800, 375×812 and 320×640: scroll top to bottom each.
2. Tab through once; read the console (no errors).
3. prefers-reduced-motion ON: page fully usable, no scrubbing, no reveals, no broken layout.
4. Submit the form in preview mode (empty once, then filled).
5. No sideways scroll at any width; no layout shift.
6. Before/after slider works with mouse, touch and keyboard.
7. At the end of the pinned build, step 05 and its text sit above the call bar.
8. Leftover search (list above).
9. Then test on a real phone over Wi-Fi: smooth-scroll feel, the call bar, battery/heat.
