# Byose Daniel — tour guide

A one-page site for **Byose Daniel**, a professional tour guide in Rwanda and East Africa. It uses the 8B template's structure, layout and scroll scenes with travel content, and changes only two things: the palette (warm cream, deep ink, one gold accent) and the typefaces (DM Serif Display headlines over Inter). One HTML file with inline CSS and scripts; GSAP, ScrollTrigger, SplitText and Lenis load from jsDelivr. No build step.

Open `index.html` in a browser, or serve the folder with any static server.

## Sections

1. **Navigation** — fixed panel with the brand, six links, a hairline and three social pills; hides on scroll down; full-screen phone menu.
2. **Hero** — black screen: "Discover Rwanda. Experience East Africa.", a short lead, location / profession / experience, "Plan your journey", and a round photograph on a yellow glow.
3. **Destinations** — "Where Every Journey Becomes a Story": six places beside a sticky frame of six photographs that open as each name is reached.
4. **Experiences** — "Experiences Worth Discovering": six rows of wildlife, gorillas, culture, hiking, lake and city with photographs that turn from grey to colour.
5. **The journey** — four steps along a diagonal line with a travelling yellow spot.
6. **Meet Your Guide** — the introduction on black with a nine-frame travel contact sheet, frame 07 marked.
7. **Gallery** — "Moments Beyond the Journey": five photographs on a sideways track.
8. **Why** — "More Than Just a Tour. A Meaningful Experience." on the yellow panel, four crossed-out shortcuts against what Daniel actually does.
9. **Region** — Rwanda and four East African countries as giant names, each with an honest tag ("home", "on request").
10. **FAQ** — six questions in native `<details>`.
11. **Contact** — checker strip, "Your Next Adventure Starts Here.", WhatsApp and email, and a validated inquiry form.
12. **Footer** — brand, links, contacts, socials, the closing line and a full-width wordmark.

## Make it Daniel's

| Placeholder | Where | What to do |
|---|---|---|
| `year`, `languages` | Meet Your Guide | Fill in only with Daniel's answers |
| `whatsapp` | Contact details, WhatsApp pill, footer, form `data-whatsapp` | One real number; digits only in wa.me and the data attribute |
| `email` | Contact details, footer, form `data-email` | One real address |
| `social` | Nav, phone menu, footer | Real profile URLs, or delete unused pills |
| `form` | `#contact .ct-form` | See below |
| `og-image`, `favicon` | `<head>` | Real preview image (absolute URL) and icon |

The hero circle is a Rwanda landscape, **not** a portrait of Daniel: replace it with a real portrait when he has one, and never use a stock person's photograph as him.

### The form

The form checks name, email and message in the page and then sends by the first route configured on it:

```html
<form class="ct-form" data-whatsapp="250…" data-email="hello@…">
```

1. **`data-whatsapp`** — opens WhatsApp with the whole inquiry composed (name, email, phone, destination, date, travellers, message).
2. **`data-email`** — opens the visitor's mail app with the same text.

An empty or invalid field is marked, focused and explained in the status line; nothing pretends to send. For a real backend, add a `fetch` POST in the `section-script:contact` block before the WhatsApp branch.

## Motion and accessibility

Scroll scenes use GSAP with Lenis smoothing and sit inside a `prefers-reduced-motion` media query, so with reduced motion the page renders in its finished state. The FAQ is native `<details>`, so it works without GSAP. The nav overlay needs JavaScript; the footer repeats every link. Images are lazy with dimensions set, and alt text describes the photograph rather than claiming Daniel or his guests appear in it.

## Deploy

Upload `index.html`, `LICENSE` and `CREDITS.md` to any static host. `index.gsap.html` is the untouched original template build, kept as a structural reference — do not upload it.

## Credits

Photos are Unsplash (see `CREDITS.md`), the typefaces are DM Serif Display and Inter from Google Fonts (OFL), and the structure and layout system are from the 8B modelling agency template (MIT). Design credit stays in the footer.
