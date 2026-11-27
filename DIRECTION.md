# DIRECTION — Living space Interior And Furniture (Jayanagar, Bengaluru)

Showcase / flagship build. Written before any UI code, per CLAUDE.md.

---

## 0. The thing you need to decide first: this client does not make kitchens

The copied site is a **modular-kitchen** site. This listing is a **Furniture Manufacturer**:
office chairs, sofa sets, cots, dining sets and furniture repair. Nothing on the listing —
category, reviews, review topics, photos or the shop's own signboard — mentions kitchens.

So the 3D KITCHEN build cannot stay literally without inventing a service they don't offer
(CLAUDE.md: no fabricated anything).

**Decided (approved 2026-11-27) — this is what was built:** keep the 3D build *mechanism* exactly —
scroll-scrubbed, pinned, five steps, progress rail, finish picker, WebGL fallback — and
remodel the geometry as **a sofa being built**, which is literally what their workshop photo
shows. The finish picker then swaps **upholstery**, using the four leather/fabric colours
that appear in their own photos. Everything the brief asked to keep stays; only the object
in the scene changes.

Alternatives if you'd rather: (a) model an **executive chair** instead of a sofa — chairs are
their biggest line (19 of 162 reviews mention office chairs) but a chair has fewer honest
"build steps"; (b) keep a literal kitchen — only if you can confirm with the client that they
do modular kitchens, which the listing does not support.

---

## 1. Three real reference URLs — one clause each on the single thing borrowed

| URL | The one thing borrowed |
| --- | --- |
| https://www.hermanmiller.com/en_gb/products/seating/office-chairs/aeron-chair/ | Each colour gets a **name and one line of description** ("Nightfall, a sophisticated midnight blue") instead of an unlabelled swatch grid — so the finish picker names its four leathers. |
| https://benchmarkfurniture.com/legacy-of-making/ | The **workshop gets its own named section**, photographed wide and talked about as the point, rather than production being hidden behind the finished product. |
| https://www.gulmoharlane.com/ | A range is shown as a **side-scrolling row of individually named pieces**, not a grid of equal cards — the model for the pinned horizontal gallery. |

## 2. What this site feels like (one sentence, no transferable adjectives)

A Jayanagar shop floor at nine in the evening under tube light: a rack of leather chairs in
a dozen colours you can actually sit in, and a shed behind it where the sofas get built.

## 3. Type and colour

**Display:** Big Shoulders Display (500, 700) — condensed, engineered, signboard-adjacent.
**Body:** Public Sans (400, 600, 700).
**Kannada:** Noto Sans Kannada (400) for ಲಿವಿಂಗ್ ಸ್ಪೇಸ್ ಇಂಟೀರಿಯರ್ ಅಂಡ್ ಫರ್ನಿಚರ್.
None of the three is used by the copied site or by any sibling in the parent folder
(checked: Bodoni Moda, Bricolage Grotesque, Cormorant, Gloock, Hepta Slab, Instrument Serif,
Marcellus, Rozha One, Syne, Yeseva One, Young Serif, Zilla Slab / Albert Sans, Figtree,
Manrope, Schibsted Grotesk, Hind, Spline Sans, Karla, Mulish, Mukta, Lexend, Sora,
Hanken Grotesk, Tiro Devanagari), nor by Bhumi, Mangesh or Harsiddhi in LESSONS.md.

**Five hex values** (all five are new to this folder — every sibling is warm cream + wood;
this one is cool grey + leather):

| Token | Hex | Where it comes from | Use |
| --- | --- | --- | --- |
| `--slate` | `#141A1E` | the dark shop interior behind the chairs | page base, hero, dark sections |
| `--concrete` | `#DFE1DE` | the shop's grey floor tiles and carpet tile | light sections (deliberately not cream) |
| `--cognac` | `#9B4A22` | the tan leather of the sectional and the boss chairs | the one accent — buttons, rules, active states |
| `--oxblood` | `#5E2230` | the maroon high-back chair outside the shop | second accent, sparing: labels, the stitch motif |
| `--chrome` | `#9AA3A6` | the five-star chair bases and mesh backs | hairlines, borders, muted marks |

Support: `--paper:#F2F3F1`, `--muted:#4A5257` (6.0:1 on concrete), `--muted-dk:#A9B2B5`
(8.2:1 on slate). Contrast checked: slate/concrete 13.4:1; cognac text on concrete 4.7:1;
white on cognac 6.2:1. No purple/blue gradients, no banned accent hexes.

**Motif:** the **twin-needle stitch seam** — two parallel dashed rules 3 px apart, in cognac,
lifted straight off the stitching on their leather chairs. Replaces the copied site's chevron
`clip-path` seam. Used as section divider, under h2s, and as the `.seq` label marker.

## 4. The signature move

**The scroll-scrubbed 3D sofa build** (pinned, five steps, progress rail, four-colour
upholstery picker). It is the thing a visitor would describe to someone else: "you scroll and
the sofa builds itself, and you can change the leather while it's doing it."
Second interactive piece: the **Made here / Lives here** drag slider (built first, per brief).

---

## 5. Facts found on the listing (2026-11-27, built-in browser, limited Maps view)

| Field | Value |
| --- | --- |
| Name | Living space Interior And Furniture |
| Kannada name | ಲಿವಿಂಗ್ ಸ್ಪೇಸ್ ಇಂಟೀರಿಯರ್ ಅಂಡ್ ಫರ್ನಿಚರ್ (Kannada, **not** Devanagari) |
| Category | Furniture Manufacturer |
| Rating | 4.9 from 162 Google reviews |
| Phone (listing) | 099010 48824 → `tel:+919901048824` |
| Phone 2 (shop signboard, photo 3/10) | 9141110193 — **not on the listing**, see gaps |
| Address | ground floor, Rajkumar Signal, 1400, 28th Main Road basement, and, S End A Cross Rd, Jayanagara 9th Block, Bengaluru, Karnataka 560041 |
| Coordinates | 12.9165407, 77.5951484 |
| Plus code | WH8W+J3 Bengaluru |
| Place ID | ChIJrXjs0FQVrjsRTFuDuQAkXT4 (`0x3bae1554d0ec78ad:0x3e5d2400b9835b4c`) |
| Hours | Sat–Thu 10:30 am – 10:30 pm. Friday showed 3 – 10:30 pm but annotated "Kanakadasa Jayanthi · Hours might differ", i.e. a holiday override — see gaps |
| Website | none ("Add website" is still showing) |
| Owner post | "Box Handle Boss Chair", 6 Oct 2026 |
| Staff name in a review | **Shabeer** (praised by Shivraj Singh) |
| Owner / proprietor name | not shown — see gaps |

**Services, from the shop's own signboard in their photos** (exact wording):
"All Types of Furniture Repair — Office Chair, Sofa Set, Cot, Daining Set, etc.."

**Review topics Google counts** (real data, usable as a factual band):
office chair 19 · office furniture 5 · chair quality 4 · 3 seater sofa 3 · customized sofas 3 ·
collection of chairs 3 · smooth buying process 3 · work from home setup 2 ·
refurbished models 2 · sturdy furniture 2

**The three full reviews the limited view shows** (quote short, exact, first name + initial):

1. **Shivraj Singh** (Local Guide, 78 reviews), a year ago —
   "They offer a great variety of designs and customization options" … "A special mention to
   Shabeer, who was extremely knowledgeable". Owner replied.
2. **Dr Preeti S**, 6 months ago — "Recently bought sofa three seater for my clinic … they were
   very quick in delivering items within 2 days .Quality is very nice ." Owner replied.
3. **Shweta**, 4 months ago — "Got a 3 Seater sofa and 2 chairs for my boutique and they did a
   stellar job." Owner replied.

Google's own review-summary snippets (no name attached, so **not** quoted as testimonials):
"Very Nice Service, staff and products are value for Money." / "Prompt response, same day
service within reasonable price."

**Real numbers for the count-ups** (nothing invented): **4.9** · **162** reviews ·
**12** hours open a day (10:30 am – 10:30 pm).

Schema: `FurnitureStore`, with `openingHours` (they are listed). **No** `aggregateRating`.

---

## 6. Photos — owner-uploaded only

All ten photos the limited view loads are credited "Living space Interior And Furniture"
(the `/maps/contrib/115750883917052666598` profile). **Eight are used.** Exported as `.webp`
in `img/` with explicit width/height.

| # | File | What it actually shows | Used for | Notes |
| --- | --- | --- | --- | --- |
| 1 | `sectional-cognac.webp` 1200×800 | Tan leather L-shaped sectional with a chrome frame, in a customer's home (marble floor, curtains) | **right half of the drag slider** | crop out the "Vivo V15Pro / AI Triple Camera" phone watermark, bottom-left |
| 5 | `workshop-floor.webp` 1200×800 | The workshop: cream tufted sofas and wing chairs part-built under a steel-truss roof | **left half of the drag slider**; the "Where they're built" section | no people, no watermark |
| 9 | `chair-rack.webp` 1400×1050 | Fourteen executive chairs racked two rows deep, in orange, maroon, black, tan, green, pink | **clip-path curtain reveal**, full-bleed | the best single photo they have |
| 2 | `boss-cognac.webp` 900×1600 | Cognac leather high-back boss chair on the showroom carpet | horizontal gallery panel 1 | portrait |
| 4 | `task-mesh-black.webp` 900×1600 | Black mesh task chair, adjustable arms, on green/orange carpet tiles | horizontal gallery panel 2 | seat still wrapped — caption honestly as showroom stock |
| 7 | `task-mesh-grey.webp` 900×1600 | Grey mesh ergonomic chair with headrest, outside the shop next to their banner | horizontal gallery panel 3 | carries their own "Living space … Jayanagar" watermark |
| 8 | `dining-quilted.webp` 900×1200 | Brown diamond-quilted dining/accent chair with metal legs | horizontal gallery panel 4 | cleanest product shot |
| 10 | `boss-black-shop.webp` 900×1200 | Black boss chair in the shop doorway, signboard legible behind it | **parallax frame** in "Find us" | signboard is the proof of address |

**Not used:** photo 3 (maroon chair outside the shop — near-duplicate of 10) and photo 6
(tan chair shot in front of a third-party "Sleep O Tek" mattress banner, plus an "OPPO F19"
watermark — someone else's brand, so it goes).

`img/og-image.jpg` (1200×630) is cropped from photo 9, the chair rack.

No identifiable faces in any of the eight. Nothing here is a 3D render; all are phone photos
on the shop floor, and the captions say so.

---

## 7. Animation set — each effect named as a mechanism, with the content it attaches to

Stack: GSAP 3.12.5 + ScrollTrigger + Lenis, from CDN as plain `<script>` tags. One Three.js
scene. No second animation or carousel library. Transform and opacity only.

### Spine (all five, per LESSONS.md)

| # | Mechanism | Attached to |
| --- | --- | --- |
| S1 | **Lenis smooth scroll**, pinned v1.1.13, `duration 1.1`; wired to ScrollTrigger via `gsap.ticker`. Desktop only — not started under 900 px, not started under `prefers-reduced-motion`. Must not touch the call-bar `visualViewport` script. | whole page |
| S2 | **Scroll-scrubbed 3D sofa build**: `#build` pins; one ScrollTrigger progress value drives (a) five module groups easing into place, (b) the step list `.on` state, (c) the rail `scaleY`, (d) a slow camera orbit. Three.js lazy-loads on IntersectionObserver at 900 px rootMargin; `no-webgl` class hides the stage and picker if WebGL fails. | the "How a sofa gets built" section |
| S3 | **Staged heading clip-up**: each h2 line starts `translateY(0.6em)` inside `overflow:hidden` and clips up once on enter, 60 ms apart. Fires once, three sections only (Build, On the floor, Reviews) — not every heading. | three h2s |
| S4 | **Section sequence labels** `.seq`: "Showroom" → "Workshop" → "Delivery" → "Find us". Static text, stitch-seam marker. No durations (none given). | each section's eyebrow |
| S5 | **Number count-ups** on enter, once: `4.9`, `162`, `12`. Real listing numbers only. `font-variant-numeric: tabular-nums` and a reserved min-width so there is no reflow. | the proof band under the reviews heading |

### Wow — all four

| # | Mechanism | Attached to |
| --- | --- | --- |
| W1 | **Drag slider** (built first). Two same-size photos stacked; the top one is clipped with `clip-path: inset(0 X% 0 0)` driven by a `--pos` custom property. Pointer events + touch + `role="slider"` with Left/Right/Home/End arrow keys on a visible handle; `aria-valuetext` reads "60% workshop". Labelled **"Made here" / "Lives here"**, with a caption saying plainly that these are two different pieces — the workshop floor and a delivered sectional — not a before and after of one object. | workshop photo ↔ sectional photo |
| W2 | **Clip-path curtain reveal**: `clip-path: inset(0 0 0 100%)` → `inset(0)` scrubbed over the section's entry, nothing else moving. | the full-bleed chair-rack photo |
| W3 | **Pinned horizontal gallery**: five panels translate on `x` while the section is pinned for the length of the overflow. The vertical list is the CSS default; the row only exists while the `.pinnable` class is on, so no-JS, reduced motion and phones all get a reachable list. | boss-cognac, task-mesh-black, task-mesh-grey, dining-quilted, plus a fifth "come and sit in them" card with the phone number |
| W4 | **Parallax inside a framed photo**: the image sits in a fixed-ratio frame with `overflow:hidden` and moves `yPercent: -6` against it while the section crosses the viewport. Desktop only, ≤6 %, never applied to text. | the shop-doorway photo in "Find us" |

### Polish (desktop pointer only)

P1 thin top **scroll-progress bar** (`scaleX`) · P2 **header shrink** on scroll-down,
restore on scroll-up (transform only) · P3 **magnetic call button** in the header
(≤6 px follow, `pointer: fine` only) · P4 **link underline wipe** on nav and inline links
(`scaleX` on a pseudo-element).

### Phone (≤900 px) drops
Lenis off · parallax W4 off · horizontal gallery W3 becomes a vertical list · no magnetic
button, no cursor effects · 3D pixel ratio capped at 1.75 and shadow map at 1024 · build pin
length 2.2 × viewport instead of 3 ×.

### Reduced motion
`prefers-reduced-motion: reduce` ⇒ no Lenis, no ScrollTrigger at all, no scrubbing, no
reveals, count-ups print their final value, the 3D build renders its finished state once
(progress = 1) and the step list shows all five steps, the clip-path photo is fully revealed,
the gallery is a vertical list. The drag slider stays draggable — it is a control, not an
animation — but has no transition.

---

## 8. Labelled gaps — things to ask the client

1. **Do they do modular kitchens or fitted interiors at all?** The name says "Interior" but
   the listing is pure furniture. This decides §0.
2. **Second phone number 9141110193** on their signboard is not on the Google listing — is it
   current, and should it be on the site?
3. **Is 099010 48824 on WhatsApp?** The WhatsApp buttons assume it is.
4. **Friday hours** — is Friday also 10:30 am – 10:30 pm, or was 3 pm only for the holiday? Is
   there a weekly off?
5. **Owner's / proprietor's name**, and whether Shabeer should be named on the site.
6. **Delivery**: one reviewer got a sofa in 2 days. Is there a time they will promise? Right
   now the site promises nothing.
7. **Customisation**: sizes, fabric/leather options, minimums, and whether a swatch visit is
   possible. The finish picker names four colours taken from their photos — confirm the names.
8. **Repair & refurbishment**: the signboard says "All Types of Furniture Repair" and two
   reviews mention refurbished models. Do they want repair as a service block, and is there a
   callout charge?
9. **Prices / "starts at"** — none shown anywhere, so the site quotes none.
10. **Warranty** on chairs and sofas.
11. **Areas served / delivery radius** around Jayanagar (the form's area placeholder is a
    guess until they say).
12. **Instagram / Facebook / website** — none on the listing.
13. **Photo permissions**: fine to use the eight owner photos on their own site? And the two
    with their "Jayanagar" watermark burned in — crop or leave?
14. **GST / years in business** — not shown, so not claimed.
15. **Which name** to print: the listing's "Living space Interior And Furniture" (lower-case
    "space") or the signboard's "LIVING SPACE INTERIOR & FURNITURE"?

---

## 9. Previous client's details to purge (searched for at the end)

`Harsiddhi` · `Harsddhi` · `हरसिद्धि` · `6377344815` / `063773 44815` / `+91-63773-44815` /
`916377344815` · `Rajas Society` · `Katraj` · `Pune` · `411046` · `18.4529322` / `73.865238` ·
`0x3bc2eb923799ffcd` · `11z8tkhs7_` · `Swaropsingh` · `Young Serif` · `Hanken Grotesk` ·
`Tiro Devanagari` · `wardrobe-sage` / `wardrobe-lilac` / `bedroom-chevron` / `bed-study-desk` /
`wall-panel-fluted` / `living-panels` / `niche-shelves` · in `index.html` **and**
`apps-script.gs`.
