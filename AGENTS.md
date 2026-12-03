# Agent guidance

This is a static Jekyll site; there is no JavaScript build step. Follow the existing Liquid, HTML, and Markdown patterns and keep changes focused on the request. Site-wide markup belongs in `_layouts/default.html`.

For validation, run `bundle exec jekyll build` after changes to Jekyll templates or site content; skip builds for documentation-only changes. Run `git diff --check` to catch whitespace errors. Avoid unrelated checks and dependency installation; if the build cannot run because required gems are missing, report that rather than spending time installing them.
