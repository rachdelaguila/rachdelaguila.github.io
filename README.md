# rachdelaguila.github.io

Personal website of **Rachelle Del Aguila**: one static page, no build step.

- `index.html`: the whole page (copy, styles, script)
- `work/*`: redirects from the previous site's project pages
- GitHub Pages serves the root of `master` directly. `.nojekyll` turns off the README fallback.

Preview: `python3 -m http.server 8000`, then open http://localhost:8000
