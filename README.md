# zhexin1904.github.io

Personal academic website, built with Jekyll (a trimmed-down
[academicpages](https://github.com/academicpages/academicpages.github.io) /
Minimal Mistakes theme) and served by GitHub Pages. Pushing to `main` updates
the live site in a minute or two.

## Where to edit things

| What                                   | File                                   |
|----------------------------------------|----------------------------------------|
| Intro, research outline, news          | `_pages/about.md` (the home page)      |
| Publications                           | one file per paper in `_publications/` |
| Publication images                     | `images/publications/`                 |
| Name, photo, sidebar links             | `_config.yml` (`author:` section)      |
| Top menu links                         | `_data/navigation.yml`                 |
| CV page (hidden for now)               | `_pages/cv.md`                         |
| Publication look: image size, colors   | `_sass/_publications.scss`             |
| Publication block HTML                 | `_includes/publication-single.html`    |
| Overall page width                     | `$site-max-width` in `_sass/_variables.scss` |

## Project layout

```
_config.yml          site settings and sidebar profile
_data/navigation.yml top menu
_pages/              about.md (home), cv.md, 404.md
_publications/       one .md file per paper
_includes/           HTML pieces (publication list, sidebar, header, footer)
_layouts/            page templates: single (home), archive (CV), default
_sass/               styles; _publications.scss is the custom part
assets/              compiled CSS entry point, JS bundle, icon fonts
images/              profile photo and publication figures
```

## Adding a publication

Copy any file in `_publications/` and edit the fields. Papers are listed newest
first by `date`, on both the home page and `/publications/`.

```yaml
---
title: "Paper title"
authors: "Zhexin Xu, Co Author, David M. Rosen"   # "Zhexin Xu" is bolded automatically
venue: "ICRA"
year: 2026
date: 2026-01-01        # release date (e.g. arXiv); newest first
selected: true          # true = highlighted block, shown first by default
image: "my-figure.png"  # in images/publications/, or "" for none
paper: ""               # link to the published PDF
arxiv: ""               # arXiv link
code: ""                # GitHub URL, or text like "Code coming soon"
video: ""               # video link
website: ""             # project page (shown as "Project Page")
award: ""               # e.g. "Best Paper Award"
note: ""                # extra last line, markdown links allowed, e.g. "Merged into [GTSAM](https://gtsam.org/)"
---
```

Leave a field as `""` to hide its link.

## Run locally

```bash
bundle install
bundle exec jekyll serve --config _config.yml,_config.dev.yml   # http://localhost:4000
```
