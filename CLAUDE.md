# House rules — web builds (SHOWCASE mode)

This is a flagship/portfolio build. It is allowed more motion than a client-lean build,
but every hard limit below still holds. Breaking a limit breaks the site; the animation
set is a menu of choices (see LESSONS.md), not a licence to animate everything.

## Before writing any UI code

Do not write code until these four exist, written into the project as DIRECTION.md:

1. Three real reference URLs, with one clause each on the single thing being borrowed.
2. One sentence on what this site feels like, using no adjective that could describe
   another company. "Premium", "modern", "clean", "sleek" are banned here.
3. A named display typeface, a named body typeface, and five hex values.
4. One signature move — the thing a visitor would describe to someone else.
   In showcase mode this is usually the interactive piece (e.g. the before/after
   drag slider or the scroll-scrubbed 3D kitchen), not a static motif.

If the brief is too thin to fill this in, stop and ask. Do not start anyway.

## Hard bans (design)

- Display typeface: never Inter, Roboto, Arial, Helvetica, Open Sans, Montserrat,
  Poppins, Playfair Display, or a bare system-ui stack.
- No purple-to-blue or purple-to-pink gradients. No #6366f1 / #8b5cf6 / #a855f7
  as accent colours.
- No three-column grid of equal rounded cards with icon-title-paragraph.
- No centred hero with eyebrow label, two-line headline, muted subhead, twin buttons.
- No hover-lift on every card. Never apply one uniform transition to every element.
- No lorem ipsum, no invented testimonials, no fabricated metrics, no invented logos
  of real companies. Leave a labelled gap and ask.

## Motion (showcase)

More than one animated moment is allowed, but from a chosen set, not everywhere.
Pick from the "Showcase animation set" in LESSONS.md: the whole spine, plus 2–3 "wow"
effects, plus light polish. Name each as a mechanism, not an adjective. "Smooth subtle
transitions" is not a brief; "the finished-kitchen photo wipes in on a clip-path as the
section enters, nothing else moves" is a brief.

Rules that make the balance hold (NON-NEGOTIABLE):
- Animate transform and opacity only. Never animate width/height/top/left/box-shadow/
  filter on scroll.
- Respect prefers-reduced-motion: reduced = show the final state, no scrubbing, no reveals.
- Lazy-init anything heavy (IntersectionObserver). The 3D scene and any scroll library
  load only when needed.
- One animation library stack only: GSAP + ScrollTrigger (+ Lenis for smooth scroll).
  One Three.js scene. No second animation or carousel library.
- Phone gets a reduced set: smooth scroll off or light, fewer parallax layers, 3D at a
  lower pixel ratio, cursor-based effects desktop-only.

## Hard bans (motion) — these kill speed or conversions

- No full-screen loading screen / preloader. It delays the call button. A tiny inline
  skeleton is the most you may do.
- No scroll-jacking or hard section snap that fights the user.
- No WebGL particle / fluid / shader backgrounds. No autoplaying video hero.
- No scrolling marquees, infinite drag carousels, breathing blobs, or cursor trails.
- Never animate on every section or every element.

## Never negotiable

- Body text renders in the initial HTML. Never hide copy behind a scroll animation.
- Keyboard reachable, visible focus states, headings in order, alt text written.
- Contrast meets WCAG AA.
- Images have explicit dimensions. No layout shift (CLS ~0).
- Works at 320px wide.

## Build one page first

Never generate a multi-page site in one pass. Build the homepage alone, open it in a
browser, and revise it at least three times before applying the system to other pages.

## Do not claim it is done

Open it in a browser, check mobile and desktop widths, scroll the whole page, tab
through it, read the console. In showcase mode also: toggle prefers-reduced-motion and
confirm the page is fully usable with motion off, and confirm no layout shift. Report
what you actually saw.
