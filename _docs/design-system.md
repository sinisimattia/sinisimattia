# Design system

The site's look comes from two places: **tokens** at the top of
`assets/css/app.css` and **components** in `_includes/`. To restyle the site,
change a token. To add UI, reuse or extend a component. Don't add one-off markup
or hard-coded values to a page.

## Tokens (`assets/css/app.css`, top of file)

| Group | Tokens | Change it to… |
|---|---|---|
| Color · frame | `--color-bg`, `--color-surface`, `--color-surface-raised`, `--color-divider`, `--color-border`, `--color-text`, `--color-text-muted` | re-theme the neutral frame; dark mode redefines the same names |
| Color · interactive | `--color-link` | the one color for anything clickable: links, hovers, focus, `:target`, the logo on hover |
| Color · content hues | `--hue-neutral`, `--hue-orange`, `--hue-blue`, matching `--gradient-*`, status colors | colors that belong to things (homepage cards, fallback fill) |
| Type | `--font-body`, `--font-mono`, `--font-display`, `--weight-heading`, `--weight-title`, `--tracking-label` | swap fonts or heading weight everywhere |
| Type scale | `--text-label` 12, `--text-small` 14, `--text-body` 16, `--text-lede` 18, `--text-subtitle` 21, `--text-title` 24, `--text-heading` 28, `--text-display` 32 (px) | resize a role everywhere; pick a step by role, never write a raw `font-size` |
| Shape | `--radius-sm`, `--radius-md`, `--radius-lg`, `--radius-pill` | make the site sharper or rounder |
| Sizes | `--size-icon`, `--size-icon-lg`, `--size-tile`, `--size-logo`, `--size-logo-lg` | resize card icons, icon tiles and the logo |
| Elevation | `--shadow-soft` (raised cards), `--shadow-raised` (filled and banner cards, hover) | flatten or deepen every card |
| Space | `--space-section`, `--space-stack`, `--header-height` | loosen or tighten page rhythm; `--header-height` keeps #anchor jumps clear of the sticky header |
| Motion | `--lift`, `--lift-sm`, `--ease`, `--sweep` | hover behavior; `--sweep` times the logo's hue wipe |

Rule: a component uses a token, never a raw color, radius, shadow, font name or
font size. Icons and the logo use the `--size-*` tokens, not the type scale.
`--font-display` (Climate Crisis) is for the SNISNI wordmark only; every other
heading uses `--font-body`.

## Color: three layers

1. **Neutral frame.** Text, surfaces and rules stay black, white and gray so
   the content colors stand out.
2. **Interactive.** `--color-link` is the only color that means "clickable".
   Hovers, focus rings and the card you jump to all use it. There's no separate
   accent color.
3. **Content hues.** Color belongs to things, not to the site. Projects bring
   their own `brand_color` (exposed as `--brand`); homepage cards pick a
   `variant` (`is-neutral`, `is-orange`, `is-blue`). Anything without a color
   falls back to `--hue-neutral` for fills and muted text for labels.

There's no site brand color. The SNISNI wordmark is the identity. To add a card
color, add a `--hue-*` and `--gradient-*` pair. A homepage card with
`variant: "is-<name>"` picks both up, with no new CSS.

## Header and navigation

There's one header on every page (`header.html`). It sticks to the top with a
blurred, slightly see-through background, and a divider fades in once the page
scrolls (scroll-driven animation; browsers without it keep no divider). If its
height changes, update `--header-height`. It holds the logo (`logo.html`) on the
left, which links home, and `site-nav.html` on the right. Whenever the links
don't fit on one row beside the logo, at any width, a small script in
`site-nav.html` folds them behind a Menu button that opens a panel under the
header (`.site-nav.is-collapsed`). The Menu button is a checkbox and a label styled as a secondary button.
Tabbing into the header never scrolls the page: header elements cancel the
`scroll-padding-top` that keeps #anchor jumps clear of the header.
Without JavaScript, the links wrap under the logo on small screens instead. The nav builds itself from
the site's top-level pages. A page is listed when its URL is one level deep
(`/something/`), it has a `title`, and it doesn't set `nav: false`. Set
`nav_order` to place a page (lower numbers come first); pages without one follow,
A–Z. `nav_title` overrides the link text. The current section is highlighted, so
a post marks Blog as active.

To add a page to the menu, create `something/index.html` (or `.md`) with a
`title`. That's all.

## Page structure

Every page starts with an h1. Index pages use `page-header`; the homepage puts
the author tagline and the intro in an outline card. Index pages (projects, skills, experience, blog) follow
this structure:

```liquid
{% include page-header.html title=page.title lede=page.description jump=jump label="…" %}

<section class="page-section" id="…">
  {% include section-header.html title="…" count=items.size noun="project" %}
  … cards, lists or chips …
</section>
```

- **`page-header.html`**: h1, an optional lede, and optional jump links (`jump-link.html`, captured by the page).
- **`section-header.html`**: section title, an optional mono count with singular and plural `noun`/`nouns`, and a divider. No panel or background.
- **`more-link.html`**: "View all … →" or "← All …" (`back=true`, `align="end"`).

## Card (`card.html`)

Every card is `card.html` or a thin wrapper around it. The base `.card` owns the
shape: radius, padding, surface, border, shadow, an optional hover lift and the
`:target` highlight. Each slot renders only when given.

| Parameter | What it does |
|---|---|
| `variant` | `raised` (default; white and bordered), `outline` (border only), `filled` (hue or gradient, white text), `banner` (image under a `--brand` tint, white text), `plain` (no surface or padding) |
| `size` | `compact` (less padding) or `large` (more padding, heading-sized title) |
| `lift` | `true` lifts the card on hover |
| `unwrap_mobile` | `true` drops surface, border and padding at 768px and below (the homepage intro) |
| `fill`, `hue`, `brand` | CSS values: the `filled` background, a primary button's text color, and the thing's own color (tints `banner` and `filled`) |
| `media`, `media_alt` | image URL: a top image, or the background for `banner` |
| `icon`, `icon_image`, `icon_tile`, `icon_top` | emoji or image; a tile behind it (default on); above the title instead of beside it |
| `eyebrow`, `title`, `level`, `href`, `external` | label, heading (h3 by default), and a link on title and media |
| `text` | one paragraph under the title |
| `meta`, `body`, `actions` | captured HTML: under the title, after the text, and pinned to the bottom |
| `tag`, `id`, `class`, `style` | wrapping element (default `article`), `#id` anchor, specialization class, inline style |

```liquid
{% capture actions %}{% include button.html href="/blog/" label="Read the blog →" %}{% endcapture %}
{% include card.html variant="filled" size="large" fill="var(--gradient-orange)"
   hue="var(--hue-orange)" icon="📝" icon_tile=false icon_top=true
   eyebrow="From the blog" title="Blog" text="Thoughts on…" actions=actions %}
```

Wrappers map their data onto it and keep their own parameters:
`brand-card.html` (filled, large), `skill-section.html` (raised, tiled icon,
chip lists in `body`) and `post-list-item.html` (plain `li` with a teaser
image). `project-card.html` takes only the outer shape (`card is-banner`,
`is-filled` or `is-raised`) and keeps its own two-column body and meta column.
A specialization class adds only what's its own, for example `.brand-card`'s
full height in a row, or `.skill-section`'s small muted description.

Don't use `include.size` in an include: when no `size` is passed, Liquid returns
the number of parameters. Read it as `include["size"]`.

## Buttons

Every button on the site is `button.html`: a link shaped like a pill. Don't
style a link as a button inline or add per-page button styles.

| Parameter | Meaning |
| --- | --- |
| `href`, `label` | where it goes; text, or captured HTML |
| `variant` | `primary` (default, solid) or `secondary` (outlined) |
| `external` | `true` opens in a new tab |
| `class` | a specialization's own class |

On light surfaces buttons use the text color and turn link blue on hover. Inside
a filled card (`.is-filled`) they turn white, and a primary button's text takes
the card's hue. Use one primary per group, for the main action ("View project",
"Read the blog"); secondaries are for the rest ("Source", "Visit site").
Specializations only change what's inside: `jump-link.html` (with a count
badge), `contact-card.html` (emoji, name and handle) and the nav's Menu button.
Rows of buttons go in a `<ul class="button-list">`.

## Components

| Include | What it is |
|---|---|
| `card.html` | the shared card; see above |
| `project-card.html` | full-width project card on the card base (banner, brand color or raised) |
| `button.html` | the one button: primary or secondary |
| `brand-card.html` | filled card with an eyebrow, a large title and a button (home page) |
| `skill-grid.html` → `skill-section.html` | two-column masonry of skill cards; long chip lists fold |
| `chip-more.html` | "+N more" toggle that ends a folding chip list (CSS only) |
| `entity-chip.html` (`project-chip`, `experience-chip`) | colored chip with a logo for a project or job |
| `tag.html` | small mono label; `variant="brand"` tints it; `href` makes it a link |
| `experience-item.html`, `education-item.html` | timeline entries |
| `post-list-item.html` | blog post or external link teaser (plain card) |
| `logo.html` | the SNISNI wordmark; `size` small or large, `href`, `link=false`. A linked logo sweeps from the text color to `--color-link` on hover and focus, and back on leave, with a soft edge (CSS only, any font); instant with reduced motion |
| `header.html`, `site-nav.html` | the site header and its self-building navigation |

Parameterize a component instead of copying it. Jekyll's `include` tag can't
take filters in its parameters, so `assign` the value first and pass the
variable.

## Names

Class names describe the component, not the page that first used it. For
example, use `.page-section`, not `.projects-group`. Variants are `is-*`
modifiers (`.tag.is-brand`, `.more-link.is-end`, `.card.is-filled`).
