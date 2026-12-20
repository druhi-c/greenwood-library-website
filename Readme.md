# Greenwood Public Library Website

A minimal, editorial-style landing page for the Greenwood Public Library, built with **HTML and Tailwind CSS (CDN) only**. No other CSS frameworks or custom fonts are used.

## Files

- `index.html` – the full landing page
- `Readme.md` – this file

## How to run

Open `index.html` in a browser. An internet connection is needed for the Tailwind CDN and the placeholder images.

## Sections

1. Sticky navbar with backdrop blur, "Open Sat" badge, underline-on-hover links, and a "Visit Us" pill button (menu links hidden on mobile)
2. Hero with a light headline, two CTAs, a zoom-on-hover image, and a 4-column stats row
3. Sections grid (1 column on mobile, 2 on desktop) with six cards and per-card hover colours
4. Gallery with a 2x2 grid and zoom-on-hover images, each with a floor tag
5. Values bento grid built with column and row spans and pastel cards
6. About text laid out with `columns-1 sm:columns-2`
7. Membership with an info card plus Basic, Student (with "Popular" badge), and Family cards
8. Testimonial with a grayscale-to-colour avatar on hover
9. Contact block with a tinted background, address, hours, and two CTAs
10. Events 4-column grid
11. Multi-column footer with social circles and a legal links row

## Tailwind features used

- Extended `tailwind.config` with a custom `fadeUp` keyframe and `animate-fade-up` animation, applied with staggered `animation-delay` values in the hero
- `group` / `group-hover`, `transition-all`, `transition-colors`, `transition-transform`
- `max-w-7xl` containers and `overflow-hidden` on all scaled images

## Notes

Images are placeholders from picsum.photos.
