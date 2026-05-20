# Quis Custodiet? — A Field Guide to Surviving Your Own AI

A reveal.js presentation remixing three essays on AI coding agents:

- **James Shore** — *You need AI that reduces your maintenance costs*
  ([jamesshore.com](https://www.jamesshore.com/v2/blog/2026/you-need-ai-that-reduces-your-maintenance-costs))
- **Mario Zechner** — *Thoughts on slowing the fuck down*
  ([mariozechner.at](https://mariozechner.at/posts/2026-03-25-thoughts-on-slowing-the-fuck-down/))
- **Koen Naulaerts** — *Who Watches the AI That Writes Your Code?*
  ([knnlrts-hq.github.io](https://knnlrts-hq.github.io/musings-blog/#/post/ai-coding-guardians))

One verdict, three angles. Aimed at anyone vibe-coding analyses, plans, and
architectures with AI agents — generating beautifully plausible slop that no
real customer asked for, on a tech stack chosen before the problem was
understood.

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

The workflow at `.github/workflows/pages.yml` deploys `docs/` to Pages on
every push to `main`.

1. Merge this branch to `main`.
2. **Settings → Pages**.
3. Under **Source**, choose **GitHub Actions**.
4. The next push to `main` (or a manual run) deploys; the URL appears on the
   workflow run page.

### Option B — Deploy from a branch (no Actions)

1. Push to `main`.
2. **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**.
4. Set **Branch** to `main` and **folder** to `/docs`. Save.

GitHub builds and serves the site within a minute or two.

## Editing the deck

```bash
node .claude/skills/revealjs/scripts/edit-html.js docs/index.html
```

Click any text in the browser to edit inline, press Escape to deselect, then
save. Useful for wordsmithing without touching HTML.

## Credits

Talk concept and remix: Koen Naulaerts. Built with [reveal.js](https://revealjs.com/),
[Chart.js](https://www.chartjs.org/), [Fraunces](https://fonts.google.com/specimen/Fraunces),
[Inter](https://fonts.google.com/specimen/Inter), and [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono).
