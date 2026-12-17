# Skills Network Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a YAML-driven network linking skills, jobs and projects. It adds a `/skills/` page, skill chips on experience rows and project pages, and a slimmed-down homepage.

**Architecture:** `_data/skills.yml` owns the skill↔job and skill↔project edges through `id`, `jobs` and `projects`. `_data/experience.yml` owns the job↔project edge through `project`, and each job gains an `id`. Every page and include derives its links by looping over those two files. No link is ever stored anywhere else.

**Tech Stack:** Jekyll 3.9 (github-pages gem), Liquid 4, plain CSS in `assets/css/app.css`.

**Spec:** `_docs/specs/2026-12-17-skills-network-design.md`. The mapping table there is binding.

## Global Constraints

- Build with `LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8 bundle exec jekyll build`. A pre-existing Faraday retry warning can be ignored.
- The network lives in YAML only. Project front matter is not touched. Never hardcode a skill, job or project link in a page or include.
- Every row of new UI is an adaptable include with a leading `{%- comment %}` documenting its params and defaults, the same pattern as `_includes/project-card.html` and `_includes/experience-item.html`.
- Colors come only from `--color-*` tokens, so dark mode works unchanged.
- An empty string in an optional YAML field behaves like an absent one.
- Liquid lookups use explicit `for` loops with `contains`. Don't rely on `where_exp` seeing outer variables.
- Copy is in English and sentence case.
- There's no test framework. A "test" means building the site and grepping `_site/`. Data checks use `ruby -ryaml -e`.
- Commits end with `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`. Stage only the task's files and leave untracked `_posts/` alone.

## Review Focus

1. **A skill id typo in YAML** (e.g. `jobs: ["evrli"]`). The page still builds and that link is silently missing. Task 1's data check catches it now. The YAML header comment tells the owner how to re-run that check.
2. **A job or project with zero skills.** The chip list must render nothing: no empty `<ul>` and no "Skills" label. Task 2 and Task 4 grep for this.
3. **A skill with no jobs, or no projects** (`csharp` has no projects, `ruby` has no jobs). Its section omits that list entirely instead of showing an empty heading. Task 3 greps for this.
4. **A project worked on by two jobs** (sii-come-bill-magazine ← sii-come-bill-2020 and sii-come-bill-2023). "Worked on as" must list both. Task 4 greps for this.
5. **An anchor collision.** Job ids and skill ids live on different pages, so ids only need to be unique within their own file. Task 1's check asserts there are no duplicates.

---

### Task 1: Network data

**Files:**
- Modify: `_data/skills.yml` (full rewrite)
- Modify: `_data/experience.yml` (add `id` to each entry and document it in the header)

**Interfaces:**
- Produces: `site.data.skills`, a list of groups `{title, skills: [{id, emoji, name, description, jobs: [job id], projects: [project slug]}]}`. `site.data.experience[*].id` is a kebab-case string.

- [ ] **Step 1: Add `id` to every job in `_data/experience.yml`.** Use these values: Contents.com `contents`, Jongo.it `jongo`, Everli `everli`, Billover 3.0 `billover`, Sii come Bill Magazine 2023-09 `sii-come-bill-2023`, Pretty Psycho Things `pretty-psycho-things`, Key2 `key2`, Donkey Commerce `donkey-commerce`, Sii come Bill Magazine 2020-08 `sii-come-bill-2020`, FoodHub `foodhub`, Creact Digital Agency `creact`, Gruppo Sincrono `gruppo-sincrono`. Document `id` in the header as "required, unique, kebab-case; used as the anchor on /experience/ and referenced from _data/skills.yml".
- [ ] **Step 2: Rewrite `_data/skills.yml` from the spec's mapping table.** Expand the shorthands (CORE, WP) into explicit lists. Keep the three existing group titles verbatim, in this order, with skills in this order:
  - **Languages & Frameworks:** javascript, php, csharp, go, ruby, html-css, wordpress
  - **Tools & Infrastructure:** docker, aws, rabbitmq, databases, seo
  - **Concepts, Architectures & Design Patterns:** event-driven-design, domain-driven-design, restful-api-design, graphql, solid, kiss, leadership

  Every skill already on the homepage keeps its existing emoji and description, updated only where the spec renames it. Names:
  - "JavaScript, TypeScript"
  - "PHP, Laravel, Symfony"
  - "C#, .NET"
  - "Go (Hugo)"
  - "Ruby (Rails, Jekyll)"
  - "HTML + CSS"
  - "WordPress"
  - "Docker"
  - "AWS Cloud"
  - "RabbitMQ"
  - "Databases"
  - "SEO"
  - "Event-Driven Design"
  - "Domain-Driven Design"
  - "RESTful API Design"
  - "GraphQL"
  - "SOLID"
  - "KISS"
  - "Leadership"

  New skills (HTML + CSS, WordPress, Databases, SEO, Leadership) get an emoji and a short description in the same tone.

  `html-css` lists all 12 job ids and every `_projects/*.md` slug except `tapi-js` and `_TEMPLATE`.

  The header comment documents the fields and the one-liner check from Step 3, so the owner can re-run it.
- [ ] **Step 3: Run the integrity check.** Expected output: `ok 19 skills`.

```bash
ruby -ryaml -e 'e=YAML.load_file("_data/experience.yml"); jobs=e.map{|j|j["id"]}; projs=Dir["_projects/*.md"].map{|f|File.basename(f,".md")}-["_TEMPLATE"]; sk=YAML.load_file("_data/skills.yml").flat_map{|g|g["skills"]}; ids=sk.map{|s|s["id"]}; abort "dup job ids" if jobs.uniq!=jobs || jobs.include?(nil); abort "dup skill ids" if ids.uniq!=ids; bad=sk.flat_map{|s|(s["jobs"]||[])-jobs+(s["projects"]||[])-projs}; abort "unknown refs: #{bad}" unless bad.empty?; puts "ok #{sk.size} skills"'
```

- [ ] **Step 4: Spot-check the mapping against the spec.** Use `ruby -ryaml -e` to print each skill's id with its jobs and projects counts. Expected (jobs/projects):
  - javascript 2/8
  - php 3/1
  - csharp 1/0
  - go 1/1
  - ruby 0/1
  - html-css 12/13
  - wordpress 6/3
  - docker 4/4
  - aws 4/4
  - rabbitmq 4/4
  - databases 4/4
  - seo 7/6
  - event-driven-design 4/4
  - domain-driven-design 4/8
  - restful-api-design 4/4
  - graphql 4/4
  - solid 4/8
  - kiss 4/8
  - leadership 9/5
- [ ] **Step 5: Build.** The site still builds, and the homepage still renders the old grid, since `skill-card.html` ignores the new fields.
- [ ] **Step 6: Commit.** `feat: model skills network in YAML`

### Task 2: Skill chips and experience anchors

**Files:**
- Create: `_includes/skill-chip.html`, `_includes/skill-chips.html`
- Modify: `_includes/experience-item.html`, `assets/css/app.css`

**Interfaces:**
- Consumes: Task 1 data.
- Produces:
  - `{% include skill-chip.html skill=skill %}` renders `<a class="skill-chip" href="/skills/#<id>">emoji name</a>`.
  - `{% include skill-chips.html job_id="…" %}` or `{% include skill-chips.html project_slug="…" %}` renders `<ul class="skill-chips">` with one `<li>` per matching skill, in YAML order. It renders nothing at all when nothing matches.
  - Experience rows carry `id="<job id>"`.

- [ ] **Step 1: Build and confirm nothing exists yet.** `grep -c 'skill-chip' _site/experience/index.html` → 0.
- [ ] **Step 2: Implement `skill-chips.html`.** Capture matching skills by looping over groups and their skills, testing `skill.jobs contains include.job_id` or `skill.projects contains include.project_slug`. Output the `<ul>` only if the capture is non-blank. Implement `skill-chip.html` using `relative_url` on `/skills/`, then append `#id`.
- [ ] **Step 3: Update `experience-item.html`.** Add `id="{{ include.job.id }}"` to both `<li>` forms, only when the id is set and non-empty. In the full form only, after the meta paragraph, add `{% include skill-chips.html job_id=include.job.id %}`. Gate it behind a new param, `show_skills`, which defaults to true. Document the param in the leading comment.
- [ ] **Step 4: Add CSS.** `.skill-chips` is a flex-wrap list with no bullets and a small gap. `.skill-chip` is styled like `.project-tag` (mono font, small, pill), with a `--color-*` text color and a light surface background. Hover uses `--color-accent`.
- [ ] **Step 5: Build and check.**
  - `grep -c 'class="skill-chips"' _site/experience/index.html` → 4, one per main role.
  - `grep -o 'id="sii-come-bill-2020"' _site/experience/index.html` → 1.
  - `grep -o 'href="/skills/#databases"' _site/experience/index.html | wc -l` → 4.
  - `grep -c '<ul class="skill-chips">\s*</ul>' _site/experience/index.html` → 0.
- [ ] **Step 6: Commit.** `feat: show skill chips and anchors on experience rows`

### Task 3: Skills page

**Files:**
- Create: `skills/index.html`, `_includes/skill-section.html`
- Modify: `assets/css/app.css`

**Interfaces:**
- Consumes: Task 1 data, and job anchors `/experience/#<job id>` from Task 2.
- Produces: `/skills/`, with one `<section id="<skill id>">` per skill. Task 2's chips link to these anchors.

- [ ] **Step 1: Build and check that `_site/skills/index.html` doesn't exist.**
- [ ] **Step 2: Implement `skill-section.html` with param `skill=`.**
  - Render `<section class="skill-section" id="{{ skill.id }}">` with an `h3` holding the emoji and name, then the description.
  - **Experience list:** jobs from `site.data.experience | sort: "start" | reverse` whose `id` is in `skill.jobs`. Each item reads `role · company`, linking to `{{ '/experience/' | relative_url }}#{{ job.id }}`.
  - **Projects list:** `site.projects | sort_natural: "title"` filtered to those whose `slug` is in `skill.projects`. Each item is the title, linking to `project.url | relative_url`.
  - Capture each list. If a capture is blank, omit its sub-heading as well.
  - Document `show_jobs` and `show_projects` params (both default true) in the leading comment.
- [ ] **Step 3: Implement `skills/index.html`.**
  - Front matter: `layout: default`, `title: "Skills"`, `description: "What I work with, and where I've used it."`, `header_size: small`.
  - Header: `projects-header` with an h1 and the lede, then a `projects-jump` nav linking to each group (`#{{ group.title | slugify }}`). Each link shows the group's skill count in `projects-jump-count`.
  - Per group: `<div class="project-group" id="{{ group.title | slugify }}">`, using the `project-group-header` and `project-group-title` h2 pattern from `projects/index.html`, then one `skill-section` per skill.
- [ ] **Step 4: Add CSS** for `.skill-section` (spacing and divider, using tokens) and its two small lists.
- [ ] **Step 5: Build and check `_site/skills/index.html`.**
  - `grep -c 'class="skill-section"'` → 19.
  - `grep -o 'id="databases"'` → 1.
  - `grep -o 'href="/experience/#key2"' | wc -l` → 12. Key2 appears under csharp, html-css, docker, aws, rabbitmq, databases, event-driven-design, domain-driven-design, restful-api-design, graphql, solid and kiss.
  - The csharp section contains no "Projects" sub-heading. Check with `awk` between `id="csharp"` and the next `skill-section`.
  - The ruby section contains no "Experience" sub-heading.
- [ ] **Step 6: Commit.** `feat: add skills page`

### Task 4: Project pages

**Files:**
- Modify: `_layouts/project.html`, `_includes/project-card.html`, `assets/css/app.css` (only if needed)

**Interfaces:**
- Consumes: `skill-chips.html` from Task 2, and `site.data.experience[*].project` and `.id`.

- [ ] **Step 1: Update `_layouts/project.html`.** Inside `.project-hero-inner`, after the meta paragraph, add `{% include skill-chips.html project_slug=page.slug %}`. Below it, capture the jobs whose `project` equals `page.slug`, newest first. If any exist, render `<p class="project-worked-as">Worked on as ` followed by the links joined with ", ". Each link reads `role, year(s)` and points to `/experience/#<id>` (e.g. "Web Developer, 2023").
- [ ] **Step 2: Add `show_skills` to `project-card.html`.** It's opt-in (`include.show_skills == true`), off by default, and renders `skill-chips` inside the meta column. Document it in the leading comment. No page passes it yet.
- [ ] **Step 3: Build and check.**
  - `_site/projects/regula/index.html` contains `href="/skills/#php"` and no `project-worked-as`.
  - `_site/projects/sii-come-bill-magazine/index.html` contains two `/experience/#sii-come-bill-20` links.
  - `_site/projects/index.html` contains no `skill-chips`, since cards are unchanged.
- [ ] **Step 4: Commit.** `feat: show skills and related experience on project pages`

### Task 5: Homepage cleanup

**Files:**
- Modify: `index.html`, `assets/css/app.css` (remove `.skill-card` and `.skill-list` rules no longer used)
- Delete: `_includes/skill-card.html`

- [ ] **Step 1: Remove the skills grid section from `index.html`, and the standalone Experience section.** After the Featured Projects `{%- endif %}`, add one unconditional `<section>` with `<p class="projects-viewall">` holding two links: `Skills →` (`/skills`) and `Experience →` (`/experience`). Separate them with a space, or use two `<p>`s matching the existing style.
- [ ] **Step 2: Delete `_includes/skill-card.html`.** Remove the CSS rules only it used: `.skill-card`, `.skill-card-title`, `.skill-list`, `.skill-emoji` and `.skill-descr`. Run `grep -rn` across `_includes _layouts *.html skills experience projects` to confirm nothing else uses them first.
- [ ] **Step 3: Build and check.**
  - `grep -c 'skill-card' _site/index.html` → 0.
  - `grep -o 'href="/skills">Skills →' _site/index.html` → 1.
  - `grep -o 'href="/experience">Experience →' _site/index.html` → 1.
  - The build output shows no "Could not locate the included file".
- [ ] **Step 4: Visual check in the browser:** home, `/skills/`, `/experience/` and one project page, in light and dark.
- [ ] **Step 5: Commit.** `feat: replace homepage skills grid with links`
