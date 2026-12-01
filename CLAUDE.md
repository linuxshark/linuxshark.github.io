# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

GitHub Pages site (linuxshark.github.io) — a collection of IT/VoIP/Cloud/AI recipes. Static HTML, no build step
(`.nojekyll`): GitHub Pages serves `master` as is.

## Structure

- `index.html` — the whole portal, «The Abyss» theme: hero with an SVG shark (`<symbol id="shark">`), then one
  `<section class="zone">` per category stacked as ocean depth zones, and a fixed depth meter whose ticks are built
  by the inline script from the `.zone` sections. Categories today: AI & Agents, Secrets, Asterisk, Linux,
  Cloud Computing.
- `dojo/` — sub-site for `agentic-dojo-kit` (Spanish): `index.html` landing («Pixel Dojo» theme, same palette as the portal), `dojo-ninja.svg` mascot (pixel-art Clawd ninja, generated from a 20×14 grid),
  `arquitectura.gif`, and `arquitectura/` = a copy of the kit's `docs/arquitectura/` build (interactive diagram).
  When the kit regenerates its diagram, copy `docs/arquitectura/{index.html,assets,arquitectura.gif}` again.
- `README.md` — legacy text; the site itself is `index.html`.

## Adding a recipe

1. Pick a `<section class="zone">` in `index.html` (or add one: copy a zone, give it an `id`, a depth range, a
   stratum name, and a `--glow` color declared in `:root`; the depth meter picks it up automatically).
2. Add an `<a class="recipe-card">` inside its `.recipe-list` with `<h3>`, `<p>`, `.tags` and the `.go` icon.
   External repos open in a new tab (`target="_blank" rel="noopener"`, diagonal-arrow icon); sub-sites in this repo
   don't (straight-arrow icon).

## Commit Convention

Prefix format from history: `[RL/ADD]:` for new content, `[RL/MOD]:` for modifications.
