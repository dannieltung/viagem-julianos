# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single self-contained static web page (`index.html`) — a romantic travel pitch (in Brazilian Portuguese) for a 16-day trip through Friuli (Italy) and the Julian Alps (Slovenia). There is no build step, no dependencies, no tests, no server. Everything (HTML, CSS, content) lives inline in `index.html`. `README.md` is a one-line stub.

## Developing

- **Preview**: open `index.html` directly in a browser, or serve the folder (`python3 -m http.server`) and visit it.
- There is nothing to build, lint, or test. Changes to `index.html` are visible on browser refresh.

## Architecture

The page is a full-screen, vertical scroll-snap deck of `<section class="slide">` panels. The order of sections in the document is the order they appear in the deck.

Slide variants, each a CSS class controlling layout/theme defined in the single `<style>` block:
- `.cover` — opening hero
- `.manifesto`, `.rhythm` — light/dark editorial text slides (the "idea" and the trip timeline)
- `.has-strip` — a stage slide with a full-bleed background plus a right-edge two-photo `.strip` (strip only shows ≥900px)
- `.gallery` — a CSS-grid photo gallery; `figure.tall` / `figure.wide` span extra rows/columns
- `.close` — final call-to-action

Shared building blocks inside a slide: `.bg` (background photo), `.scrim` (gradient overlay for text legibility), `.content` (the text column), `.num`/`.place`/`.lede`/`ul.hi` (caption, location, paragraph, pill tags).

Theme colors are CSS custom properties on `:root` (`--paper`, `--ink`, `--soca`, `--forest`, etc.). Typography uses Google Fonts (Fraunces serif for headings, Inter for body), loaded via `<link>`.

## Conventions

- **All photos are remote** Google `lh3.googleusercontent.com/place-photos/...` URLs hardcoded in inline `style="background-image:..."` or `<img src>`. There are no local image assets. The same photo URL is intentionally reused across several slides.
- **Print / PDF export is a supported output**: an `@media print` block forces one slide per landscape page and forces background/photo printing (`print-color-adjust:exact`). Preserve this when restructuring slides — test by printing to PDF, not just on-screen.
- Content is Brazilian Portuguese; keep copy in `pt-BR` and the tone intimate/editorial.
