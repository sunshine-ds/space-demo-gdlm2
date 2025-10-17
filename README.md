# Hello Space

A tiny, single-file HTML page that says "Hello Space" — fully responsive and built with Tailwind CSS. This project is intentionally minimal and polished: a beautiful, accessible landing card with a starry background, dark-friendly design, and a couple of small interactions (copy text, share, theme toggle).

## Features

- Single-file (index.html) — drop-in and ready to open
- Built with Tailwind CSS via CDN for fast styling
- Fully responsive: looks great on phones, tablets, and desktops
- Accessible: semantic markup, focus states, and reduced-motion awareness
- Small UI interactions implemented with inline JavaScript:
  - Copy "Hello Space" to clipboard
  - Toggle theme (dark/light) persisted in localStorage
  - Share link (Web Share API with clipboard fallback)
- Decorative: procedurally generated stars and subtle nebula overlay

## Usage

1. Download or clone the repository and open `index.html` in a modern browser.

   - No build step required.
   - Works offline after first CDN load (if your browser has cached Tailwind CDN script).

2. Interact with the page:

   - Click "Copy Text" to copy "Hello Space" to your clipboard.
   - Click "Toggle Theme" to switch between dark and light appearances.
   - Click "Share" to invoke the native share dialog, or copy the page URL.

## Development

This project intentionally contains everything in a single HTML file. If you want to modify the greeting or tweak styles:

- Open `index.html` in your editor.
- Edit the <h1> content to change the displayed text.
- Adjust Tailwind configuration inside the top <script> block.

Because Tailwind is loaded via CDN, you can also add utility classes directly in the markup.

## Compatibility

Works in modern browsers (Chrome, Edge, Firefox, Safari). The Web Share API and clipboard may have limited support on older browsers — fallbacks are provided where reasonable.

## License

This project is licensed under the MIT License. See the included LICENSE file for details.
