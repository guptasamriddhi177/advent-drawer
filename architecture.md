# Architecture & Design

## Product
A small, fixed tribute page for the user's mother: a simple desk scene with three native disclosure drawers showing an ESP32 board, a deer drawn on a blackboard with the user's caption, and a short appreciation note.

## Architecture
- Static, dependency-free site using `index.html` and `styles.css`.
- Drawer interaction uses native `<details>/<summary>` and CSS transitions; no JavaScript, external libraries, server, or database.
- User-supplied images live in `assets/images/`; the page has no editing controls.
- The platform serves the project root on port 3000. `manus-routes.json` declares `/`.

## Visual direction
A restrained, warm desk palette: parchment background, medium wood-brown surface, sage accents, and a coral detail. The composition stays simple: a short headline, a single note card, and three plainly labeled drawers. Content is informal and affectionate, with a little playful slang. The drawers use hover/focus on desktop and native tap-to-open behavior on mobile.
