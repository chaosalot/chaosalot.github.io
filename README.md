# Kelsey Lumsden's site

A Hugo site with a locally editable copy of the LofiCode theme.

## Preview and build

Install Hugo **0.152.2** (the same version used in GitHub Actions). Extended Hugo
is not required. From the repository root:

```sh
hugo server --source site --buildDrafts
```

Open the local address Hugo prints. For a production build:

```sh
hugo --source site --minify --panicOnWarning
```

Generated output goes into `site/public/` and is ignored by Git. Edit source
files rather than generated HTML.

## Change homepage links

Edit the `[[params.homeLinks]]` entries in `site/hugo.toml`. They appear in file
order. Each entry accepts any label and URL, so no supported-platform list or
template change is needed:

```toml
[[params.homeLinks]]
  label = "My portfolio"
  url = "https://example.org/portfolio/"
  symbol = "↗" # Optional plain text or emoji
  newTab = true # Optional; defaults to false
```

Use `/projects/` for an internal page, `https://...` for an external page, or
`mailto:you@example.org` for email. Delete an entry to remove it, or move the
whole block to reorder it. Labels remain visible even when `symbol` is omitted.

## Edit the site

| Change | Source |
| --- | --- |
| Homepage layout | `site/layouts/index.html` |
| Homepage link markup | `site/layouts/partials/home-links.html` |
| Introductory homepage text | `site/content/_index.md` |
| Name, tagline, photo, navigation | `site/hugo.toml` |
| Main navigation markup | `site/layouts/partials/header.html` |
| Colors, fonts, spacing | `site/static/css/custom.css` |
| Full theme stylesheet | `site/static/css/style.css` |
| Theme JavaScript | `site/static/js/main.js` |
| Page content | `site/content/*.md` |
| Photos and audio | `site/static/images/`, `site/static/audio/` |

For a new navigation item, add a `[[menu.main]]` block to `site/hugo.toml` with
`name`, `url`, and `weight`. Lower weights appear first. Blog posts belong in
`site/content/posts/`. Keep the LofiCode license notice when editing its code;
see `THEME.md` for provenance.

## GitHub Pages

The default address is **https://chaosalot.github.io/**. No custom domain is
required. In GitHub **Settings → Pages → Build and deployment**, select
**GitHub Actions** as the source. Clear any old custom-domain setting if one is
present. The workflow no longer creates a CNAME or publishes to a `gh-pages`
branch.

Pull requests build and upload an artifact without deploying. Pushes to `main`
build and deploy through the single `.github/workflows/hugo.yml` workflow.
After merging, check **Actions → Build and deploy Hugo site** for the deployment
result. A local successful build alone does not confirm a live deployment.
