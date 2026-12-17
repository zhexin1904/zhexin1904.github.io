# zhexin1904.github.io

Personal academic website (Jekyll, based on the academicpages / Minimal Mistakes theme), served by GitHub Pages.

## Where to edit things

| What                          | File                                  |
|-------------------------------|---------------------------------------|
| Intro, news (home page)       | `_pages/about.md`                     |
| Research outline (home page)  | `_pages/about.md`                     |
| CV page (hidden for now)      | `_pages/cv.md`                        |
| Top navigation links          | `_data/navigation.yml`                |
| Name, avatar, sidebar links   | `_config.yml` (`author:` section)     |
| Publications                  | one file per paper in `_publications/`|
| Publication images            | `images/publications/`                |
| Publication look / colors     | `_sass/_publications.scss`, `_includes/publication-single.html` |

## Adding a publication

Copy any file in `_publications/` and edit the fields. Papers are listed newest
first by `date`, on both the home page and `/publications/`.

```yaml
---
title: "Paper title"
authors: "Zhexin Xu, Co Author, David M. Rosen"   # "Zhexin Xu" is bolded automatically
venue: "ICRA"
year: 2026
date: 2026-01-01        # used only for ordering
selected: true          # true = highlighted block, shown first by default
image: "my-figure.png"  # in images/publications/, or "" for none
paper: ""               # link to the published PDF
arxiv: ""               # arXiv link
code: ""                # GitHub URL, or text like "Code coming soon"
video: ""
website: ""
award: ""               # e.g. "Best Paper Award"
note: ""                # extra last line, markdown links allowed, e.g. "Merged into [GTSAM](https://gtsam.org/)"
---
```

Leave a field as `""` to hide its link.

## Run locally

```bash
bundle install
bundle exec jekyll serve   # http://localhost:4000
```
