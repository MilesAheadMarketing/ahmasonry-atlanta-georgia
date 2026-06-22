# AH Masonry — AGENTS.md

## Project Type

Static HTML/CSS marketing website. No build pipeline, no framework, no JavaScript.

## File Structure

```
/
├── index.html      # Single-page site with all sections
├── style.css       # All styles — reset, typography, layout, components, responsive
└── README.md       # Setup and customization notes
```

## Architecture Decisions

- **No JavaScript**: The mobile nav toggle uses a hidden `<input type="checkbox">` paired with a `<label>` and CSS sibling selectors (`~`). Smooth scrolling is handled by `scroll-behavior: smooth` on `html`.
- **Single file**: Everything is in one `index.html` to keep deployment trivially simple and minimize HTTP requests.
- **No external dependencies**: No CDN links, no Google Fonts (system fonts only), no icon libraries (inline SVG).
- **Responsive via CSS Grid + Flexbox**: Three breakpoints — desktop (>960px), tablet (≤960px), mobile (≤640px).
- **Semantic HTML**: Uses `<header>`, `<main>`, `<footer>`, `<nav>`, `<section>`, `<article>`, `<figure>`, and ARIA attributes throughout.
- **Image placeholders**: All portfolio/project images are CSS-styled div placeholders. Replace with `<img>` tags when real photos are available.

## Coding Conventions

- CSS is organized top-to-bottom: reset → typography → layout → buttons → nav → sections in DOM order → responsive
- Each CSS block is preceded by a comment heading (e.g., `/* === HERO SECTION === */`)
- Each HTML section has a comment label (`<!-- ========== HERO SECTION ========== -->`)
- Color palette is documented in a comment block at the top of `style.css`
- Hover/focus transitions use `0.18s–0.22s ease` consistently
- All interactive elements have `:focus-visible` styles for keyboard accessibility

## SEO

- `<title>` includes primary keyword phrase
- `<meta name="description">` with service + location
- Proper heading hierarchy: one `<h1>` per section, `<h2>` for section titles, `<h3>` for cards
- `aria-label` and `aria-labelledby` used throughout
- `alt` text pattern established for image placeholders

## Form

The bid form (`<form class="bid-form">`) currently has `action="#"`. To make it functional:
- **Netlify Forms**: Add `data-netlify="true"` and a hidden `input[name="form-name"]` — Netlify will handle submissions automatically.
- Any other backend: point `action` at the handler endpoint.
