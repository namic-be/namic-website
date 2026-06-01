# Namic website

The source for [www.namic.be](https://www.namic.be) — a static site built with
[Hugo](https://gohugo.io/) using the [Bookworm Light](https://github.com/gethugothemes/bookworm-light-hugo)
theme.

## Prerequisites

- **Hugo (extended)** `0.162.1` or newer — required to compile SCSS
- **Go** `1.20+` — resolves the theme's Hugo Modules (the components under `config/_default/module.toml`)
- **Node.js** `22` + npm — runs the PostCSS / PurgeCSS asset pipeline

## Local development

```bash
npm install        # install the asset-pipeline dependencies
npm run dev        # hugo server with live reload at http://localhost:1313
```

Other useful scripts:

```bash
npm run build      # production build into ./public
npm run preview    # production-mode preview (minified, drafts included)
npm run format     # prettier
```

## Project structure

```
config/_default/   Site configuration (hugo.toml, params.toml, menus, modules)
content/english/   Page and blog content (Markdown)
assets/            SCSS and images processed by the asset pipeline
layouts/           Local template overrides on top of the theme
static/            Files copied verbatim (incl. CNAME for GitHub Pages)
themes/            Vendored Bookworm Light theme
```

## Deployment

Pushing to `main` triggers
[`.github/workflows/hugo.yml`](.github/workflows/hugo.yml), which builds the site
and deploys it to GitHub Pages. The custom domain is set via `static/CNAME`
(`www.namic.be`).

## License

Site code is released under the [MIT License](LICENSE). The bundled Bookworm
Light theme is covered by its own license under `themes/`.
