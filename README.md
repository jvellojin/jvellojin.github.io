# Jesús Vellojin — personal website

Source of [jvellojin.github.io](https://jvellojin.github.io), the academic website of Jesús Vellojin, Assistant Professor at the Departamento de Ciencias, Universidad Técnica Federico Santa María (Valparaíso, Chile), and member of [FEMLab USM](https://numerico-usm.netlify.app).

Research interests: numerical analysis of partial differential equations, finite element, virtual element and discontinuous Galerkin methods, mixed formulations, and eigenvalue problems in fluid and solid mechanics.

## Where things live

| Content           | File                              |
| ----------------- | --------------------------------- |
| About / bio       | `_pages/about.md`                 |
| Publications      | `_bibliography/papers.bib`        |
| CV                | `assets/json/resume.json`         |
| Teaching          | `_pages/teaching.md`              |
| Talks             | `_pages/talks.md`                 |
| Projects          | `_projects/*.md`                  |
| Contact & socials | `_data/socials.yml`               |
| Site settings     | `_config.yml`                     |

## Local preview

Requires Ruby 3.3 (via rbenv) and ImageMagick.

```bash
bundle install
bundle exec jekyll serve   # http://localhost:4000
```

Changes to `_config.yml` require restarting the server.

## Deployment

Pushing to `master` triggers the **Deploy site** GitHub Action, which builds the site and publishes it to the `gh-pages` branch. Run `git pull --rebase origin master` before pushing, since automated workflows (e.g. Google Scholar citation updates) may commit to `master`.

## Credits

Built with [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) theme (v1), released under the MIT license.
