# Native Gantt for Odoo — Docs

User manual for `web_gantt_native` and `project_native` (Odoo 18).
Hosted on GitHub Pages: https://nativegantt.github.io/gantt-native-docs/

## Local preview

```sh
uvx --with mkdocs-material --with mkdocs-glightbox mkdocs serve
```

Open http://127.0.0.1:8000/ — live reload on edit.

## Build

```sh
uvx --with mkdocs-material --with mkdocs-glightbox mkdocs build --strict
# Output: site/
```

## Deploy

Push to `main` — GitHub Actions builds and publishes to `gh-pages` branch.
See `.github/workflows/deploy.yml`.
