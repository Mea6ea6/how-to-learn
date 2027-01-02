<div align="center">
  <img src="images/x-icon/favicon.svg" width="88" alt="How to learn icon">

# How to learn
**A single-page article layout about effective learning techniques.**

[![Live demo](https://img.shields.io/badge/Live%20demo-open-111827?style=for-the-badge)](https://mea6ea6.github.io/how-to-learn/)

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)](#tech-stack) [![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)](#tech-stack) [![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)](#tech-stack) [![BEM](https://img.shields.io/badge/BEM-nested%20folders-444?style=flat)](#tech-stack)

<img src="docs/screenshots/home-desktop.png" width="720" alt="How to learn: hero section">
</div>

## About
A layout practice project made during the Yandex Practicum web development course. The page is a long-read about modern learning approaches (Barbara Oakley, the Feynman method, Josh Kaufman, Salman Khan) built from a design mockup with semantic HTML and the BEM methodology. It is a static page without JavaScript.

## Screenshots
| Hero | Full page (top part) |
| --- | --- |
| <img src="docs/screenshots/home-desktop.png" width="420" alt="Hero section"> | <img src="docs/screenshots/full-desktop.png" width="420" alt="Full page, desktop"> |

## Features
- Hero with title, illustration and a rotated decorative square
- Two-column text blocks ("The main problems in learning", "The Story of Barbara Oakley")
- Five-card grid with "Five Practices from Barbara Oakley"
- Two embedded YouTube (TED) videos
- Feynman method block, "Facts and figures" table and a dark "Learning Principles" table (Kaufman) with an SVG triangle
- Salman Khan quote with book cover, "Useful resources" logos, footer with link columns and social icons
- Desktop layout only: the stylesheets contain no media queries, so the page is not adaptive to phones. Several links are placeholders (`href="#"`).

## Tech stack
- HTML5, CSS3 (Flexbox, Grid), BEM with nested folders (`blocks/<block>/__<element>/`)
- CSS variables in `variables/root.css`, `normalize.css` in `vendor/`
- Git

## Project structure
```
index.html     # the whole page
pages/         # index.css: imports all block styles
blocks/        # BEM blocks (header, cards, two-columns, khan, kaufman, footer, ...)
variables/     # CSS custom properties
vendor/        # normalize.css
images/        # illustrations, icons and favicon
docs/          # README screenshots
```

## Getting started

No build step: it is plain static files.

```bash
git clone https://github.com/Mea6ea6/how-to-learn.git
cd how-to-learn
# open index.html in a browser, or serve the folder:
npx serve .
# alternative: python3 -m http.server 8000
```

## Notes
Educational project. Brand names and logos belong to their owners.

## License
MIT, see [LICENSE](LICENSE).
