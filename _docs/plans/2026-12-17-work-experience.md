# Work Experience Page Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a `/experience/` page that lists Mattia's career from a single data file, newest first, so recruiters can read it at a glance.

**Architecture:** Positions live in `_data/experience.yml`. `experience/index.html` sorts them and renders two blocks: full rows for main roles (full-time and part-time) and compact one-liners for everything else. A homepage link points to the page.

**Tech Stack:** Jekyll 3.9 (github-pages gem), Liquid, plain CSS in `assets/css/app.css`.

**Spec:** `_docs/specs/2026-12-17-work-experience-design.md`

## Global Constraints

- Serve locally with `LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8` (otherwise Sass fails on non-ASCII). Build check: `LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8 bundle exec jekyll build`.
- Colors come only from the existing `--color-*` tokens in `app.css`. No raw colors in new rules, so dark mode works without extra CSS.
- Don't reuse `project-card.html`.
- All copy is in English.
- There's no test framework. A "test" means building the site and grepping `_site/experience/index.html`.

## Review Focus

1. A position with `end` empty must render "Present", not an empty string or "–".
2. A position whose `start` equals `end` (one-month gigs) must render a single date ("Sep 2023"), not "Sep 2023 – Sep 2023".
3. Year-only dates ("2025", the Jongo entry) must render as "2025", with no month name.
4. A `project` slug must link to `/projects/<slug>/`. A position without `project` or `url` renders the company as plain text, with no empty `href`.
5. Sorting must put "2025" (year only) above "2024-04" and below nothing older. String sort on zero-padded `YYYY` / `YYYY-MM` is correct, so use `sort: "start" | reverse`.

---

### Task 1: Data file and experience page

**Files:**
- Create: `_data/experience.yml`
- Create: `experience/index.html`
- Create: `_includes/experience-item.html`, `_includes/experience-date.html`
- Modify: `assets/css/app.css` (append an "Experience page" block after the projects-page rules, around line 575)

**Interfaces:**
- Produces: the page at `/experience/` (`{{ '/experience' | relative_url }}`), used by Task 2.
- Data fields, all strings: `company`, `role`, `type` (`full-time` | `part-time` | `freelance` | `temp`), `start` (`"YYYY-MM"` or `"YYYY"`), `end` (same format, or omitted for Present), `location` (optional), `summary` (optional), `url` (optional), `project` (optional slug in `_projects/`).

- [ ] **Step 1: Write `_data/experience.yml`.** These values are copied from LinkedIn on 2026-12-17 and translated. Quote every date.

```yaml
- { company: "Contents.com", role: "Full Stack Developer", type: "full-time", start: "2024-04", location: "Remote" }
- { company: "Jongo.it", role: "Web Developer", type: "freelance", start: "2025", end: "2025", project: "jongo" }
- { company: "Everli", role: "Full Stack Developer", type: "full-time", start: "2022-01", end: "2024-03", location: "Remote" }
- { company: "Billover 3.0", role: "Web Developer", type: "freelance", start: "2023-09", end: "2023-09", location: "Remote", project: "billover" }
- { company: "Sii come Bill Magazine", role: "Web Developer", type: "freelance", start: "2023-09", end: "2023-09", location: "Remote", project: "sii-come-bill-magazine" }
- { company: "Pretty Psycho Things", role: "Web Developer", type: "freelance", start: "2023-07", end: "2023-07", location: "Remote" }
- { company: "Key2", role: "Software Engineer", type: "full-time", start: "2020-09", end: "2022-01", location: "Rome, Italy" }
- { company: "Donkey Commerce", role: "Full-Stack Developer", type: "part-time", start: "2019-04", end: "2020-09", location: "Milan, Italy" }
- { company: "Sii come Bill Magazine", role: "Full-Stack Developer", type: "freelance", start: "2020-08", end: "2020-08", location: "Remote", project: "sii-come-bill-magazine" }
- { company: "FoodHub", role: "Web Developer", type: "freelance", start: "2020-07", end: "2020-07", location: "Remote" }
- { company: "Creact Digital Agency", role: "Web Developer", type: "freelance", start: "2019-10", end: "2020-01" }
- { company: "Gruppo Sincrono", role: "Temp.", type: "temp", start: "2019-02", end: "2019-02", location: "Rome, Italy" }
```

Use block-style YAML in the real file (one key per line, as in the spec), with a short header comment documenting the fields. The flow style above is only for brevity.

- [ ] **Step 2: Build and confirm the page doesn't exist yet**

Run: `LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8 bundle exec jekyll build && test -f _site/experience/index.html; echo $?`
Expected: build succeeds, prints `1`.

- [ ] **Step 3: Create `experience/index.html`**

- Front matter: `layout: default`, `title: "Experience"`, `description: "Where I've worked, newest first."`, `header_size: small`.
- Header: `<header class="projects-header"><h1 class="title">Experience</h1><p class="projects-lede">{{ page.description }}</p></header>`, reusing the existing classes.
- `{% assign jobs = site.data.experience | sort: "start" | reverse %}`. Main roles are `type == "full-time"` or `type == "part-time"`. The rest are "other".
- Date rendering: write the logic once in a `_includes/experience-date.html` include taking `date=`. It splits on `-`. With 2 parts, it maps the month via `"Jan,Feb,Mar,Apr,May,Jun,Jul,Aug,Sep,Oct,Nov,Dec" | split: ","` (index `month | plus: 0 | minus: 1`) and prints `Mon YYYY`. Otherwise it prints the year. The date range is: start; then, if `end` is blank, ` – Present`; else if `end != start`, ` – ` + end.
- Company link: if `project` → `{{ '/projects/' | append: job.project | append: '/' | relative_url }}`, else if `url` → `url` with `target="_blank" rel="noopener"`, else plain text.
- **Adaptable component (user requirement, same pattern as `_includes/project-card.html`):** each row is rendered by `_includes/experience-item.html`, called as `{% include experience-item.html job=job %}`. The page holds no row markup of its own; the component must be reusable elsewhere (e.g. a future homepage teaser). Parameters, documented in a `{%- comment %}` at the top of the include like project-card's:
  - `job` (required): one entry from `site.data.experience`.
  - `compact` (default false): `true` renders the one-line form `role · company · dates`, with no meta pills or summary.
  - `show_type` (default true): `false` hides the type pill.
  - `show_summary` (default true): `false` hides the summary even when it's set.
  The full form is `<li class="experience-item">` with `<h3 class="experience-role">role</h3>`, then `<p class="experience-meta">` holding company, date range, location (if set) and `<span class="project-tag">type</span>`, then `<p class="experience-summary">` (only if `summary` is set and allowed). The compact form is `<li class="experience-item is-compact">`. The company link and the date range (via `experience-date.html`) live in this include.
- Main roles block: `<section class="experience-group"><h2 class="project-group-title">Main roles</h2><ol class="experience-list">`, with one include per job.
- Other block: `<h2 class="project-group-title">Freelance & short engagements</h2><ul class="experience-list is-compact">`, with one include per job using `compact=true`.

- [ ] **Step 4: Add CSS to `app.css`.** Use `.experience-group` (top margin between blocks), `.experience-list` (no list style, no padding, column flex with `gap: 1.25rem`, `.is-compact` gap `0.5rem`), `.experience-item` (bottom border `1px solid var(--color-divider)`, `padding-bottom: 1.25rem`), `.experience-role` (`margin: 0 0 0.25rem`), and `.experience-meta` (`color: var(--color-text-muted)`, flex-wrap with `gap: 0.5rem`, `align-items: center`, `margin: 0`). Add a one-line comment block above, matching the file's style.

- [ ] **Step 5: Build and check the output**

Run:
```bash
LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8 bundle exec jekyll build >/dev/null && f=_site/experience/index.html && \
grep -c 'class="experience-item"' $f && \
grep -o 'Apr 2024 – Present' $f && grep -o 'Jan 2022 – Mar 2024' $f && \
grep -c 'Sep 2023 – Sep 2023' $f; grep -o '>2025<\|2025 –' $f; \
grep -o 'href="/projects/billover/"' $f; grep -c 'href=""' $f
```
Expected, in order: `4` items; `Apr 2024 – Present`; `Jan 2022 – Mar 2024`; `0` duplicated ranges; a bare `2025` with no `2025 –`; the billover link; `0` empty hrefs.

- [ ] **Step 6: Visual check** at `http://localhost:4000/experience/` in light and dark mode. Contents.com comes first in Main roles, and Jongo first in the compact list.

- [ ] **Step 7: Commit**

```bash
git add _data/experience.yml experience/index.html _includes/experience-item.html _includes/experience-date.html assets/css/app.css
git commit -m "feat: add work experience page"
```

### Task 2: Homepage link

**Files:**
- Modify: `index.html` (the `projects-viewall` paragraph in the Featured Projects section, around line 35)

**Interfaces:**
- Consumes: `/experience/` from Task 1.

- [ ] **Step 1:** Add `<p class="projects-viewall"><a href="{{ '/experience' | relative_url }}">Experience →</a></p>` right after the projects `viewall` paragraph, outside its `if` so that it shows whenever the Featured section renders.
- [ ] **Step 2:** Build, then run `grep -o 'href="/experience">Experience →' _site/index.html`. Expected: one match.
- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: link experience page from homepage"
```

Also commit `_docs/` (spec + plan) with the first task's commit, or separately as `docs: add work experience design and plan`.
