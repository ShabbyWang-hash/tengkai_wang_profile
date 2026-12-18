# tengkai_wang_profile

Personal homepage and blog, built by GitHub Pages with Jekyll. Live at https://shabbywang-hash.github.io/tengkai_wang_profile/ (base path `/tengkai_wang_profile`).

## Component library (keep it up to date)

Reusable UI lives in `_includes/components/`, one file per component, each starting with a comment that lists its params. Styles are in `style.css`. The catalog page `components/index.html` (served at `/components/`, noindex, not in the menu) shows every component live with its usage line.

Whenever a UI change is made:
- If the new or changed markup could be reused, make it (or update) a component in `_includes/components/` and use the include on the page instead of copying markup.
- Add or update its entry in `components/index.html`: name, file path, one-line description, a live demo, and the usage line inside `{% raw %}`. Write `<` and `>` in that usage code as `&lt;` and `&gt;`, or the browser renders the tags instead of showing them.
- Add one line to the Changelog section at the bottom of that page, with the date.

## Conventions

- Commit as `ShabbyWang-hash <ShabbyWang-hash@users.noreply.github.com>`. Stage files by name, never `git add -A`: the owner keeps unfinished drafts in `_posts/` that must not be pushed.
- Bump the `?v=N` on `style.css` in both `index.html` and `_layouts/default.html` when the CSS changes.
- Posts: `_posts/YYYY-MM-DD-slug.md` with front matter `title`, `description`, `tags`, optional `math: true`. Never edit the text of a post unless asked.
- Papers read: `_papers/slug.md` (served at `/papers/slug/`) with front matter `title` (the paper's title), `description` (one-line takeaway), `date` (shown on the card), `authors`, `venue`, `org`, `paper`, `project`, `code`, `tags`, optional `heading` (title of the notes), `lang`, `math`. Leave the body empty for a paper without notes. Math is written as `$$...$$`, inline and display.
- Desktop is the primary target; check the live site at 1280px after each push.
