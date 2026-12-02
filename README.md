# www.the-oronco.com

Personal site and tech art portfolio, built with [Zola](https://www.getzola.org/) (single binary, no JS framework).

## Preview locally

```sh
podman compose up    # http://localhost:1111, rebuilds on save
podman compose down
```

## Structure

| Path | What |
|---|---|
| `content/_index.md` | Landing page (`/`) |
| `content/blog/` | Blog posts (`/blog/`) |
| `content/portfolio/<id>/index.md` | One folder per project (`/portfolio/<id>/`); put images next to `index.md` |
| `content/for/<name>.md` | Curated, unlisted page per job application (`/for/<name>/`); lists project ids |
| `templates/components.html` | Project card + media embeds (YouTube, Vimeo, click-to-load demo iframes, galleries) |
| `sass/style.scss` | All styles |

Application pages are not linked anywhere, are left out of the sitemap and carry `noindex`. They are still public to anyone with the link.
A typo in a project id fails the build.

## Languages (English / German)

English is the default (`/…`), German lives under `/de/…`. A German version is a file next to the English one:
`foo.md` → `foo.de.md`, and `portfolio/<id>/index.md` → `portfolio/<id>/index.de.md`.
A German project file only needs `title`, `description` and the body. Every `[extra]` field it leaves out (tools, media, links, …) comes from the English file.
Listings in German show the English version (marked "nur auf Englisch") of anything that isn't translated yet.
UI strings live in the `[translations]` tables in `zola.toml`.

## Theme and language via link

Both are also switchable in the header (language menu, light/dark button). Visitors' own choices are remembered in the browser.

| Link | Effect |
|---|---|
| `…/?theme=dark` or `?theme=light` | forces the theme |
| `…/?lang=de` or `?lang=en` | switches to that translation of the page, if one exists |

Params work on every page and can be combined (`?lang=de&theme=light`). They are saved as the visitor's choice and then removed from the address bar.

Application pages (only those) can also set a **first-landing default** in their front matter:

```toml
[extra]
default_theme = "dark"   # "light" | "dark"; leave out to follow the visitor's system setting
default_lang  = "de"     # sends visitors to the .de.md version
```

Priority: URL param > visitor's own earlier choice > application default > system setting / the language in the URL.

## Deploy

Pushing to `main` runs `.github/workflows/deploy.yml` (Zola build → GitHub Pages).
One-time setup: **Settings → Pages → Source: GitHub Actions**.



# TODO

- [ ] add some playable WASM demos
- [ ] add some live shaders
- [ ] new style for the web page
- [ ] fill out contents for the pages
  - [ ] add the actual problem and how I solved it for each project
  - [ ] write text
  - [ ] add images
  - [ ] add playable demos where possible
  - [ ] add info about me
- [ ] add some juice to the pages (animations and reactivity to hover) 
- [x] add multi-language support for german and english for each page
- [x] light and dark mode
- [ ] add a gay / trans theme (hidden and only settable via url param)