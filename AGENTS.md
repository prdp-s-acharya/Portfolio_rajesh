# AGENTS.md

## Project Overview
This is a simple static HTML portfolio website.

## Architecture
- **Single Page**: The entire site is contained within `index.html`, including CSS and JavaScript.
- **Image Gallery**: Images are loaded dynamically from a list defined in `images/image-list.js`.

## Developer Guide
### Running the Project
No build process or dependencies are required.
- Open `index.html` directly in any modern web browser.

### Adding New Images
1. Add the image file to the `images/` directory.
2. Add the filename to the `GALLERY_IMAGES` array in `images/image-list.js`.

## Key Features & Logic
- **Theme Toggle**: Implements light and dark modes via a `light-mode` class on the `body`.
- **View Toggle**: Supports both a stacking list view (default) and a grid view via the `grid-mode` class.
- **Animations**: Uses `requestAnimationFrame` and `getBoundingClientRect` for smooth, scroll-based card animations.
- **Infinite Scroll**: Automatically appends more sets of images when the user reaches the bottom of the page.
