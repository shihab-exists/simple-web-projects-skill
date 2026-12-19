---
name: simple-web-projects
description: >-
  Build clean, beginner-friendly static HTML5, CSS3, and JavaScript websites
  (single-page or multi-page, with optional Bootstrap 5 CDN) modeled after
  Agricultural Information Hub, Liberation War Archive, Personal Portfolio, and
  Blooming Oasis Online Plant Store. Use when the user asks for a simple,
  beginner-friendly website, specification-sheet project, or static web app
  without build tools or heavy frameworks.
---

# Simple Beginner-Friendly Web Projects

Follow these conventions when building static websites so the code stays easy
to read, maintain, grade, and run directly in any browser.

## 1. Core Principles

- **Zero build tools**: Plain HTML5, CSS3, and vanilla JavaScript only. No
  React, Vite, Webpack, or Node.js build steps unless explicitly requested.
- **Strictly external CSS and JS**: Put all styles in `style.css` and all
  scripts in `script.js`. Avoid inline `<style>` blocks and inline `<script>`
  tags in HTML files.
- **Flat, predictable folder layout**:
  - Single-page sites: `index.html`, `style.css`, `script.js`, plus local
    image files in the root or `images/`.
  - Multi-page sites: `index.html`, `about.html`, `contact.html`, and
    feature pages (`portfolio.html`, `services.html`, `product.html`), plus
    `style.css`, `script.js`, `images/`, and `media/`.
- **Offline-safe local assets**: Prefer local `.svg`, `.jpg`, or `.mp4` files
  over external image URLs that can break.

## 2. Choose the Right Pattern

1. **Vanilla Single-Page Showcase** (like *Agricultural Information Hub* or
   *Liberation War Archive*):
   - Sticky header with anchor links (`#home`, `#guides`, `#contact`).
   - Clean CSS Grid card layouts (`.grid`, `.card`) and category filter
     dropdowns (`filterItems(...)` in `script.js`).
   - Native HTML `<details><summary>` for expandable item details.
2. **Bootstrap 5 Multi-Page Website** (like *Personal Portfolio* or *Blooming
   Oasis Online Plant Store*):
   - Load Bootstrap 5.3 CSS & JS via jsDelivr CDN.
   - Use Bootstrap components where helpful: **Carousel** for hero banners,
     **Modal** for certificates/confirmation popups, **Accordion** for FAQs.
   - Keep custom hover transitions, custom list styling, and layout tweaks in
     `style.css`.

## 3. Standard Checklist

- [ ] **Navigation & Footer**: Present on every page with clear hover
      effects and working internal links.
- [ ] **Live Date & Time**: Include a footer element (e.g., `#liveDateTime`)
      updated every second in `script.js` using `new Date().toLocaleString()`.
- [ ] **Form Validation & Feedback**: Validate required fields in `script.js`
      using `addEventListener("submit", ...)` and show a clear Bootstrap alert
      or confirmation Modal.
- [ ] **SEO & Accessibility**: Include `<meta name="description">`,
      `<meta name="keywords">`, semantic tags (`<header>`, `<nav>`, `<main>`,
      `<section>`, `<footer>`), and `alt` text on all images.
- [ ] **Browser Verification**: Serve locally with `python3 -m http.server` and
      verify zero console errors, zero missing assets, and working interactive
      controls before finishing.
