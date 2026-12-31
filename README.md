# Litzinger Labs website

The landing page at [litzingerlabs.com](https://litzingerlabs.com): what Litzinger Labs does, a few projects, and a contact address.

It is a single static page with no build step and no dependencies to install. The only outside resource is the IBM Plex Mono font from Google Fonts.

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole page, with its CSS inline |
| `img/` | Project pictures |
| `CNAME` | The custom domain, used by GitHub Pages. Don't delete it |
| `AGENTS.md` | Points coding agents to this README |
| `_config.yml` | Keeps the Markdown files off the public site |

## Clone and work on it

```sh
git clone https://github.com/Litzinger-Labs/site.git
cd site
python3 -m http.server 8000
```

Open http://localhost:8000, edit `index.html`, and reload. Check a narrow (phone) width as well as a wide one.

Project previews are 720×480 (3:2) JPEGs. Each project is one `<div class="project">` block in `index.html`; copy one to add another. Clicking a preview opens the project's YouTube video if it has one, and otherwise the full-size picture (for example `img/map-full.jpg`).

The repository and the site are public, so check new pictures for addresses, network details and other private information before committing them.

## Deploy

**Pushing to `main` deploys the site**, including when a pull request is merged into `main`. GitHub Pages publishes the root of `main`, usually within a few minutes.

For anything you want to look over first, work on a branch and open a pull request. There is no separate preview site and there are no automated checks, so preview locally.

To check a deployment, look for the "pages build and deployment" run under the repository's **Actions** tab. To undo a change, `git revert` the commit and push.

## Hosting setup (already done)

- **GitHub Pages** (Settings → Pages): deploy from branch `main`, folder `/`, custom domain `litzingerlabs.com`, Enforce HTTPS on.
- **Cloudflare DNS**, all set to "DNS only":
  - `A` records for `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
  - `CNAME` for `www`: `litzinger-labs.github.io`

If HTTPS stops working or the certificate is missing while DNS is correct, remove the custom domain in Settings → Pages and add it again. GitHub may commit to `CNAME` when you do, so pull afterwards.
