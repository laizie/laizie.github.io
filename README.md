# laidenz.com

Personal site and portfolio for Laiden Ziegler, built with Jekyll and the [Hydejack](https://hydejack.com/) theme.

## Where things live

- `index.html`: home page (hero, current work, selected projects, experience)
- `_data/projects.yml`: every project card on the home and projects pages
- `_projects/*.md`: the full write-up for each project
- `_includes/experience.html`: experience timeline (used on home and About)
- `_sass/my-inline.scss`: all custom styling, with light and dark mode tokens
- `_data/resume.yml` and `assets/resume.pdf`: the resume on `/resume/`. Both are generated, so don't edit them here. After rebuilding the resume in `resume-redo`, run `python3 scripts/sync-resume.py`

## Adding a project

1. Add an entry to `_data/projects.yml` (set `featured: true` to show it on the home page).
2. Create `_projects/<id>.md` and put `{% include project-meta.html id="<id>" %}` at the top.

## Running locally

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.
