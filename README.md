# Vibes Are Not A Strategy

A reveal.js presentation remixing two essays on AI coding agents:

- James Shore — *You need AI that reduces your maintenance costs*
- Mario Zechner — *Thoughts on slowing the fuck down*

The deck lives in [`docs/`](docs/) as a static HTML site. No build step.

## View locally

Open `docs/index.html` in a browser, or serve the folder:

```bash
python3 -m http.server -d docs 8000
# then visit http://localhost:8000
```

## Publish on GitHub Pages

Two options. Pick one and you're done.

### Option A — GitHub Actions (recommended)

The workflow at `.github/workflows/pages.yml` deploys `docs/` to Pages on every
push to `main`.

1. Push this branch to `main` (e.g. merge or fast-forward).
2. Go to **Settings → Pages**.
3. Under **Source**, choose **GitHub Actions**.
4. The next push to `main` deploys; the URL appears on the workflow run.

### Option B — Deploy from a branch (no Actions)

1. Push to `main`.
2. Go to **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**.
4. Set **Branch** to `main` and **folder** to `/docs`. Save.

GitHub builds and serves the site within a minute or two.

## Editing the deck

```bash
node .claude/skills/revealjs/scripts/edit-html.js docs/index.html
```

Click any text in the browser to edit inline, press Escape to deselect, then
save. Useful for wordsmithing without touching HTML.
