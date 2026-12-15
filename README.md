# Bowen Wang's homepage

Source of https://www.bowen-wang.com, served by GitHub Pages. Plain HTML, no build step.

| Page | File |
|---|---|
| Home (English) | `index.html` |
| Publications | `publications/index.html` |
| CV | `cv/index.html` |
| 中文 | `zh/index.html` |
| 日本語 | `ja/index.html` |
| Styles | `assets/css/style.css` |
| Images | `assets/img/` |

`home/` holds redirects from the old Google Sites URLs (`/home`, `/home/publications`, …).

To update: edit the HTML (on GitHub or locally), commit and push. The site rebuilds in about a minute.

When you change `assets/css/style.css`, also bump the `?v=` number on the stylesheet link in every HTML file, so browsers do not mix new pages with a cached old stylesheet.
