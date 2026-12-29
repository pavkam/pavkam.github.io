# Alexandru Ciobanu's personal web-site

This is the place where I put all my thoughts and irrelevant posts.

Live at **[pavkam.dev](https://pavkam.dev)**.

## The theme

A hand-rolled **personal terminal** theme, after the computers in *Alien* and
*Alien: Isolation*: one still tube, one typeface, thin green boxes and solid
green bars, with whatever is selected in off-white. No framework, no icon font,
no animation.

| Piece | Where |
| --- | --- |
| Palette (single source of truth) | `_config.yml`, the `crt-*` keys |
| Layout + components | `assets/css/crt.css` |
| Syntax highlighting | `assets/css/crt-syntax.css` |
| Search, keys, cover images | `assets/js/crt.js` |
| Title bar and menu, key hints | `_includes/hud-top.html`, `_includes/hud-bottom.html` |
| Screens | `_layouts/`, `index.html`, `tags.html`, `404.html` |

Keys: `1` to `9` open menu entries, left and right move between posts, `/`
opens search, `Esc` closes it, and the Konami code switches the tube to amber.

### Retuning the look

Every colour resolves from `_config.yml`, so a palette change is a config edit:

```yaml
crt-bg: "#020c05"        # the tube
crt-panel: "#053b1d"     # fill of a selected box, quiet rules
crt-green: "#00a44b"     # solid bars
crt-green-mid: "#27b566" # labels, dates, headings
crt-line: "#12944c"      # box outlines
crt-text: "#c3dccc"      # reading text
crt-lit: "#e6f5ec"       # whatever is selected
crt-link: "#48d1c1"      # links
```

The typeface is IBM Plex Mono, set in `--font` in `assets/css/crt.css`. The
wordmark uses `--font-glyph`, because it is drawn in block characters. Labels
only say things that are true: no made-up status readouts.

## Running it locally

```bash
bundle install
bundle exec jekyll serve
```

GitHub Pages builds the published site with its own legacy toolchain, so keep
templates compatible with Jekyll 3.9.

## Origins

The site started as a fork of a third-party Jekyll theme. That theme is gone --
its CSS, JavaScript, layouts, includes, gemspec and unused integrations have all
been removed, and the repository is no longer part of its fork network. A few
small Liquid helpers it left behind (`head.html`, `ext-css.html`,
`footer-scripts.html`) still trace back to it, so its MIT licence is retained in
`LICENSE`.
