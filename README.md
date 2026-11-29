# Personal Portfolio — Diah Fitrianingrum

Three case studies, one HTML file, one CSS file, zero JavaScript. This repo holds the site itself, not a build pipeline pretending to be one.

**Live site:** https://diahfn.github.io/Portfolio/

## What's in here

- `index.html` — the page: case studies, skills breakdown, contact links
- `styles.css` — all styling and layout
- `Diah-Fitrianingrum.pdf` — the resume, in case scrolling isn't your thing

## Stack

Plain HTML and CSS. No React, no bundler, no `node_modules` folder eating your disk.

The architecture diagrams (IBM ACE flows, Kong Gateway routing) are hand-built SVG, animated with CSS keyframes when a case study is opened. The case toggles use `<details>` and the mobile menu uses `:target`, so there is no JavaScript at all.

## What it covers

- Where I work and what I actually build (enterprise middleware, API integration)
- Three real integration projects, each with the problem I hit, what I built, and the numbers that came out of it
- A skills breakdown by category instead of one giant tag cloud
- Ways to reach me

## Running it

Clone it, open `index.html`. That's the whole setup.
