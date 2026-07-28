# Phoebe — Portfolio

A single-page personal portfolio for **Phoebe**, product builder.
Self-contained static site (no build step): React 18 + inlined fonts, rendered
client-side. Served via GitHub Pages.

**Live site:** https://phoebe-poon.github.io

---

## How it's built

- `index.html` — the entire site (markup, styles, JS bundle, and fonts all
  embedded in one file). Open it directly in a browser and it just works.
- `.nojekyll` — tells GitHub Pages to skip Jekyll processing, so the bundled
  runtime and asset files pass through untouched.
- `.github/workflows/deploy.yml` — auto-deploys on every push to `main`.

The only runtime dependency that isn't embedded is React/ReactDOM, loaded from
the unpkg CDN.

---

## Update your contact info

The contact section ships with placeholder links. Edit `index.html` and replace
these strings with your real details:

| What | Find in `index.html` | Replace with |
|------|----------------------|--------------|
| Email | `mailto:hello@example.com` | `mailto:your.real@email.com` |
| GitHub profile | the GitHub link's `href` | `https://github.com/<your-handle>` |
| X / Twitter | the X link's `href` | `https://x.com/<your-handle>` |

Commit and push — the site updates automatically within a minute or two.

---

## Local preview

Just open `index.html` in a browser. No server required. (If you prefer one:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

)

---

## Deploy

Deployment is automatic. Pushing to `main` triggers the GitHub Actions workflow,
which publishes the site to GitHub Pages. The first time, confirm Pages is set
to **Source → GitHub Actions** under the repo's **Settings → Pages**.
