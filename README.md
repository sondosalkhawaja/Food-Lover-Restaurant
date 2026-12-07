# Food Lover — Static Restaurant Website

A clean, responsive static website for a restaurant called "Food Lover". The project contains a single-page HTML site with a stylesheet and a collection of images used for the layout and content.

## Domain

Click here <a href="https://sondosalkhawaja.github.io/Food-Lover-Restaurant/">Food Lover</a> to see the full project (Best shown on Desktops).


## Project Overview

- Title: Food Lover
- Purpose: A small landing site for a restaurant showcasing hero, about, offers, menu, gallery, and contact sections.
- Tech: Plain HTML5, CSS3, Google Fonts (Quicksand), and Font Awesome for icons. No build tools or JavaScript required.

## Live preview

Open <a href="https://github.com/sondosalkhawaja/Food-Lover-Restaurant/blob/main/index.html" target="_blank">index.html</a> in a browser. For local development it's recommended to use VS Code's Live Server extension (or any static file server) to get live reload while editing.

## How to run

1. Clone or copy the project files to your machine.
2. From the project folder open <a href="https://github.com/sondosalkhawaja/Food-Lover-Restaurant/blob/main/index.html" target="_blank">index.html</a> in your browser, or run a static server. Example (VS Code Live Server recommended):

    - Open the workspace in VS Code and start Live Server.

No installation or build step is required.

## Files and structure

Top-level files:

- <a href="https://github.com/sondosalkhawaja/Food-Lover-Restaurant/blob/main/index.html" target="_blank">index.html</a> — the single-page site.
- <a href="https://github.com/sondosalkhawaja/Food-Lover-Restaurant/blob/main/style.css" target="_blank">style.css</a> — all styles for the site.
- <a href="https://github.com/sondosalkhawaja/Food-Lover-Restaurant/blob/main/favicon.ico">favicon.ico</a> — the site favicon.
- <a href="https://github.com/sondosalkhawaja/Food-Lover-Restaurant/tree/main/img">img/</a> - Images assets.

Folder layout (simplified):

```
.
├─ index.html
├─ style.css
├─ favicon.ico
└─ img/
   ├─ logo.png
   ├─ home_bg.jpeg
   ├─ about_img.png
   ├─ offer-background.jpg
   ├─ offer1.png
   ├─ ...
   └─ gallery6.jpeg
```

## External resources used

- Google Fonts: Quicksand (imported in <a href="https://github.com/sondosalkhawaja/Food-Lover-Restaurant/blob/main/style.css" target="_blank">style.css</a>).
- Font Awesome (CDN link in <a href="https://github.com/sondosalkhawaja/Food-Lover-Restaurant/blob/main/index.html" target="_blank">index.html</a>) for icons.

## Editing tips

- To change the layout/styles update <a href="https://github.com/sondosalkhawaja/Food-Lover-Restaurant/blob/main/style.css" target="_blank">style.css</a>.
- To edit site content change <a href="https://github.com/sondosalkhawaja/Food-Lover-Restaurant/blob/main/index.html" target="_blank">index.html</a> sections: `#about`, `#offers`, `#menu`, `#gallery`, `#contact`.
- Replace or add images in the <a href="https://github.com/sondosalkhawaja/Food-Lover-Restaurant/tree/main/img">img/</a> folder and update the `src` attributes in <a href="https://github.com/sondosalkhawaja/Food-Lover-Restaurant/blob/main/index.html" target="_blank">index.html</a>.

## Accessibility & responsiveness notes

- The site uses semantic HTML sections and smooth scrolling via `html { scroll-behavior: smooth; }`.
- Images should include descriptive `alt` attributes (most already have them; consider improving any that are generic).
- There is a responsive stylesheet included using media queries; test on different viewport widths.

## Suggested improvements / next steps

- Add a small JS form handler or integrate a backend to make the contact form functional.
- Add ARIA attributes and improve keyboard navigation for better accessibility.
- Add optimized image formats (webp) and lazy-loading for performance.
- Add a simple build pipeline (optional): a package.json + tooling (prettier, stylelint, imagemin) if you plan to expand the project.

## License

This project is provided as-is. Check the <a href="https://github.com/sondosalkhawaja/Food-Lover-Restaurant/blob/main/LICENSE" target="_blank">LICENSE</a> file for details.

---

Created by <a href="https://github.com/sondosalkhawaja" target="_blank" rel="noopener noreferrer">Sondos Alkhawaja</a>
