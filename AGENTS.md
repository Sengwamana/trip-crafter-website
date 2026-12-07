# AGENTS.md: Byose Daniel tour guide site

One-page site for **Byose Daniel**, a professional tour guide in Rwanda and East Africa. It keeps the original 8B template's structure, layout and scroll scenes; only content, colour tokens and typography differ. One file, `index.html`, inline CSS and scripts, no build step. Motion: GSAP 3.13.0, ScrollTrigger, SplitText, Lenis 1.3.27 from jsDelivr.

`index.gsap.html` is the untouched original template build. It is kept as the structural reference: when you need to know how a block was meant to work, read it. Do not ship it.

## Section map (template block → travel content)

| id | Template block | Travel content |
|---|---|---|
| `site-nav` | fixed panel, overlay | brand, six links, social pills, phone menu |
| `opening` | open-call hero, round photo on a glow | hero: label, headline, location/profession/experience, CTA |
| `board` | casting board, sticky portraits | six destinations, name ↔ photo pairs |
| `spotted` | found-people rows | six experiences, each with spot, place, story, photo |
| `method` | four steps on a diagonal | the journey: four planning steps |
| `develop` | nine-frame contact sheet | Meet Your Guide + nine travel frames, frame 07 marked |
| `shows` | horizontal five-card track | gallery, five photographs |
| `promise` | yellow panel, crossed-out rows | what you won't get vs what you will |
| `network` | five giant city names | Rwanda and four regional countries, one tag each |
| `faq` | six `<details>` | travel questions |
| `contact` | checker strip, details, form | booking inquiry form |
| `site-footer` | black footer, wordmark | brand, links, contacts, closing line |

## Keep

- Every `id`, `data-8b-section`, `data-8b-motion`, `data-8b-part` block name and the cascade layers (`tokens, base, atoms, layout, sections, scenes`).
- The scripts `motion-queue`, `page-init`, `motion`, `section-script:site-nav`, `section-script:contact`, and the scenes `board`, `method`, `develop`, `shows`, `network`, `contact`.
- Selectors the scripts and CSS read: `.bd-names .bd-item .bd-photo`; `.sp-row .sp-mark .sp-img`; `.md-track .md-rail .md-line .md-spot .md-step`; `.dv-pin .dv-stage .dv-copy .dv-sheet .dv-frame .dv-mark .dv-note`; `.sh-pin .sh-view .sh-track .m-card`; `.nw-row .nw-city .nw-tag`; `.ct-flag .ct-cell .ct-form .ct-status`; `.nv-panel .nv-links .nv-menu .nv-close #nv-overlay`.
- `data-8b-motion` values in use: `rise` (masked line reveal), `rule` (line draw), `spot` (dot pop), `develop` (grey → colour image). Add these to new copy freely.
- Fixed counts the CSS assumes: 6 board name/photo pairs (same order and length), 4 method steps (four grid rows, one `--f` offset each), 9 contact-sheet frames with the frame-07 SVG mark inside the seventh, 5 show cards (3rd and 5th wider), 45 checker squares in a 15-column grid.
- `style="--len:11"` on the footer wordmark `BYOSEDANIEL` (11 characters). The brand also appears in the nav and the phone overlay.
- The footer "Design: 8B" credit, `LICENSE`, the header comment and `<meta name="generator">`.
- Motion must stay readable with `prefers-reduced-motion: reduce`: every scene is inside `gsap.matchMedia('(prefers-reduced-motion: no-preference)')`, and the static layout is the template's finished one.

## Tokens (`data-8b-part="tokens"`, layer tokens)

`--color-1` #f7f3ee cream ground · `--color-2` #0f172b ink (text, guide, region, footer) · `--color-3` #f59e0b gold accent · `--color-4` #ffffff white bands (experiences, gallery, questions) · `--color-5` #64748b slate body copy · `--color-6` #fdeccd pale gold (checker) · `--color-7` #94a3b8 slate on ink · `--color-8` #e2e8f0 photo fill · `--font-1` Inter · `--font-2` DM Serif Display.

Colour and type are the site's only deviations from the template build. The tokens live in the template's `tokens` layer and `.m-text-2` / `.m-text-3` name `--font-2`; everything else — spacing, radii, buttons, chips, section grounds, scenes — is the template's own CSS and should stay that way.

## Type

Two families. **DM Serif Display** (400) for every display line — h1, h2, the promise panel and the region names; **Inter** (400/500/600) for body, labels, buttons, chips, card titles and the footer wordmark. `.m-text-2` is the display step, `.m-text-3` section headings, `.m-text-4` 11px uppercase labels at .14em, `.m-text-5` card and row titles. Body is 16px/1.55.

Display sizes are the template's own on desktop (h1 `clamp(34px, 4.7vw, 68px)`, `.m-text-2` 38–78px, `.m-text-3` 30–56px, region names 44–132px) with the template's tight tracking; the serif sits at its real 400 weight rather than a synthesised bold. Sections open straight into their heading — there are no eyebrow labels.

The `type-mobile` block at the end of the head raises only the phone floors, because the template's minimums were tuned for a wide grotesque: h1 40–54px, `.m-text-3` 32–44px, board names 34–46px, experience places 28–38px, journey steps 26–32px, promise panel 42–58px, region names 44–64px. It also sets `text-wrap: balance` on display headings. Keep phone overrides there, not in the template's section CSS.

## Replace before publishing

- **Phone / WhatsApp** — `+250 000 000 000` in `#contact`, the `wa.me/250000000000` links (contact and footer), the WhatsApp pill, and `data-whatsapp` on the form. All must carry the same real number; digits only in wa.me and the data attribute.
- **Email** — `hello@example.com`, its two `mailto:` links, and `data-email` on the form.
- **Social pills** — nav, phone menu, footer: real profiles or delete unused pills.
- **About facts** — `[add year]` and `[add languages]` in `#develop`; only with Daniel's own answers. Never invent experience, licences or certifications.
- **`og:image`** (absolute URL) and **favicon**.
- **Form transport** — the form validates name, email and message in the page, then uses the first configured route: `data-whatsapp` (opens `wa.me` with the inquiry), `data-email` (`mailto:` with the same text). Set the real values; there is no `data-endpoint` hook in this build, so a backend means adding a fetch POST in `section-script:contact`.
- **Hero photograph** — the round hero image is a Rwanda landscape, not Daniel. Swap it for a portrait of Daniel when he has one (square crop, `alt` updated); never use a stock person's photo as him.

## Content rules

Do not invent facts about Daniel: years guiding, licences, languages, awards, guest names, review quotes, traveller counts or partnerships. The site deliberately says Rwanda is what he guides and marks other countries "on request". The `#promise` rows describe service style, not prices or guarantees. There is no testimonials block in this structure; do not add invented reviews.

## Known limits

- Without JavaScript the phone Menu does nothing; the footer repeats navigation, contacts and socials.
- The board, contact sheet and gallery stages stick or track sideways; on short screens check them at 375 px and on a laptop.
- The contact sheet hides the two longer About paragraphs on phones while it is pinned (`.dv-more`); the intro and the note stay visible.
- Fonts (Google Fonts) and photos (Unsplash) need a network connection on first visit. Hero is `fetchpriority`-less but not lazy; the rest are lazy with dimensions.
- The `#shows` track is driven by a CSS height variable (`--sh-dist`) and sticky positioning, not ScrollTrigger pinning — keep `.sh-pin`/`.sh-view` intact.

## Check

375 px and 1440 px, reduced motion on, a browser without GSAP (finished static layout), console clean. Confirm the six board names still match their six photos, the four steps sit on the line, the frame-07 mark is inside the seventh frame, the checker is 45 squares, the form flags empty name/email/message, and the wordmark still fills the footer.
