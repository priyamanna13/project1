# Priya Manna — Personal Portfolio (InternCircle Project 01)

A lightweight, responsive one-page personal portfolio built with semantic **HTML5** and **CSS3** (zero frameworks, zero build step) for the InternCircle Full Stack Web Development internship assignment.

## Features

- **Semantic HTML5**: Uses `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, and `<footer>` landmarks with a keyboard skip link and accessible focus states.
- **CSS Flexbox & CSS Grid**: Flexbox powers the header navigation, hero action buttons, and footer; CSS Grid structures the hero composition, about card, skills grid, and featured project cards.
- **Responsive Design**: Tested at `360px` (mobile), `768px` (tablet), and `1280px` (desktop), with a dedicated `@media (max-width: 700px)` breakpoint that stacks layouts and adapts navigation cleanly without horizontal overflow.
- **Editorial Visual Identity**: Preserves the paper-and-ink palette (`#FAFAF8`, `#0E0E0C`), faint drawing-paper grid, `Inter Tight` + `Instrument Serif` typography, and subtle botanical line-art accent from the main portfolio.

## Project Structure

```text
interncircle-portfolio/
├── index.html
├── style.css
├── images/
│   ├── aerotrace.jpg
│   ├── gau-setu.jpg
│   ├── git-atlas.jpg
│   └── priya-portrait.webp
└── README.md
```

## Featured Projects

1. **AeroTrace A(Q)I** — Urban air-quality intelligence platform ([Live](https://aerotrace-a-q-i.vercel.app/) | [GitHub](https://github.com/priyamanna13/AeroTrace-A-Q-I))
2. **GitAtlas** — Multi-agent GitHub repository analysis workspace ([GitHub](https://github.com/priyamanna13/GitAtlas-Hackathon))
3. **GauSetu** — Breed-specific dairy ecosystem mobile-first UI/UX prototype

## Design Decision I'm Proud Of

Preserving the **paper-and-ink editorial aesthetic** using only pure CSS3 (`Inter Tight` paired with italic `Instrument Serif`, a subtle `background-image` architectural grid, and a high-contrast `#0E0E0C` contact band) without any JavaScript or CSS frameworks. Even the portrait-oriented project screenshots (`GitAtlas` and `GauSetu`) use `object-fit: contain` inside framed `#11110f` containers so mobile UI recordings remain uncropped and legible across all screen sizes.
