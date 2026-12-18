# Design system

The site's look comes from two places: **tokens** at the top of
`assets/css/app.css` and **components** in `_includes/`. To restyle the site,
change a token. To add UI, reuse or extend a component. Don't add one-off markup
or hard-coded values to a page.

## Tokens (`assets/css/app.css`, top of file)

| Group | Tokens | Change it to… |
|---|---|---|
| Color · frame | `--color-bg`, `--color-surface`, `--color-surface-raised`, `--color-divider`, `--color-border`, `--color-text`, `--color-text-muted` | re-theme the neutral frame; dark mode redefines the same names |
| Color · interactive | `--color-link` | the one color for anything clickable: links, hovers, focus, `:target` |
| Color · content hues | `--hue-neutral`, `--hue-orange`, `--hue-blue`, matching `--gradient-*`, status colors | colors that belong to things (homepage cards, fallback fill) |
| Type | `--font-body`, `--font-mono`, `--font-display`, `--weight-heading`, `--weight-title`, `--tracking-label` | swap fonts or heading weight everywhere |
| Type scale | `--text-label` 12, `--text-small` 14, `--text-body` 16, `--text-lede` 18, `--text-subtitle` 21, `--text-title` 24, `--text-heading` 28, `--text-display` 32 (px) | resize a role everywhere; pick a step by role, never write a raw `font-size` |
| Shape | `--radius-sm`, `--radius-md`, `--radius-lg`, `--radius-pill` | make the site sharper or rounder |
| Elevation | `--shadow-soft`, `--shadow-card`, `--shadow-raised` | flatten or deepen every card |
| Space | `--space-section`, `--space-stack` | loosen or tighten page rhythm |
| Motion | `--lift`, `--lift-sm`, `--ease` | hover behavior |

Rule: a component uses a token, never a raw color, radius, shadow, font name or
font size. Emoji and the wordmark are the only sizes outside the scale.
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
color, add a `--hue-*` and `--gradient-*` pair, plus a `.brand-card.is-*` rule.

## Page structure

Every index page (projects, skills, experience, blog) has the same structure:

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

## Components

| Include | What it is |
|---|---|
| `project-card.html` | full-width project card (banner, brand color or plain) |
| `brand-card.html` | gradient card with an eyebrow, a display title and pill CTAs (home page) |
| `skill-grid.html` → `skill-section.html` | two-column masonry of skill cards; long chip lists fold |
| `chip-more.html` | "+N more" toggle that ends a folding chip list (CSS only) |
| `entity-chip.html` (`project-chip`, `experience-chip`) | colored chip with a logo for a project or job |
| `tag.html` | small mono label; `variant="brand"` tints it; `href` makes it a link |
| `experience-item.html`, `education-item.html` | timeline entries |
| `post-list-item.html` | blog post or external link teaser |

Parameterize a component instead of copying it. Jekyll's `include` tag can't
take filters in its parameters, so `assign` the value first and pass the
variable.

## Names

Class names describe the component, not the page that first used it. For
example, use `.page-section`, not `.projects-group`. Variants are `is-*`
modifiers (`.tag.is-brand`, `.more-link.is-end`, `.is-filled`).
