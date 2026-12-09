# scottmyers.dev

Source for [scottmyers.dev](https://scottmyers.dev), my personal site, built with Jekyll and served by GitHub Pages.

## Run it locally

Needs Ruby 3.x and Bundler.

```bash
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve --livereload      # http://localhost:4000
bundle exec jekyll serve --drafts          # also shows posts in _drafts/
```

The `github-pages` gem pins the same Jekyll and plugin versions GitHub uses, so what you see locally is what goes live.

## Where things are

| What | Where |
| --- | --- |
| Site settings, top navigation | `_config.yml` |
| Project cards (home + /projects/) | `_data/projects.yml` |
| Project pages | `projects/` |
| Blog posts | `_posts/YYYY-MM-DD-title.md` |
| Unpublished drafts | `_drafts/` (not built unless `--drafts`) |
| Layouts and partials | `_layouts/`, `_includes/` |
| Styles (light and dark) | `assets/css/main.css` |
| Images | `assets/blog_images/`, `assets/projects/` |
| Resume | `resume/resume.tex` (source), `resume/resume.pdf` (published) |

## Publishing a draft

Move the file from `_drafts/` to `_posts/` and put the date in front of its name, for example
`_posts/2026-12-15-building-fooderal-reserve.md`.

## Notes

- The site runs no JavaScript. A Content-Security-Policy meta tag in `_includes/head.html` keeps it that way;
  loosen it there if you ever add a script or an embed.
- `_site/` is build output and is ignored. Don't commit it.
