# isisalencastro.site

My personal website and portfolio: [isisalencastro.site](https://isisalencastro.site/). English at the root, Portuguese in [`/pt/`](https://isisalencastro.site/pt/).

Plain HTML, CSS and JavaScript, with no framework and no build step, published with GitHub Pages.

## Structure

```
index.html  projects.html  resume.html   English pages
projects/                                English case studies
pt/                                      Portuguese version of every page
en/  projetos/  projetos.html  ...       redirects from the old addresses
assets/                                  styles, scripts and images
```

## Run locally

```bash
python3 -m http.server 8000
```

Open <http://localhost:8000>.

## Notes

- Dark theme, saved in the browser.
- Animations are turned off for anyone who asks their system for reduced motion.
- Every page declares its language alternates, canonical address and structured data.
- A page that changes in one language has to change in the other. New pages also go in `sitemap.xml`.

© 2026 Isis Alencastro. All rights reserved.
