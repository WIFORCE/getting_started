# WIFORCE: Getting started

Source for the **Getting started** website of the Data and Computation Support
Centre, built with [Quarto](https://quarto.org) and published to GitHub Pages at
<https://wiforce.github.io/getting_started/>.

## Layout

| Path | What it is |
|---|---|
| `site/` | The Quarto website project |
| `site/_quarto.yml` | Site config: title, navbar, sidebar, theme |
| `site/index.qmd`, `site/about.qmd` | Home and About pages |
| `site/pages/` | Guides. Every `.qmd` here (subfolders too) is rendered; add new ones to the navbar, sidebar and home page in `site/_quarto.yml` and `site/index.qmd` |
| `.github/workflows/publish.yml` | Renders the site and deploys it to GitHub Pages on every push to `main` |
| `doc/` | Project description (`dataset_description.yml`) |
| `pixi.toml` | Environment (Quarto, Python, Jupyter) and tasks |

## Working on the site

1. [Install pixi](https://pixi.prefix.dev/latest/installation/).
2. Preview with live reload at http://localhost:4200:

   ```bash
   pixi run preview
   ```

3. Build the static site into `site/_site/`:

   ```bash
   pixi run render
   ```

### Adding pages from another Quarto site

Copy the `.qmd` files into `site/pages/`, along with any images or data they
reference (keep the relative paths the same). Then check:

- **Front matter**: per-page `format:` or `execute:` options override this site's config. Remove them unless a page really needs them.
- **Links**: links to other pages of the old site need updating to their new paths.
- **Code cells**: Python cells run with the pixi environment. Add any packages they need to `pixi.toml` (`pixi add <package>`). R cells would need `r-base` and `r-rmarkdown` added.
- **Menus**: new pages are not added to the menus automatically. Add each one to `navbar` and `sidebar` in `site/_quarto.yml`, and to the list on `site/index.qmd`.

## Publishing

Pushes to `main` trigger `.github/workflows/publish.yml`, which renders the site
with pixi and deploys it. In the repository's **Settings → Pages**, **Source**
must be set to **GitHub Actions** (one-time setup).

## License

- Website content and documentation (`site/`, `doc/`, READMEs): [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), see [`LICENSE-docs`](LICENSE-docs).
- Code and configuration (workflows, scripts, `src/`): [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/), see [`LICENSE`](LICENSE).

Both licences allow free use, sharing and adaptation for non-commercial purposes.
