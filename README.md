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
- [ ] add multi-language support for german and english for each page
