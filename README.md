# Neon Glow Effect Card (HTML + CSS)

A simple, step-by-step guide to build an animated neon card with pure CSS.

## What you’ll learn
- Center a card with Flexbox
- Make neon glows with `box-shadow`
- Add an animated gradient border with `::before`
- Use basic keyframe animation

## What you need
- Basic HTML and CSS knowledge (tags, classes, selectors)
- A code editor (e.g., VS Code)
- A modern browser

## Project files
- index.html — HTML structure with comments
- style.css — Fully commented CSS
- README.md — This guide

## How to build it (quick steps)
1) Reset defaults  
   In `style.css`, set margin/padding to 0 and `box-sizing: border-box`.
2) Page background and centering  
   On `body`, set a dark background and `display: flex; justify-content: center; align-items: center; min-height: 100vh;`.
3) Card base  
   Create `.neon-card` with a dark gradient, rounded corners, padding, and one soft `box-shadow`.
4) Hover glow  
   Add multiple `box-shadow` values on `.neon-card:hover` to get a stronger glow and a slight lift with `transform: translateY(-8px);`.
5) Animated border (fun part)  
   Use `.neon-card::before` with a colorful linear gradient, `background-size: 400% 400%`, and an animation like `animation: gradient-rotate 2s linear infinite;`. Masking (`mask-composite` / `-webkit-mask-composite`) keeps only the border visible.
6) Content  
   Add a decorative number, an icon box, a heading, a short description, a list with custom checkmarks, and small tool badges.

## Customize
- Colors: swap the purple hex codes (e.g., `#6b5ce7`) for your own colors.
- Glow strength: change the `rgba` alpha values in `box-shadow`.
- Speed: change the animation time (e.g., `gradient-rotate 1.5s linear infinite` for faster).
- Size: adjust `max-width` and `padding` on `.neon-card`.

## Common fixes
- Border not visible: ensure `.neon-card` is `position: relative` and `::before` has `content: ''`.
- Card not centered: check `display: flex`, `justify-content: center`, `align-items: center`, `min-height: 100vh` on `body`.
- Hover not working: confirm the selector is `.neon-card:hover` and transitions exist on the base card.

## License
Free to use for learning and personal projects.
