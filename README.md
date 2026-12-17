# For My Secret Santa 🎀

An interactive, multi-chapter digital thank-you gift built as a static web experience.

## Overview

Each chapter pairs a gift photo and personal thank-you note with a mini-game that unlocks the next chapter, culminating in an animated finale reveal:

1. **Opening Letter** — Welcome message and start button.
2. **Chapter 1: Coffee Mug** — *"Best Bro in the Universe"* polaroid & 3×4 Memory Match.
3. **Chapter 2: Peace Lily & Muffin** — *Calm & Cozy* polaroid & 9×9 Pastel Garden Maze (arrow keys, WASD, or on-screen controls).
4. **Chapter 3: Perfume** — *The Perfume (That Made Me Dance)* polaroid & Hit the Mole mini-game.
5. **Chapter 4: Crossbody Backpack** — *The Crossbody Backpack* polaroid & Tricky Switch Puzzle.
6. **Chapter 5: Grand Finale** — Animated multi-stage transition from colored `"REBECCA"` characters into the final portrait photo, followed by a thank-you note.

## Features

- **Organized Static Assets**: Photos and background music are stored cleanly under [`assets/`](./assets/) so [`index.html`](./index.html) stays lightweight and fast to load.
- **Looped Background Music**: Plays continuously across chapters with an automatic first-interaction fallback for browser autoplay policies and a fixed bottom-right mute/unmute button (`🔊` / `🔇`).
- **Progress Navigation**: Top progress ribbon tracks unlocked chapters so completed levels can be revisited.

## Running Locally

Serve the repository folder over HTTP (for example `npx serve` or VS Code Live Server) so canvas pixel sampling for the final `"REBECCA"` character portrait runs without `file://` origin restrictions, then open `http://localhost:<port>/`.

## Repository Files

- `index.html` — Main interactive web page.
- `assets/` — Gift photos (`1-coffee-mug.jpg` through `5-my-santa.jpg`) and `background-music.mp3`.
- `vercel.json` — Vercel routing configuration serving `index.html` at `/` while preserving `/assets/*`.
- `README.md` — Project documentation.
- `.gitignore` — Ignores OS, editor, and temporary files.
- `.gitattributes` — Enforces consistent LF line endings and binary asset handling.
- `.nojekyll` — Disables Jekyll preprocessing when hosted on GitHub Pages.
