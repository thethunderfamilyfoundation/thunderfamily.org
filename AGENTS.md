# Agent guidance

This is a static Jekyll site; there is no JavaScript or Node build step. Use Ruby 3.4.x and the Bundler version recorded in `Gemfile.lock`. For local preview, run `bundle exec jekyll serve` and open `http://127.0.0.1:4000`.

Follow the existing Liquid, HTML, and Markdown patterns and keep changes focused on the request. Site-wide markup belongs in `_layouts/default.html`.

For validation, run `bundle exec jekyll build` after changes to Jekyll templates or site content; skip builds for documentation-only changes. Run `git diff --check` to catch whitespace errors. GitHub Actions builds with `JEKYLL_ENV=production` and temporary GitHub Pages URL/base-path settings; its pull request build does not deploy. Avoid unrelated checks and dependency installation; if the build cannot run because required gems are missing, report that rather than spending time installing them.
