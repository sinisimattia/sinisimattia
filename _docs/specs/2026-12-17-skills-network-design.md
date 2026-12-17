# Skills network — design

## Intent
Turn skills, projects and work experience into one network that a visitor
(mainly a recruiter) can navigate in any direction:
job → its skills → every other job/project using that skill → that project's
page → the job it came from, and so on. At the same time, clean up the
homepage by moving the skills grid to its own page.

**The network is managed only in YAML.** The owner edits data files; every
page that shows a link derives it from that data. No link is ever written by
hand in a page or include.

## Goals
- A `/skills/` page listing every skill, grouped, each with the jobs and
  projects that use it.
- Skill chips on experience rows and project pages that link to the skill.
- Every link resolves in both directions from a single source of truth.
- Homepage: intro, featured projects, then plain links to Skills and
  Experience. No skills grid.

## Non-goals
- A page per skill (approach B, rejected below).
- Pages per job (jobs stay rows on `/experience/`, addressable by anchor).
- Validating ids at build time (Liquid on GitHub Pages can't fail a build
  on a bad reference; an unknown id simply renders nothing).

## Anti-goals
- Links that need editing in more than one place.
- The mapping living in Markdown front matter or HTML.
- A busier homepage or busier project cards.

## Approaches
- **A. One `/skills/` page, a section per skill, mapping in YAML (chosen).**
  Matches the single-file pattern of Experience; whole picture on one
  scroll; every node still addressable (`/skills/#id`, `/experience/#id`).
- B. One page per skill (`_skills/` collection). Each skill gets its own URL
  and room for a write-up, but 20 more files and click-through-one-at-a-time
  browsing. Rejected: works against "at a glance".

## Single source of truth

### `_data/skills.yml` — owns the skill ↔ job and skill ↔ project edges
Groups of skills, as today, but each skill gains `id`, `jobs` and `projects`:

```yaml
- title: "Languages & Frameworks"
  skills:
    - id: "javascript"
      emoji: "📒"
      name: "JavaScript, TypeScript"
      description: "Vue, Nuxt, Svelte, Sapper, Nest, Node.js"
      jobs: ["contents", "everli"]           # ids from _data/experience.yml
      projects: ["forge", "tapi-js"]         # slugs of files in _projects/
```

### `_data/experience.yml` — owns the job ↔ project edge
Each job gains a required, unique `id` (kebab-case, used as the anchor on
`/experience/` and referenced from `skills.yml`). The existing `project`
field stays the only job ↔ project link.

### Derived, never stored
- A job's skills = skills whose `jobs` contains the job's `id`.
- A project's skills = skills whose `projects` contains the project's slug
  (`page.slug` / file name without `.md`).
- A project's jobs = jobs whose `project` equals the project's slug.

Project front matter is not touched.

## Job ids (my call)
`contents`, `jongo`, `everli`, `billover`, `sii-come-bill-2023`,
`pretty-psycho-things`, `key2`, `donkey-commerce`, `sii-come-bill-2020`,
`foodhub`, `creact`, `gruppo-sincrono`.

## Skills, groups and mapping (confirmed with Mattia, 2026-12-17)
The three groups are the homepage's own sections, and every skill that was on
the homepage stays as its own item (nothing is merged away). Go stays, now
for Hugo (Jongo is a Hugo site, not Jekyll). New skills: HTML + CSS,
WordPress, Databases, SEO, Leadership. That makes 20 skills.

Shorthand: **CORE jobs** = contents, everli, key2, donkey-commerce.
**CORE projects** = forge, regula, voku, tubeguessr.
**WP jobs** = billover, sii-come-bill-2023, sii-come-bill-2020, foodhub,
pretty-psycho-things, creact. **WP projects** = billover,
sii-come-bill-magazine, agenxia. **Static** (non-WordPress sites) = job jongo; projects jongo,
ostiacore, opentoolbox.

| Group | id | Name | Jobs | Projects |
|---|---|---|---|---|
| Languages & Frameworks | `javascript` | JavaScript, TypeScript | everli, contents | forge, tapi-js, tic-tac-vue, voku, modulations-circle, munchkin-counter, tubeguessr, ostiacore |
| Languages & Frameworks | `php` | PHP, Laravel, Symfony | contents, everli, donkey-commerce | regula |
| Languages & Frameworks | `csharp` | C#, .NET | key2 | — |
| Languages & Frameworks | `ruby` | Ruby (Rails, Jekyll) | — | opentoolbox |
| Languages & Frameworks | `go` | Go (Hugo) | jongo | jongo |
| Languages & Frameworks | `html-css` | HTML + CSS | all 12 jobs | all projects except tapi-js |
| Languages & Frameworks | `wordpress` | WordPress | WP jobs | WP projects |
| Tools & Infrastructure | `docker` | Docker | CORE jobs | CORE projects |
| Tools & Infrastructure | `aws` | AWS Cloud | CORE jobs | CORE projects |
| Tools & Infrastructure | `rabbitmq` | RabbitMQ | CORE jobs | CORE projects |
| Tools & Infrastructure | `databases` | Databases | CORE jobs | CORE projects |
| Tools & Infrastructure | `seo` | SEO | WP jobs + jongo | WP projects + jongo, ostiacore, opentoolbox |
| Concepts, Architectures & Design Patterns | `event-driven-design` | Event-Driven Design | CORE jobs | CORE projects |
| Concepts, Architectures & Design Patterns | `domain-driven-design` | Domain-Driven Design | CORE jobs | CORE projects + tapi-js, tic-tac-vue, modulations-circle, munchkin-counter |
| Concepts, Architectures & Design Patterns | `restful-api-design` | RESTful API Design | CORE jobs | CORE projects |
| Concepts, Architectures & Design Patterns | `graphql` | GraphQL | CORE jobs | CORE projects |
| Concepts, Architectures & Design Patterns | `solid` | SOLID | CORE jobs | CORE projects + tapi-js, tic-tac-vue, modulations-circle, munchkin-counter |
| Concepts, Architectures & Design Patterns | `kiss` | KISS | CORE jobs | CORE projects + tapi-js, tic-tac-vue, modulations-circle, munchkin-counter |
| Concepts, Architectures & Design Patterns | `leadership` | Leadership | contents, everli + WP jobs + jongo | agenxia, billover, jongo, ostiacore, sii-come-bill-magazine |

Emojis and descriptions for existing skills are kept or merged; new ones
(WordPress, HTML + CSS, Databases, SEO, Leadership) get
an emoji and a short description in the same tone — my call, easy to edit.

## Components (adaptable includes, like `project-card.html`)
- `_includes/skill-chip.html` — `skill=` → a pill linking to
  `/skills/#<id>` (emoji + name). Reuses existing pill/tag styling.
- `_includes/skill-chips.html` — `job_id=` *or* `project_slug=` → finds the
  matching skills across all groups and renders a list of `skill-chip`s, in
  `skills.yml` order. Renders nothing if none match.
- `_includes/skill-section.html` — `skill=` → the `/skills/` section:
  `id` anchor, emoji, name, description, an "Experience" list (role ·
  company → `/experience/#<job id>`, newest first) and a "Projects" list
  (title → project page, alphabetical). Empty lists are omitted.
- `_includes/experience-item.html` — gains `id="<job id>"` on its `<li>` and
  a `show_skills` param (default true in the full form; the compact form
  never shows chips).
- `_includes/skill-card.html` — removed (homepage grid goes away).

## Pages
- **`/skills/`** (`skills/index.html`) — projects-style header (title +
  lede), a jump nav to each group, then per group an `h2` and one
  `skill-section` per skill.
- **`/experience/`** — unchanged layout; full rows now show skill chips;
  every row (full and compact) carries its anchor id.
- **Project pages** (`_layouts/project.html`) — below the hero meta, a
  "Skills" chip list and, if any job has `project` = this slug, a "Worked on
  as" line linking to `/experience/#<job id>`.
- **Project cards** — unchanged (anti-goal: busier cards). `project-card`
  gets an opt-in `show_skills` param, default false, for later reuse.
- **Homepage** — the skills grid section is removed; the standalone
  Experience link section is removed; after Featured Projects, one section
  with "Skills →" and "Experience →" links in the existing
  `projects-viewall` style.

## Constraints
- Jekyll 3.9 / github-pages gem; Liquid 4 (`where_exp` with `contains`
  works on arrays).
- Build: `LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8 bundle exec jekyll build`.
- Colors only from `--color-*` tokens; dark mode must work unchanged.
- Empty strings in optional YAML fields behave as absent (as already done
  in `experience-item.html`).

## Left to the builder
Spacing, typography and exact markup inside the components, within existing
tokens and classes; emoji choices for new skills.
