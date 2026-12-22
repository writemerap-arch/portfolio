# Abdullah Khan, web design portfolio

One page, five concept websites: Happy's, Jharoka, Don of Burgers, Mehrab and Sitara. Each project gets its own colour, typeface and layout, and one piece of the real site you can play with.

Plain HTML, CSS and vanilla JavaScript. No build step, no dependencies.

**Live site:** https://writemerap-arch.github.io/portfolio/

## Run it locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## What is where

- `index.html` holds everything: copy, styles and script.
- `assets/film/` has the short films in the opening bars, recorded from the live sites, with a first frame for each.
- `assets/seq/` has the playable pieces: four polaroids for Happy's, and still frames for the others.
- `assets/img/` has three screenshots per project and one phone screenshot (`<project>-phone.webp`).
- `assets/fonts/` has the self-hosted fonts, cut down to the letters used. All are open licence (SIL OFL or Apache).
- `assets/og.jpg` is the link preview image.

## When a site changes

The films, frames and screenshots are recordings, so record them again after a visible change to a site. The phone section can run the live site, so that part is always current.

## Edit

- WhatsApp: search `923249527273` for the link and `+92 324 9527273` for the visible number.
- Project fonts only contain the letters they need. New wording in a project's display font needs a new font file.
- If you rename the repository, update the `canonical`, `og:` and JSON-LD URLs near the top of `index.html`.

## Note

All five sites are concept demos. They are not the official websites of the businesses named.
