# Ember 200 Styling — Motion Edition

**200 website styles, each with its own motion — made with Ember 1.1.**

Browse all 200 styles live: **Live site: https://rustydrops.github.io/ember-200-styling/**

Or open `index.html` locally and click any style. Every style opens as its own full page in `styles/NNN.html`.

## What this is

A design benchmark showcase. One fixed sample page (the "Hearthlight Studio" interior-design demo page: header/nav, hero, feature cards, pricing row, form, list, footer) was restyled 200 ways by Ember 1.1 — 20 categories × 10 styles, from Pure Minimalism to E-Ink. Then a second pass added a **motion layer**: every style got a unique primary entrance animation, its own hover/micro-interaction set, and one signature ambient loop. No two styles share an entrance.

The index page itself is styled in the design system of style **157 Cosmic Nebula** (deep-space background, lavender/violet palette, big display type), chosen because it rendered the most striking full-screen page in QA.

## How it was made

- **Generator:** Ember 1.1 (Muse), one fresh session per style, same fixed sample page and prompt shape so styles are directly comparable.
- **Photos:** real photography only, from Pexels and Unsplash, loaded as remote URLs (`images.pexels.com` / `images.unsplash.com`). Drawn scenes standing in for photos were treated as a failure. No external scripts, stylesheets, fonts, or frameworks anywhere — each style file is fully self-contained apart from its photo URLs.
- **Motion sourcing:** entrances, hovers, and ambients were mined and adapted from two sister benchmarks, *Web Motion 200* (patterns cited as M###) and *Website Elements 200* (cited as E###). Each style's full assignment (entrance name, hover set, ambient, sources) is recorded in `MOTION-SPEC-v2.md` / `MOTION-SPEC-FULL.md` in the project archive.
- **Motion rules:** transform/opacity-only animation (blur and clip-path only where a style's identity calls for it), entrances ≤ 1.4s ending exactly at the static layout, exactly one ambient loop per style, and a mandatory `prefers-reduced-motion` block in every file. Accessibility-category styles (191–200) are deliberately restrained — 193 Reduced Motion stays near-static by design.

## Elements adapted for the index page

From Website Elements 200:

- **E023** Search autocomplete — the search box suggests matching styles by name/number as you type.
- **E074** Filterable product grid — the category filter pills driving the 200-card grid.
- **E048** Real-time stats — the animated counters in the hero (200 styles, 20 categories, 200 entrances, 400 patterns mined).
- **E082** Carousel + thumbs — the featured-styles spotlight carousel (shown here with dot navigation).
- **E171** Tilt card — the pointer tilt and glow on the style cards.
- **E018** Scroll-aware sticky — the header condenses once you scroll.

## How to browse

- **Search:** type a name fragment ("zen", "brutalism") or a number (157) to narrow the grid; suggestions appear under the search box.
- **Filter:** use the category pills to show one of the 20 categories.
- **Open a style:** click its card. It loads as a normal full page (`styles/NNN.html`), so its entrance animation plays on load and the page is directly linkable/shareable.
- **Replay an entrance:** reload the style's page.

## Known quirk

- **198 Right-to-Left:** in headless capture the first viewport renders blank even though the hero is present in the layout. This is a rendering property inherited from the static RTL source file, not the motion layer; the page content is all there on scroll. Flagged rather than silently rewritten, since changing it would mean altering the benchmark's static source.

## Notes

- Static site, plain HTML/CSS/JS, UTF-8. Serve the folder with any static host or open `index.html` locally; GitHub Pages works as-is (`.nojekyll` included).
- Nothing here is a template kit for sale — it is a benchmark artifact: the point is that one model produced 200 distinct, coherent design systems plus 200 distinct motion identities on demand.
