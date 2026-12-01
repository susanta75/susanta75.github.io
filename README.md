# susanta75.github.io

Source for my academic homepage, <https://susanta75.github.io>, built with [al-folio](https://github.com/alshedivat/al-folio) v1.2 (Jekyll).

The theme's code ships as Ruby gems, so this repository only holds content and settings. Day to day you edit Markdown, YAML and BibTeX files; you never need to touch theme code.

## Everyday tasks

| I want to…                         | Edit this                                                                                     |
| ---------------------------------- | --------------------------------------------------------------------------------------------- |
| Write a blog post                  | Copy a template from `_drafts/` into `_posts/` (steps below)                                  |
| Add a news item                    | Add a file to `_news/` (copy any existing one and change the date and text)                   |
| Add or update a publication        | `_bibliography/papers.bib`                                                                    |
| Change a publication badge colour  | `_data/venues.yml`                                                                            |
| Edit my bio or research interests  | `_pages/about.md`                                                                             |
| Change my photo                    | Replace `assets/img/prof_pic.jpg`                                                             |
| Update the CV page                 | `_data/cv.yml`                                                                                |
| Update the downloadable resume     | Replace `files/susanta-khamrui-resume.pdf` (keep the same file name)                          |
| Add/remove social links            | `_data/socials.yml` (e.g. add `scholar_userid:` once I have a Google Scholar profile)         |
| Update teaching                    | `_pages/teaching.md`                                                                          |
| Change site title, description     | `_config.yml`                                                                                 |

### Writing a blog post

There are two templates in `_drafts/`:

- `paper-note-template.md`: paper summaries (category **Paper Notes**; adds a paper card and a "Cited as" block)
- `experience-template.md`: conferences, workshops, volunteering, internships (category **Experiences**)

1. Copy a template into `_posts/`.
2. Rename it `YYYY-MM-DD-short-name.md`, e.g. `2026-12-22-indoml-2026.md`. The date in the file name is the date shown on the post.
3. Fill in the front matter (`title`, `description`, `categories`, `tags`; plus the `paper:` block for paper notes), then write under the headings.
4. Commit and push. The post appears on the **Blog** page (filterable by category) and in "Latest Posts" on the homepage.

Every post gets a collapsible table of contents built from its `##` and `###` headings (`toc: false` hides it).
Posts support math (`$$ ... $$`), code blocks, images (put them in `assets/img/blog/`) and tables.
To add another category, add it to `_data/blog_categories.yml`.
Keep tags short and consistent (`calibration`, `neurosymbolic`, `conference`, …); each tag gets its own page.

### Adding a publication

Add a BibTeX entry to `_bibliography/papers.bib`. Useful extra fields:

- `abbr = {NeurIPS}`: venue badge (add a colour in `_data/venues.yml`)
- `selected = {true}`: also show it on the homepage
- `pdf`, `code`, `arxiv`, `html`: buttons under the entry
- `bibtex_show = {true}`: adds a "Bib" button

Use `@unpublished` with `abbr = {Under Review}` for papers under review.

## Publishing

Push to `main`. The **Deploy site** GitHub Action builds the site and pushes the result to the `gh-pages` branch, and GitHub Pages serves it. That takes about 4 minutes; check the **Actions** tab if something doesn't appear.

One-time GitHub settings (already needed once when switching to this template):

1. **Settings → Actions → General → Workflow permissions**: *Read and write permissions*.
2. **Settings → Pages → Build and deployment**: Source *Deploy from a branch*, branch **`gh-pages`**, folder `/ (root)`.

## Previewing locally

Needs Ruby (tested with 4.0.5) and ImageMagick (`brew install imagemagick`).

```bash
bundle install
bundle exec jekyll serve --drafts   # http://localhost:4000 ; --drafts also shows the template note
```

## Local customizations (for future reference)

These files intentionally differ from the stock theme:

- `_layouts/blog-post.liquid`: layout of every blog post: meta line, paper card, table of contents, citation block, tags, newer/older links (set for all `_posts/` via `defaults` in `_config.yml`).
- `_pages/blog.md`: the Blog index with category filters (shown at `/blog/`).
- `_includes/blog-styles.liquid`: styles shared by the Blog index and posts; `_data/blog_categories.yml`: the categories.
- `_pages/about.md`: renders news, latest posts and selected publications itself, so they appear in that order.
- `_includes/social-colors.liquid`: brand colours for the social icons on the homepage.
- `_includes/news.liquid`: theme override; news dates show month and year only.
- `_includes/footer.liquid`: theme override; the footer is just "© Copyright YEAR Susanta Khamrui" when `footer_text` is empty.
- `_sass/_variables.scss`, `_sass/_themes.scss`: theme override; light-mode accent is deep blue instead of magenta.

The overrides are tracked in `.al-folio-overrides.yml`. After a theme update (`bundle update`), run `bundle exec al-folio upgrade overrides audit` to see whether any of them need refreshing.
