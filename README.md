# DoubleCup Studios — Landing Page

## Project Structure

```
doublecup_project/
├── index.html                  ← Main HTML (entry point)
├── README.md                   ← This file
└── assets/
    ├── css/
    │   └── styles.css          ← All styles (design tokens, layout, animations, lightbox)
    ├── js/
    │   └── main.js             ← All JavaScript (3D viewer, lightbox, lang toggle, interactions)
    ├── images/
    │   ├── favicon.png         ← Favicon (transparent background, full size)
    │   ├── favicon-32.png      ← Favicon 32×32
    │   ├── favicon-64.png      ← Favicon 64×64
    │   ├── shadow_warrior.png  ← Portfolio: character normal map
    │   ├── skull_operative.png ← Portfolio: Skull Operative character
    │   ├── sacred_blade.png    ← Portfolio: low poly katana
    │   ├── katana_detail.png   ← Portfolio: katana detail view
    │   ├── base_mesh.png       ← Portfolio: T-pose wireframe
    │   ├── dark_operative.png  ← Portfolio: character sculpt
    │   └── prototype_engine.png← Portfolio: in-engine prototype
    └── model/
        ├── doublecup.obj       ← 3D model (OBJ format)
        └── doublecup.mtl       ← 3D model materials (MTL format)
```

## How to Run

Open `index.html` directly in a browser, **or** serve with a local server for best results:

```bash
# Python
python3 -m http.server 8080

# Node.js (npx)
npx serve .
```

Then visit: http://localhost:8080

## Features

- **3D Interactive Logo** — Three.js OBJ viewer with procedural styrofoam + crystal liquid textures
- **Crystal Text Logo** — SVG layered effect mimicking faceted 3D lettering
- **Lightbox Gallery** — Click any portfolio image to expand; keyboard ←→ and swipe navigation
- **Language Toggle** — EN / PT-BR full page translation (no reload)
- **Dark Fantasy Aesthetic** — PS1 retro grid, scanlines, noise, VT323 pixel font
- **Responsive** — Mobile-friendly layout

## External Dependencies (CDN)

- **Three.js r128** — 3D rendering (loaded from cdnjs.cloudflare.com)
- **Google Fonts** — VT323, Share Tech Mono, Cinzel (loaded via @import in CSS)

> All other assets are local — no other external dependencies.

## Notes

- The `.obj` / `.mtl` files are included for reference; the 3D viewer uses
  pre-parsed geometry baked into `main.js` for instant loading (no runtime OBJ parsing).
- Texture for the 3D model is procedurally generated in JS (Canvas API) to match
  the original reference images (white styrofoam cup body + purple crystal liquid).
