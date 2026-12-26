# Ali Amiri portfolio

This repository contains the source for [aliamiri.github.io](https://aliamiri.github.io/).

- `website/config.yaml` contains the Hugo site settings.
- `layouts/index.html` contains the homepage content and structure.
- `static/css/portfolio.css` contains the homepage styles.
- `website/static/resume.pdf` is the downloadable CV.

The GitHub Actions workflow builds the Hugo site from `website/` and publishes it to the `demo` branch. To build locally with Hugo 0.79.0:

```sh
cd website
hugo --gc --minify --themesDir .
```
