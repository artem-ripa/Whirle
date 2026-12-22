# Sushi Shinobi

Website for a sushi cafe with two locations in Cherkasy region, Ukraine.

**Live:** [artem-ripa.github.io/Whirle](https://artem-ripa.github.io/Whirle/)

## Features

- Three.js scenes: rotating sushi rolls in the hero and an animated background
- Menu loaded from JSON files, so the owner can change dishes and prices without touching code
- Admin panel built on Decap CMS (`/admin`)
- Responsive layout for desktop, tablet and mobile
- Structured data, sitemap and Open Graph tags for search and social previews

## Stack

HTML, CSS, vanilla JavaScript, Three.js, Decap CMS, GitHub Actions

## Run locally

```bash
npx serve -l 3000 .
```

Then open <http://localhost:3000>. No build step is needed.

## Structure

| Path | Purpose |
|---|---|
| `index.html` | Main page |
| `css/sushi.css`, `js/sushi.js` | Styles, 3D scenes and interactions |
| `data/` | Menu and site content |
| `admin/` | CMS config and setup guide |

Notes in Ukrainian for editing the content: [ONBOARDING.md](ONBOARDING.md).

## Author

Artem Ripa, [github.com/artem-ripa](https://github.com/artem-ripa)
