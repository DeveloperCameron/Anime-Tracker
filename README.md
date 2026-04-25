# Anime Log — Watch Tracker
 
A fully client-side anime tracking app built with vanilla JavaScript. Log anime you've watched, rate them, write notes, and search or filter your list in real time — no backend, no database, no frameworks.
 
🔗 **Live Site:** [developercameron.github.io/Anime-Tracker](https://developercameron.github.io/Anime-Tracker/)
 
---
 
## Overview
 
This project was built to demonstrate core JavaScript fundamentals in a real, usable app. Everything runs in the browser — data persists via localStorage so your list survives page refreshes and browser closes.
 
---
 
## Built With
 
- HTML5
- CSS3 — Grid, Flexbox, custom transitions
- Vanilla JavaScript (ES6+)
- localStorage API — client-side data persistence
- Google Fonts — Bebas Neue, DM Sans
- Deployed on GitHub Pages
---
 
## Features
 
- **Add entries** — title, 1–5 star rating, and freeform notes
- **Real-time search** — filters by title and notes content as you type
- **Filter by rating** — show only 4★+, 5★ only, or all entries
- **Sort controls** — newest, oldest, highest rated, lowest rated, A–Z
- **localStorage persistence** — data saves automatically, survives refresh
- **Live stats** — total watched count and average rating in the header
- **Delete entries** — remove any card with one click
- **Toast notifications** — feedback on add and delete actions
- **Input validation** — requires title and rating before saving
- **Enter key to submit** — keyboard-friendly UX
- Fully responsive — works on mobile and desktop
---
 
## JavaScript Concepts Demonstrated
 
| Concept | Where Used |
|---|---|
| DOM manipulation | Cards rendered dynamically from JS — no hardcoded HTML |
| localStorage | All entries saved and loaded from browser storage |
| Array methods | `.filter()`, `.sort()`, `.map()` used for search and display |
| Event handling | Search, filter, sort, add, delete all wired via JS |
| Input validation | Prevents empty or unrated submissions |
| XSS protection | User input escaped before rendering to the DOM |
 
---
 
## Running Locally
 
No dependencies or build steps needed.
 
```bash
git clone https://github.com/DeveloperCameron/Anime-Tracker.git
cd Anime-Tracker
open index.html
```
 
Your saved entries are stored in your browser's localStorage — they won't transfer between devices or browsers.
 
---
 
## Part of a Larger Portfolio
 
This project is one of three in my developer portfolio.  
👉 [View full portfolio](https://developercameron.github.io/Cameron_Portfolio/)
