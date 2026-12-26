# Native Gantt for Odoo — User Manual

Official user manual for the **Native Gantt** suite for Odoo 18, 19 and 20:

- [`web_gantt_native`](https://apps.odoo.com/apps/modules/browse?author=Viktor%20Vorobjov) — Gantt UI framework (the engine)
- [`project_native`](https://apps.odoo.com/apps/modules/browse?author=Viktor%20Vorobjov) — Gantt view adapter for Odoo Project

Companion modules covered in future releases: `mrp_gantt_native`, `hr_holidays_gantt_native`, `project_native_exchange`, `project_native_report_advance`.

**Live site:** https://nativegantt.github.io/gantt-native-docs/

**Author:** Viktor Vorobjov — [Odoo App Store](https://apps.odoo.com/apps/modules/browse?author=Viktor%20Vorobjov) · Support: vostraga@gmail.com

---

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

Push to `main` — GitHub Actions builds the site and publishes it to GitHub Pages via the modern Pages artifact mechanism (`actions/deploy-pages@v4`). No `gh-pages` branch is used.

See `.github/workflows/deploy.yml` for the full workflow.

## License

The manual content (everything under `docs/`) is licensed under **[Creative Commons Attribution 4.0 International](LICENSE)** (CC BY 4.0).

Build configuration and tooling (`mkdocs.yml`, `.github/workflows/*`, `requirements.txt`) is licensed under **[MIT](LICENSE-CODE)**.

When reusing manual content (full chapters, translations, derivative works), include attribution:

> Based on *Native Gantt for Odoo — User Manual* by Viktor Vorobjov, licensed under CC BY 4.0. Source: https://github.com/nativegantt/gantt-native-docs
