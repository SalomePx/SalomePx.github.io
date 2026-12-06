# salomepx.github.io

Personal academic website of Salomé Papereux, PhD student in computer vision for biomedical imaging at Inria Lyon.

Live at **https://salomepx.github.io**. Built with [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) starter (MIT license), deployed by GitHub Actions to the `gh-pages` branch.

## Where to edit

| What | File |
| --- | --- |
| Bio, photo, subtitle | `_pages/about.md`, `assets/img/prof_pic.jpg` |
| Publications | `_bibliography/papers.bib` (figure in `assets/img/publication_preview/`) |
| Talks & events | `_data/talks.yml` |
| News | `_news/*.md` |
| CV (PDF shown on /cv/) | `assets/pdf/cv.pdf` (LaTeX source: `cv-source/CV-web.tex`) |
| Social links | `_data/socials.yml` |
| Colors and small style tweaks | `_sass/_themes.scss` |
| Publication card layout | `_layouts/pub.liquid` |

Every push to `main` rebuilds and redeploys the site (see `.github/workflows/deploy.yml`).

## Local preview

```bash
bundle install
bundle exec jekyll serve   # http://127.0.0.1:4000
```
