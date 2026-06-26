# Recursive Coding Agents — field notes

A single-page docs site distilling Recursive Language Model (RLM) principles into
practical coding-agent workflow conventions: bindings discipline, bounded recursion,
the six dynamic-workflow patterns, and the 5-point RLM rubric.

## Files

- `index.html` — the whole site. Self-contained, zero dependencies, no build step.
- `.nojekyll` — tells GitHub Pages to serve files as-is.
- `.github/workflows/pages.yml` — deploys on every push to `main`.

## Deploy to GitHub Pages

**Option A — Actions (bundled):** push to GitHub, then repo **Settings → Pages →
Source: GitHub Actions**. Every push to `main` redeploys.

**Option B — branch:** repo **Settings → Pages → Source: Deploy from a branch**,
branch `main`, folder `/ (root)`.

```bash
git init && git add -A && git commit -m "docs site"
git branch -M main
git remote add origin git@github.com:USER/REPO.git
git push -u origin main
```

## Local preview

```bash
python3 -m http.server -d . 8000   # http://localhost:8000
```
