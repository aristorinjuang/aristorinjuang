<h1 align="center">Aristo Rinjuang</h1>

<p align="center">Software engineer · Go · TypeScript</p>

<p align="center">
  I build <a href="https://github.com/aristorinjuang/lesstruct">Lesstruct</a>, a Go CMS.
  This repository is the Lesstruct theme and site configuration behind
  <a href="https://aristorinjuang.com">aristorinjuang.com</a>.
</p>

<p align="center">
  <a href="https://go.dev/"><img src="https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white" alt="Go"></a>
  <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript"></a>
  <a href="https://github.com/aristorinjuang/lesstruct/releases"><img src="https://img.shields.io/github/v/release/aristorinjuang/lesstruct?label=Lesstruct&color=00adb5" alt="Lesstruct release"></a>
  <a href="https://github.com/sponsors/aristorinjuang"><img src="https://img.shields.io/badge/Sponsor-&hearts;-ea4aaa?logo=GitHub&logoColor=white" alt="Sponsor me"></a>
</p>

## About

Software engineer since 2013. Go for the back end, TypeScript for the front
end. DDD and TDD. ThinkPad, Linux, and Neovim user.

## What I build

- **[Lesstruct](https://github.com/aristorinjuang/lesstruct)** — *Everything is
  a module.* The Go CMS you can shrink, extend, and ship as one binary — for
  humans and AI agents. MIT. [Docs](https://lesstruct.dev).
- **[Agent skills](https://github.com/aristorinjuang/skills)** — `ddd`, `go`,
  `qa`, and `pentest`: composable skills that carry a project from domain
  modelling through implementation, testing, and security review. They work
  with Claude Code, OpenCode, Cursor, Codex, and any Agent Skills-compatible
  agent. Also standalone:
  [ddd-agent-skill](https://github.com/aristorinjuang/ddd-agent-skill) and
  [pentest-agent-skill](https://github.com/aristorinjuang/pentest-agent-skill).
- **Smaller projects** —
  [plantuml-editor](https://github.com/aristorinjuang/plantuml-editor)
  (PlantUML in the browser),
  [image-service](https://github.com/aristorinjuang/image-service)
  (client-side image conversion),
  [jira-clone](https://github.com/aristorinjuang/jira-clone), and
  [lesstruct-custom-contact](https://github.com/aristorinjuang/lesstruct-custom-contact)
  (a Lesstruct custom module demo).

## Support my open-source work

If Lesstruct, the agent skills, or my articles save you time, consider
[sponsoring my work](https://github.com/sponsors/aristorinjuang) — it keeps
Lesstruct's development, the skills, and the writing going.

<p align="center"><a href="https://aristorinjuang.com">aristorinjuang.com</a> · <a href="mailto:contact@aristorinjuang.com">contact@aristorinjuang.com</a></p>

---

## About this repository — the aristorinjuang.com theme

The custom theme and site configuration powering
[aristorinjuang.com](https://aristorinjuang.com), built with
[Lesstruct](https://lesstruct.dev), a Go CMS/SSG engine.

This repository is publishable as-is: all content, uploads, and credentials
live in the Lesstruct data directory (gitignored). Only the theme + config are
tracked.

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

## How this site is built

Lesstruct loads the theme from `themes/aristorinjuang/` (pointed at with
`THEME_DIR`) and reads `config.toml` from the project root. The static site is
generated with:

    lesstruct-cli ssg --extract-dir _build

Want a similar setup for your own site? Start from the
[Lesstruct theme development docs](https://lesstruct.dev/docs/theme-development/).

## License

© Aristo Rinjuang. All rights reserved — see [LICENSE](LICENSE). This
repository is published for inspiration and education: you're welcome to read
and learn from how the theme and configuration are put together, but the code
and assets are not licensed for reuse or redistribution.
