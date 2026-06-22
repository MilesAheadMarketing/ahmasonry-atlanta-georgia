# AH Masonry Website

A professional, static marketing website for **AH Masonry** — a family-owned masonry contractor serving Metro Atlanta and North Georgia with 40+ years of experience.

## Key Technologies

- Pure **HTML5** (semantic, accessible markup)
- Pure **CSS3** (CSS Grid, Flexbox, custom properties, responsive design)
- No JavaScript frameworks, no CSS frameworks, no external dependencies

## Sections

| Section | Purpose |
|---|---|
| Navigation | Sticky nav with mobile hamburger (CSS-only toggle) |
| Hero | Bold headline, stats bar, dual CTAs |
| Services | 6 service cards with SVG icons |
| Why Choose Us | 6 value proposition cards |
| Commercial Masonry | Two-column layout targeting GCs and builders |
| Residential Masonry | Two-column layout for homeowners |
| Portfolio | 4 project placeholders |
| About | Company story and stats |
| Contact / Bid Form | Info panel + styled bid request form |
| Footer | Brand, services nav, contact |

## Running Locally

Since this is a static HTML/CSS site, simply open `index.html` in a browser:

```bash
# Option 1: Open directly
open index.html

# Option 2: Serve with any static server
npx serve .
# or
python3 -m http.server 8080
```

No build step required.

## Customization

- **Colors** — defined as comments at the top of `style.css`
- **Phone number** — appears in the nav CTA, contact section, and footer; search for `678-662-4976`
- **Portfolio images** — replace `.image-placeholder` divs with `<img>` tags pointing to real photos
- **Form action** — update the `action` attribute on `.bid-form` to your form handler endpoint (Netlify Forms recommended)
