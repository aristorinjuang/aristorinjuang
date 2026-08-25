# aristorinjuang.com — Lesstruct Theme & Site Config

The custom theme and site configuration powering
[aristorinjuang.com](https://aristorinjuang.com), built with
[Lesstruct](https://lesstruct.dev) (a Go CMS/SSG engine).

This repo is publishable as-is: all content, uploads, and credentials live in
the Lesstruct data directory (gitignored). Only the theme + config are tracked.

## Repo layout

    config.toml                     Site configuration (Lesstruct reads this)
    themes/aristorinjuang/
      templates/                    All 12 engine templates — the loader falls
                                    back to its embedded default theme when a
                                    file is missing, so shipping all of them
                                    keeps the design consistent everywhere
                                    (login/register/reset included)
      static/                       Copied verbatim to /static/ — demo pages,
                                    icons, JS, images
      root/                         Files served at the site root (service
                                    workers need fixed-scope URLs)

## config.toml highlights

- **Unpaginated archive** — the homepage renders every post through a
  `[[homepage_section]]` (limit 200) because `.Posts` is capped by the
  engine's per-page setting
- **Per-post code injection** — `[[post_type]]` extends the built-in `post`
  with a reserved `post_script` system field (textarea); its raw HTML is
  emitted via `{{.PostScripts}}`, used here for Chart.js educational charts
- **CSP appends** — `script_src`/`connect_src`/`frame_src` entries for GA4,
  Disqus, and Webpushr; `frame_ancestors = ["'self'"]` lets posts embed their
  own demo pages in same-origin iframes
- **Registration disabled** — single-author site

## Theme techniques

- **Server-rendered syntax highlighting** — Lesstruct emits class-based
  chroma markup; the palette in `layout.html` restyles it dark
  (`#393e46` blocks) to match the site instead of the default light theme
- **Custom-field feature flags** — posts set `hasMath` / `hasChart` /
  `hasDiagrams` / `hideMobileImages`, and `post.html` conditionally loads
  MathJax, Chart.js, or Mermaid from a CDN only where needed
- **Self-contained demos** — the jQuery Semantic Tabs demo (embedded via
  iframe) vendors jQuery locally so the site CSP (`script-src 'self' …`)
  stays strict
- **Crawler-safe og:image** — the fallback meta is an absolute URL, since
  social crawlers don't resolve relative ones

## Usage

Run inside a [Lesstruct](https://lesstruct.dev) project:

1. Clone this repo as `themes/aristorinjuang` (or set `THEME_DIR`)
2. Point the engine at `config.toml`
3. Generate the static site: `lesstruct-cli ssg --extract-dir _build`

## License

© Aristo Rinjuang. All rights reserved.

This repository is published for inspiration and education — you're welcome
to read and learn from how the theme and configuration are put together, but
the code and assets are not licensed for reuse or redistribution.
