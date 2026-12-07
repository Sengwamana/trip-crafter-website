---
version: alpha
name: "Byose Daniel — tour guide site"
description: "The 8B template's layout and scroll scenes with travel content; only the palette and the typefaces are new."
colors:
  cream: "#f7f3ee"
  ink: "#0f172b"
  accent: "#f59e0b"
  white: "#ffffff"
  slate: "#64748b"
  pale-gold: "#fdeccd"
  slate-on-dark: "#94a3b8"
  photo-fill: "#e2e8f0"
typography:
  hero:
    fontFamily: DM Serif Display
    fontSize: 68px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: -0.03em
  section:
    fontFamily: DM Serif Display
    fontSize: 56px
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: -0.025em
  panel:
    fontFamily: DM Serif Display
    fontSize: 118px
    fontWeight: 400
    lineHeight: 0.98
    letterSpacing: -0.035em
  body:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.55
  label:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: 500
    letterSpacing: 0.14em
  button:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: 500
    letterSpacing: 0.08em
rounded:
  card: 12px
  button: 999px
  field: 8px
spacing:
  gutter: 34px
  section: 150px
  photo-gap: 8px
---

# Byose Daniel: tour guide site

## What this is

The 8B modelling-agency template with travel content. The structure, layout, spacing, radii, buttons, chips, section grounds and every scroll scene are the template's own. Only two systems were replaced: **colour** and **type**. There is no design layer beyond that, no eyebrows, no extra sections and no added buttons.

## Colour

The template's eight tokens, re-pointed:

- **Cream #f7f3ee** — `--color-1`, the page ground: hero's neighbours, board, experiences, gallery, FAQ, contact.
- **Ink #0f172b** — `--color-2`, text and every dark band: the hero screen, the guide section, the region section and the footer.
- **Gold #f59e0b** — `--color-3`, the accent: hero glow and halo, board spot, journey spot, buttons, the whole promise panel, checker flag, region tags.
- **White #ffffff** — `--color-4`, nav panel, journey section, the contact sheet, form panel and button text.
- **Slate #64748b** — `--color-5`, supporting paragraphs on cream.
- **Pale gold #fdeccd** — `--color-6`, alternate checker squares.
- **Slate on dark #94a3b8** — `--color-7`, muted text and hairlines on ink.
- **Photo fill #e2e8f0** — `--color-8`, behind images while they load.

Bands are the template's: ink hero → cream → cream → white (journey) → ink (guide) → cream → gold (promise) → ink (region) → cream → cream → ink footer.

Body copy clears 4.5:1 on cream (#64748b is 5.1:1), white on ink, ink on gold, and #94a3b8 on ink (6.9:1).

## Typography

Two families replace the template's single grotesque:

- **DM Serif Display** (400 only) for h1, h2, the promise panel, region names, destination and experience titles, the journey steps and the phone-menu links. It carries the template's tight tracking (−.02 to −.035em) and leading (0.98–1.05); the real 400 weight is used rather than the faux bold a 900 request would produce.
- **Inter** (400/500/600) for body, labels, buttons, chips, card titles, the nav wordmark and the footer wordmark.

Desktop sizes are the template's own: hero 34–68px, `.m-text-2` 38–78px (promise panel 40–118px), `.m-text-3` 30–56px, region names 44–132px, board names 30–62px, body 16px/1.55, labels 11px at .14em, buttons 12.5–13px uppercase at .08em.

The switch is made in two places: `--font-2` in the tokens and `.m-text-2` / `.m-text-3` naming it. Section sizes stay untouched on desktop.

On phones (`type-mobile`, ≤900px) the display floors are raised, because the template's minimums were set for a wide grotesque and a 30px serif stops reading as a heading: h1 40–54px, `.m-text-3` 32–44px, board names 34–46px, experience places 28–38px, journey steps 26–32px, promise panel 42–58px, region names 44–64px. Display headings also carry `text-wrap: balance` so a serif headline does not end on a lone short line.

## Layout, shape and motion

Unchanged from the template: 16–34px gutters, 80–150px section padding, the heading-left / paragraph-right section header, 8px photo gaps, fully rounded pills, 12px cards, 8px nav panel and fields, the round hero photograph on its radial gold glow, the 45-square checker, the sticky destination frame, the nine-frame contact sheet with frame 07 marked, the sideways gallery and the giant drifting region names.

Motion is the template's GSAP + ScrollTrigger + Lenis setup, unchanged, and still fully inside `prefers-reduced-motion: no-preference` so the reduced-motion page is the finished static layout.
