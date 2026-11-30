## Mrinal Chandra Sarkar

The source repository for [mrinalcs.github.io](https://mrinalcs.github.io), a personal website and blog featuring articles, personal projects, and other work.

## Features

- Blog posts with tag pages, yearly and monthly archives, search, tables of contents, RSS feed, and sitemap
- Automatic tag additions from `_data/add-tags.yml` and descriptions from `_data/tags.yml`
- Project showcase, photo gallery, and statistics-related pages
- Git-based `date` and `last_modified_at` metadata in production builds
- Nested post assets copied to the corresponding post destination
- Responsive image dimensions added automatically during HTML rendering
- Production HTML cleanup, external-link handling, table wrapping, and image-to-figure conversion
- Custom redirects from `_data/redirects.yml`, configurable layouts, includes, and Sass styles




## Local setup

### Prerequisites

- Ruby 3.3 or a compatible Ruby version
- Bundler
- Make sure the Ruby executable is available in your `PATH`

Install Bundler and the project dependencies:

```bash
gem install bundler
bundle install
```

### Run the website

```bash
bundle exec jekyll serve
```

Open <http://localhost:4000>. Jekyll watches the source files and rebuilds the site when files change.

Useful variants:

```bash
bundle exec jekyll serve --livereload
bundle exec jekyll serve --drafts
bundle exec jekyll serve --future
bundle exec jekyll serve --incremental --profile
bundle exec jekyll clean
bundle exec jekyll build
```

The production build can be generated with:

```bash
JEKYLL_ENV=production bundle exec jekyll build
```

## Writing posts

Add published posts to `_posts/` using the `YYYY-MM-DD-post-title.md` filename format. Posts may also be organized in dated subdirectories such as `_posts/2026/nov/`.

Place works-in-progress in `_drafts/` and preview them with `bundle exec jekyll serve --drafts`.

Posts use front matter such as:

```yaml
---
title: "Post Title"
description: "Short description"
image: "post-image.jpg"
date: 2026-11-30
tags: [stat, project] 
---

Post content begins here.
```

## Repository structure

```text
_config.yml       Jekyll configuration
_data/            YAML data for tags, photos, redirects, and captions
_drafts/          Unpublished draft posts
_includes/        Reusable Liquid partials
_layouts/         Page and post layouts
_pages/           Static and generated-style pages
_plugins/         Custom Ruby Jekyll plugins
_posts/           Published blog posts
_sass/            Sass partials
assets/           Images, styles, scripts and other assets
.github/workflows Deploys the site to GitHub Pages
```

## Deployment

Changes pushed to the `main` branch trigger the GitHub Actions workflow in `.github/workflows/jekyll.yml`. The workflow builds the site in production mode and deploys it to GitHub Pages.

The workflow runs automatically after pushes and on a daily schedule, or it can be started manually with **Actions > Deploy site > Run workflow**.
