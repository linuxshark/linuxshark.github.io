# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

GitHub Pages site (linuxshark.github.io) — a collection of IT/VoIP/Cloud/AI recipes. Static HTML, no build step
(`.nojekyll`): GitHub Pages serves `master` as is.

## Structure

- `index.html` — the whole portal: hero, then «Knowledge Base» with collapsible categories (`.category`). Each recipe
  is an `<a class="recipe-card">` linking to its GitHub repo (or to a sub-site in this repo). Categories today:
  AI & Agents, Secrets, Asterisk, Linux, Cloud Computing.
- `dojo/` — sub-site for `agentic-dojo-kit` (Spanish): `index.html` landing, `dojo-ninja.svg` mascot,
  `arquitectura.gif`, and `arquitectura/` = a copy of the kit's `docs/arquitectura/` build (interactive diagram).
  When the kit regenerates its diagram, copy `docs/arquitectura/{index.html,assets,arquitectura.gif}` again.
- `README.md` — legacy text; the site itself is `index.html`.

## Adding a recipe

1. Pick a category in `index.html` (or add one: header with `.category-icon.<name>` + `.dot.<name>` colors in the
   `<style>` block).
2. Add an `<a class="recipe-card">` with `<span class="dot <name>">`, `<span class="text">` and the arrow, and bump
   `.category-count`. External repos open in a new tab (`target="_blank" rel="noopener"`); sub-sites in this repo
   don't.

## Commit Convention

Prefix format from history: `[RL/ADD]:` for new content, `[RL/MOD]:` for modifications.
