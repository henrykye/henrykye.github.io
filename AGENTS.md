# AGENTS.md

Guidelines for maintaining Henry Kye's personal website (`henrykye.github.io` / `henrykye.com`).

## Stack & Publishing
- `docs/` is the live GitHub Pages site, served directly with no build step.
- Keep the site plain static HTML and CSS (`docs/index.html`, `docs/styles.css`) with no JavaScript.
- Do not reintroduce Quarto, Bootstrap, or jQuery.

## Design Aesthetic
- Maintain a simple, calm editorial design on a warm off-white canvas (`#f8f9f5` ground, `#202720` heading ink, `#404943` body text, `#d5dcd4` hairline rules) with one muted green accent (`#315c4b`).
- Use `Pretendard Variable` (with system sans-serif fallbacks) throughout: `600`-weight headings, `17px` body copy, and a fluid display `<h1>`.
- Keep the intro text-only (no portrait or boxed header) inside an `848px` (`53rem`) container, with a `192px` (`12rem`) left section-heading column that stacks at `640px` (`40rem`) and below.

## Assets & Links
- Preserve `docs/CNAME`, `docs/.nojekyll`, `docs/sitemap.xml`, and the research PDF paths under `docs/static/pdf/` (`HKye_nyse_floor_closure.pdf`, `HKye_tick_size.pdf`).
- Do not publish or link a CV (`docs/static/pdf/cv.pdf`), and keep public contact limited to the DanteVision email and LinkedIn.
- Optimize any future images before committing, and visually check both desktop and mobile layouts after UI changes.

## Copy
- Improve and polish wording naturally for clarity unless Henry provides exact wording to use verbatim.
