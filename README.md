# bpugnaire.github.io

Personal page: one page, built with [Eleventy](https://www.11ty.dev/) and deployed to GitHub Pages on every push to `main`
(`.github/workflows/deploy.yml`).

```bash
npm install
npm start        # http://localhost:8080, reloads on save
npm run build    # -> _site/
```

All text is in `src/index.njk`; links and contact details in `src/_data/site.js`; styles in `src/assets/css/style.css`.
Links are relative, so the site works at any address.
