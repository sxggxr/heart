# particle-heart ❤️

An interactive 3D heart built with particles. Type any word and watch the heart dissolve and reform into that text, then return to its original shape.

🔗 **Live:** [particle-heart.netlify.app](https://particle-heart.netlify.app/)

![particle-heart demo](demo.gif)

## Features

- 3D particle heart with red/pink gradient
- Morphing animation from heart → text → heart
- Responsive layout for desktop, tablet and mobile (portrait & landscape)

## Tech stack

- [Three.js](https://threejs.org/) — 3D rendering
- [GSAP](https://gsap.com/) — animations
- [Google Fonts](https://fonts.google.com/) — Inter typeface

## File structure

```
particle-heart/
├── index.html
├── styles.css
├── main.js
└── README.md
```

## Usage

No build step needed. Just open `index.html` in a browser or deploy the folder to any static hosting (Vercel, Netlify, GitHub Pages).

1. Type a word in the input field (max 20 characters)
2. Press **Crear** or hit `Enter` ↵
3. Watch the particles morph into the text and back
