# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install Ruby dependencies
bundle install

# Serve locally with live reload (http://localhost:4000)
bundle exec jekyll serve --livereload

# Build static site to _site/
bundle exec jekyll build

# Build including draft posts
bundle exec jekyll serve --drafts
```

Builds need a UTF-8 locale (e.g. `LANG=C.UTF-8`); al-folio's core plugin fails on non-ASCII content otherwise.

## Architecture

This is a Jekyll 4 static site using the [al-folio](https://github.com/alshedivat/al-folio) theme, installed as gems (`al_folio_core` plus the `al_*` plugin gems pinned in the `Gemfile`). Source Markdown files are compiled to `_site/` (not committed).

**Key configuration:** `_config.yml` (copied from the al-folio starter): site metadata, author name, enabled features (dark mode, search, math, ImageMagick are toggled here), plugins and collections.

**Pages** live in `_pages/` (`about.md` is the home page at `/`). Navigation is generated from pages with `nav: true`, ordered by `nav_order`.

**Collections:**
- `_projects/`: portfolio project pages. Front matter: `title`, `description` (card text), `img` (card thumbnail), `importance` (sort order), `permalink`.
- `_posts/`: blog posts (`layout: post`), listed on `/blog/`.

**Social links** shown on the about page are in `_data/socials.yml`. The profile photo is `assets/img/birdpicture.avif`; favicons are in `assets/favicon/` and referenced from `_config.yml` (`icon`, `apple_touch_icon`).

**Resume** is a git submodule at `/resume/` (LaTeX source + compiled PDFs). Update it with `git submodule update --remote resume`.

**Course slides** (`cpsc213/`) are stored as raw PDF and Keynote files. The listing page is `_pages/cpsc213.md`.

**Assets** use `.avif` format for images.
