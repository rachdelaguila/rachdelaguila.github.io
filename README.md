# rachdelaguila.github.io

Personal website of **Rachelle Del Aguila**: one static page, no build step.

- `site/index.html`: the whole page (copy, styles, script)
- `site/work/*`: redirects from the previous site's project pages
- `.github/workflows/deploy.yml`: publishes `site/` to GitHub Pages when `master` changes

Preview: `python3 -m http.server -d site 8000`, then open http://localhost:8000
