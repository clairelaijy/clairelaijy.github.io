# Jiaying Lai's website

[Visit the website](https://clairelaijy.github.io/)

A personal academic website built with Jekyll and hosted on GitHub Pages.

## Edit content

| Content | File |
| --- | --- |
| Home and biography | `index.md`, `about.md` |
| Research interests (used on both Home and Research) | `_themes/*.md` |
| Projects | `_works/*.md` |
| CV | `cv.md`, `assets/Jiaying_Lai_CV.pdf` |
| Contact and site settings | `contact.md`, `_config.yml` |
| Navigation | `_data/navigation.yml` |
| Layout and styling | `_layouts/`, `_includes/`, `_sass/` |

In project files, set `featured: true` to show a project on Home. Use `published: false` for drafts. In research files, `order` controls display order and `related_work` is the project filename without `.md`.

Changes to the default branch are published by GitHub Pages.

## Preview locally

With Ruby and Bundler installed:

```sh
bundle install
bundle exec jekyll serve
```

Open [localhost:4000](http://localhost:4000).
