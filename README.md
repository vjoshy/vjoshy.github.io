# vinayjoshy.ca

Source for my personal academic website, [www.vinayjoshy.ca](https://www.vinayjoshy.ca).

## Where things are

| Content | Location |
|---|---|
| Pages (About, Publications, Talks, Teaching, Projects, Bookshelf) | `_pages/` |
| Publications list | `_bibliography/papers.bib` |
| News items | `_news/` |
| Social links, coauthors and venues | `_data/` |
| Site settings | `_config.yml` |

## Preview locally

You need Bundler and Ruby 3.3, the version the deploy workflow uses. The pinned gems do not install on Ruby 4.

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.

## Publishing

Pushing a site change to `main` runs [the deploy workflow](.github/workflows/deploy.yml), which builds the site and publishes it to the `gh-pages` branch.

## Credits

Built with [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) theme, used under the [MIT License](LICENSE).
