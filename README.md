# For My Secret Santa 🎀

An interactive, multi-chapter digital thank-you gift built as a single self-contained HTML file.

## Overview

Each chapter pairs a gift photo and personal thank-you note with a mini-game that unlocks the next chapter, culminating in an animated finale reveal:

1. **Opening Letter** — Welcome message and start button.
2. **Chapter 1: Coffee Mug** — *"Best Bro in the Universe"* polaroid & 3×4 Memory Match.
3. **Chapter 2: Peace Lily & Muffin** — *Calm & Cozy* polaroid & 9×9 Pastel Garden Maze (arrow keys, WASD, or on-screen controls).
4. **Chapter 3: Perfume** — *The Perfume (That Made Me Dance)* polaroid & Hit the Mole mini-game.
5. **Chapter 4: Crossbody Backpack** — *The Crossbody Backpack* polaroid & Tricky Switch Puzzle.
6. **Chapter 5: Grand Finale** — Animated multi-stage transition from colored `"REBECCA"` characters into the final portrait photo, followed by a thank-you note.

## Features

- **Self-Contained Delivery**: All gift photos, the finale portrait, and background music are embedded directly inside [`For My Secret Santa.html`](./For%20My%20Secret%20Santa.html) as base64 data URIs so it works offline from a single file (internet access is only used for Google Fonts and Tailwind CSS CDN).
- **Looped Background Music**: Plays continuously across chapters with an automatic first-interaction fallback for browser autoplay policies and a fixed bottom-right mute/unmute button (`🔊` / `🔇`).
- **Progress Navigation**: Top progress ribbon tracks unlocked chapters so completed levels can be revisited.

## Running Locally

Open [`For My Secret Santa.html`](./For%20My%20Secret%20Santa.html) directly in any modern web browser (Chrome, Edge, Firefox, or Safari).

## Repository Files

- `For My Secret Santa.html` — Complete interactive web page with embedded media.
- `README.md` — Project documentation.
- `.gitignore` — Ignores OS, editor, and temporary files.
- `.gitattributes` — Enforces consistent LF line endings and binary asset handling.
- `.nojekyll` — Disables Jekyll preprocessing when hosted on GitHub Pages.
