# TacSE3_Web — Academic Paper Project Website

A clean, minimal, single-file static website for an academic paper, designed
for hosting on **GitHub Pages**.  No build tools or JavaScript frameworks are
required — it is pure HTML + CSS.

---

## Live site

Once deployed, the site is available at:

```
https://<your-github-username>.github.io/<repository-name>/
```

---

## Customisation guide

All editable content is in **`index.html`**.  Search for the placeholder
strings below and replace them with your actual content.

| Placeholder | Where to replace |
|---|---|
| `YOUR PAPER TITLE` | `<title>` tag and `<h1>` in `<header>` |
| `Author 1`, `Author 2` | `.authors` paragraph |
| `Institution One`, `Institution Two` | `.affiliations` paragraph |
| `YOUR ABSTRACT HERE` | `#abstract` section |
| Method description | `#method` section |
| `method.png` | Replace the dashed placeholder `<div>` with `<img src="method.png" …>` |
| `demo1.mp4`, `demo2.mp4` | `<source>` tags inside `#results` — place the MP4 files in the repo root |
| BibTeX fields | `#citation` section `.bibtex` block |
| Acknowledgements | `<footer>` |
| Button `href="#"` links | `<a class="btn">` tags in `<header>` |

### Adding / removing demo videos

Each video follows this pattern — duplicate or remove `<div class="video-item">` blocks as needed:

```html
<div class="video-item">
  <h3>Demo 1</h3>
  <video controls autoplay muted loop>
    <source src="demo1.mp4" type="video/mp4" />
    Your browser does not support HTML5 video.
  </video>
</div>
```

Place the corresponding `.mp4` files in the repository root alongside
`index.html`.

---

## GitHub Pages deployment

The repository includes a GitHub Actions workflow at
`.github/workflows/deploy.yml` that automatically deploys the site to GitHub
Pages whenever you push to the `main` branch.

### One-time setup

1. Go to **Settings → Pages** in your GitHub repository.
2. Under **Source**, select **GitHub Actions**.
3. Push a commit to `main` — the workflow will build and deploy the site.

> **Note:** GitHub Pages must be enabled in the repository settings before the
> first deployment succeeds.

---

## File structure

```
.
├── index.html              # Main (and only) HTML file — edit this
├── demo1.mp4               # Demo video 1 (add your own)
├── demo2.mp4               # Demo video 2 (add your own)
├── method.png              # Method overview figure (optional)
├── .github/
│   └── workflows/
│       └── deploy.yml      # GitHub Actions deployment workflow
└── README.md               # This file
```