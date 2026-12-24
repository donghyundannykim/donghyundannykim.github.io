# donghyundannykim.github.io

Source for my personal site: [donghyundannykim.github.io](https://donghyundannykim.github.io)

| Page | Edit |
|---|---|
| About | `_pages/about.md` |
| CV | `assets/json/resume.json` |
| Projects | one file per project in `_projects/` |
| Site settings and social links | `_config.yml` |

Pushing to `master` builds the site with GitHub Actions and publishes it from the `gh-pages` branch.

To preview it locally:

```bash
bundle install
bundle exec jekyll serve
```

Built with [Jekyll](https://jekyllrb.com) and the [al-folio](https://github.com/alshedivat/al-folio) theme (MIT license).
