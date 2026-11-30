# tengkai_wang_profile

Personal homepage and blog. GitHub Pages builds it with Jekyll; nothing needs to be installed locally.

Live at: https://shabbywang-hash.github.io/tengkai_wang_profile/

- `index.html` — the homepage
- `style.css` — all styling, light and dark mode
- `_posts/` — blog posts in Markdown
- `assets/blog/` — images used in posts

## Writing a post

1. Create `_posts/YYYY-MM-DD-short-title.md`. The file name becomes the URL: `/blog/short-title/`.
2. Start the file with:

   ```yaml
   ---
   title: My Post Title
   description: One sentence shown in the blog list and in search results.
   tags: [3d-vision, notes]
   math: true   # only if the post uses $...$ or $$...$$
   ---
   ```

3. Put images in `assets/blog/` and link them as `![alt text](/tengkai_wang_profile/assets/blog/figure.png)`.
4. Commit and push. The site rebuilds in about a minute.
