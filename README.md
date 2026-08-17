# Your Quarto Website

A simple 3-page Quarto website: Home, About Me, and Research.

## Structure

```
quarto-site/
├── _quarto.yml      # Site config: title, navbar, domain, footer
├── index.qmd        # Home / landing page
├── about.qmd        # About me page
├── research.qmd     # Research/publications page
├── styles.css        # Custom styling (hero section, profile photo)
└── files/            # Put your CV, papers, slides, and profile photo here
```

## What to update

1. **Domain name & site title** — in `_quarto.yml`, update:
   - `title:` — your name/site title
   - `site-url:` — your actual domain (e.g., `https://www.yourname.com`)
   - `page-footer.center` — copyright text
   - navbar `right` links — email, GitHub, LinkedIn (or remove)

2. **Files** — drop your actual files into the `files/` folder, e.g.:
   - `files/cv.pdf`
   - `files/profile.jpg`
   - `files/paper1.pdf`, `files/paper2.pdf`, etc.
   - `files/talk1.pdf`, etc.

   Then in `index.qmd`, `about.qmd`, and `research.qmd`, update any
   `files/...` links to match your actual filenames. All such spots are
   marked with `<!-- CHANGE ... -->` comments.

3. **Text content** — replace bracketed placeholders like `[Your Name]`,
   `[Field]`, `[Year]` etc. with your real information.

## Preview locally

If you have Quarto installed (https://quarto.org/docs/get-started/):

```bash
quarto preview
```

## Build the site

```bash
quarto render
```

This outputs static HTML into the `docs/` folder (as configured in
`_quarto.yml`), which you can deploy to GitHub Pages, Netlify, or any
static host, and point your custom domain to it.

### Deploying with your domain (quick options)

- **GitHub Pages**: push this repo to GitHub, enable Pages pointing at the
  `docs/` folder, then add a `CNAME` file in `docs/` with your domain, and
  set up a DNS record pointing to GitHub Pages.
- **Netlify**: connect the repo, set build command `quarto render` and
  publish directory `docs`, then add your custom domain in Netlify's
  domain settings.
