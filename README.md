# shlok-kulkarni.github.io

Personal academic website of Shlok Kulkarni, live at <https://shlok-kulkarni.github.io>.

Built with Jekyll on the [al-folio](https://github.com/alshedivat/al-folio) theme (MIT license).
See `INSTALL.md` and `CUSTOMIZE.md` for the theme's setup and customization docs.

## Local development

```bash
docker compose up        # serves at http://localhost:8080
# or, with Ruby installed:
bundle install && bundle exec jekyll serve
```

## Where things live

| What              | File                          |
| ----------------- | ----------------------------- |
| Home page         | `_pages/about.md`             |
| CV                | `assets/json/resume.json`, `assets/pdf/shlok-kulkarni-cv.pdf` |
| Publications      | `_bibliography/papers.bib`    |
| Blog posts        | `_posts/`                     |
| Site settings     | `_config.yml`                 |

Pushing to `main` deploys via GitHub Actions (`.github/workflows/deploy.yml`).
