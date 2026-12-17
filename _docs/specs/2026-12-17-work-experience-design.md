# Work experience page — design

## Intent
A standalone page where recruiters can see Mattia's career at a glance. It is
lighter than Projects: no per-job pages, no banners, just who / what / when.

## Goals, non-goals
- Goal: one page at `/experience/` that can be read in seconds, newest first.
- Goal: adding or editing a job is a few lines in one file.
- Non-goal: a page per job, or long write-ups.
- Non-goal: syncing with LinkedIn automatically (LinkedIn has no public API for
  this, and GitHub Pages can't fetch at build time). The data is a one-time
  import, then kept up to date by hand.
- Anti-goal: something that looks like the project cards (too heavy to skim).

## Approaches
- **A. `_data/experience.yml` + one page (chosen).** One file, compact rows,
  simplest to maintain.
- B. `_experience/` collection, like Projects. Consistent, but many files and a
  page-per-job structure that isn't needed.
- Rejected: reusing `project-card.html`. Built for logos, banners and "View
  project" links, which is too much for skimming.

## Data: `_data/experience.yml`
One entry per position:

```yaml
- company: "Contents.com"
  role: "Full Stack Developer"
  type: "full-time"        # full-time | part-time | freelance | temp
  start: "2024-04"         # YYYY-MM
  end:                     # "YYYY-MM", empty = Present
  location: "Remote"
  summary: ""              # optional, 1–2 lines
  url: ""                  # optional company site
  project: ""              # optional slug in _projects/ → links its page
```

Imported from LinkedIn on 2026-12-17 (12 positions, translated to English).
None of the positions have a description on LinkedIn, so `summary` starts out
empty.

## Page: `experience/index.html`
- `layout: default`, `header_size: small`, with a header styled like the
  Projects header (title + lede).
- **Main roles** (full-time / part-time: Contents.com, Everli, Key2, Donkey
  Commerce) as full rows: role, company (linked if `url`), dates
  (`Apr 2024 – Present`), location, type pill, and summary if set.
- **Freelance & short engagements** (everything else) in a compact list below,
  one line each: role · company · dates. Links to the project page if `project`
  is set (Billover, Sii come Bill Magazine, Jongo already exist in
  `_projects/`).
- Sorted newest first by `start` in Liquid.
- Styling reuses the existing tokens and pill classes in `style.scss`, and
  works in dark mode.

## Discoverability
The site header has no nav. Add an "Experience →" link on the homepage next to
"View all projects →".

## Left to the builder
Exact spacing and typography, within the existing design tokens.
