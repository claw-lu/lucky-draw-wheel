# Lucky Draw Wheel - Architecture

## Overview

A single-page web application for a lucky draw / prize wheel experience. Built with vanilla HTML, CSS, and JavaScript (no dependencies).

## File Structure

```
lucky-draw-wheel/
├── index.html       # Single-file app (HTML + CSS + JS)
└── doc/
    └── architecture.md
```

## Architecture Decisions

### Single-File Design
All code is in `index.html` to allow zero-config deployment (GitHub Pages, drag-and-drop, etc.).

### Canvas Rendering
- HTML5 Canvas API renders the spinning wheel
- Each participant gets a colored segment
- Text labels drawn per segment using `ctx.rotate()`

### Animation
- `requestAnimationFrame` loop for smooth 60fps animation
- Ease-out curve: `1 - (1-t)^4` for natural deceleration
- Duration: 4–5.5 seconds per spin

### Winner Determination
- Winner index picked via `Math.random()` before animation starts
- Rotation calculated to land pointer exactly on winner's segment center
- CSS animation modal with trophy and confetti effect

## Features
- Canvas-based spinning wheel
- 8 default participants (Alice, Bob, Charlie, Diana, Edward, Fiona, George, Hannah)
- Add/remove participants (max 30)
- Spin button + clickable center button
- Winner popup modal with confetti
- Responsive design (mobile-friendly)
- 16-color palette, cycles for >16 participants
