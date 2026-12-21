# Michael Norrington — Design Direction

This website is a vibe-coded experiment using Claude.

A small Jekyll site, built and hosted for free by GitHub Pages.
You edit it with markdown (`.md`) files, either on github.com or on your computer.

## What's where

```
index.md                 Homepage introduction (markdown)
_thinking/               One .md file per article; these build the "Thinking" list
_layouts/home.html       Homepage template (intro + Thinking list)
_layouts/article.html    Article template (Back link, title, date, content)
_includes/analytics.html Google Tag Manager (head part)
_includes/analytics-body.html Google Tag Manager (noscript part, after <body>)
_includes/figure.html    Full-width image with caption, for use in articles
_includes/head.html      Shared <head> (fonts, styles, analytics)
_includes/footer.html    Shared footer
css/style.css            Original stylesheet (unchanged)
css/markdown.css         Small additions so markdown keeps the original layout
images/                  Images (profile photo; add your own here)
_config.yml              Site settings (analytics ID, base URL)
archive/                 The original site files (not published)
```

## Add a new article

1. In the `_thinking` folder, create a new file, e.g. `my-new-article.md`
   (on github.com: open the `_thinking` folder → **Add file → Create new file**).
   The file name becomes the web address: `/thinking/my-new-article/`.
2. Start it with this block, then write the article in markdown underneath:

   ```markdown
   ---
   title: My New Article
   date: 2026-01-15
   order: 12
   description: One sentence summary, used by search engines.
   ---

   First paragraph.

   Second paragraph. Leave a blank line between paragraphs.

   {% include figure.html src="/images/my-picture.jpg" alt="What the image shows" caption="Figure 1: Caption text." %}

   ## A subheading

   More text, **bold**, *italic*, [a link](https://example.com).
   ```
3. Commit. The article gets its own page, and a link appears in the
   "Thinking" list on the homepage.

**Dates:** the `date:` line sets the date shown on the homepage list and the
article page. Change it to any date you like, written as `YYYY-MM-DD`
(e.g. `2024-06-01`). Only the month and year are shown ("June 2024").

**Order of the list:** links are sorted by `order`. Give a new article the next
number up (currently 12) to put it at the end of the list. You can renumber
articles to reorder them.

**Images:** upload them to the `images` folder and use `/images/file-name.jpg`
in the `figure` line, or use a full `https://` address.

**Sharing preview:** when a link is shared in Slack, LinkedIn, iMessage etc.,
it shows `images/og-image.png` (1200×630) with the page title and description.
To give one article its own preview picture, add `image: /images/my-image.png`
to its front matter (ideally 1200×630). Browser tab icons are
`images/favicon.png`, `images/apple-touch-icon.png` and `images/icon-512.png`.

## Analytics (Google Tag Manager)

Every page loads the Google Tag Manager container set in `_config.yml`:
`google_tag_manager: "GTM-5724F777"`. Change the ID there to use another
container, or empty it (`""`) to switch tracking off.

What gets tracked is set up in Tag Manager (tagmanager.google.com), not here:
add a **Google tag** with your GA4 Measurement ID (`G-…`), trigger it on
**All Pages** (Initialization – All Pages is best), and **Publish** the container.

The code is in `_includes/analytics.html` (top of `<head>`) and
`_includes/analytics-body.html` (right after `<body>`).

## Publish on GitHub Pages

The free address for a GitHub account is `https://<username>.github.io`
(GitHub Pages doesn't use `www.`). For `https://michaelnorrington.github.io`,
your GitHub username must be `michaelnorrington`.

1. On github.com, create a **public** repository named exactly
   `<your-username>.github.io` (e.g. `michaelnorrington.github.io`).
2. Upload everything in this folder (including the folders starting with `_`)
   to the repository, or push it with git.
3. In the repository, go to **Settings → Pages**. Under *Build and deployment*,
   set Source to **Deploy from a branch**, Branch **main**, folder **/ (root)**, and save.
4. After a minute or two the site is live at `https://<your-username>.github.io`.
   Each later commit rebuilds it automatically; the **Actions** tab shows progress and any build errors.

If you use a repository with any other name (e.g. `design-direction`), the site will be at
`https://<your-username>.github.io/design-direction/`, and you must set `baseurl: "/design-direction"` in `_config.yml`.

A custom domain (e.g. `www.michaelnorrington.com`) can be added later under
Settings → Pages → Custom domain, once you own that domain.

## Preview on your computer (optional)

Requires Ruby and Bundler:

```bash
bundle install
bundle exec jekyll serve
```

Then open http://127.0.0.1:4000.
